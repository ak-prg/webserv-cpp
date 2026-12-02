# Streams module

The `streams` module moves data in chunks from one place to another, with backpressure: when one side is slow, it tells the faster side to wait. It knows nothing about HTTP or file descriptors. The design follows Node.js streams (`Readable`, `Writable`, `pipe()`), adapted to C++98 with no event emitter.

| Class                                                                       | Role                                                       | Node.js equivalent                                                 |
| --------------------------------------------------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------ |
| `ReadableStream`                                                            | Base class for anything that produces data                 | `stream.Readable`                                                  |
| `WritableStream`                                                            | Base class for anything that consumes data                 | `stream.Writable`                                                  |
| `Pipeline`                                                                      | Connects one readable to one writable                      | `pipe()` / `pipeline()`                                            |
| `ReadableCallbacks`, `WritableCallbacks`, `StreamObserver`, `PipeCallbacks` | Callback interfaces (they replace Node events)             | `'readable'`, `'end'`, `'drain'`, `'finish'`, `'close'`, `'error'` |
| `Queue<T>` (templates)                                                      | FIFO of chunks with a byte limit, used inside both streams | none                                                               |

Dependencies: `templates → streams → net → http, cgi`. Streams use `Queue`, `Enums.hpp` and the `Scheduler` (utils).

Where streams are used:

- `Socket` (net) is readable and writable at the same time.
- `Request` inherits `ReadableStream`. The request body is read from it chunk by chunk.
- `Response` inherits `WritableStream`. Writes are framed (Content-Length or chunked) and passed to the socket.
- Pipelines created by handlers:
    - Upload: `Request` → file
    - Static file: file → `Response`
    - Cgi: `Request` → script stdin (`PipeWriter`), and script stdout (`PipeReader`) → `Response` through `CgiPipeline` (handler), a `Pipeline` that reads the CGI headers first

---

## Core ideas

### Readable and writable work in opposite directions

```
Readable:  [producer (derived class)] --push()/pushEnd()--> [queue] --read()--------> [consumer]
Writable:  [writer]                   --write()/end()-----> [queue] --pull()--------> [backend (derived class)]
                                                                     <-confirmDelivery()-
```

- In a **readable** stream, the derived class fills the queue and the consumer empties it.
- In a **writable** stream, the writer fills the queue and the derived class (the backend) empties it.

### Backpressure is a wait signal, not an error

Each stream has a queue with a byte limit (`bufferLimit`, typically `cfg::STREAM_BUFFER_LIMIT`). A chunk is always accepted, even when it takes the queue over the limit. The `false` return value only means "stop for now":

|                     | Readable                       | Writable                               |
| ------------------- | ------------------------------ | -------------------------------------- |
| Who gets the signal | the producer (derived class)   | the writer (caller)                    |
| Signal              | `push()` returns `false`       | `write()` returns `false`              |
| Resume              | `_produce()` is called         | `onDrain()` is called                  |
| No more data        | the producer calls `pushEnd()` | the writer calls `end()`               |
| Done                | `onEnd()`: everything was read | `onFinish()`: everything was delivered |

### The consumer pulls

Readable streams have only one mode. Node calls it "paused mode": there is no flowing mode and no `'data'` event. The stream calls `onReadable()`, and the consumer then calls `read()` until it returns `""`.

**Consumer rule:** after `setCallbacks(this)`, call `read()` until it returns `""`. That picks up any data that arrived before the consumer was attached. `Pipeline` does this in its constructor.

### Delivery confirmation (writable)

When the backend takes a chunk with `pull()`, the chunk has not been delivered yet. For example, `Socket` sends it only on a later `EPOLLOUT`. The stream therefore counts bytes that were pulled but not yet confirmed. The backend reports delivered bytes with `confirmDelivery(bytes)`, and the stream passes that number to its writer through `onConfirm(bytes)`. A backend that adds bytes of its own (for example `Response` with headers and chunk framing) confirms only the bytes that came from its writer.

`_final()` runs only when all of the following are true:

- the writer has called `end()`
- the queue is empty
- every pulled byte has been confirmed

The backend then calls `finishStream()`, and `onFinish()` follows. So `onFinish()` means the data really has been delivered, however many streams are chained.

### Callback rule

Stream callbacks follow the project's callback rule, described in [`DOCS.md`](DOCS.md) (section 4): a callback never deletes objects, and the "data available" notification is delivered at the end of the loop turn.

### A stream outlives its consumer

