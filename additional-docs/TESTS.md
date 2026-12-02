# Tests

The tests are plain C++98 programs, with no framework. Each test file is one executable that prints `PASS` or `FAIL` for every check, and exits with 0 only if all checks passed. They are organized in three levels. Each level has its own folder and decides which classes are real and which are replaced by fakes:

| Level       | Folder             | Real classes                                       | Faked                    | Checks                                           |
| ----------- | ------------------ | -------------------------------------------------- | ------------------------ | ------------------------------------------------ |
| Unit        | `tests/unit/`      | the class under test (and the exceptions below)    | every collaborator       | the class's own logic                            |
| Component   | `tests/component/` | all classes of one module                          | every other module       | how the classes of one module work together      |
| Integration | `tests/integration/` | several modules, up to the whole server            | nothing, or only the OS edge | the wiring across modules                    |

So a failing unit test points to one class, a failing component test to one module, and a failing integration test to the connection between modules.

Three more kinds of tests run the real `./webserv` from outside, written in Python or shell:

| Kind | File | Checks |
| ---- | ---- | ------ |
| Config parser | `tests/config_smoke.py` | broken configuration files are rejected, and valid ones serve requests |
| End-to-end | `tests/e2e/` | a real server over real sockets, with curl and load tools |
| School tester | `make school` | the subject's `tester` against a server on port 8000 |

The config parser has no C++ unit test yet: `ConfigParser` is tested only through the real binary, by `config_smoke.py`.

---

## Layout

```
tests/
├── Makefile
├── unit/
│   ├── test.hpp                 CHECK, CHECK_THROWS, SECTION, TEST_SUMMARY
│   └── <module>/test_<Class>.cpp
├── component/
│   └── <module>/test_<Module>Component.cpp
├── integration/
│   ├── <module>/test_<Module>Module.cpp
│   └── app/test_App.cpp
├── stubs/                       fakes and test helpers shared by all levels
├── config_smoke.py              config parser checks on the real binary
└── e2e/
    ├── run.sh                   starts webserv, runs the checks, stops webserv
    └── webserv_tests.sh         the end-to-end checks
```

A test is named after what it tests: `unit/net/test_Socket.cpp` tests `Socket`, `integration/http/test_HttpModule.cpp` tests the http module with everything below it.

---

## Running

From the project root, `make test` builds `webserv` and runs `make -C tests`. The other commands below run from `tests/` through `make -C tests`:

| Command                      | Effect                                                                |
| ---------------------------- | --------------------------------------------------------------------- |
| `make test`                  | builds `webserv`, then runs `make -C tests`                           |
| `make -C tests`              | builds and runs every C++ test and prints one summary, then runs `config_smoke.py` |
| `make -C tests test_Socket`  | builds and runs one test                                              |
| `make -C tests compile`      | builds every test without running it                                  |
| `make -C tests config`       | runs only `config_smoke.py` (needs `./webserv` built)                 |
| `make -C tests clean`        | removes the object and dependency files, keeps the test executables   |
| `make -C tests fclean`       | removes everything the tests built (`tests/build/`)                   |
| `make -C tests re`           | `fclean`, then `all`                                                  |

Tests are compiled with `-Wall -Wextra -Werror -std=c++98 -g -fsanitize=address,undefined`, so a memory error stops the test. The sources of `src/` and `tests/stubs/` are compiled once into `tests/build/obj/`, with these flags and apart from the real build, and recompiled only when they or a header they include change. The test executables run from `tests/`.

Each test's output is printed as it runs. Then the summary shows the total of checks passed and failed, every failed check with its test, and the tests that failed or crashed, or `ALL TESTS PASSED`. If a C++ test fails, `make` stops there and `config_smoke.py` does not run.

---

## Core ideas

### What is real and what is faked

**Unit tests** follow the solitary style: every class that the class under test calls, receives or creates is a fake. That includes:

- collaborators it receives (`ServerLoop`, `Socket`, `Request`, `Response`, `Router`, `CgiKeeper`, `HttpConnection`…);
- objects it creates (Acceptor → `Socket`, HttpKeeper → `HttpConnection`, Router → the handlers, CgiHandler → the pipe streams and pipelines);
- members it holds by value (HttpConnection's `HttpParser` and `ReqBuilder`, each handler's `HandlerCore`).

Exceptions, which stay real at every level:

| Kept real                     | Examples                                         | Why                                                    |
| ----------------------------- | ------------------------------------------------ | ------------------------------------------------------ |
| base classes                  | `ReadableStream`, `WritableStream`, `Pollable`   | they cannot be replaced: the class *is* one of them    |
| value types and header-only code | `Queue`, `ConfigData`, `HandlerContent`, `CgiOptions` | they have no behaviour of their own to isolate |
| pure helpers                  | `StringUtils`, `HandlerUtils`                    | no state and no side effects                           |
| infrastructure singletons     | `Logger`, `Scheduler`                            | used everywhere; the test runs `Scheduler::instance().run()` itself to end a loop turn |
| the class's own OS resources  | a socketpair for `Socket`, a temp file for `FileReader`, a pipe for `PipeReader`, a real child for `Fork` | that is the class's job, so faking it would test nothing |

**Component tests** use the real classes of one module and fakes for the classes of every other module. They check only how those classes work together, for example that the Router creates the right handler and deletes it at the end of the turn. They do not test each class's logic again: the unit tests do that.

**Integration tests** use the real modules. They may replace only the edge of the program: the clock (`FakeTime`), or a guard around the system calls (`IoGuard`).

### Fakes: link-time substitution

A fake does not change the code under test, and needs no interface or virtual method. The test includes the real header and links a fake definition of the class's methods instead of its `.cpp`. The class under test calls the same methods, but they now run the fake's code.

- A fake is a header in `tests/stubs/` that defines the methods of one class. It must be included in **one** test file only, because it defines functions.
- A fake records what it was asked to do, and takes what it should answer, in a global state object (`g_loop`, `g_req`, `g_cgi`…). The test resets it with `reset()`, sets answers before the call, and checks the record after.
- The real `.cpp` of a faked class must not appear in the test's `// SRCS:` line. Otherwise the linker finds the same method twice.

### The `SRCS` and `STUBS` lines

The Makefile finds every `test_*.cpp` in `unit`, `component` and `integration` by itself, so adding a test never changes the Makefile. At the top of the test, two kinds of lines say what to link:

```cpp
// SRCS: net/Socket.cpp streams/ReadableStream.cpp streams/WritableStream.cpp
// SRCS: utils/Scheduler.cpp
// STUBS: FakeTime.cpp
```

- `// SRCS:` lists files of `src/`, relative to `src/`.
- `// STUBS:` lists `.cpp` files of `tests/stubs/`. Header-only fakes are just included.
- Both lines are optional and may be repeated.

The `SRCS` line makes the level visible. A unit test lists only its own class plus the exceptions above. A component test lists its module plus the exceptions. An integration test lists several modules.

---

## Shared helpers

### test.hpp

| Macro                             | Effect                                                                    |
| --------------------------------- | ------------------------------------------------------------------------- |
| `CHECK(name, cond)`               | prints `PASS name` or `FAIL name (file:line)`                             |
| `CHECK_THROWS(name, expr, ExType)` | passes only if `expr` throws `ExType` or a type derived from it         |
| `SECTION(title)`                  | prints a heading for the checks that follow                               |
| `TEST_SUMMARY()`                  | prints `passed/run passed` and returns the exit code for `main`           |

A test file is a list of `static void testSomething()` functions, each starting with `SECTION()`, and a `main` that calls them and returns `TEST_SUMMARY()`.

### Fakes (`tests/stubs/`)

