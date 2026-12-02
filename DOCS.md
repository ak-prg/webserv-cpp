# webserv

An HTTP/1.1 server in C++98, built like Node.js: one epoll loop on one thread, a parser that only understands bytes, and streams that carry every body in chunks with backpressure.

---

## 1. Requirements (subject)

### General rules

- The program must never crash or stop unexpectedly, even when it runs out of memory. A crash means grade 0.
- A Makefile that compiles the sources without unnecessary relinking, with the rules `$(NAME)`, `all`, `clean`, `fclean`, `re`.
- Compile with `c++ -Wall -Wextra -Werror`. The code must follow C++98 and still compile with `-std=c++98`.
- Prefer C++ features and headers (`<cstring>` over `<string.h>`). C functions are allowed, but the C++ version is preferred.
- No external libraries, no Boost.

### Program

| | |
|---|---|
| Name | `webserv` |
| Files | `Makefile`, `*.{h,hpp}`, `*.cpp`, `*.tpp`, `*.ipp`, configuration files |
| Usage | `./webserv [configuration file]` |

Allowed external functions: `execve`, `pipe`, `strerror`, `gai_strerror`, `errno`, `dup`, `dup2`, `fork`, `socketpair`, `htons`, `htonl`, `ntohs`, `ntohl`, `select`, `poll`, `epoll` (`epoll_create`, `epoll_ctl`, `epoll_wait`), `kqueue` (`kqueue`, `kevent`), `socket`, `accept`, `listen`, `send`, `recv`, `shutdown`, `chdir`, `bind`, `connect`, `getaddrinfo`, `freeaddrinfo`, `setsockopt`, `getsockname`, `getprotobyname`, `fcntl`, `close`, `read`, `write`, `waitpid`, `kill`, `signal`, `access`, `stat`, `open`, `opendir`, `readdir`, `closedir`.

HTTP/1.0 is suggested as a reference but not enforced. Read the RFCs and compare with telnet and NGINX.

### Server requirements

- Use a configuration file given on the command line (or a default path).
- Do not `execve` another web server.
- Stay non-blocking at all times and handle client disconnections.
- Use **one** `poll()` or equivalent for all I/O between clients and server, listening sockets included. It must watch reading and writing at the same time.
- **Never read or write a socket or pipe without readiness from that `poll()` (grade 0).** Regular disk files are exempt.
- Checking `errno` after a read or write to change the server's behaviour is forbidden.
- All macros and helpers of the chosen poll function may be used.
- A request must never hang forever.
- Work with a standard web browser. NGINX can be used to compare headers and behaviour.
- Status codes must be accurate. Provide default error pages when none are configured.
- `fork` only for CGI.
- Serve a fully static website. Clients must be able to upload files.
- Support at least `GET`, `POST` and `DELETE`.
- Stress test the server: it must stay available.
- Listen on several ports to serve different content.
- Virtual hosts are out of scope (allowed as an extra).

### Configuration file

Inspired by NGINX's `server` block. It must be able to:

- define every `interface:port` pair to listen on (several websites);
- set default error pages;
- set the maximum client body size;
- set rules per URL/route (no regex):
  - accepted HTTP methods;
  - HTTP redirection;
  - root directory (`/kapouet` rooted at `/tmp/www`: `/kapouet/pouic/toto/pouet` → `/tmp/www/pouic/toto/pouet`);
  - directory listing on or off;
  - default file for a directory;
  - uploads allowed, and where files are stored;
  - CGI by file extension (for example `.php`).

CGI notes:

- Pass the full request and its arguments through the environment variables.
- Un-chunk chunked requests: the CGI expects EOF at the end of the body.
- If the CGI output has no content length, EOF marks the end of the data.
- Run the CGI in the right directory for relative paths.
- Support at least one CGI (php-cgi, Python…).

Provide configuration files and default files that show every feature during the evaluation. Test with more than one program (Python, Go, C/C++…).

### Bonus

- Cookies and session management, with simple examples.
- Several CGI types.

---

## 2. Architecture overview

The server copies Node's layered design. Each module is a folder under `src/`. Classes are global and named after their module (`HttpKeeper`, `CgiKeeper`), not placed in C++ namespaces.

