# Utils module

The `utils` module holds small helpers that the other modules share: logging, deferred work at the end of a loop turn, streams over regular files and pipes, string helpers, and the shared enums and constants. It has no lifecycle of its own: `Logger` and `Scheduler` are singletons, and file and pipe streams are owned by whoever creates them.

| Class / file    | Role                                                                      | Node.js equivalent     |
| --------------- | ------------------------------------------------------------------------- | ---------------------- |
| `Logger`        | Prints log lines by level.                                                | `console`              |
| `Scheduler`     | Runs `onScheduled()` on registered objects at the end of the loop turn.   | `setImmediate`         |
| `FileReader`    | `ReadableStream` over a regular file.                                     | `fs.createReadStream`  |
| `FileWriter`    | `WritableStream` into a regular file.                                     | `fs.createWriteStream` |
| `PipeReader`    | `ReadableStream` over the read end of a pipe, watched by epoll.           | `child.stdout`         |
| `PipeWriter`    | `WritableStream` into the write end of a pipe, watched by epoll.          | `child.stdin`          |
| `StringUtils`   | String helpers in namespace `util`.                                       | —                      |
| `Enums`         | Shared enums: error codes, log levels, states, close reasons.             | —                      |
| `Constants`     | Shared limits and timeouts in namespace `cfg`.                            | —                      |

`PipeReader` and `PipeWriter` are `Pollable`s and register with the `ServerLoop`, so unlike the rest of utils they depend on net.

---

## Logger

Singleton. Writes `[LEVEL] message (code N)`: errors go to `std::cerr`, everything else to `std::cout`. Lines below the current mode are skipped. The default mode is `LOG_INFO`.

### Public methods

**`static Logger& instance()`**: returns the single Logger.

**`void setMode(LogCode mode)`**: sets the lowest level that is printed (`LOG_DEBUG`, `LOG_INFO`, `LOG_WARNING`, `LOG_ERROR`).

**`void debug(ErrCode err, const std::string& message)`**, **`info(...)`**, **`warning(...)`**, **`error(...)`**: log one line at that level.

- `err`: the error code printed with the message.
- `message`: the text.

**`void errorNoAlloc(ErrCode err, const char* message)`**: same as `error()`, but takes a C string, so it can be used after `std::bad_alloc` without building a `std::string`.

---

## Scheduler

Singleton that defers work to the end of the current loop turn, when no callback is running. An object implements `Schedulable` (one method, `onScheduled()`) and registers itself. Each registration runs once; to run again, the object schedules itself again.

Groups (`SchedulerType`):

| Type         | Used by                                         |
| ------------ | ----------------------------------------------- |
| `SC_STREAM`  | `ReadableStream`: delivers the "data available" notification |
| `SC_HANDLER` | `Router`: deletes finished handlers             |
| `SC_REQ_RES` | `HttpConnection`: deletes the request/response pair and resets |
| `SC_TIMEOUT` | `HttpKeeper`: checks connection deadlines       |

`run()` works in three steps:

1. **Drain** `SC_STREAM`, then `SC_HANDLER`, then `SC_REQ_RES`. Each group runs until it is empty, so an object scheduled into a group while that group runs is executed in the same turn.
2. **Run `SC_TIMEOUT` once.** It is not drained, because `HttpKeeper` schedules itself again every time it runs: an object that schedules itself here runs in the next turn. It runs after step 1, so the deadlines already include the data the connections read in this turn.
3. **Drain** the same three groups again, so a connection closed by a timeout is torn down in the same turn.

Before a group runs, its set is swapped out; draining repeats this until the set stays empty. An object scheduled into an earlier group while a later group runs waits for the second drain. During the second drain, it waits for the next turn.

**Deletion order.** Handlers (`SC_HANDLER`) are deleted before request/response pairs (`SC_REQ_RES`), and both before the `ServerLoop` deletes closed connections and Sockets after `run()`. So a stream is always deleted after its consumer (see `DOCS.md`, section 4).

### Public methods

**`static Scheduler& instance()`**: returns the single Scheduler.

**`void schedule(Schedulable* owner, SchedulerType type)`**: registers `owner` in the group. Registering twice in the same turn has no extra effect.

- `owner`: the object whose `onScheduled()` will run. Not owned.
- `type`: the group.

**`void unschedule(Schedulable* owner)`**: removes `owner` from every group. Must be called before the object is deleted.

**`void run()`**: runs the three steps above. `ServerLoop::endTurn()` calls it once per turn, after the ready fds have been handled and before closed Sockets are deleted, and once more at shutdown. `epoll_wait` waits at most `cfg::EPOLL_TIMEOUT`, so it also runs when no fd is ready.

---

## FileReader

`ReadableStream` over a regular file, used to send a file through a `Pipeline` (static files, error pages). Regular files need no epoll readiness, so it reads directly: on `open()` it reads chunks of `cfg::RECV_CHUNK` until the queue is full or the file ends. When the consumer drains the queue, `_produce()` reads again. At the end of the file it ends the stream and closes the fd. A read error destroys the stream with `ERR_READ`. Not copyable.

### Public methods

**`FileReader(size_t bufferLimit)`**: creates the stream without a file.

- `bufferLimit`: the byte limit of the queue (`cfg::STREAM_BUFFER_LIMIT`).

**`~FileReader()`**: closes the fd.

**`ErrCode open(const std::string& path)`**: opens the file and starts reading.

- `path`: the file path.
- Returns `ERR_SUCCESS`, `ERR_NOT_FOUND`, `ERR_IS_DIR`, `ERR_FORBIDDEN` (not a regular file or not readable), `ERR_FAILURE`, or `ERR_READ` when the first read fails (the stream is then already destroyed).

**`size_t getSize() const`**: the file size, for `Content-Length`.

---

