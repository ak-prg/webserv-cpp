# Handler module

The `handler` module answers requests. The `Router` receives every request from the http module, checks it against the config, and creates one handler for it. The handler reads the request body (or discards it) and writes the response, usually by connecting streams with a `Pipeline`. Handlers know nothing about sockets or the HTTP framing: they only use `Request` and `Response`.

| Class           | Role                                                                     | Node.js equivalent                   |
| --------------- | ------------------------------------------------------------------------ | ------------------------------------ |
| `Router`        | Checks each request, creates its handler, deletes finished handlers.     | Express `app` / router               |
| `Handler`       | Interface of every handler: one `start()` method.                        | a route handler `(req, res) => {}`   |
| `HandlerCore`   | Shared code inside each handler: error pages, sending a file, discarding the body. | helpers like `res.sendFile()` |
| `Static`        | Sends a file.                                                            | `express.static`                     |
| `Directory`     | Sends the index file or a directory listing.                             | `serve-index`                        |
| `Upload`        | Stores the raw request body in a file.                                   | `req.pipe(fs.createWriteStream())`   |
| `MultiUpload`   | Stores the files of a `multipart/form-data` body.                        | `multer`                             |
| `BodyParser`    | Splits a multipart body into parts, for `MultiUpload`.                   | `busboy`                             |
| `Delete`        | Deletes a file.                                                          | `fs.unlink`                          |
| `Redirect`      | Answers with a redirect from the config.                                 | `res.redirect()`                     |
| `Error`         | Answers with an error page.                                              | error-handling middleware            |
| `CgiHandler`    | Runs a script for the request through `CgiKeeper` and connects its pipes. | a route that calls `spawn()`         |
| `CgiPipeline`   | `Pipeline` from the script's stdout to the Response; reads the CGI headers first. | —                          |
| `HandlerContent`| The data of one request, prepared by the Router for the handler.         | `req` with route info                |
| `HandlerUtils`  | Free helper functions (namespace `handlerUtil`).                         | —                                    |

Dependencies: `streams → net → http, Cgi → handler`. Handlers use `Request`, `Response`, the streams, `FileReader`, `FileWriter`, `PipeReader` and `PipeWriter` (utils), and `CgiKeeper` (Cgi).

---

## Core ideas

### Request flow in the Router

For every request, the Router fills a `HandlerContent` and runs its checks in this order. The first failing check decides the answer:

| Check                                             | Failure                   |
| ------------------------------------------------- | ------------------------- |
| the request already carries an error status (from the parser) | that status |
| a server block for the listen address and `Host`, and a valid server body size | 500 |
| URL: starts with `/`, decodes, does not climb above the root | 400 |
| a location matches the path (longest prefix)      | 404                       |
| a valid location body size, if the location sets one | 500                    |
| declared `Content-Length` above the body limit    | 413                       |
| the location has a `return`                       | `Redirect` with its status |
| the method is allowed by the location             | 405                       |
| the file-system path can be built                 | 403                       |

A failing check creates `Error` (3xx creates `Redirect`). Otherwise the handler is chosen in this order:

1. a CGI interpreter is configured for the file's extension → `CgiHandler`
2. `POST` with `multipart/form-data` → `MultiUpload`; other `POST` → `Upload`
3. `DELETE` → `Delete`
4. the path is a directory → `Directory`
5. anything else → `Static`

The path maps like the subject's `root`: the location prefix is replaced by the root (`/kapouet` rooted at `/tmp/www`: `/kapouet/pouic` → `/tmp/www/pouic`).

### Body limit

The body limit is the location's `clientMaxBodySize` when it sets one, otherwise the server's (as nginx allows `client_max_body_size` inside a `location`). The Router can only know it after the location is matched, so the 413 check comes after the 404 check: a request that is too large for a path no location matches gets 404. The Router gives the limit to the `Request`. A declared `Content-Length` above it is answered with 413 at once. A body that grows over it while it arrives (chunked, for example) destroys the Request with `ERR_TOO_LARGE`, and the handler that reads it answers 413.

### Handler lifetime

- The Router creates the handler and calls `start()`.
- Each handler has a `HandlerCore` member, which observes the `Response`.
- When the Response closes (finished or destroyed), `HandlerCore` tells the Router, which deletes the handler at the end of the loop turn (`Scheduler`, `SC_HANDLER`).
- Handlers left when the Router is deleted are deleted with it.

A handler never deletes itself, following the callback rule (see `DOCS.md`).

The handler is always deleted before its Request and Response (`SC_HANDLER` runs before `SC_REQ_RES`, see `DOCS.md`, section 4). So the handler's consumers detach from the streams in their destructors, while the streams are still alive:

| Destructor         | Detaches from                                                        |
| ------------------ | -------------------------------------------------------------------- |
| `~Pipeline()`      | its source and destination                                           |
| `~HandlerCore()`   | the Request (consumer slot) and the Response (observer); deletes its `Pipeline` before its `FileReader` |
| `~MultiUpload()`   | the Request (consumer slot); its `FileWriter`s are its own and are deleted with it |
| `~CgiHandler()`    | nothing itself: it deletes its two pipelines (they detach from the Request, the Response and the pipe streams), then the `PipeReader` and `PipeWriter`, then asks `CgiKeeper` to stop the child |

Inside one owner the consumer is deleted before its stream: `HandlerCore` deletes its Pipeline before the FileReader, `Upload` its Pipeline before the FileWriter, and `CgiHandler` its pipelines before the PipeReader and PipeWriter.

### Errors

Every handler answers an error the same way, through `HandlerCore::fail()`:

- statuses that close the connection (400, 413, 500…) turn keep-alive off on the Response;
- 405 adds an `Allow` header with the location's methods;
- the server's configured error page is sent if it exists, otherwise a built-in HTML page.

A file or Cgi error (`ErrCode`) becomes an HTTP status with `handlerUtil::errToStatus()`.

---

## Router

`Router` implements `HttpCallbacks`, so the http module passes every request to it. It holds the config and the `CgiKeeper`, and owns every handler it creates. `App` creates one Router for the whole run. Not copyable.

### Public methods

**`Router(const ConfigData& config, CgiKeeper& keeper)`**: stores the config and the keeper.

- `config`: the parsed configuration. Not owned, and must outlive the Router.
- `keeper`: passed to every `CgiHandler`.

**`~Router()`**: deletes the handlers that are still running.

**`void onRequest(Request& req, Response& res, std::string ipPort)`**: runs the checks above, creates the handler and starts it.

- `req`, `res`: the request and its response, owned by the connection.
- `ipPort`: the listen address the request arrived on, used to choose the server block.

**`void onScheduled()`**: deletes the handlers that finished during this turn.

**`void onHandlerFinish(Handler* handler)`**: marks a handler for deletion at the end of the turn. Called by `HandlerCore` when the Response closes.

- `handler`: the finished handler.

**`bool resolvePath(const ServerData* server, const std::string& uri, std::string& fsPath)`**: maps a URI to a file path the same way as a request path. Used for error pages.

- `server`: the server block.
- `uri`: the URI, e.g. the value of an `error_page`.
- `fsPath`: receives the path. Returns `false` if no location matches.

---

## HandlerContent

Plain struct, filled by the Router and copied into each handler's `HandlerCore`.

| Field         | Meaning                                                     |
| ------------- | ----------------------------------------------------------- |
| `req`, `res`  | the request and its response                                |
| `server`      | the chosen server block                                     |
| `location`    | the matched location (`NULL` if none matched)               |
| `path`        | the decoded URL path                                        |
| `query`       | the query string, without `?`                               |
| `fsPath`      | the file-system path                                        |
| `interpreter` | the CGI interpreter for the file's extension, or `""`       |
| `bodyLimit`   | the body limit in bytes: the location's if set, otherwise the server's; `0` for none |

---

## Handler

The interface of every handler. Not copyable.

**`void start()`**: handles the request: reads or discards the body and writes the response. Called once by the Router.

All handlers below take the same constructor arguments, plus a status for `Error` and `Redirect`:

- `ctx`: the request data. It is copied.
- `router`: told when the handler has finished.
- `status` (`Error`, `Redirect`): the status to answer with.

---

## HandlerCore

The code that every handler shares. Each handler has one as a member. It observes the Response to tell the Router when the handler has finished, and it owns the `FileReader` and `Pipeline` of `sendFile()`. Not copyable.

### Public methods

**`HandlerCore(const HandlerContent& ctx, Router& router, Handler& handler)`**: copies the context and subscribes to the Response's closing.

- `ctx`: the request data.
- `router`: told when the Response closes.
- `handler`: the handler that owns this core, passed to the Router.

**`~HandlerCore()`**: deletes the pipeline, then the file reader of `sendFile()`. Then it detaches from the Request (`setCallbacks(NULL)`) and stops observing the Response. Both are still alive, because they are deleted after the handler.

**`const HandlerContent& getContext() const`**: returns the request data.

**`void discardBody()`**: reads and drops the request body, so the connection can read the next request.

**`void respondNoBody(int status)`**: sends a response with only a status line and headers.

- `status`: the HTTP status.

**`void respondShortBody(int status, std::string contentType, std::string body)`**: sends a small body that is already in memory, with its `Content-Length`.

