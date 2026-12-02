# Http module

The `http` module turns a socket's bytes into `Request` objects, and a handler's writes into response bytes. It knows the HTTP/1.1 grammar but never touches an fd: it reads from and writes to `Socket` only through the stream interfaces. The handler is called when the headers are complete, not when the whole message has arrived. It gets `(Request&, Response&, ipPort)`, like Node's `(req, res)` plus the listen address the request arrived on, and connects streams instead of waiting for the whole body.

| Class            | Role                                                                                                                    | Node.js equivalent                          |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| `HttpKeeper`     | Creates one `HttpConnection` per new Socket, deletes it when the Socket closes, and checks timeouts.                    | connection handling in `http.Server`        |
| `HttpConnection` | One per socket. Feeds bytes to the parser, creates the request/response pair, and decides between keep-alive and close. | connection logic in `_http_server.js`       |
| `HttpParser`     | Byte-by-byte state machine, documented in [`HTTP_PARSER.md`](HTTP_PARSER.md).                                           | llhttp                                      |
| `ReqBuilder`     | Collects the parser's output and creates the `Request`.                                                                 | the HTTPParser wrapper in `_http_common.js` |
| `Request`        | `ReadableStream` holding the request body, plus method, URL, version and headers.                                       | `IncomingMessage`                           |
| `Response`       | `WritableStream`: status line, headers and body framing, written into the Socket.                                       | `ServerResponse`                            |
| `HttpCallbacks`  | Interface for whoever handles requests (the Router).                                                                    | the `'request'` event                       |

Dependencies: `templates → streams → net → http`. Http uses net through `NetCallbacks` and `Socket`, and uses the `Scheduler` from utils.

---

## Core ideas

### Request flow

```
Socket --read()--> HttpConnection --parse()--> HttpParser --onUrl, onHeaderField...--> ReqBuilder
                                                                                           |
            Router <--onRequest(req, res, ipPort)-- HttpConnection <--onRequest(Request*)--+  (headers complete)
              |                                                                            |
          handler                                    Request <--pushBody()-- HttpConnection <--onBody() (body bytes)
              |
          Response --write()--> Socket (writable side)
```

1. The Socket reports `onReadable()`. `HttpConnection` reads the chunks and passes them to `HttpParser::parse()`.
2. At headers complete, `ReqBuilder` creates the `Request`. `HttpConnection` adds a `Response`, decides keep-alive, and passes both to the handler.
3. Body bytes go into the `Request`, which the handler reads (usually through a `Pipeline`).
4. The handler writes into the `Response`, which adds the head and framing and writes into the Socket.
5. When every response byte has been sent, the `Response` tells the connection. At the end of the loop turn the connection deletes the pair, and then either waits for the next request (keep-alive) or closes. If the `Response` is destroyed instead, the connection closes at once.

### One request at a time

After a complete message the parser stops, and the connection stops reading until the response has finished. Bytes already received for the next, pipelined request stay in the connection's buffer and are parsed after the reset. A client's EOF or a later request is therefore seen only after the current response. When the Request's queue is full, reading pauses too, and `Request::_produce()` resumes it.

### Errors in the request

When the parser or `ReqBuilder` finds an error, `ReqBuilder` still creates a `Request` from what it has collected so far. `HttpConnection` creates the `Response` with the error status and keep-alive off, and calls the handler as usual. The Router sees the status and creates the Error handler. The response then finishes through the normal path, and the connection closes.

| Status | Cause                                                                                                                   |
| ------ | ----------------------------------------------------------------------------------------------------------------------- |
| 400    | invalid byte, duplicate `Host` or `Content-Length`, both `Content-Length` and `Transfer-Encoding`, bad `Content-Length` |
| 431    | request line plus headers larger than `cfg::MAX_HEADER_SIZE`                                                     |
| 501    | `Transfer-Encoding` other than `chunked`                                                                                |

