# HttpParser

`HttpParser` reads an HTTP/1.1 request byte by byte with a state machine. It keeps its state between calls, so a request can arrive split at any byte, across any number of `recv()` calls. It never stores request data. Each byte of the method, URL, version, header names and values goes straight to `ReqBuilder` as a `(pointer, length)` callback, and `ReqBuilder` collects it. Body bytes are passed as spans: every body byte available in the input, up to the end of the body or chunk, in one callback. The parser stores only what it needs to control parsing: the state, the body length, the remaining chunk size and the chunked flag. The design follows Node's llhttp:

- **states** are positions in the HTTP grammar (RFC 9112);
- **events** are single bytes, with no tokenizer in front.

`HttpConnection` owns one parser and its `ReqBuilder`, and both live as long as the connection. Not copyable.

---

## How a byte is processed

Each state has a lookup row of 256 entries that classifies every byte. The rows are built once, in the constructor. The body states (`HP_BODY`, `HP_CHUNK_DATA`) skip the lookup: `parse()` passes their bytes on as a span and counts them.

| Event | Meaning | Action |
|---|---|---|
| `BE_CONTENT` | the byte is part of the current element | the state's handler passes it to `ReqBuilder` (or counts it) |
| `BE_SEPARATOR` | the byte ends the current element | `handleSeparator()` moves to the next state |
| `BE_INVALID` | the byte is not allowed here | parsing stops with 400 |

Most transitions are a plain table lookup (`m_transitions`). The special ones are handled in `handleSeparator()`: an empty header value, the end of headers (choosing how the body is framed), the chunk size, and the last chunk.

### States

SP = space, HTAB = tab, CR = `\r`, LF = `\n`. tchar is the set of characters allowed in a token: letters, digits and `` !#$%&'*+-.^_`|~ ``.

| State | Content | Separator → next state | Meaning | RFC |
|---|---|---|---|---|
| `HP_START` | tchar | CR, LF → `HP_START` | before the method; empty lines are skipped | 9112 §2.2 |
| `HP_METHOD` | tchar | SP → `HP_URL` | method, e.g. `GET` | 9112 §3.1 |
| `HP_URL` | visible ASCII 33–126 | SP → `HP_VERSION` | request target (simplified) | 9112 §3.2 |
| `HP_VERSION` | `A-Z 0-9 / .` | CR → `HP_REQUEST_LINE_LF` | e.g. `HTTP/1.1` (exact value not checked) | 9112 §2.3 |
| `HP_REQUEST_LINE_LF` | — | LF → `HP_HEADER_LINE_START` | | 9112 §2.1 |
| `HP_HEADER_LINE_START` | tchar | CR → `HP_HEADERS_END_LF` | a header name starts, or an empty line starts | 9112 §2.1 |
| `HP_HEADER_NAME` | tchar | `:` → `HP_HEADER_VALUE_WS` | header name | 9112 §5.1 |
| `HP_HEADER_VALUE_WS` | visible ASCII, 128–255 | SP, HTAB → stay; CR → `HP_HEADER_LF` (empty value) | whitespace after `:` | 9110 §5.6.3 |
| `HP_HEADER_VALUE` | visible ASCII, SP, HTAB, 128–255 | CR → `HP_HEADER_LF` | header value | 9110 §5.5 |
| `HP_HEADER_LF` | — | LF → `HP_HEADER_LINE_START` | the header is complete | 9112 §2.1 |
| `HP_HEADERS_END_LF` | — | LF → body framing, see below | end of headers | 9112 §6.3 |
| `HP_BODY` | any byte | — (ends by byte count) | fixed-length body | 9112 §6.2 |
| `HP_CHUNK_SIZE` | hex digits | `;` → `HP_CHUNK_EXT`; CR → `HP_CHUNK_SIZE_LF` | chunk size | 9112 §7.1 |
| `HP_CHUNK_EXT` | visible ASCII, SP, HTAB, 128–255 | CR → `HP_CHUNK_SIZE_LF` | chunk extension, ignored | 9112 §7.1.1 |
| `HP_CHUNK_SIZE_LF` | — | LF → `HP_CHUNK_DATA`, or end of message if the size is 0 | | 9112 §7.1 |
| `HP_CHUNK_DATA` | any byte | — (ends by byte count) | chunk data | 9112 §7.1 |
| `HP_CHUNK_DATA_CR` | — | CR → `HP_CHUNK_DATA_LF` | | 9112 §7.1 |
| `HP_CHUNK_DATA_LF` | — | LF → `HP_CHUNK_SIZE` | | 9112 §7.1 |
| `HP_ERROR` | — | — | final state: every byte is rejected | 9112 §2.2 |

### End of headers: body framing

At the end of the headers, the parser must know where the body ends before it reads it. It decides this from `transfer-encoding` and `content-length`, which it gets from `ReqBuilder`:

| Headers | Body ends | Next |
|---|---|---|
| `transfer-encoding: chunked` | at the chunk of size 0 | `HP_CHUNK_SIZE` |
| `content-length: N`, N > 0 | after N bytes | `HP_BODY` |
| neither, or N = 0 | no body | end of message |

The parser then reports that the headers are complete and starts reading the body. If the framing headers are invalid, parsing stops with an error instead:

| Invalid framing | Code |
|---|---|
| both headers present | 400 |
| `transfer-encoding` other than `chunked` | 501 |
| `content-length` empty, not digits, or too large | 400 |

The body passed on is already decoded: the chunk sizes and CRLFs are removed.

### End of message, pause and error

- **End of message:** the parser reports the end of the request, gets ready for the next one, and stops parsing after this byte. Bytes that belong to the next (pipelined) request stay with the caller until the connection is ready for them.
- **Pause:** if the Request's queue is full, parsing stops after the current body span.
- **Error:** the parser enters `HP_ERROR` and stays there, because the connection will be closed. The parser reports its own errors together with a status. Errors found by `ReqBuilder` (431 for headers that are too large, 400 for a duplicate header) have already been reported by `ReqBuilder`, so the parser only stops.

### Limits

- Request line plus headers: `cfg::MAX_HEADER_SIZE`, checked by `ReqBuilder`. Larger → 431.
- Chunk extension: `HP_MAX_CHUNK_EXT`. Longer → 400.
- Chunk size or Content-Length that would overflow `size_t` → 400.

### Not supported yet (TODO in `HttpParser.cpp`)

- Trailer fields after the last chunk.
- Checking the method and version values: only their characters are checked.
- Accepting a bare LF as a line ending: it is rejected with 400.

---

## Public methods

**`HttpParser(ReqBuilder& builder)`**: builds the lookup tables and starts in `HP_START`.
- `builder`: receives all parser callbacks. It must outlive the parser.

**`size_t parse(const std::string& data)`**: feeds bytes to the state machine. It returns the number of bytes consumed, which is less than `data.size()` when parsing stopped early. That happens at the end of a message, on a pause, or on an error. The caller keeps the remaining bytes and passes them in again later.
- `data`: the next bytes received from the client. Must not be empty: an empty string returns 0.