| Module (folder) | Role | Node.js equivalent |
|---|---|---|
| `net` | Watches fds with epoll, accepts clients, moves raw bytes. Knows nothing about HTTP. | libuv, `net` |
| `streams` | Chunked data flow with backpressure. Knows nothing about HTTP or fds. | `stream` |
| `http` | Turns bytes into `Request` objects and `Response` writes into bytes. | `http`, llhttp |
| `Cgi` | Runs CGI scripts as child processes (`CgiKeeper`, `Fork`). | `child_process` |
| `handler` | `Router` and the request handlers (static files, uploads, CGI…). | the app / framework layer |
| `configParser` | Reads the configuration file into `ConfigData`. | a JSON config |
| `utils` | `Logger`, `Scheduler` (deferred work at the end of a loop turn), file and pipe reading and writing, string helpers. | `console`, `setImmediate`, `fs` |
| `templates` | Generic helpers such as `Queue`. | — |
| (top level) | `main` and `App`: create every long-lived object, run the loop, shut down in order. | the script that calls `http.createServer()` and `listen()` |

Dependencies point one way: `templates → streams → net → http, Cgi → handler`. `http` uses `net` and `streams`; `net` never includes `http` or `Cgi`. `utils` is used by every module; only its pipe streams (`PipeReader`, `PipeWriter`) use `net`, because they register with the `ServerLoop`. When a lower module must notify a higher one, the higher module implements a callbacks interface (`NetCallbacks`, `HttpCallbacks`, `ReadableCallbacks`, `WritableCallbacks`) and the lower one calls it.

### Rules that shape the design

- C++98, no external libraries, and the program must never crash. `App::start()` catches `std::bad_alloc` and other exceptions, and `main` catches those thrown while the `App` is constructed. Both log without allocating (`Logger::errorNoAlloc`) and exit with an error code.
- No global variables. The only static state is the singletons (`Logger`, `Scheduler`) and the stop-signal flag, a private static member of `ServerLoop`.
- Every socket and pipe is read or written only after epoll reports it ready.
- Classes follow the Orthodox Canonical Form. Classes that own an fd or stream state are not copyable.

### Why epoll