| Fake                     | Replaces         | What it does                                                                 |
| ------------------------ | ---------------- | ---------------------------------------------------------------------------- |
| `FakeReadableStream.hpp` | `ReadableStream` | no queue, no Scheduler: `read()` returns the chunks the test scripted, `push()` returns `pushResult`; records `setCallbacks()`, `destroy()` and whether a consumer was attached then (`fakeOf(stream)`) |
| `FakeWritableStream.hpp` | `WritableStream` | no queue, no backend: `write()` records the chunk and returns `writeResult`; records `end()`, `setCallbacks()`, `destroy()` (`fakeOf(stream)`) |
| `FakeServerLoop.hpp`     | `ServerLoop`     | no epoll: records registered fds, their events and owners, and `scheduleClose()` calls (`g_loop`); `addResult` and `modifyResult` make the calls fail |
| `FakeSocket.hpp`         | `Socket`         | no fd work and no epoll; records Sockets created and deleted, `setup()` (returns `setupResult`), `close()`, `startLinger()`, `_produce()` and the `handleEpoll*()` calls (`g_sock`); `isLingerDone()` is true unless the fd is in `g_sock.lingering`. Its stream sides use the stream base classes, real or fake; a test subclass can push into the readable side and pull from the writable side (`TestSocket` in the http tests) |
| `FakeRequest.hpp`        | `Request`        | a plain readable body that the test fills with `pushBody()` / `endBody()`; records `setBodyLimit()` and `_produce()` (`g_req`) |
| `FakeResponse.hpp`       | `Response`       | delivers every chunk at once and records the status, headers, body, keep-alive and HEAD flags (`recorded(res)`) |
| `FakeHttpConnection.hpp` | `HttpConnection` | records what the builder, Request and Response report to the connection (`g_conn`), and per connection its constructor arguments, `close()` reasons and `checkTimeouts()` calls (`g_conn.of(conn)`); needs a `ReqBuilder`, an `HttpParser` and a `Request`, real or fake |
| `FakeReqBuilder.hpp`     | `ReqBuilder`     | records exactly what the parser passes: request-line pieces, each header as received, body spans, events in order; answers `hasHeader()`/`getHeader()` from the current request; every return value can be scripted (`g_builder`) |
| `FakeHttpParser.hpp`     | `HttpParser`     | records the bytes it is given; a test hook can play what the real parser would report, and decide how many bytes `parse()` consumes (`g_parser`) |
| `FakeRouter.hpp`         | `Router`         | records which handler finished; resolves error pages against `g_router.errorRoot` |
| `FakeCgiKeeper.hpp`      | `CgiKeeper`      | `create()` starts nothing: records the options, returns `g_cgi.result` and hands out `g_cgi.fork`; records `close()` |
| `FakeFork.hpp`           | `Fork`           | starts no process; records its options; the fd getters return `g_fork.stdinFd` / `stdoutFd` |
| `FakeHandlerCore.hpp`    | `HandlerCore`    | sends and opens nothing: records every call in order (`g_core.calls`: `"discard;send:<path>;fail:404;"`...); `sendFile()`, `checkDirectory()`, `createWriter()` return scripted answers |
| `FakeHandlers.hpp`       | every handler    | records which handler the Router created, with what context and status, and whether it was started and deleted (`g_handlers`) |
| `FakeBodyParser.hpp`     | `BodyParser`     | parses nothing: records the chunks; `parse()`, `resume()`, `isPaused()`, `isDone()` return scripted answers |
| `FakeMultiUpload.hpp`    | `MultiUpload`    | records the parts the parser reports, in order (`g_multi.calls`); `addWriter()` / `writePart()` return scripted answers |
| `FakePipeline.hpp`       | `Pipeline`       | moves nothing; records source, destination, owner and deletion (`g_pipes`) |
| `FakeCgiPipeline.hpp`    | `CgiPipeline`    | reads no headers; records what it was built with (`g_cgiPipes`); needs `FakePipeline.hpp` |
| `FakeFileReader.hpp`     | `FileReader`     | reads no file: `open()` returns a scripted result and size; or, with `g_fileReader.files`, a small file system that serves content by path |
| `FakeFileWriter.hpp`     | `FileWriter`     | writes no file: `open()` returns a scripted result; with the real stream base, collects the bytes per path (`g_fileWriter.data`) |
| `FakePipeReader.hpp`     | `PipeReader`     | no fd, no epoll: records its fd and `setup()`; with the real stream base, `setup()` pushes the scripted script output |
| `FakePipeWriter.hpp`     | `PipeWriter`     | no fd, no epoll: records its fd and `setup()`; with the real stream base, collects the script's stdin |
| `FakeLog.hpp`            | —                | `g_fakeLog`: one log the fakes share for events whose order matters across classes, such as deletion order |

### Other helpers