## FileWriter

`WritableStream` into a regular file, used for uploads. It writes each chunk directly, confirms the written bytes, and closes the fd when the stream ends. If the stream is destroyed, or deleted before it ends, the unfinished file is removed (`unlink`). A write error destroys the stream with `ERR_WRITE`. Not copyable.

### Public methods

**`FileWriter(size_t bufferLimit)`**: creates the stream without a file.

- `bufferLimit`: the byte limit of the queue (`cfg::STREAM_BUFFER_LIMIT`).

**`~FileWriter()`**: if the file is still open, closes and removes it.

**`ErrCode open(const std::string& path)`**: creates or truncates the file (mode `0644`).

- `path`: the file path.
- Returns `ERR_SUCCESS`, `ERR_IS_DIR`, `ERR_FORBIDDEN` (exists but not a regular file or not writable) or `ERR_FAILURE`.

**`const std::string& getPath() const`**: the opened path.

---

## PipeReader

`ReadableStream` over the read end of a pipe, used for a Cgi script's stdout (see `CGI.md`). Unlike a regular file, a pipe may only be read after epoll reports it ready, so the reader is also a `Pollable` registered with the `ServerLoop`. It owns the fd. Not copyable.

- **Reading:** on `EPOLLIN` it reads up to `cfg::RECV_CHUNK` once and pushes the bytes. When the queue is full, it removes the fd from epoll, and `_produce()` registers it again. A 0 event mask would not be enough: epoll always reports `EPOLLHUP`, so once the script exited, a paused reader would wake the loop on every turn.
- **End:** `read()` returning 0 ends the stream with `pushEnd()`, and the fd is removed from epoll.
- **Hang-up:** the writer has closed. The reader reads once more. Level-triggered epoll reports the hang-up again until `read()` returns 0.
- **Errors:** a failed `read()` or `EPOLLERR` destroys the stream with `ERR_READ`.
- **Destroy and destructor:** remove the fd from epoll and close it.

### Public methods

**`PipeReader(size_t bufferLimit, int fd, ServerLoop& loop)`**: wraps the fd. Nothing is registered until `setup()`.

- `bufferLimit`: the byte limit of the queue (`cfg::STREAM_BUFFER_LIMIT`).
- `fd`: a non-blocking read end of a pipe. The reader owns it from now on.
- `loop`: the loop to register with.

**`~PipeReader()`**: removes the fd from epoll if it is still registered, and closes it.

**`ErrCode setup()`**: registers the fd with `EPOLLIN`. Returns `ERR_EPOLL_ADD` on failure.

**`int getFd() const`**: returns the fd (`-1` once closed).

**`void handleEpollIn()`**, **`void handleEpollHangUp()`**, **`void handleEpollError()`**: the reading, hang-up and error steps described above. Called by the loop.

**`void handleEpollOut()`**: does nothing.

---

## PipeWriter

`WritableStream` into the write end of a pipe, used for a Cgi script's stdin. Like `PipeReader`, it is a `Pollable` registered with the `ServerLoop`, and it owns the fd. Not copyable.

- **Writing:** on `EPOLLOUT` it pulls a chunk, if it has none left over, and calls `write()` once. It keeps the bytes the pipe did not take for the next `EPOLLOUT`, and confirms the written bytes with `confirmDelivery()`.
- **Interest:** when there is nothing to write, it stops watching `EPOLLOUT`. `write()` and `end()` turn it on again (`_consume()`).
- **End:** when the writer has ended and every byte is confirmed, `_final()` removes the fd from epoll and closes it, so the reader of the pipe gets EOF. It then calls `finishStream()`.
- **Errors:** a failed `write()` or `EPOLLERR` (the reading end was closed) destroys the stream with `ERR_WRITE`.
- **Destroy and destructor:** remove the fd from epoll and close it.

### Public methods

**`PipeWriter(size_t bufferLimit, int fd, ServerLoop& loop)`**: wraps the fd. Nothing is registered until `setup()`.

- `bufferLimit`: the byte limit of the queue (`cfg::STREAM_BUFFER_LIMIT`).
- `fd`: a non-blocking write end of a pipe. The writer owns it from now on.
- `loop`: the loop to register with.

**`~PipeWriter()`**: removes the fd from epoll if it is still registered, and closes it.

**`ErrCode setup()`**: registers the fd with `EPOLLOUT`. Returns `ERR_EPOLL_ADD` on failure.

**`int getFd() const`**: returns the fd (`-1` once closed).

**`void handleEpollOut()`**, **`void handleEpollError()`**: the writing and error steps described above. Called by the loop.

**`void handleEpollIn()`**, **`void handleEpollHangUp()`**: do nothing.

---

## StringUtils

Free functions in namespace `util`.

**`bool parseSize(const std::string& str, size_t& out)`**: parses a size such as `"1024"`, `"10K"`, `"5M"`, `"1G"` (units are powers of 1024, any case). Returns `false` on an empty value, a bad character or overflow.

**`bool percentDecode(const std::string& in, std::string& out)`**: decodes `%XX` escapes (`"%20"` → `" "`). Returns `false` on a bad escape or an encoded NUL byte.

**`std::string toLower(const std::string& str)`**: returns a lowercase copy.

**`bool normalizePath(const std::string& path, std::string& out)`**: removes empty parts, `.` and `..` (`"a/./b/../c"` → `"a/c"`). The result has no leading or trailing slash. Returns `false` if `..` goes above the start.

**`std::string trim(const std::string& str)`**: returns a copy without leading and trailing spaces and tabs.

---

## Enums and Constants

`Enums.hpp` holds the enums shared between modules, such as `ErrCode` (also used as the program's exit code).

`Constants.hpp` holds the shared limits and timeouts in namespace `cfg`. The other docs refer to them by name.