A body larger than the body limit (the location's, or else the server's `client_max_body_size`) is answered with 413 by the Router when `Content-Length` declares it. Otherwise the Router gives the limit to the `Request`, and a body that grows over it while it arrives (chunked, for example) destroys the Request with `ERR_TOO_LARGE`; the handler then answers 413.

An error during the body, when a request already exists, cannot get a response of its own: the connection closes with `CLOSE_PROTOCOL_ERROR`.

### Keep-alive

The connection is kept open for HTTP/1.1, unless the client sends `Connection: close`. For HTTP/1.0 it is kept open only if the client sends `Connection: keep-alive`. A request error always turns keep-alive off. The choice also decides the response framing (see `Response`).

The `Response` holds the final choice. `HttpConnection` sets it from the request, and a handler may turn it off, for example when it answers with a status that closes the connection (400, 413, 500…). After the response, the connection closes or stays open according to the Response, so the `connection` header the client got always matches what the connection does.

### Timeouts

The connection keeps three deadlines. A deadline of `0` means it is off.

| Timeout    | Constant (`cfg`)       | Started                                        | Pushed forward             | Cleared                        |
| ---------- | ---------------------- | ---------------------------------------------- | -------------------------- | ------------------------------ |
| Request    | `REQUEST_TIMEOUT`      | when the connection is created                 | when bytes arrive          | when the message is complete   |
| Keep-alive | `KEEPALIVE_TIMEOUT`    | after a response, if the connection stays open | —                          | when bytes arrive              |
| Send       | `SEND_TIMEOUT`         | when the Response is created                   | when the Socket sends data | when the response has finished |