- **Learning:** epoll is what production servers use on Linux (Node through libuv, nginx, Go's runtime). `select` is mostly legacy.
- **Design:** the subject allows any equivalent of `poll()`, and our Node-style design already assumes an epoll/libuv-style loop.

At our load `select` or `poll` would work too: the choice is about learning and design, not speed.

---

## 3. Modules

### net

Waits for the kernel and moves bytes. It watches listening sockets, client sockets and CGI pipes.

| Class | Role | Node.js |
|---|---|---|
| `ServerLoop` | Repeats `epoll_wait` and calls the `Pollable` that owns each ready fd (`add`, `modify`, `remove`, `run`, `stop`). | libuv event loop |
| `Acceptor` | Owns one listening socket per `interface:port`. When it is readable, it accepts, creates a `Socket` and calls `NetCallbacks::onConnection(socket, ipPort)` (the `HttpKeeper`). | `net.Server` |
| `Socket` | One client connection: reads on `EPOLLIN`, keeps the output queue and sends on `EPOLLOUT`, and reports the close through `NetCallbacks::onClose`. It is a readable and a writable stream at once. | `net.Socket` |

### streams

Every data flow is a readable stream feeding a writable stream in chunks, and the slow side can tell the fast side to wait.

| Class | Role | Node.js |
|---|---|---|
| `ReadableStream` | Base class for anything that produces data. | `Readable` |
| `WritableStream` | Base class for anything that consumes data. | `Writable` |
| `Pipeline` | Connects one readable to one writable and moves chunks between them. | `pipe()` / `pipeline()` |
| `Queue` (templates) | Generic FIFO used for the chunk queue. | — |

The three pipe cases:

- Upload: `Request` → file
- Static file: file → `Response`
- CGI: `Request` → script stdin (`PipeWriter`), and script stdout (`PipeReader`) → `Response` (through `CgiPipeline`)

### http

Turns a socket's bytes into requests, and a handler's writes into response bytes. It knows the HTTP grammar but never touches an fd. 

| Class | Role | Node.js |
|---|---|---|
| `HttpKeeper` | Implements `NetCallbacks`. Creates one `HttpConnection` per new `Socket`, deletes it when the Socket closes, and checks timeouts once per loop turn. | connection handling in `http.Server` |
| `HttpConnection` | One per Socket. Feeds bytes to the parser, creates the `Request`/`Response` pair, decides keep-alive or close, and keeps the request, keep-alive and send deadlines. | `_http_server.js` connection logic |
| `HttpParser` | Byte-by-byte state machine. Calls `ReqBuilder` for each piece of the request. | llhttp |
| `ReqBuilder` | Collects method, URL, version and headers. At headers complete (or on an error) it creates the `Request` and hands it to the connection, then passes body bytes on. | the HTTPParser wrapper in `_http_common.js` |
| `Request` | `ReadableStream` with the decoded body, plus method, URL, version and headers. | `IncomingMessage` |
| `Response` | `WritableStream`: builds the status line and headers, frames the body (content-length, chunked or close) and writes into the Socket. | `ServerResponse` |
| `HttpCallbacks` | Interface of the request handler, implemented by `Router`. | the `'request'` event |

The handler runs at **headers complete**, not at message complete. It receives `(Request&, Response&, ipPort)`, like Node's `(req, res)` plus the listen address the request arrived on, and connects streams instead of waiting for the whole body.

Request errors (400, 431, 501) still produce a `Request`, and the `Response` already carries the error status, so the `Router` can pick the Error handler.

### Cgi

Runs one child process per request that needs a script. See `CGI.md`.

| Class | Role | Node.js |
|---|---|---|
| `CgiKeeper` | One for the whole program, built with the `ServerLoop`. Starts a `Fork` when a request needs a script and owns it until the handler is done; then it kills the child with `SIGKILL` and reaps it with `waitpid()`. | `child_process` |
| `Fork` | One child process: two pipes, `fork()`, `execve()` of the interpreter with the script, in the script's directory. | `ChildProcess` |
| `CgiOptions` | The interpreter, its arguments and the environment. | the options of `spawn()` |

`CgiHandler` (handler) wraps the parent's pipe ends in `PipeWriter` and `PipeReader` (utils). They are fds, so they go through `ServerLoop` like sockets. Chunked request bodies are already decoded by the parser, and the script gets EOF when the request stream ends. A script that hangs is stopped by the connection's send timeout.

### handler

`Router` (implements `HttpCallbacks`) and the handlers: `CgiHandler`, `Delete`, `Directory`, `Error`, `MultiUpload`, `Redirect`, `Static`, `Upload`. `CgiHandler` sends the script's output through a `CgiPipeline`, a `Pipeline` that reads the CGI headers first. Each handler has a `HandlerCore` member with the shared code: error pages, sending a file through a `Pipeline`, discarding the request body. Helpers that keep no state (MIME types, status messages, file names) are free functions in `HandlerUtils`. `MultiUpload` reads `multipart/form-data` bodies with its `BodyParser`. The `Router` is built with the config data and the `CgiKeeper`. For each request it picks the server block (`listen` and `Host`), checks the URL, the location, the body size (the location's limit, or else the server's) and the method, and creates the handler. A 3xx result creates `Redirect`, any other error creates `Error`.

### configParser

`ConfigParser::parse(path, config)` reads the file and fills a `ConfigData` (in Node this would be a JSON config). `config.servers[i].listen` holds each server's `interface:port`. A body limit can be set per server (`clientMaxBodySize`) and overridden per location (`LocationData::clientMaxBodySize`, empty = use the server's). Until the parser is finished, `MockConfig.cpp` fills `ConfigData` with fixed values, including a server on `127.0.0.1:8000` set up for the subject's tester.

### utils