A stream keeps a plain pointer to its consumer (and to its writer and observers). So the consumer must never be deleted while the stream still points to it:

- every stream is deleted after the consumers, writers and observers attached to it (the order is described in [`DOCS.md`](DOCS.md), section 4);
- every consumer detaches itself in its destructor (`setCallbacks(NULL)`, `removeObserver()`), which is safe because the stream is still alive at that point.

A notification already scheduled for a stream whose consumer has detached finds no consumer, and `onScheduled()` skips it.

### Stream states (`StreamState`)

| State          | Readable                                              | Writable                                            |
| -------------- | ----------------------------------------------------- | --------------------------------------------------- |
| `ST_READY`     | accepting `push()`                                    | accepting `write()`                                 |
| `ST_PAUSED`    | queue full; waits for the consumer to read            | queue full; the writer waits for `onDrain()`        |
| `ST_ENDED`     | `pushEnd()` was called; the queue may still hold data | `end()` was called; the queue may still hold data   |
| `ST_CLOSING`   | not used                                              | `_final()` was called; waiting for `finishStream()` |
| `ST_CLOSED`    | the last data was read and `onEnd()` was called       | `finishStream()` was called                         |
| `ST_DESTROYED` | `destroy()` was called                                | `destroy()` was called                              |

---

## ReadableStream

`ReadableStream` is the abstract base class for anything that produces data over time, such as a request body, a file or a script's stdout. It holds a chunk queue with a byte limit:

- The derived class (the producer) adds data with the protected `push()` / `pushEnd()` and implements `_produce()` and `_destroy()`.
- The consumer, usually a `Pipeline`, attaches with `setCallbacks()` and takes chunks with `read()`.

Because `Request` and other sources inherit this class, any code that takes a `ReadableStream&` works with all of them. That is the same reason Node uses inheritance for streams. Not copyable.

### Public methods

**`ReadableStream(size_t bufferLimit)`**: creates an empty stream in `ST_READY` with no consumer attached.

- `bufferLimit`: number of bytes in the queue at which the stream counts as full and `push()` starts returning `false`.

**`virtual ~ReadableStream()`**: destroys the stream and its queue, and cancels a notification that is still waiting. It calls no callback.

**`void setCallbacks(ReadableCallbacks* readableCB)`**: attaches the consumer that receives `onReadable()`, `onEnd()` and `onError()`, or detaches it.

- `readableCB`: the consumer, not owned by the stream. `NULL` detaches the current consumer.

**`std::string read()`**: removes and returns the next chunk from the queue. It returns `""` when the queue is empty or the stream is destroyed.

- No arguments.
- If the stream has ended and the queue is empty, the stream becomes `ST_CLOSED` and calls `onEnd()`.
- If the stream was paused and the queue drops below the limit, the stream calls `_produce()` to ask the producer for more.

**`void destroy(ErrCode err)`**: stops the stream for good. Queued data is dropped, the producer releases its resources, and the consumer is told about the error, if there is one. Later calls do nothing.

- `err`: the reason. `ERR_SUCCESS` means a normal shutdown, and in that case no `onError()` is called.

**`bool isDestroyed() const`**: returns `true` once `destroy()` has been called.

- No arguments.

### Protected interface (for derived classes)

| Member                                | Purpose                                                                                                                                                                                                                                                                                      |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `bool push(const std::string& chunk)` | Adds a chunk to the queue. If the consumer is waiting, `onReadable()` is called at the end of the loop turn. Returns `false` when the queue is full: stop producing until `_produce()` is called. `chunk`: the data. An empty string is ignored. A push after the end or after `destroy()` is ignored and returns `false`. |
| `void pushEnd()`                      | Marks the end of the data. Calls `onReadable()` at once if the consumer is waiting; at the end of the loop turn if called from inside `read()`.                                                                                                                                                                                                                  |
| `virtual void _produce() = 0`         | Called when the consumer has drained a paused stream below its limit, so the producer can resume (for example `Request` asks its connection to read from the socket again). Node: `_read()`.                                                                                                 |
| `virtual void _destroy() = 0`         | Called from `destroy()`, to release the producer's resources.                                                                                                                                                                                                                                |

---

## WritableStream

`WritableStream` is the abstract base class for anything that consumes data, such as a response, a file or a script's stdin.