- `status`, `contentType`, `body`: the status, the `Content-Type` value and the body.

**`void fail(int status)`**: answers with an error page, as described in "Errors".

- `status`: the error status.

**`ErrCode sendFile(const std::string& fsPath)`**: sends a file through a `Pipeline`, with its `Content-Type` and `Content-Length`. Returns the file's open error, and then sends nothing.

- `fsPath`: the file path.

**`bool checkDirectory()`**: for uploads; answers 500 and returns `false` if the location has no upload store.

**`FileWriter* createWriter(const std::string& filePath)`**: for uploads; opens a file for writing. On failure it answers with the matching error and returns `NULL`.

- `filePath`: the path of the new file.

**`void respondCreated(const std::string& name)`**: for uploads; answers 201 with a `Location` header (location path + `name`).

- `name`: the stored file name.

`onClose()` and the stream and pipe callbacks are called by the Response, the Request and the Pipeline, not by user code.

---

## Static

Sends the file at `fsPath` and discards the request body. A missing file gives 404, a directory or an unreadable file 403.

---

## Directory

Handles a path that is a directory. It sends the location's index file if it exists. Otherwise, with `autoindex` on, it sends an HTML list of the entries, sorted, with names escaped; with `autoindex` off it answers 404, as the subject's tester expects (nginx would answer 403).

---

## Upload

Stores the raw request body in the upload store, through a `Pipeline` from the Request to a `FileWriter`. The file name comes from the URL after the location prefix; if it is empty or already taken, a name `upload_<time>` is generated. Answers 201 with the file's `Location`. If the body fails (for example `ERR_TOO_LARGE`), the unfinished file is removed and the error is answered.

---

## MultiUpload

Stores every file of a `multipart/form-data` body in the upload store. It reads the body itself and feeds it to a `BodyParser`, which calls it back for each part. Each file is written with its own `FileWriter`, one at a time, with backpressure: when a writer is full, parsing pauses until it drains. Answers 201 with the first file as `Location`. On any error all stored files are removed: a missing boundary or a body that ends early gives 400. Not copyable.

### Public methods

**`~MultiUpload()`**: detaches from the Request (`setCallbacks(NULL)`), then deletes its file writers and the `BodyParser`.

Called by `BodyParser`:

**`bool addWriter(const std::string& name)`**: opens a file for a new part. Returns `false` (and answers the error) if it cannot be opened.

- `name`: the part's `filename`, cleaned of any path.

**`bool writePart(const std::string& data)`**: writes part data to the current file. Returns `false` when the writer is full and parsing should pause.

- `data`: the bytes.

**`void endPart()`**: ends the current file.

**`void stopUpload(int status)`**: removes the stored files, discards the rest of the body and answers with an error.

- `status`: the error status.

The stream callbacks are called by the Request and the writers, not by user code.

---

## BodyParser

Splits a multipart body into parts, as RFC 7578 describes: the preamble, then each part's headers and data between delimiters (`"\r\n--" + boundary`), up to the closing delimiter. It keeps unparsed bytes between calls, so the body can arrive in any chunks. Parts without a `filename` are skipped. It is owned by `MultiUpload` and calls it directly. Not copyable.

### Public methods

**`BodyParser(MultiUpload* owner, std::string delimeter)`**: starts before the first delimiter.

- `owner`: receives the parts. Not owned.
- `delimeter`: `"\r\n--" + boundary`, from `handlerUtil::getDelimeter()`.

**`bool parse(const std::string& chunk)`**: adds bytes and parses as far as possible. Returns `false` on a malformed body.

- `chunk`: the next body bytes.

**`bool resume()`**: continues after a pause, with the bytes already kept. Returns `false` on a malformed body.

**`bool isPaused() const`**: `true` while waiting for the current file's writer to drain.

**`bool isDone() const`**: `true` once the closing delimiter has been read.

---

## Delete

Deletes the file at `fsPath` and answers 204. A missing path gives 404; a directory, or a file that cannot be removed, gives 403.

---

## Redirect

Answers with the status and `Location` from the location's `return`, without a body.

---

## Error

Answers with an error page for the status it was created with (`HandlerCore::fail()`), and discards the request body.

---

## CgiHandler

Runs the script at `fsPath` with the location's interpreter. The whole flow, the environment and the errors are described in `CGI.md`. Its constructor also takes the `CgiKeeper`. Not copyable.

`start()`:

1. checks the script and the interpreter: a script that exists but is not a readable regular file gives 403, an interpreter that is not executable 500. A missing script is passed to the interpreter, which decides (see `CGI.md`, "Missing script");
2. fills a `CgiOptions` (the interpreter, `[interpreter, fsPath]`, the environment) and calls `CgiKeeper::create()`. If the script cannot be started, it answers `errToStatus()` of the error (500);
3. wraps the child's stdin in a `PipeWriter` and its stdout in a `PipeReader`, and connects them: a `Pipeline` from the Request to the `PipeWriter`, and a `CgiPipeline` from the `PipeReader` to the Response;
4. registers both pipe streams with the loop. If that fails, it answers 500.

On every early answer the request body is discarded.

### Public methods

**`~CgiHandler()`**: deletes both pipelines, then the `PipeReader` and the `PipeWriter` (which closes the pipe fds), then calls `CgiKeeper::close()`, which kills and reaps the child.

**`void onPipeDone()`**: does nothing. The handler finishes when the Response closes (`HandlerCore`).

**`void onPipeError(ErrCode code)`**: called by either pipeline. Both of the failed pipeline's streams have already been destroyed.

- `ERR_WRITE`: writing to the script's stdin failed, for example because the script did not read its body. The rest of the body is not read, so keep-alive is turned off, and the script's output is still sent.
- any other error, before the head is sent: answers with the error page `errToStatus(code)`, for example 502 for `ERR_BAD_GATEWAY` or 413 for `ERR_TOO_LARGE`.
- any other error, after the head is sent: destroys the Response, so the connection closes.
- `code`: the error that stopped the pipeline.

---

## CgiPipeline

`CgiPipeline` is a `Pipeline` from the script's stdout (`PipeReader`) to the `Response`. It reads the script's header block first (see `CGI.md`, "Script output"). Until the empty line, it collects the bytes instead of writing them. It then sets the status and headers on the Response, writes the rest of what it collected as the body, and from then on moves chunks like `Pipeline`, with backpressure. It is owned and deleted by `CgiHandler`. Not copyable.

- The end of stdout ends the Response, as in `Pipeline`.
- If stdout ends before the header block is complete, it reports `ERR_BAD_GATEWAY` to its owner.
- If the header block is longer than `cfg::MAX_CGI_HEADERS`, it destroys the `PipeReader` (without an error) and reports `ERR_BAD_GATEWAY`. The limit applies however the block arrives: still incomplete and already too long, or complete in one read but too long.
- Errors from either stream are handled as in `Pipeline`: both streams are destroyed and the owner gets `onPipeError()`.

### Public methods

**`CgiPipeline(PipeReader& in, Response& out, PipeCallbacks* owner)`**: attaches to both streams, like `Pipeline`.

- `in`: the script's stdout. Not owned, and it must outlive the pipe.
- `out`: the response. Not owned, and it must outlive the pipe.
- `owner`: receives `onPipeError()` (the `CgiHandler`). Not owned.

**`~CgiPipeline()`**: detaches from both streams (`~Pipeline()`).

The stream callbacks are called by the streams, not by user code. `onReadable()` and `onDrain()` move data, through the header block first. `onEnd()` ends the Response, or reports the missing headers. The other callbacks are those of `Pipeline`.

---

## HandlerUtils

Free functions in namespace `handlerUtil`.

**`std::string getMimeType(const std::string& path)`**: the `Content-Type` for a file's extension; `application/octet-stream` if unknown.

**`std::string getStatusMessage(int status)`**: the reason phrase of a status, e.g. `"Not Found"`.

**`std::string buildPage(int status)`**: the built-in HTML error page for a status.

**`bool closesConnection(int status)`**: `true` for statuses after which the connection is closed (400, 413, 500…).

**`int errToStatus(ErrCode err)`**: maps an error to a status: `ERR_NOT_FOUND` → 404, `ERR_IS_DIR` and `ERR_FORBIDDEN` → 403, `ERR_TOO_LARGE` → 413, `ERR_BAD_GATEWAY` → 502, anything else → 500.

**`FileType getFileType(const std::string& path)`**: what is at a path, from one `stat()`: `FT_NONE`, `FT_FILE`, `FT_DIR` or `FT_OTHER`.

**`std::string makeFileName(const std::string& dir)`**: a free name `upload_<time>` in a directory, with `_1`, `_2`… if taken.

**`std::string getFilename(const std::string& filename, const std::string& uploadStore)`**: returns `filename`, or a generated name if it is empty or already taken.

**`std::string cleanFileName(const std::string& name)`**: the last part of a path (after `/` or `\`); `""` for `.` and `..`.

**`std::string getHeaderParam(const std::string& header, const std::string& name)`**: the value of a header parameter such as `boundary` or `filename`, with quotes removed; `""` if missing. The name is matched in any case.

**`std::string getDelimeter(const std::string& contentType)`**: the multipart delimiter `"\r\n--" + boundary` from a `Content-Type` value; `""` if there is no boundary.
