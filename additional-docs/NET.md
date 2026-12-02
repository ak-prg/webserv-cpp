# Net module

The `net` module waits for the kernel and moves raw bytes. It runs the single epoll loop, accepts clients and reads and writes client sockets. It knows nothing about HTTP. Where it has to tell a higher module about something (a new connection, a closed one), it calls the `NetCallbacks` interface that the higher module implements.

| Class          | Role                                                                         | Node.js / libuv equivalent        |
| -------------- | ---------------------------------------------------------------------------- | --------------------------------- |
| `ServerLoop`   | The epoll loop. Calls the owner of each ready fd, lets closed sockets linger, then deletes them. | libuv event loop                  |
| `Acceptor`     | One listening socket per `host:port`. Accepts clients and creates `Socket`s. | `net.Server`                      |
| `Socket`       | One client connection, readable and writable at once.                        | `net.Socket` (Duplex)             |
| `Pollable`     | Interface for every object that owns an fd registered in the loop.           | libuv handle                      |
| `NetCallbacks` | Interface for the subscriber of new and closed sockets (`http::Keeper`).     | `'connection'` / `'close'` events |

Dependencies: `templates → streams → net → http, cgi`. `Socket` inherits from both stream base classes, so net depends on streams.

---

## Core ideas

### One loop turn

1. `epoll_wait` waits up to `cfg::EPOLL_TIMEOUT`. If a signal interrupts it (`EINTR`), the wait simply starts again.
2. For each ready fd, the loop calls its owner:
    - `EPOLLERR` → `handleEpollError()` only;
    - otherwise, in this order: `EPOLLIN` → `handleEpollIn()`, `EPOLLOUT` → `handleEpollOut()`, `EPOLLHUP` → `handleEpollHangUp()`.

    A hang-up is often reported together with the peer's last data (`EPOLLIN | EPOLLHUP`), for example when a Cgi script writes its output and exits. Calling `handleEpollIn()` first means that data is read before the hang-up is handled. epoll always reports `EPOLLERR` and `EPOLLHUP`, even for an fd whose event mask is 0.
3. `endTurn()`:
    - `Scheduler::instance().run()` (utils) runs the work that other modules deferred during the turn;
    - for each socket passed to `scheduleClose()`, the loop calls its subscriber's `onClose(socket)` and then starts the Socket's lingering (`startLinger()`, see "Graceful close"). Sockets come last, so everything that uses a Socket has already been dealt with;
    - the loop deletes every lingering Socket whose lingering is done (`isLingerDone()`). Deleting a Socket closes its fd.
4. If the memory reserve was used up, the loop allocates it again.

The loop ends after the turn in which `stop()` was called or a stop signal arrived (see "Stop signals"). The owner of the loop (`App`) then calls `endTurn()` once more during shutdown, to delete what the shutdown closed. Sockets still lingering then are deleted by `~ServerLoop()`.

### Stop signals

`SIGINT` (Ctrl-C) and `SIGTERM` (`kill`) stop the server cleanly instead of killing it. `App` installs `ServerLoop::onSignal()` for both with `signal()`. The handler only sets the static flag `s_stopRequested` (`volatile sig_atomic_t`), the one thing a signal handler may safely do. The signal also interrupts `epoll_wait` with `EINTR`: the loop goes back to its condition, sees the flag and returns `ERR_SUCCESS`. A signal handler gets no user pointer, so the flag must be static; it is a private member of `ServerLoop`, not a global variable.

The loop never registers an fd itself. Each owner registers its own fd and stores itself as `epoll_event.data.ptr`, so the loop needs no fd → object map. Registered fds are listening sockets (`Acceptor`), client sockets (`Socket`) and Cgi pipes (`PipeReader`, `PipeWriter` in utils). epoll is level-triggered: an fd that is still ready is reported again on the next turn.

### Deferred deletion

Callbacks run synchronously. If a Socket were deleted when it reports a close, the call stack would return into a method of an object that no longer exists. So a closing Socket is only marked with `scheduleClose()`, and the loop deals with it at the end of the turn, when none of its methods is running. Other objects defer their work the same way through `Scheduler`.

### Graceful close (lingering)

If an fd is closed while the kernel's receive buffer for it still holds unread client data (a body that was rejected or not read, a pipelined request), the kernel sends RST instead of FIN. The client's kernel then drops whatever the client has not read yet, which can include the end of the response.

So a closed Socket is not deleted at once. At the end of the turn, after `onClose()`, the loop calls `startLinger()`:

