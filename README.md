<h1>Multithreaded HTTP Proxy (with LRU Cache)</h1>

A lightweight HTTP proxy server written in C with pthread-based concurrency and a simple in-memory LRU cache for GET responses.

Parsing helpers are adapted from a public educational parser. Original parsing reference: <a href="https://github.com/vaibhavnaagar/proxy-server">vaibhavnaagar/proxy-server</a>.

## Features

- Multithreaded server using pthreads (one thread per client)
- Semaphore-based connection limiting (configurable MAX_CLIENTS)
- Basic HTTP/1.0 and HTTP/1.1 GET support
- In-memory cache with LRU eviction
- Simple console logging for cache HIT/MISS and connections

## Architecture (high level)

1. Accept TCP connections on a configurable port.
2. Spawn a thread per client (bounded by a semaphore).
3. Parse the client request, normalize headers, and forward to the origin server.
4. Stream the response back to the client and optionally store it in the cache.
5. On subsequent identical requests, serve from cache directly.

### UML

![Proxy Server UML](pics/UML.JPG)

## Build and Run

Requirements: Linux, GCC, pthreads.

```bash
make
./proxy <port>
```

Example: open in a browser (disable the browser cache for testing):

```
http://localhost:<port>/https://www.cs.princeton.edu/
```

Notes
- Linux only. Tested on GNU/Linux.
- To run without cache, switch the source in the Makefile to `proxy_server_without_cache.c`.

## Configuration

Tune these in `proxy_server_with_cache.c`:
- MAX_BYTES: buffer size per I/O operation (default 4096)
- MAX_CLIENTS: concurrent client limit (default 400)
- MAX_SIZE: total cache size (default 200MB)
- MAX_ELEMENT_SIZE: max single cached object size (default 10MB)

## Caching behavior

- Cache key: raw request string (as built by the client). Requests must match exactly for a HIT.
- Eviction: LRU by access time.
- Only successful GET responses are cached.

## Limitations

- Only GET is supported; no HTTPS CONNECT tunneling.
- Large responses > MAX_ELEMENT_SIZE aren’t cached.
- Cache key is the full request; minor header differences can cause misses.
- No persistent cache across restarts.

## Troubleshooting

- No output? Run from a terminal and watch logs: cache HIT/MISS, connection info.
- Cache never hits? Ensure the exact same URL and headers are used; try the same tab twice.
- Busy port? Change the port or ensure no process is using it.

## Attribution

- HTTP parsing approach inspired by: <a href="https://github.com/vaibhavnaagar/proxy-server">vaibhavnaagar/proxy-server</a>.

## Author

Maintained by Shanmukh.

