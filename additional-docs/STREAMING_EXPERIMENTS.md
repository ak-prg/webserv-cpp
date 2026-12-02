# webserv — Streaming experiments

Five experiments, run on 2026-11-10, that measure what streaming with backpressure changes compared with a server that buffers whole bodies in memory.

All five ran on localhost on a 6-core laptop, against `./webserv` with the mock config (`127.0.0.1:8080`). Memory is the server's peak resident memory, `VmHWM` in `/proc/<pid>/status`, read before and after each experiment. The server was restarted before each memory experiment, because `VmHWM` keeps the highest value since start.

## Summary

| # | Experiment | webserv (measured) | Buffering server (expected by design) |
| --- | --- | --- | --- |
| 1 | 10 parallel downloads of 200 MB (2 GB in total) | Peak memory 3.6 → 5.8 MB | At least 200 MB, up to 2 GB |
| 2 | Download of a 1 GB file | First byte after 1.2 ms, done in 1.7 s | First byte only after the whole file is read |
| 3 | 50 uploads of 50 MB over a 1 MB limit | 50 × 413, no resets | A mix of 413 and connection resets |
| 4 | CGI script printing one line per second | Lines arrive one per second | All lines at once, when the script exits |
| 5 | Upload of 1 GB | 201, file identical, peak memory +212 KB | At least +1 GB while the body is held |

The right-hand column is what a buffering design needs by construction (the whole file, body or script output held in a `std::string`). It was not measured; see "Next step".

---

## 1. Parallel downloads: memory does not grow with file size

**Question:** how much memory does the server need to send 2 GB to 10 clients at once?

```bash
PID=$(pgrep -nx webserv); grep VmHWM /proc/$PID/status
for i in $(seq 10); do curl -s --limit-rate 20M -o /dev/null http://127.0.0.1:8080/huge.bin & done; wait
grep VmHWM /proc/$PID/status
```

`huge.bin` is 200 MB. Each client reads at 20 MB/s, so all ten are active at the same time for about 10 seconds.

**Result:**

```
VmHWM:      3648 kB      before
VmHWM:      5824 kB      after 10 × 200 MB
```

The peak grew by 2.1 MB while 2 GB passed through. A server that reads each file into memory before sending would need at least 200 MB, and 2 GB if every client gets its own copy.

**Why:** the file is read in 16 KB chunks (`RECV_CHUNK`) into a queue limited to 64 KB (`STREAM_BUFFER_LIMIT`). When a client is slower than the disk, the queue fills, the `FileReader` stops reading, and it continues only when the socket has drained the queue (backpressure). Memory per transfer stays near the queue limit, whatever the file size.

---

## 2. Large file: the first byte does not wait for the whole file

**Question:** how long does a client wait before data starts arriving?

```bash
head -c 1G /dev/urandom > www/site/giga.bin
curl -s -o /dev/null -w 'first byte: %{time_starttransfer}s  total: %{time_total}s\n' http://127.0.0.1:8080/giga.bin
```

**Result:**

```
first byte: 0.001151s  total: 1.697737s
```

The response started after 1.2 ms and the whole gigabyte arrived in 1.7 s (about 630 MB/s). A server that reads the file into memory first sends nothing until all of it is read, and needs 1 GB of memory to do so.

**Why:** the response head and the first chunk are written as soon as the file is opened. Reading and sending then overlap, chunk by chunk.

---

## 3. Rejected uploads: every client gets its 413

**Question:** when an upload is too large, does the client actually receive the error page?

```bash
head -c 50M /dev/urandom > /tmp/big50.bin
for i in $(seq 50); do curl -s -o /dev/null -w '%{http_code}\n' --data-binary @/tmp/big50.bin http://127.0.0.1:8080/upload/x; done | sort | uniq -c
```

The body limit is 1 MB, so each request is answered with 413 while most of its 50 MB body is still on its way.

**Result:**

```
     50 413
```

All 50 clients received the 413 page. None saw a reset (which curl would report as `000`).

**Why:** if a server calls `close()` while the client is still sending, the kernel answers with a TCP reset, and the client's kernel can drop the response before the client reads it. webserv closes gracefully instead: `shutdown(SHUT_WR)` sends the end of the response and a FIN, then the server reads and discards the rest of the body until the client closes, for at most 5 seconds (`LINGER_TIMEOUT`). The client always gets the complete response first.

---

## 4. CGI: output arrives while the script runs

**Question:** does the client see a script's output as it is produced, or only at the end?

```bash
printf 'import time\nprint("Content-Type: text/plain\\n", flush=True)\nfor i in range(5):\n    print("tick", i, flush=True)\n    time.sleep(1)\n' > www/cgi-bin/ticks.py
curl -sN http://127.0.0.1:8080/cgi-bin/ticks.py | while read -r l; do echo "$(date +%T) $l"; done
```

The script prints one line per second for 5 seconds. Each output line is stamped with the time the client received it.

**Result:**

```
13:29:27 tick 0
13:29:28 tick 1
13:29:29 tick 2
13:29:30 tick 3
13:29:31 tick 4
```

Each line arrived one second after the previous one, as the script printed it. A server that collects the whole output before answering would deliver all five lines at 13:29:31.

**Why:** the script's stdout is a `PipeReader` registered with epoll. `CgiPipeline` reads the CGI headers, sets them on the response, and then moves each chunk to the response as soon as it arrives, with the same backpressure as a file. A script with a large output therefore uses no more server memory than a small one.

---

## 5. Large upload: memory does not grow with body size

**Question:** how much memory does the server need to receive a 1 GB upload?

For this experiment the body limit in `MockConfig.cpp` was raised to `"2g"` and the server rebuilt.

```bash
PID=$(pgrep -nx webserv); grep VmHWM /proc/$PID/status
curl -s -o /dev/null -w '%{http_code}\n' -X POST -T www/site/giga.bin http://127.0.0.1:8080/upload/giga_copy.bin
grep VmHWM /proc/$PID/status
cmp www/site/giga.bin www/uploads/giga_copy.bin && echo INTACT
```

**Result:**

```
VmHWM:      3808 kB      before
201
VmHWM:      4020 kB      after a 1 GB upload
INTACT
```

The upload was stored byte for byte, and the peak grew by 212 KB. A server that keeps the body in memory before writing it needs at least 1 GB.

**Why:** the request handler starts as soon as the headers are complete, before the body arrives. A `Pipeline` connects the `Request` stream to a `FileWriter`, so each chunk goes to disk as it arrives. When the disk is slower than the network, the request queue fills and the server stops reading from the socket until it drains.

**Side note:** the first attempt used `curl --data-binary @giga.bin`, and curl itself failed with `out of memory`. In that mode curl loads the whole file into memory before sending: the buffering approach, on the client side. `curl -T` streams the file and worked at once.

---

## Next step

The "buffering server" column is a prediction. To turn it into a measurement, run the same five commands against a second implementation (a classmate's webserv, or one from GitHub) and against nginx as a reference, on the same machine with the same files. Restart each server before the memory experiments.

## Clean-up

The test files are large:

```bash
rm -f www/site/giga.bin www/uploads/giga_copy.bin /tmp/big50.bin
```

Set the body limit in `MockConfig.cpp` back to `"1m"` after experiment 5.
