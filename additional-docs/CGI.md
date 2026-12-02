# Cgi module

The `Cgi` module runs CGI scripts as child processes. `CgiKeeper` starts one `Fork` per request that needs a script, and keeps it until the request is done. A `Fork` creates two pipes and forks. The child then runs the interpreter with the script, using the pipes as its stdin and stdout. The module knows nothing about HTTP or streams. `CgiHandler` (handler) builds the options from the request. It wraps the parent's pipe ends in a `PipeWriter` and a `PipeReader` (utils), which go through the `ServerLoop` like sockets.

| Class        | Role                                                                                       | Node.js equivalent        |
| ------------ | ------------------------------------------------------------------------------------------ | ------------------------- |
| `CgiKeeper`  | Starts Forks and owns them until the handler is done. One for the whole run.               | `child_process`           |
| `Fork`       | One child process: two pipes, `fork()` and `execve()`, then `kill()` and `waitpid()` at the end. | `ChildProcess`            |
| `CgiOptions` | What to run: the interpreter, its arguments and the environment.                           | the options of `spawn()`  |

Dependencies: `utils → Cgi → handler`. `Fork` uses only the `Logger`. `CgiKeeper` holds the `ServerLoop` (net) only to give it to the handler, which registers the pipes with it. Cgi calls nothing above it.

---

## Core ideas

### One CGI request

1. The Router finds a CGI interpreter for the file's extension (the location's `cgi` map) and creates a `CgiHandler`.
2. `CgiHandler` checks the script and the interpreter: a script that exists but is not a regular, readable file → 403; an interpreter that is not executable → 500. A missing script is not checked: deciding what a script path means is the interpreter's job (see "Missing script"). It fills a `CgiOptions` and calls `CgiKeeper::create()`.
3. `Fork` creates the stdin and stdout pipes and forks:
    - **child:** it maps the pipes onto stdin and stdout, closes every other fd it inherited and moves into the script's directory. Then it calls `execve(interpreter, [interpreter, script file name], environment)`;
    - **parent:** it closes the child's pipe ends and makes its own two ends non-blocking.
4. `CgiHandler` wraps the write end of stdin in a `PipeWriter` and the read end of stdout in a `PipeReader`, then connects:
    - `Request` → `PipeWriter`, through a `Pipeline`: the request body goes to the script's stdin;
    - `PipeReader` → `Response`, through a `CgiPipeline`: the script's output goes to the client.

    Then it registers both pipes with the loop.
5. The parser has already decoded the body, chunked or not. When the Request ends, the `PipeWriter` closes its fd, so the script reads EOF.
6. `CgiPipeline` reads the script's header block, sets the status and headers on the Response, and sends the rest as the body (see "Script output"). EOF on stdout ends the Response.
7. When the Response closes, the Router deletes the handler at the end of the turn. The handler's destructor deletes the pipelines, then the pipe streams, which closes the fds. It then calls `CgiKeeper::close()`, which kills the child and reaps it.

### Pipes and the loop

The parent's pipe ends are fds, so they are read and written only after epoll reports them ready, like sockets. `PipeReader` registers for `EPOLLIN` and `PipeWriter` for `EPOLLOUT`. When the script exits, its stdout reports `EPOLLHUP`, often together with the last data (`EPOLLIN`). The loop then calls `handleEpollIn()` before `handleEpollHangUp()` (see `NET.md`), so no output is lost, and EOF arrives as `read()` returning 0. If the script exits without reading its stdin, the write end reports `EPOLLERR`, and the `PipeWriter` is destroyed with `ERR_WRITE`.

### Environment

`CgiHandler` builds the environment. Each request header becomes `HTTP_` plus its name in upper case, with `-` replaced by `_` (`user-agent: curl` → `HTTP_USER_AGENT=curl`). Then come:

| Variable            | Value                                                  |
| ------------------- | ------------------------------------------------------ |
| `GATEWAY_INTERFACE` | `CGI/1.1`                                              |
| `SERVER_PROTOCOL`   | `HTTP/1.1`                                             |
| `SERVER_SOFTWARE`   | `webserv`                                              |
| `SERVER_NAME`       | the server block's `server_name`                       |
| `SERVER_PORT`       | the port of the server block's `listen`                |
| `REQUEST_METHOD`    | the request method                                     |
| `QUERY_STRING`      | the query string, without `?`                          |
| `PATH_INFO`         | the decoded URL path                                   |
| `SCRIPT_FILENAME`   | the script's file name; the child runs in its directory |
| `CONTENT_LENGTH`    | the `Content-Length` header, or empty                  |
| `CONTENT_TYPE`      | the `Content-Type` header, or empty                    |
| `REDIRECT_STATUS`   | `200` (php-cgi refuses to run without it)              |

`SCRIPT_NAME` is not set. RFC 3875 splits the request path into `SCRIPT_NAME` + `PATH_INFO`. When both held the full path, the subject's `cgi_tester` answered `PATH_INFO incorrect`; with every other variable unchanged and only `SCRIPT_NAME` removed, it answered `200 OK`.

`CONTENT_LENGTH` is empty for a chunked body, because the body is streamed and its length is not known in advance. Scripts that read stdin until EOF work; php-cgi, which reads exactly `CONTENT_LENGTH` bytes, sees an empty body.

### Script output

The script writes a header block, an empty line, then the body (RFC 3875 §6). `CgiPipeline` reads it like this:

- The header block ends at the first `\r\n\r\n` or `\n\n`. Lines may end with CRLF or LF.
- Each `Name: value` line sets a header on the Response. Lines without `:` are ignored.
- `Status: 404 Not Found` sets the status. A value outside 100–599 gives 200.
- With no `Content-Type`, `text/html` is added.
- Everything after the empty line is the body. If the script sends `Content-Length`, the body is sent as it is. Otherwise the Response chunks it, or ends it by closing the connection (see `HTTP.md`, "Head and body framing").

### Errors

| Case                                                     | Result                                                      |
| -------------------------------------------------------- | ----------------------------------------------------------- |
| script missing                                           | the interpreter decides: `cgi_tester` answers 200; Python exits without headers → 502 |
| script exists but is not a regular file, or not readable | 403                                                         |
| the script's folder does not exist                       | `chdir()` fails in the child, which exits without output → 502 |
| interpreter not executable                               | 500                                                         |
| `pipe()` or `fork()` fails (`ERR_CREATE_PIPE`, `ERR_CREATE_FORK`) | 500                                                 |
| registering a pipe with the loop fails                   | 500                                                         |
| `execve()` fails in the child                            | the child logs and exits with `ERR_EXECVE`; its stdout ends without headers → 502 |
| stdout ends before the header block is complete          | 502 (`ERR_BAD_GATEWAY`)                                     |
| header block longer than `cfg::MAX_CGI_HEADERS`, however it arrives (in pieces or in one read) | 502              |
| writing to stdin fails (the script did not read its body) | keep-alive is turned off; the output is still sent         |
| any other pipe error before the head is sent             | the matching error page (`errToStatus()`), e.g. 413 for a body over the limit |
| any pipe error after the head is sent                    | the Response is destroyed and the connection closes         |

### Missing script

The server does not check that the script file exists. Like nginx with PHP, where PHP itself answers "File not found", the interpreter receives the path and decides. The subject's tester needs this: it posts to `/directory/youpla.bla`, a file that does not exist, and expects `cgi_tester` to answer 200. The cost is that a missing Python script gives 502 instead of 404, and a request for a script name that does not exist still starts a process.

### Timeouts

The module has no timer of its own. A script that hangs is stopped by the connection's deadlines (see `HTTP.md`, "Timeouts"). The send deadline starts when the Response is created, and moves forward only when the Socket sends data. If the script produces nothing, the deadline expires and the connection closes. The Response is destroyed, the handler is deleted, and the child is killed.

### Child process lifetime