- The writer calls `write()` and `end()`. It learns about progress through `WritableCallbacks`.
- The derived class (the backend) takes chunks with `pull()` when it can send them, and reports delivered bytes with `confirmDelivery()`. It implements `_consume()`, `_final()` and `_destroy()`.
- Observers (`StreamObserver`) can subscribe to learn when the stream closes, for example an owner that must know when a `Socket` is gone.

Not copyable.

### Public methods

**`WritableStream(size_t bufferLimit)`**: creates an empty stream in `ST_READY` with no writer callbacks and no observers.

- `bufferLimit`: number of bytes in the queue at which the stream counts as full and `write()` starts returning `false`.

**`virtual ~WritableStream()`**: destroys the stream and its queue. It calls no callback.

**`void setCallbacks(WritableCallbacks* writableCB)`**: attaches the writer that receives `onDrain()`, `onConfirm()`, `onFinish()` and `onError()`, or detaches it.

- `writableCB`: the writer, not owned by the stream. `NULL` detaches the current writer.

**`bool write(const std::string& chunk)`**: adds a chunk to the queue and calls `_consume()` so the backend can send it. It returns `true` if the writer may keep writing, and `false` if the writer should wait for `onDrain()`. On `false` the chunk is still accepted, so don't send it again.

- `chunk`: the data to write. An empty string is ignored and returns `true`.
- After `end()` or `destroy()`, the chunk is ignored and `write()` returns `false`.

**`void end()`**: tells the stream that no more data will be written. When everything has been delivered, the stream calls `_final()` and, after the backend calls `finishStream()`, `onFinish()`.

- No arguments.
- Has no effect if the stream has already ended or been destroyed.

**`void destroy(ErrCode err)`**: stops the stream for good. Queued data is dropped, the backend releases its resources, the writer is told about the error (if there is one), and the observers learn that the stream closed. Later calls do nothing.

- `err`: the reason. `ERR_SUCCESS` means a normal shutdown, and in that case no `onError()` is called.

**`void addObserver(StreamObserver* observer)`**: subscribes an observer to `onClose()`. That is called once, when the stream finishes or is destroyed.

- `observer`: the object to notify, not owned by the stream. Adding the same observer twice has no extra effect.

**`void removeObserver(StreamObserver* observer)`**: unsubscribes an observer. It is safe to call from inside `onClose()`.

- `observer`: an observer added earlier.

**`bool isDestroyed() const`**: returns `true` once `destroy()` has been called.

- No arguments.

### Protected interface (for derived classes)

| Member                               | Purpose                                                                                                                                                                                                                                                                             |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `std::string pull()`                 | Removes and returns the next chunk, or `""` if there is none. Calls `onDrain()` when a paused queue drops below its limit, and starts `_final()` when the stream has ended and everything is confirmed. Calls can nest: `onDrain()` → writer → `write()` → `_consume()` → `pull()`. |
| `void confirmDelivery(size_t bytes)` | Reports bytes that were really delivered and passes them to the writer as `onConfirm(bytes)`. `bytes`: only bytes that came from this stream's writer. May start `_final()`.                                                                                                        |
| `void finishStream()`                | Called when the work started in `_final()` has been delivered. The stream becomes `ST_CLOSED`, then `onFinish()` and the observers' `onClose()` are called.                                                                                                                         |
| `bool isClosing() const`             | Returns `true` between `_final()` and `finishStream()`.                                                                                                                                                                                                                             |
| `virtual void _consume() = 0`        | Called after `write()` and `end()`. The backend calls `pull()` when it is able to send.                                                                                                                                                                                             |
| `virtual void _final() = 0`          | Called once, when all data has been delivered after `end()`. The backend does its last work here (for example `Response` writes the chunked ending), then calls `finishStream()`.                                                                                                   |
| `virtual void _destroy() = 0`        | Called from `destroy()`, to release the backend's resources.                                                                                                                                                                                                                        |

---

## Pipeline

`Pipeline` connects one `ReadableStream` (the source) to one `WritableStream` (the destination) and moves chunks between them with backpressure. It registers itself as the callbacks of both streams. It reads from the source until either the source is empty or the destination's `write()` returns `false`, and it continues on `onReadable()` or `onDrain()`. When the source ends it ends the destination. When the destination finishes it reports completion to its owner. On an error from either side it destroys both streams. The owner (usually a handler) creates the pipe and deletes it, at the end of the loop iteration as the callback rule requires. The callbacks are virtual, so a derived pipe can change how data moves: `CgiPipeline` (see `HANDLER.md`) reads the script's headers before it writes. Not copyable.

### Public methods