1. `shutdown(fd, SHUT_WR)`: the kernel sends FIN after the bytes already sent, so the client gets the whole response and then EOF.
2. The Socket goes to `SS_CLOSING`: epoll reports only `EPOLLIN`, and each `handleEpollIn()` reads and discards. Nothing reaches the streams; their subscribers are already gone.
3. Lingering ends with the client's FIN (`recv()` returns 0), an error or a hang-up, or after `cfg::LINGER_TIMEOUT` seconds. The loop then deletes the Socket, which closes the fd.

A Socket that was already destroyed by an error (not registered), or whose `shutdown()` fails, is done at once and is deleted in the same turn.

### Never crash

- Every dispatch runs inside `try`. On `std::bad_alloc` the loop first frees a reserve block (`cfg::MEMORY_RESERVE`), so logging and cleanup can still allocate. On any exception, it calls the owner's `handleEpollError()` and drops only that client.
- `send()` uses `MSG_NOSIGNAL`, so writing to a socket the client has closed returns an error instead of raising `SIGPIPE`.
- Every fd is non-blocking, and setup failures (bind, listen, epoll) come back as `ErrCode`, not as exceptions.

### Socket and epoll interest (`SocketState`)

A Socket asks epoll only for the events it can handle right now. Without this, an idle `EPOLLOUT` would wake the loop on every turn.

| State                | Events                | Meaning                                              |
| -------------------- | --------------------- | ---------------------------------------------------- |
| `SS_READING`         | `EPOLLIN`             | accepting input, nothing to send                     |
| `SS_READING_WRITING` | `EPOLLIN \| EPOLLOUT` | accepting input and has output to send               |
| `SS_WRITING`         | `EPOLLOUT`            | input paused or ended, has output to send            |
| `SS_IDLE`            | none                  | input paused or ended, nothing to send, or destroyed |
| `SS_CLOSING`         | `EPOLLIN`             | lingering after the close: reads and discards        |

- Reading stops when the readable queue is full (`push()` returns `false`) or the client sends EOF. It resumes in `_produce()`.
- Writing starts in `_consume()` and stops when there is nothing left to send.

---

## ServerLoop

`ServerLoop` owns the epoll fd and runs the event loop described above. It also owns the set of sockets waiting to be closed, the set of lingering sockets, and the emergency memory reserve. It is a member of `App`, set up before any other net object, and it lives for the whole run. Not copyable.

### Public methods

**`ErrCode setup()`**: allocates the memory reserve and creates the epoll instance. Returns `ERR_SETUP` on failure.

**`ErrCode add(int fd, uint32_t events, Pollable* owner)`**: registers an fd with epoll. Returns `ERR_EPOLL_ADD` on failure.

- `fd`: the descriptor to watch.
- `events`: the epoll event mask, e.g. `EPOLLIN`.
- `owner`: the object called when the fd is ready (not owned by the loop).

**`ErrCode modify(int fd, uint32_t events, Pollable* owner)`**: changes the event mask of a registered fd. Returns `ERR_EPOLL_ADD` on failure.

- `fd`, `events`, `owner`: as in `add()`.

**`ErrCode remove(int fd)`**: removes an fd from epoll. Returns `ERR_EPOLL_DELETE` on failure, which is logged only at debug level.

- `fd`: a registered descriptor.

**`ErrCode run()`**: runs the loop until `stop()` is called or a stop signal arrives. Returns `ERR_SUCCESS` after a stop, or `ERR_EPOLL_WAIT` if `epoll_wait` fails. Exceptions from `endTurn()` are not caught here: they leave `run()` and are caught by `App::start()`.

**`void stop()`**: makes `run()` return after the current turn.

**`void endTurn()`**: the end of a loop turn: runs the Scheduler, calls `onClose()` and `startLinger()` for the Sockets passed to `scheduleClose()`, then deletes the lingering Sockets that are done. `run()` calls it every turn, and `App::~App()` calls it once at shutdown.

**`static void onSignal(int sig)`**: the handler for `SIGINT` and `SIGTERM`. It only sets the stop flag.

- `sig`: ignored.

**`void scheduleClose(Socket* socket)`**: marks a socket for closing at the end of the current turn. At that point the loop calls the socket's `onClose()` and starts its lingering; it deletes the socket when the lingering is done. Calling it twice for the same socket has no extra effect.

- `socket`: the socket to close. The loop takes ownership and deletes it.

---

## Acceptor

`Acceptor` owns one listening TCP socket (IPv4) for one `host:port` from the config. `App` creates one per distinct listen entry. When epoll reports the listening fd readable, meaning that the kernel has completed a handshake and queued the connection, the Acceptor:

1. takes one connection with `accept()`, makes it non-blocking and turns on `TCP_NODELAY`;
2. creates a `Socket` for it and registers it with the loop;
3. hands the Socket and its own `host:port` to its subscriber with `onConnection()`.

If any step fails, the client is dropped and the server keeps running. A failed `TCP_NODELAY` is the exception: it only costs speed, so the client is kept.

The Acceptor creates Sockets but does not own them. It lives until shutdown, when `App` deletes it first so that no new client arrives. Its destructor closes the listening fd. Not copyable.

### Why TCP_NODELAY

By default the kernel uses Nagle's algorithm: while a small packet is still waiting for its ACK, it holds back the next small packet. The client's kernel delays its ACK by up to about 40 ms (delayed ACK). A response is often sent in two small writes, the head and then the body, so the body waits for that late ACK. Without keep-alive this is hidden, because closing the connection flushes everything at once. With keep-alive, every response waits about 40 ms.

Measured with `ab -n 10000 -c 10 -k` on a 23-byte page:

|                   | Without `TCP_NODELAY` | With `TCP_NODELAY` |
| ----------------- | --------------------- | ------------------ |
| Requests per second | 243                 | 25 288             |
| Mean latency      | 41 ms                 | 0.4 ms             |

`TCP_NODELAY` turns Nagle's algorithm off, so each write is sent at once. nginx does the same on keep-alive connections (`tcp_nodelay on`).

### Public methods

**`Acceptor(const std::string& ipPort, NetCallbacks* callbacks, ServerLoop& loop)`**: stores the parameters. Nothing is opened until `setup()`.

- `ipPort`: the address to listen on, `"host:port"`. It is split at the last `:`.
- `callbacks`: the subscriber that receives `onConnection()`, and later each Socket's `onClose()` (`http::Keeper`).
- `loop`: the loop to register with.

**`ErrCode setup()`**: resolves the address and opens the listening socket. It sets `SO_REUSEADDR` (so the server can restart without waiting for old connections to time out) and `O_NONBLOCK`, then binds, listens with a backlog of `SOMAXCONN`, and registers with `EPOLLIN`. Returns `ERR_SETUP` (or `ERR_EPOLL_ADD`) on failure, for example when the port is already in use.

**`int doAccept()`**: accepts one pending connection, makes it non-blocking and sets `TCP_NODELAY` (see "Why TCP_NODELAY"). Returns the new fd, or `-1` on failure. Called by `handleEpollIn()`.

**`void handleEpollIn()`**: accepts one client and creates its Socket, as described above. Any other pending connections are reported again on the next turn.

**`void handleEpollOut()`**, **`void handleEpollHangUp()`**, **`void handleEpollError()`**: do nothing. A listening socket is never written to and has no peer.

---

## Socket

`Socket` is one client connection. It inherits `ReadableStream` (incoming bytes), `WritableStream` (outgoing bytes) and `Pollable` (the loop calls it). It knows nothing about HTTP.

- **Reading:** on `EPOLLIN` it receives up to `cfg::RECV_CHUNK` and pushes the bytes as a chunk. The consumer is told at the end of the loop turn (see `STREAMS.md`). EOF (`recv` returns 0) becomes `pushEnd()`.
- **Writing:** on `EPOLLOUT` it pulls a chunk, sends as much as the kernel accepts, and keeps the rest until the next `EPOLLOUT`. Partial sends are normal, caused by a slow client. It confirms each sent byte count with `confirmDelivery()`. That makes it the end of every confirmation chain: `onFinish()` on its writable side means the bytes are in the kernel.
- **Errors:** `EPOLLERR`, a hang-up (`EPOLLHUP`), a failed `recv()` or a failed `send()` destroy both sides (`ERR_READ` / `ERR_WRITE`). The consumer and the writer each get `onError()`. A hang-up means that both directions are closed, so nothing more can be sent.
- **Lingering (`SS_CLOSING`):** after the close, the Socket only reads and discards until the client's FIN, an error or the timeout (see "Graceful close"). Errors and hang-ups then end the lingering without destroying the streams.

The output buffer is the writable stream's queue plus the chunk being sent. It belongs to the Socket, not to a Response, because it lives across the responses on a keep-alive connection.

**Ownership:**

- The Acceptor creates the Socket.
- Its consumer and writer (`HttpConnection`) attach with the stream `setCallbacks()` methods.
- Calling `close()` hands the Socket to the loop. At the end of the turn the loop starts its lingering, and deletes it when the lingering is done. The destructor removes the fd from epoll and closes it.