| Helper                         | Used by          | What it does                                                         |
| ------------------------------ | ---------------- | -------------------------------------------------------------------- |
| `FakeTime.cpp/.hpp`            | timeout tests    | replaces the C library's `time()`: `setFakeTime()`, `advanceFakeTime()`, `useRealTime()` |
| `IoGuard.cpp/.hpp`             | integration tests | wraps `epoll_wait()`, `epoll_ctl()`, `recv()`, `send()`, `read()` and `write()`, and counts every socket or pipe read or written without the readiness the last `epoll_wait()` reported (EPOLLIN / EPOLLOUT, or HUP / ERR); `read()` / `write()` are checked only on fds registered with epoll, so regular files stay exempt (the subject's grade-0 rule) |
| `unit/handler/HandlerTest.hpp` | handler tests    | `HandlerFixture`: one request context (config, Request, Response, Router) built from the fakes; `endTurn()` |
| `unit/handler/TestFiles.hpp`   | handler tests    | a scratch directory (`TEST_DIR`) and helpers to create, read and check files in it |
| fake `ConfigParser` in `integration/app/test_App.cpp` | `test_App` | `parse()` reads no file: it copies the test's `g_config` into the `ConfigData` |

---

## Writing a new test

1. Pick the level: one class → `unit/`, one module → `component/`, several modules → `integration/`.
2. Create `tests/<level>/<module>/test_<Name>.cpp`.
3. Write the `// SRCS:` line: the code under test, plus only what the level allows to stay real.
4. Include a fake for every other class the code uses. If a fake is missing, add it to `tests/stubs/`, with a comment saying what it records and how to make it fail.
5. Write one `static void` function per behaviour, each with a `SECTION()`. Reset every fake's state at its start, so the sections don't depend on each other.
6. End `main` with `return TEST_SUMMARY();`, and run `make -C tests test_<Name>`.

A good check names the behaviour, not the code: `CHECK("full readable side stops EPOLLIN", ...)` rather than `CHECK("m_state == SS_IDLE", ...)`.

---

## Config parser test (`tests/config_smoke.py`)

Runs the real `./webserv` from the project root. Python 3 standard library only. Part of `make test`, or alone with `make -C tests config`.

- **31 rejected files:** each is written to a temporary file and must make `webserv` exit with an error that names the file and the line (`:1:`). Among them: an empty file or only a comment, an unclosed block, a missing `;`, an unknown directive, a missing `root`, ports 0, 65536, -1 and too large, a repeated `listen`, `root`, location or server, a root or upload store that does not exist, bad `autoindex` or `methods`, a body size that overflows, `return 304`, a relative CGI interpreter, `..` or `%` in a path, quotes, bad bytes (`\0`, `\xff`), a token over 4096 bytes, and a file over 1 MiB.
- **7 requests to valid configurations:** on `127.0.0.1:18089`, `GET /` (200), a missing page (custom 404), `DELETE` where it is not allowed (405), a redirect (302) and a body over the limit (413); on `127.0.0.1:18090`, a Python and a shell CGI script (200). Each server is stopped with `SIGINT` and must exit with 0.

It prints `PASS: 38 configuration/HTTP checks`, or stops at the first failed check with an assertion error. Ports 18089 and 18090 must be free, and it uses `public/site` and `public/cgi-bin/hello.py` and `hello.sh`.

---

## End-to-end tests (`tests/e2e/`)

End-to-end tests run the real `./webserv` and talk to it over real sockets, like a client would. They are separate from `make test`: they take longer, need free ports, and depend on the machine (CPU load, disk space for a 200 MB test file), so a failure there is not always the code's fault.

| Command | What it runs | Time |
| ------- | ------------ | ---- |
| `make e2e` | builds `webserv`, starts it, runs `tests/e2e/webserv_tests.sh`, stops it | about 30 s |
| `make e2e-all` | the same with `--all`: adds ab, wrk and siege, and the 60 s and 75 s timeouts | about 3.5 min |

- `tests/e2e/run.sh` refuses to start if port 8080 or 8081 is already in use. It copies the site files (`public/site/index.html`, `public/site/errors/`, `public/second/index.html`, `public/cgi-bin/`) into a new folder `/tmp/webserv_e2e_work.XXXXXX` and prints its path. It starts `webserv` with `conf/default.conf` from that folder, because the configuration's paths are relative to the working directory. Serving the files from the Linux file system keeps WSL's slow `/mnt/c` access out of the load measurements. It waits until port 8080 answers, runs the checks, and stops the server with `SIGINT`, also on Ctrl-C. On failure it keeps the folder and prints the path of the server's log (`server.log`).
- When every check passes, or on Ctrl-C, it deletes the folder, including the 200 MB `huge.bin` the checks create there.
- `tests/e2e/webserv_tests.sh` holds the checks: static files, keep-alive, malformed requests, uploads, large files and backpressure, CGI, idle CPU, fd and child-process leaks. It prints `PASS` / `FAIL` per check and exits with 0 only if all passed. It can also run by hand against a server you started yourself, from the folder whose `public/` the server serves (the project root, if you started `./webserv` there): `--load` adds the load tools, `--slow` the timeouts, `--all` both.

---

## School tester (`make school`)

Runs the subject's `tester` against `conf/tester.conf` on port 8000. The `tester`, `cgi_tester` and the `YoupiBanane` folder are in the project root.

`make school` builds `webserv`, copies `cgi_tester` to `/tmp/cgi_tester` (the absolute path `conf/tester.conf` gives for `.bla` files), empties `YoupiBanane/post_here/`, starts `webserv` with its output in `school.log`, and runs `./tester http://127.0.0.1:8000`. Press Enter at each pause. Then it stops the server and empties `post_here/` again. The tester ends with `GG, So far so good!` if every test passed.

Without the Makefile, see `to_run_school_tester.txt`:

```bash
cp cgi_tester /tmp/cgi_tester
rm -f YoupiBanane/post_here/*
./webserv conf/tester.conf
./tester http://127.0.0.1:8000      # in a second terminal
```

Each `YoupiBanane` file holds `content: <its path>`, so the tester's `content returned:` lines show which file was served.

---

## Before an evaluation

Run `make test`, then `make e2e-all`, then `make school`.