**`Pipeline(ReadableStream& src, WritableStream& dst, PipeCallbacks* owner)`**: attaches the pipe to both streams and immediately moves any data the source already holds.

- `src`: the source stream. Not owned, and it must outlive the pipe.
- `dst`: the destination stream. Not owned, and it must outlive the pipe.
- `owner`: receives `onPipeDone()` / `onPipeError()`. Not owned, and must not be `NULL`.

**`~Pipeline()`**: detaches from both streams (`setCallbacks(NULL)`). Both streams outlive the pipe, so they are still alive here.

The remaining public methods implement `ReadableCallbacks` and `WritableCallbacks`. The streams call them, not user code.

**`void onReadable()`**: the source has data again, so chunks are moved to the destination.

- No arguments.

**`void onEnd()`**: the source is fully read, so `end()` is called on the destination.

- No arguments.

**`void onDrain()`**: the destination has room again, so chunks are moved to the destination.

- No arguments.

**`void onConfirm(size_t bytes)`**: the destination has delivered bytes. The pipe ignores this.

- `bytes`: the number of bytes delivered.

**`void onFinish()`**: the destination has delivered everything, so the pipe tells its owner that the transfer is done.

- No arguments.

**`void onError(ErrCode err)`**: one side failed. The pipe detaches from both streams, destroys both, and reports the error to its owner.

- `err`: the error reported by the failing stream.

---

## Callback interfaces

These structs replace Node events. A class implements one by inheriting it and is then registered with `setCallbacks()`, `addObserver()` or the `Pipeline` constructor. All methods are pure virtual, and the destructors are virtual.

### ReadableCallbacks (consumer of a ReadableStream)

**`void onReadable()`**: data, or the end of the data, is available after the consumer found the queue empty. Call `read()` until it returns `""`. For data, it is called at the end of the loop turn.

- No arguments.

**`void onEnd()`**: all data has been read. It is called from inside the `read()` that found the ended stream empty.

- No arguments.

**`void onError(ErrCode err)`**: the stream was destroyed because of an error.

- `err`: the error code passed to `destroy()`.

### WritableCallbacks (writer of a WritableStream)

**`void onDrain()`**: the queue dropped below its limit after being full, so the writer may write again.

- No arguments.

**`void onConfirm(size_t bytes)`**: the backend has delivered bytes. A writer that is itself the backend of another stream can confirm them to its own stream.

- `bytes`: the number of bytes delivered.

**`void onFinish()`**: all data has been delivered and the final work is done. After this the writer can safely close.

- No arguments.

**`void onError(ErrCode err)`**: the stream was destroyed because of an error.

- `err`: the error code passed to `destroy()`.

### StreamObserver (closing of a WritableStream)

**`void onClose()`**: the stream has closed, either after `onFinish()` or after `destroy()`. It is called once. Observers may remove themselves during this call.

- No arguments.

### PipeCallbacks (owner of a Pipeline)

**`void onPipeDone()`**: the transfer is complete, because the destination has finished.

- No arguments.

**`void onPipeError(ErrCode err)`**: the transfer failed, and both streams have already been destroyed.

- `err`: the error that stopped the pipe.

---

## Queue&lt;T&gt; (templates)

`Queue<T>` is a FIFO built on `std::deque`. Each item is stored with its size in bytes, and the queue keeps a running byte total against a limit. It never refuses an item: "full" only means that the total has reached the limit. Both streams use `Queue<std::string>` as their chunk queue.

### Public methods

**`Queue(size_t size)`**: creates an empty queue.

- `size`: the byte limit. `isFull()` is `true` when the total is at or above this value.

**`bool push(T value, size_t bytes)`**: appends an item and adds its size to the total. Returns `false` if the queue is now full; the item is stored either way.

- `value`: the item to store.
- `bytes`: the item's size, added to the total.

**`T pop()`**: removes and returns the oldest item and subtracts its size from the total. Throws `std::runtime_error` if the queue is empty.

- No arguments.

**`T peek(int index) const`**: returns the item at a position without removing it. Throws `std::runtime_error` if the queue is empty, and `std::out_of_range` if the index is invalid.

- `index`: the position, where 0 is the oldest item.

**`bool isFull() const`**: returns `true` when the byte total is at or above the limit.

- No arguments.

**`bool isEmpty() const`**: returns `true` when the queue holds no items.

- No arguments.

**`void clear()`**: removes all items and resets the total to 0.

- No arguments.

**`size_t getBytes() const`**: returns the current byte total.

- No arguments.