Once per loop turn, `HttpKeeper` checks the deadlines of every connection (the Scheduler's `SC_TIMEOUT` group). An expired deadline closes the connection with `CLOSE_TIMEOUT`, and the Scheduler tears it down in the same turn. Deadlines are counted in whole seconds (`std::time`).

### Ownership and deletion

| Object                     | Created by                   | Owned and deleted by | Deleted when                                                                  |
| -------------------------- | ---------------------------- | -------------------- | ----------------------------------------------------------------------------- |
| `HttpConnection`           | `HttpKeeper::onConnection()` | `HttpKeeper`         | the loop calls `onClose(socket)`, before the Socket lingers and is deleted    |
| `HttpParser`, `ReqBuilder` | `HttpConnection` (members)   | `HttpConnection`     | with the connection                                                           |
| `Request`                  | `ReqBuilder`                 | `HttpConnection`     | at the end of the turn in which the response finished or the connection closed (`SC_REQ_RES`) |
| `Response`                 | `HttpConnection`             | `HttpConnection`     | same as `Request`                                                             |

A connection never deletes itself. `close()` destroys the current Response and schedules the pair's deletion, then hands the Socket to the loop. The Keeper deletes the connection when the loop reports `onClose()`.

The order is the same whether the response finished or the connection closed: in one turn the Scheduler deletes the handler (`SC_HANDLER`), then the Request and Response (`SC_REQ_RES`), and after the Scheduler the loop deletes the connection; the Socket then lingers and is deleted in a later turn (see "Graceful close" in `NET.md`). So the Request and Response outlive the handler that consumes them, and the Socket outlives the connection.

---

## HttpKeeper

`HttpKeeper` connects net to http. It implements `NetCallbacks`, so every Acceptor passes new Sockets to it. It keeps a map from each Socket to its `HttpConnection`, deletes a connection when the loop reports that its Socket is closing, and checks timeouts on every loop turn. It is a member of `App` and lives for the whole run. At shutdown, `App` calls `closeAll()`; its destructor deletes any connections that are still left. Not copyable.

### Public methods

**`HttpKeeper(HttpCallbacks* callbacks)`**: stores the request handler and schedules the first timeout check.

- `callbacks`: the object that receives every request (the Router), passed on to each connection. Not owned.

**`void onConnection(Socket* socket, std::string ipPort)`**: creates the `HttpConnection` for a new Socket. If memory runs out, the Socket is closed and the client is dropped.

- `socket`: a Socket that is connected and registered with the loop.
- `ipPort`: the `host:port` of the Acceptor that accepted the client, passed on to the connection.

**`void onClose(Socket* socket)`**: deletes the connection that belongs to the Socket. The loop calls this at the end of the turn in which the Socket was closed, before the Socket lingers and is deleted.

- `socket`: the closed Socket.

**`void onScheduled()`**: checks the timeouts of every connection, then schedules itself again for the next turn.

**`void closeAll()`**: shutdown: calls `close(CLOSE_SHUTDOWN)` on every connection. It only closes: the deletions happen in the following `ServerLoop::endTurn()`, in the usual order (handlers, request/response pairs, connections); the Sockets then linger, and those still lingering are deleted by `~ServerLoop()`. The entries leave the map in `onClose()`. Called once, by `App::~App()`.

---

## HttpConnection

`HttpConnection` runs the HTTP side of one client connection. It holds the Socket and owns the `HttpParser` and `ReqBuilder` (members), the current `Request`/`Response` pair, the incoming bytes that have not been parsed yet, and the three deadlines. It consumes the Socket's readable side (`ReadableCallbacks`). It is called back by `ReqBuilder` while parsing, and by `Request` and `Response` while the pair is active. Not copyable.

Reading state (`ConnState`):

| State        | Meaning                                                                              |
| ------------ | ------------------------------------------------------------------------------------ |
| `CS_IDLE`    | waiting for data from the Socket                                                     |
| `CS_READING` | inside the read-and-parse loop                                                       |
| `CS_PAUSING` | a pause was requested while inside the loop; becomes `CS_PAUSED` when the loop exits |
| `CS_PAUSED`  | not reading: a request is in progress, or the Request's queue is full                |
| `CS_CLOSED`  | `close()` was called; everything else is ignored                                     |

### Public methods

**`HttpConnection(Socket* socket, HttpCallbacks* callbacks, std::string ipPort)`**: attaches to the Socket's readable side, starts the request deadline, and reads anything already received.

- `socket`: this connection's Socket. Not owned.
- `callbacks`: the request handler (the Router).
- `ipPort`: the listen address (`host:port`) the client connected to, passed to the handler with every request.

**`~HttpConnection()`**: marks the connection closed (so a callback cannot call `close()` again), cancels a pending reset, destroys the current response if there is one (with `ERR_ABORTED`, which also destroys the Socket's writable side), releases the request/response pair, and detaches from the Socket's readable side. After a close, including the shutdown close, the Scheduler has already deleted the pair, so only the detach is left. The rest is a fallback for a connection deleted without being closed first (`~HttpKeeper()` with connections still in its map).

**`void onReadable()`**: the read-and-parse loop. It parses leftover bytes first, then reads chunks from the Socket, until the Socket is empty or reading is paused or closed. Each chunk from the Socket clears the keep-alive deadline and pushes the request deadline forward.

**`void onEnd()`**, **`void onError(ErrCode err)`**: the Socket's readable side ended or failed. The connection closes with `CLOSE_CLIENT_EOF` or `CLOSE_SOCKET_ERROR`.

- `err`: ignored.

**`void onRequest(Request* request, int status)`**: starts handling a new request. It pairs the request with a fresh response that already carries the keep-alive choice, the HEAD flag and any error status, starts the send deadline, and passes the pair and the connection's `ipPort` to the handler. If a request is already in progress, the new one can only be an error found in the middle of a body: it is discarded and the connection closes with `CLOSE_PROTOCOL_ERROR`.

- `request`: the new Request. The connection takes ownership.
- `status`: `0` for a valid request, otherwise the HTTP error status (400, 431, 501…).

**`bool onBody(const char* data, size_t len)`**: pushes body bytes into the Request. Returns `false` when the Request's queue is full: reading pauses, and the parser stops.

- `data`, `len`: decoded body bytes from the parser.

**`void onMessageComplete()`**: ends the Request's body, clears the request deadline and pauses reading until the response has finished.

**`void pauseReading()`**, **`void resumeReading()`**: stop or restart reading from the Socket and parsing. `resumeReading()` is called by `Request::_produce()` when the handler has read enough, and after a keep-alive reset.

**`void close(CloseReason reason)`**: logs the reason. If a Response exists, it destroys it (`ERR_ABORTED`), which tells the handler, and schedules the deletion of the request/response pair (`SC_REQ_RES`). It then closes the Socket, which the loop deletes at the end of the turn, after the Scheduler. The Keeper then deletes this connection. Later calls do nothing.

- `reason`: why the connection closes.

| `CloseReason`            | When                                                                |
| ------------------------ | ------------------------------------------------------------------- |
| `CLOSE_CLIENT_EOF`       | the client closed its side                                          |
| `CLOSE_SOCKET_ERROR`     | a read, write or epoll error                                        |
| `CLOSE_NO_KEEPALIVE`     | the response finished and keep-alive is off                         |
| `CLOSE_PROTOCOL_ERROR`   | an error the connection cannot answer (for example during the body) |
| `CLOSE_RESPONSE_ABORTED` | the Response was destroyed before it finished (`onResponseAborted()`) |
| `CLOSE_TIMEOUT`          | a deadline expired                                                  |
| `CLOSE_SHUTDOWN`         | the server is stopping (`HttpKeeper::closeAll()`)                   |

**`void onResponseFinished()`**: the response has been fully sent. The send deadline is cleared, and the connection resets at the end of the loop turn.

**`void onResponseAborted()`**: the Response was destroyed before it finished, for example by a Pipeline error or a Socket error. Destroying the Response also destroys the Socket's writable side, so the connection cannot continue: it closes with `CLOSE_RESPONSE_ABORTED` at once, instead of waiting for a timeout. Called by `Response::_destroy()`.

**`void onScheduled()`**: deletes the request/response pair. If the connection is closed, it only deletes the pair. Otherwise it is the reset: it takes the keep-alive choice from the Response, deletes the Request and Response, then either closes with `CLOSE_NO_KEEPALIVE`, or starts the keep-alive deadline and resumes reading, beginning with any pipelined bytes. On a reset the Response is deleted rather than destroyed, because `destroy()` would also destroy the Socket's writable side.

**`void onSendProgress()`**: pushes the send deadline forward. The `Response` calls it whenever the Socket sends data or drains.

**`void checkTimeouts(std::time_t now)`**: closes with `CLOSE_TIMEOUT` if any active deadline has passed. Called by `HttpKeeper`.

- `now`: the current time.

---

## ReqBuilder

`ReqBuilder` receives the parser's callbacks and collects the method, URL, version and headers. It adds up the size of the request line and headers against `cfg::MAX_HEADER_SIZE`. At headers complete, or on an error, it creates the `Request` and hands it to `HttpConnection`. It then clears its fields for the next request, and passes body bytes and the end of the message on to the connection. The parser also asks it for `content-length` and `transfer-encoding`, before the Request exists. Not copyable.

Every callback returns `ReqBuilderCode`:

- `OK`: continue.
- `ERROR`: the parser stops. The request has already been reported to the connection with an error status.
- `PAUSE`: the parser stops after this byte (body backpressure).

Headers are stored with lowercase names, and values are trimmed of spaces and tabs. Repeated headers:

| Header                                                                                                                                                                           | Repeated                |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- |
| `host`, `content-length`                                                                                                                                                         | 400                     |
| other single-value headers (`content-type`, `user-agent`, `referer`, `authorization`, `proxy-authorization`, `from`, `if-modified-since`, `if-unmodified-since`, `max-forwards`) | the first value is kept |
| `cookie`                                                                                                                                                                         | joined with `"; "`      |
| any other header                                                                                                                                                                 | joined with `", "`      |

### Public methods

**`ReqBuilder(HttpConnection* connection)`**: starts empty.

- `connection`: receives the Request and the body. Not owned.

**`ReqBuilderCode onMethod(const char* data, size_t len)`**, **`onUrl(...)`**, **`onVersion(...)`**, **`onHeaderField(...)`**, **`onHeaderValue(...)`**: append a piece of the current element. An element can arrive in several pieces. Each returns `ERROR` (and reports 431) if the header size limit is exceeded.

- `data`, `len`: the bytes to append. They point into the parser's input and are only valid during the call.

**`ReqBuilderCode onHeaderValueComplete()`**: stores the current header using the rules above. Returns `ERROR` (and reports 400) for a duplicate `host` or `content-length`.

**`ReqBuilderCode onHeadersComplete()`**: hands the finished request to the connection, which starts the handler, and clears the collected fields for the next request.

**`ReqBuilderCode onBody(const char* data, size_t len)`**: passes decoded body bytes to the connection. Returns `PAUSE` when the Request's queue is full.

- `data`, `len`: the body bytes.

**`ReqBuilderCode onMessageComplete()`**: tells the connection that the request has ended.

**`ReqBuilderCode onParseError(int code)`**: hands the connection a request built from whatever was collected, marked with the error status, so that the client still gets an error response. Always returns `ERROR`.

- `code`: the HTTP error status.

**`bool hasHeader(const std::string& name) const`**, **`std::string getHeader(const std::string& name) const`**: look up a header that has been collected, before the Request exists. `getHeader()` returns `""` if the header is missing.

- `name`: the header name, already in lowercase.

---

## Request

`Request` is a `ReadableStream` that carries the request body, together with the method, URL, version and headers. `ReqBuilder` creates it at headers complete, and `HttpConnection` owns it. The body is pushed in while the handler is already running, and the handler reads it, usually through a `Pipeline` (an upload to a file, or into a Cgi script's stdin). The body is decoded: chunked framing has been removed. When the handler drains a full queue, `_produce()` tells the connection to read from the Socket again. Not copyable.

### Public methods

**`Request(HttpConnection* connection, size_t bufferLimit, const std::string& method, const std::string& url, const std::string& version, const std::map<std::string, std::string>& headers)`**: creates the request with its fields and an empty body.

- `connection`: told to resume reading when the queue has room again (`_produce()`).
- `bufferLimit`: the byte limit of the body queue (`cfg::STREAM_BUFFER_LIMIT`).
- `method`, `url`, `version`: from the request line, exactly as received, e.g. `"GET"`, `"/index.html?x=1"`, `"HTTP/1.1"`. They may be partial or empty for a request with an error.
- `headers`: lowercase names mapped to their values, with repeated headers already combined.

**`bool pushBody(const std::string& chunk)`**, **`void endBody()`**: add body bytes and mark the end of the body. `HttpConnection` uses them, because the stream's own `push()` and `pushEnd()` are protected.

- `chunk`: decoded body bytes.

**`void setBodyLimit(size_t limit)`**: sets the largest body the request accepts. Set by the Router.

- `limit`: the size in bytes. `0` means no limit. A body that goes over it destroys the Request with `ERR_TOO_LARGE`.

**`std::string getMethod() const`**, **`getUrl() const`**, **`getVersion() const`**: return the request-line fields.

**`std::string getHeader(std::string name) const`**: returns a header value, or `""` if the header is missing.

- `name`: the header name, in any case.

**`std::map<std::string, std::string> getAllHeaders() const`**: returns a copy of every header: lowercase names mapped to their values. The Cgi handler uses it to build the script's environment.

---

## Response

`Response` is a `WritableStream`: the handler writes the body into it, directly or through a `Pipeline`. It is also the writer of the Socket's writable side (`WritableCallbacks`). It keeps the status and headers until the first body chunk is sent, or until `end()` is called. It then sends the status line and headers, frames the body, and writes everything into the Socket. `HttpConnection` creates it, sets the keep-alive and HEAD flags, and owns it. Not copyable.

### Head and body framing

When the head is sent, the body mode is chosen and `connection` and `date` headers are added. Header names are sent in lowercase.

| `BodyMode`   | Condition                               | Body                                                                                               |
| ------------ | --------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `BM_NONE`    | HEAD request, or status 1xx, 204 or 304 | written chunks are discarded                                                                       |
| `BM_LENGTH`  | the handler set `content-length`        | sent as is                                                                                         |
| `BM_CHUNKED` | keep-alive, no `content-length`         | `transfer-encoding: chunked`; each chunk is framed as `size\r\ndata\r\n`; `end()` adds `0\r\n\r\n` |
| `BM_CLOSE`   | no keep-alive, no `content-length`      | sent as is; closing the connection ends the body                                                   |

If `end()` is called without any write and a body is allowed, `content-length: 0` is added.

### Delivery and backpressure

- The Response counts the bytes it adds itself: the head, the chunk framing and the last chunk. When the Socket confirms delivered bytes, the Response first deducts its own bytes and confirms only the rest to its writer. Discarded chunks (`BM_NONE`) are confirmed at once.
- The response is finished when its writer has ended and every byte, its own included, has been confirmed. The Response then reports the finish to its writer and to the connection.
- When the Socket's `write()` returns `false` for a body chunk, the Response stops pulling until the Socket calls `onDrain()`. The head and the last chunk (`0\r\n\r\n`) are written regardless, since the Socket queues them anyway.
- If the Socket fails, the Response destroys itself with the same error. Destroying the Response destroys the Socket's writable side with `ERR_ABORTED`, and tells the connection with `onResponseAborted()`, which closes it.

### Public methods

**`Response(Socket& socket, size_t bufferLimit, HttpConnection* con)`**: attaches itself as the writer of the Socket's writable side. The defaults are status 200, no keep-alive, and not a HEAD request.

- `socket`: the Socket to write into.
- `bufferLimit`: the byte limit of the body queue (`cfg::STREAM_BUFFER_LIMIT`).
- `con`: told about send progress, about the end of the response, and when the response is destroyed.

**`~Response()`**: detaches from the Socket.

**`void setStatus(int code)`**: sets the status code. Ignored once the head has been sent.

- `code`: an HTTP status. Codes without a known reason phrase are sent as `Unknown`.

**`void setHeader(std::string name, const std::string& value)`**: sets or replaces a header. Ignored once the head has been sent.

- `name`: the header name, in any case. It is stored in lowercase.
- `value`: the header value.

**`int getStatus() const`**: returns the status. A status other than 200 set before the handler runs means a request error.

**`bool isHeadersSent() const`**: returns `true` once the head has been sent, after which the status and headers can no longer change.

**`void setKeepAlive(bool keepAlive)`**: sets whether the connection stays open after this response. `HttpConnection` sets it from the request before the handler runs; a handler may turn it off. It decides the `connection` header and the body mode, and `HttpConnection` follows it after the response.

**`bool isKeepAlive() const`**: returns the keep-alive choice. `HttpConnection` reads it when the response has finished.

**`void setHeadRequest(bool isHead)`**: set by `HttpConnection` before the handler runs. A HEAD request gets no body.

`onDrain()`, `onConfirm(size_t)`, `onFinish()` and `onError(ErrCode)` implement `WritableCallbacks` for the Socket, as described above. They are not called by user code.

---

## HttpCallbacks

`HttpCallbacks` is the interface of the request handler, implemented by the Router.

**`void onRequest(Request& req, Response& res, std::string ipPort)`**: a request's headers are complete. The handler connects streams or writes the response, and must not wait for the body. When the request had an error, `res` already holds the error status (`getStatus()`) and keep-alive is off. Both objects belong to the connection and are valid until the response finishes or the connection closes.

- `req`: the request. Its body may still be arriving.
- `res`: the response to write.
- `ipPort`: the listen address the request arrived on, e.g. `"127.0.0.1:8080"`. The Router uses it to choose the server block.