- `Logger`: singleton (`Logger::instance()`) with `debug`, `info`, `warning`, `error` and the non-allocating `errorNoAlloc`. `App::start()` sets `LOG_DEBUG`.
- `Scheduler`: singleton that runs `onScheduled()` on registered objects at the end of the loop turn. Used for the "data available" stream notification (`SC_STREAM`), deleting finished handlers (`SC_HANDLER`), deleting the request/response pair and resetting the connection (`SC_REQ_RES`) and the timeout check (`SC_TIMEOUT`). It drains the first three groups in order, runs the timeout check once, and drains them again (see `UTILS.md`).
- `FileReader`, `FileWriter`: reading and writing regular files (no readiness needed for disk files).
- `PipeReader`, `PipeWriter`: reading and writing pipes, after epoll reports them ready (the Cgi script's stdout and stdin).
- `StringUtils`: string helpers.

---

## 4. Request flow and lifetimes

A request goes Socket → HttpConnection → HttpParser → ReqBuilder → Request → handler → Response → Socket.

- `Socket` → `HttpConnection`: `onReadable()`
- `HttpConnection` → `Socket`: `read()`
- `HttpConnection` → `HttpParser`: `parse(bytes)`
- `HttpParser` → `ReqBuilder`: `onMethod`, `onUrl`, `onHeaderField`…
- `HttpParser` → `ReqBuilder`: `onHeadersComplete`
- `ReqBuilder` → `HttpConnection`: `onRequest(Request*, status)`
- `HttpConnection` → `Router`: `onRequest(req, res, ipPort)`
- `HttpParser` → `ReqBuilder`: `onBody(data, len)`
- `ReqBuilder` → `HttpConnection`: `onBody` → `Request.pushBody()`
- `HttpParser` → `ReqBuilder`: `onMessageComplete`
- `ReqBuilder` → `HttpConnection`: `onMessageComplete` → `Request.endBody()`
- `Router` → `Socket`: `Response.write()` → Socket writable side
- `Socket` → `HttpConnection`: delivery confirmed → `onResponseFinished()`
- `HttpConnection`, at the end of the turn (`Scheduler`): delete the request/response pair, then keep-alive or close

The handler starts at headers complete. Body bytes keep flowing into the `Request` afterwards, and the response goes out chunk by chunk through the Socket. Only one request per connection is handled at a time: a pipelined request waits in the connection's buffer until the current response has finished. Two reasons for this. HTTP/1.1 requires responses in the same order as the requests, and this guarantees it. It also keeps things simple: each connection has only one `Request`/`Response` pair at a time. Other connections are not affected; they keep working in parallel.

### Creation and deletion

Creation goes top-down: the `Acceptor` creates the `Socket` and tells the `HttpKeeper`, which creates the `HttpConnection`. Deletion mirrors it, from the inside out: handler, then `Request` and `Response`, then `HttpConnection`, then `Socket`. A connection never deletes itself.

> **Lifetime rule: a stream outlives its consumer.**
> A stream keeps plain pointers to its consumer, writer and observers, and a deferred notification can reach the consumer after the call that scheduled it. So:
>
> 1. **Different owners:** the deletion order guarantees that the consumer goes first. Handlers are deleted in `SC_HANDLER`, request/response pairs in `SC_REQ_RES`, and the `ServerLoop` deletes connections and Sockets only after `Scheduler::run()`. This holds both when the response finishes and when the connection closes: `close()` destroys the Response and schedules the pair, so the handler and the pair are deleted in the same turn, before the connection. Shutdown closes every connection the same way (section 5).
> 2. **Same owner:** the owner deletes the consumer before the stream (`HandlerCore`: Pipeline, then FileReader; `Upload`: Pipeline, then FileWriter; `CgiHandler`: both pipelines, then PipeReader and PipeWriter).
> 3. **Consumers detach in their destructors** (`Pipeline`, `HandlerCore`, `MultiUpload`, `HttpConnection`, `Response`), which is safe because the stream is still alive. A notification already scheduled then finds no consumer and is skipped.
> 4. **Destructors never call callbacks.** They only detach and free resources.

> **Callback rule.**
> Stream and net callbacks (`onReadable`, `onEnd`, `onDrain`, `onFinish`, `onError`, `onClose`) are called immediately, inside the caller's method, not deferred like Node's next tick. Therefore:
>
> 1. A callback never deletes objects. It only changes state, closes a Socket (handing it to the ServerLoop), or schedules the deletion with the `Scheduler`.
> 2. Deletion happens at the end of the loop turn, when no method of the object is running:
>    - Handler (with its `Pipeline`): `Router::onScheduled()` (`SC_HANDLER`), after its Response closes.
>    - Request and Response: `HttpConnection::onScheduled()` (`SC_REQ_RES`), after the response has finished or the connection has closed.
>    - HttpConnection: `HttpKeeper::onClose()`, when the ServerLoop closes its Socket, after `Scheduler::run()`.
>    - Socket: the ServerLoop, right after `onClose()`.
> 3. A stream updates its own state before calling a callback, so a callback that re-enters the stream (for example `read()` from inside `onReadable`) sees consistent state.
>
> **Exception.** The "data available" notification is not called at once. It is delivered at the end of the loop turn. Some producers, like the file reader, add new data while the consumer is still reading. If the notification came at once, the consumer would be called again from inside its own reading, and data could be lost. Delivering the notification later means the consumer is never called inside itself. Node.js does the same. Because the notification is deferred, the consumer can be deleted before it is delivered; the lifetime rule above makes that safe.

### Timeouts

A request never hangs: each connection has three deadlines (in whole seconds, `std::time`), checked once per loop turn by `HttpKeeper`.

| Timeout | Constant (`cfg`) | Started | Cleared |
|---|---|---|---|
| Request | `REQUEST_TIMEOUT` | connection created; pushed forward when bytes arrive | message complete |
| Keep-alive | `KEEPALIVE_TIMEOUT` | after a response on a kept-open connection | bytes arrive |
| Send | `SEND_TIMEOUT` | Response created; pushed forward when the Socket sends | response finished |

An expired deadline closes the connection with `CLOSE_TIMEOUT`.

A closed Socket has one more deadline, `LINGER_TIMEOUT`: after the close it keeps reading and discarding until the client's FIN, for at most that long, checked by `ServerLoop` (see `NET.md`, "Graceful close").

---

## 5. Object lifetimes

`main` creates one `App` and calls `App::start()`. `App` owns every long-lived object: its members are created in the order below, and `start()` parses the config, sets up the loop and the Acceptors, installs the stop signals and runs the loop. Nothing else is created until a client connects.

### Startup (once, before the first client)

| # | Class | Created by | Created when | Owned by | Deleted when | Lives |
|---|---|---|---|---|---|---|
| 1 | `App` | `main` (stack) | program start | `main` | `main` returns; its destructor runs the shutdown sequence below | whole run |
| 2 | `ConfigData` | `App` (member) | with `App`; filled by `start()` | `App` | with `App` | whole run |
| 3 | `ConfigParser` | `App` (member) | with `App` | `App` | with `App` (only used for `parse()`) | whole run |
| 4 | `ServerLoop` | `App` (member) | with `App`; `start()` calls `setup()`, which creates the epoll fd | `App` | with `App`, after the shutdown sequence | whole run |
| 5 | `CgiKeeper` | `App` (member) | after `ServerLoop`; gets the loop | `App` | with `App` | whole run |
| 6 | `Router` | `App` (member) | after `CgiKeeper`; gets the config data and the `CgiKeeper` | `App` | with `App`, after its handlers were deleted by the shutdown sequence | whole run |
| 7 | `HttpKeeper` | `App` (member) | after `Router`; gets the `Router` as `HttpCallbacks` | `App` | with `App`, after its connections were closed and deleted by the shutdown sequence | whole run |
| 8 | `Acceptor` (one per distinct `interface:port`) | `App` (`new`, in `setupAcceptors()`) | in `start()`; `setup()` binds, listens and registers with the loop | `App` (`std::map` of pointers) | first step of the shutdown sequence; listening fd closed | whole run |

### Shutdown

The loop stops when `epoll_wait` fails, when an exception leaves it (caught by `App::start()`), or when `SIGINT` (Ctrl-C) or `SIGTERM` arrives (see `NET.md`, "Stop signals"). `start()` returns, `main` returns, and `App::~App()` runs the shutdown sequence:

1. delete the Acceptors, so that no new client arrives;
2. `HttpKeeper::closeAll()`: every connection is closed with `CLOSE_SHUTDOWN`, which destroys its Response (its handler is scheduled for deletion) and schedules its request/response pair and Socket;
3. `ServerLoop::endTurn()`: one last end of a turn deletes the handlers (a `CgiHandler` kills and reaps its child), then the request/response pairs, then the connections, in the order of the lifetime rule (section 4); the Sockets start lingering.

Then C++ destroys the members in reverse order: `HttpKeeper` (now empty), `Router` (no handlers left), `CgiKeeper` (no children left), `ServerLoop` (deletes the Sockets still lingering), `ConfigParser`, `ConfigData`. Plain member destruction alone could not keep the lifetime rule: `HttpKeeper` would delete the request/response pairs before `Router` deletes the handlers that use them. The destructor catches every exception, because a destructor must not throw.

### Per connection

| # | Class | Created by | Created when | Owned by | Deleted when | Lives |
|---|---|---|---|---|---|---|
| 9 | `Socket` | `Acceptor` | listening socket readable → `accept()` returns a new fd | `ServerLoop` | client closed (`recv` = 0, `EPOLLHUP`/`ERR`), timeout, or the connection closes it; at the end of that turn its `HttpConnection` is deleted and the Socket starts lingering; deleted when the client's FIN, an error or `LINGER_TIMEOUT` ends the lingering | one client connection |
| 10 | `HttpConnection` | `HttpKeeper` | `Acceptor` calls `onConnection(socket, ipPort)` | `HttpKeeper` | the loop reports the Socket's close → `HttpKeeper::onClose()` deletes it, after its handler and request/response pair, before the Socket | same as its Socket |
| 11 | `HttpParser`, `ReqBuilder` | `HttpConnection` (members) | with the connection | `HttpConnection` | with the connection; reset between requests, not recreated | same as their connection |

### Per request

| # | Class | Created by | Created when | Owned by | Deleted when | Lives |
|---|---|---|---|---|---|---|
| 12 | `Request` | `ReqBuilder` | headers complete, or a parse error (then with the fields collected so far) | `HttpConnection` | end of the turn in which the response finished or the connection closed (`HttpConnection::onScheduled()`, `SC_REQ_RES`), after its handler | one request/response pair |
| 13 | `Response` | `HttpConnection` | `ReqBuilder` hands over the Request (`onRequest`) | `HttpConnection` | same as `Request` (deleted, not destroyed, so keep-alive works) | one request/response pair |
| 14 | Handler (`Static`, `Directory`, `Upload`, `MultiUpload`, `Delete`, `Redirect`, `CgiHandler`, `Error`) | `Router` | headers complete: the Router has checked the request and chosen the handler. A request that arrives with an error status, or fails a check, gets `Error` (3xx gets `Redirect`). | `Router` | its Response closes (finished, or destroyed when the connection closes) → the Router marks it and deletes it at the end of the turn (`Router::onScheduled()`, `SC_HANDLER`), before its Request and Response; any left are deleted with the Router | one request |
| 15 | `Pipeline`, `CgiPipeline`, and the file and pipe streams (`FileReader`, `FileWriter`, `PipeReader`, `PipeWriter`) | the handler (or its `HandlerCore`) | the handler connects a source to a destination: file → Response (Static, error pages), Request → file (Upload), Request → script stdin and script stdout → Response (CGI) | the handler (or its `HandlerCore`) | with its handler, each pipeline before its streams | one transfer |
| 16 | `Fork` (and its child process) | `CgiKeeper` | `CgiHandler::start()` calls `CgiKeeper::create()` | `CgiKeeper` | the `CgiHandler` is deleted → `CgiKeeper::close()` kills and reaps the child; any left are cleaned up with the `CgiKeeper` | one CGI request |

### No lifecycle of their own

- `ReadableStream`, `WritableStream`: base classes inside `Socket`, `Request`, `Response` and the file and pipe streams. Created and deleted with them.
- `Queue`: member of `ReadableStream` (the chunk queue). Created and deleted with its stream.
- `Logger`, `Scheduler`: singletons, alive for the whole program.

---