Not copyable.

**Name clash:** `setCallbacks()`, `destroy()` and `isDestroyed()` exist in both stream bases, so calls must name the side: `socket->ReadableStream::setCallbacks(this)`.

### Public methods

**`Socket(int fd, ServerLoop& loop, NetCallbacks* callbacks)`**: wraps an accepted fd. Both stream queues are limited to `cfg::STREAM_BUFFER_LIMIT`. The fd is not registered until `setup()`.

- `fd`: an accepted, non-blocking client fd. The Socket owns it from now on.
- `loop`: the loop to register with and to schedule the close on.
- `callbacks`: the subscriber that gets `onClose(this)` when the Socket is closed, before its lingering.

**`ErrCode setup()`**: registers the fd with `EPOLLIN`. Returns `ERR_EPOLL_ADD` on failure.

**`void handleEpollIn()`**, **`void handleEpollOut()`**, **`void handleEpollError()`**: the reading, writing and error steps described above. In `SS_CLOSING`, `handleEpollIn()` discards what it reads and ends the lingering on EOF or error, and `handleEpollError()` only ends the lingering. Called by the loop.

**`void handleEpollHangUp()`**: the same as `handleEpollError()`. Called by the loop.

**`void close()`**: schedules the Socket to be closed at the end of the current turn (`scheduleClose()`). The Socket's queued output is still sent in this turn; the `shutdown()` comes later, in `startLinger()`.

**`void startLinger()`**: called by the loop at the end of the turn, after `onClose()`. Calls `shutdown(fd, SHUT_WR)`, switches to `SS_CLOSING` and sets the deadline to now + `cfg::LINGER_TIMEOUT`. A second call does nothing. If the Socket is not registered (destroyed by an error) or `shutdown()` fails, the lingering is done at once.

**`bool isLingerDone(std::time_t now) const`**: true when the lingering has ended (the client's FIN, an error, a hang-up, or nothing to linger for) or `now` has reached the deadline. The loop calls it every turn and deletes the Socket when it returns true.

- `now`: the current time (`std::time(NULL)`).

**`NetCallbacks* getCallbacks() const`**: returns the subscriber. The loop uses it to call `onClose()`.

The stream hooks (protected) connect the streams to epoll:

| Hook         | Action                                                                                                   |
| ------------ | -------------------------------------------------------------------------------------------------------- |
| `_produce()` | The consumer has made room, so `EPOLLIN` is turned on again.                                             |
| `_consume()` | There is data to send, so `EPOLLOUT` is turned on.                                                       |
| `_final()`   | Calls `finishStream()` at once. Every byte has already been sent and confirmed, and there is no trailer. |
| `_destroy()` | Removes the fd from epoll. The fd stays open until the Socket is deleted. Does nothing in `SS_CLOSING`, so a stream destroyed while lingering does not stop it. |

---

## Pollable

`Pollable` is the interface for every object registered in `ServerLoop`: `Acceptor`, `Socket`, and the Cgi pipe ends (`PipeReader`, `PipeWriter`). The loop calls these methods when epoll reports the object's fd. Not copyable.

**`void handleEpollIn()`**: the fd is readable.

**`void handleEpollOut()`**: the fd is writable.

**`void handleEpollHangUp()`**: epoll reported `EPOLLHUP`: the peer has closed (a client, or the other end of a pipe). Called after `handleEpollIn()` and `handleEpollOut()` of the same turn. The owner decides what a hang-up means: `Socket` treats it as an error, while `PipeReader` keeps reading until EOF.

**`void handleEpollError()`**: epoll reported `EPOLLERR`, or a handler threw an exception. It must not throw.

**`int getFd() const`**: returns the watched fd.

---

## NetCallbacks

`NetCallbacks` is the interface that `http::Keeper` implements to learn about connections. The Acceptor passes the same pointer to every Socket it creates.

**`void onConnection(Socket* socket, std::string ipPort)`**: a new client is connected and registered with the loop. The subscriber now builds its objects around the Socket (an `HttpConnection`).

- `socket`: the new Socket. It is not owned by the subscriber: the loop deletes it after `close()` and its lingering.
- `ipPort`: the `host:port` of the Acceptor that accepted the client, e.g. `"127.0.0.1:8080"`.

**`void onClose(Socket* socket)`**: called by the loop at the end of the turn in which the Socket was closed, before its lingering starts. The subscriber deletes or detaches everything that uses this Socket: after this call the Socket only lingers and is then deleted by the loop. Unlike other callbacks, deleting here is safe.

- `socket`: the closed Socket. It must not be used after this call.