A child that has exited stays a zombie until its handler is deleted and `CgiKeeper::close()` reaps it. `close()` sends `SIGKILL`, which has no effect on a child that has already exited, then waits with a blocking `waitpid()`. That wait returns at once, because the child has exited or has just been killed. No `SIGCHLD` handler is installed. `~CgiKeeper()` cleans up any child that is still left.

---

## CgiKeeper

`CgiKeeper` starts and owns every `Fork`. It is a member of `App`, built with the `ServerLoop`, and lives for the whole run. `Router` holds a reference to it and passes it to each `CgiHandler`. Not copyable.

### Public methods

**`CgiKeeper(ServerLoop& loop)`**: stores the loop.

- `loop`: the loop that the pipe streams register with. Not owned.

**`~CgiKeeper()`**: kills and reaps every child that is still running, and deletes its Fork.

**`ErrCode create(const CgiOptions& options, Fork*& fork)`**: creates and starts a Fork. On success `fork` points to it, and the keeper owns it until `close()`. On failure `fork` is `NULL`, and the error of `Fork::start()` is returned (`ERR_CREATE_PIPE`, `ERR_CREATE_FORK`). An `execve()` failure is not returned here, because it happens in the child. `std::bad_alloc` goes on to the caller.

- `options`: what to run. It is copied.
- `fork`: receives the new Fork.

**`void close(Fork* fork)`**: kills the child, reaps it and deletes the Fork. A pointer the keeper does not own, `NULL` included, does nothing.

- `fork`: a Fork returned by `create()`.

**`ServerLoop& getLoopRef() const`**: returns the loop, so the handler can register the pipe streams.

---

## Fork

`Fork` is one child process and its two pipes. It runs the command from its `CgiOptions` in the child, with the pipes as stdin and stdout. The parent keeps the write end of stdin and the read end of stdout, both non-blocking. Those two fds belong to whoever wraps them (`PipeWriter` and `PipeReader`), which close them. Not copyable.

What the child does, in order. On a failure it exits with the error code shown:

1. maps the pipes onto stdin and stdout with `dup2()` (`ERR_CREATE_PIPE`);
2. closes the original pipe fds, then every other fd above 2 that it inherited from the server (listed in `/proc/self/fd`). Otherwise the script would hold client sockets and other scripts' pipes open: a closed client would get no EOF, and another script would never see the end of its stdin;
3. if `commands[1]` (the script) contains a `/`, it moves into that directory with `chdir()`, and `commands[1]` becomes the file name (`ERR_FAILURE`). The script can then use relative paths. Because this happens before `execve()`, the interpreter path in the config must be absolute: a relative one would be looked up from the script's directory;
4. calls `execve(path, commands, env)`. If that fails, it logs the reason and exits (`ERR_EXECVE`).

### Public methods

**`Fork(const CgiOptions& options)`**: copies the options. Nothing is started.

- `options`: what to run. `commands[1]` must be the script path.

**`~Fork()`**: does nothing. The child must already have been reaped with `cleanup()` (`CgiKeeper` does this), and the parent's pipe ends belong to the pipe streams.

**`ErrCode start()`**: creates the pipes and forks, as described above. Returns `ERR_SUCCESS`, `ERR_CREATE_PIPE` or `ERR_CREATE_FORK`. On failure every pipe fd is closed.

**`void cleanup()`**: if a child was started, kills it with `SIGKILL`, waits for it with `waitpid()` and keeps its exit status (its exit code, or 128 + the signal number). Later calls do nothing.

**`int getChildStdInFd() const`**: the parent's end of the child's stdin, for writing. `-1` before `start()`.

**`int getChildStdOutFd() const`**: the parent's end of the child's stdout, for reading. `-1` before `start()`.

---

## CgiOptions

Plain struct, filled by `CgiHandler` and copied into the `Fork`.

| Field      | Meaning                                                                    |
| ---------- | -------------------------------------------------------------------------- |
| `path`     | the executable passed to `execve()`: the interpreter from the config      |
| `commands` | the arguments (`argv`): the interpreter, then the script's file-system path |
| `env`      | the environment, as `NAME=value` strings (see "Environment")              |
