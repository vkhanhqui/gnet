# gnet — New Contributor Onboarding Guide

Welcome to **gnet**! This guide walks you from zero to productive contributor.
No networking internals knowledge required — everything builds up from scratch.

---

## Table of Contents

1. [What is gnet?](#1-what-is-gnet)
2. [Mental Map — the big picture](#2-mental-map--the-big-picture)
3. [Core Concepts](#3-core-concepts)
4. [Codebase Tour — what to read first](#4-codebase-tour--what-to-read-first)
5. [Your First gnet Server](#5-your-first-gnet-server)
6. [Key Interfaces Explained](#6-key-interfaces-explained)
7. [Practice Tasks](#7-practice-tasks)
8. [Running Tests](#8-running-tests)
9. [Where to Get Help](#9-where-to-get-help)

---

## 1. What is gnet?

In one sentence: **gnet is a high-performance Go networking library that lets you
build TCP/UDP servers without spawning a goroutine per connection.**

### The problem it solves

Go's standard `net` package spawns **one goroutine per connection**. At 10 k
concurrent connections that is 10 k goroutines — fine for most apps, but heavy
for ultra-high-throughput services.

gnet instead uses the OS event notification APIs directly:

| Platform     | Syscall        |
|-------------|----------------|
| Linux        | `epoll`        |
| macOS / *BSD | `kqueue`       |
| Windows      | IOCP (dev only)|

A small, fixed pool of **event-loops** watches *all* connections. When a
socket becomes readable/writable the OS notifies the event-loop, which calls
your handler callback. No goroutine is blocked waiting on I/O.

### Who uses this pattern?

The same reactor pattern is used by: **Node.js** (libuv), **Java Netty**,
**Python Tornado**, **Nginx**, and **Redis**.

---

## 2. Mental Map — the big picture

```
  User code
  ──────────────────────────────────────────────────────────────────
  │  type MyHandler struct{ gnet.BuiltinEventEngine }              │
  │  func (h *MyHandler) OnTraffic(c gnet.Conn) gnet.Action { … } │
  ──────────────────────────────────────────────────────────────────
              │  gnet.Run(handler, "tcp://:9000")
              ▼
  ┌─────────────────────────────────────────────────────────────┐
  │                        Engine                               │
  │  • starts listeners (one per address)                       │
  │  • starts N event-loops (default: 1 per CPU core)           │
  │  • runs the load-balancer to assign connections             │
  └──────────┬──────────────────────────────────────────────────┘
             │
     ┌───────▼────────────────────────────────────┐
     │           Acceptor goroutine                │
     │  (wraps the listening socket in epoll/kqueue│
     │   and accepts new TCP connections)          │
     └───────┬────────────────────────────────────┘
             │  new connection arrives
             │  load-balancer picks an event-loop
             ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  Event-Loop 0     Event-Loop 1     …     Event-Loop N-1      │
  │  ┌──────────┐     ┌──────────┐           ┌──────────┐        │
  │  │ epoll/kq │     │ epoll/kq │           │ epoll/kq │        │
  │  └────┬─────┘     └────┬─────┘           └────┬─────┘        │
  │       │ fd ready       │ fd ready              │ fd ready     │
  │       ▼                ▼                       ▼              │
  │   conn.OnTraffic   conn.OnTraffic         conn.OnTraffic      │
  └──────────────────────────────────────────────────────────────┘
             │
             ▼
  ┌─────────────────────────────────────────────────────────────┐
  │                   Conn (per connection)                     │
  │  • inbound  ring-buffer  (read  side)                       │
  │  • outbound elastic buffer (write side)                     │
  │  • file descriptor (fd)                                     │
  │  • user context slot (attach anything you want)             │
  └─────────────────────────────────────────────────────────────┘

  Internal packages
  ─────────────────────────────────────────────────────────────
  pkg/netpoll   — thin wrapper around epoll / kqueue syscalls
  pkg/buffer    — ring-buffer, elastic buffer, linked-list buffer
  pkg/pool      — byte-slice, goroutine, ring-buffer pools
  pkg/queue     — lock-free MPSC queue (task scheduling)
  pkg/socket    — low-level socket option helpers
  pkg/logging   — structured logging (uber/zap)
  pkg/errors    — sentinel error values
  internal/gfd  — gnet file-descriptor wrapper type
```

### Request lifecycle (step by step)

```
Client TCP connect
        │
        ▼
  Acceptor accepts fd
        │
        ▼
  LoadBalancer.next() → picks an event-loop
        │
        ▼
  EventHandler.OnOpen(conn)         ← your code runs here
        │
        ▼
  Client sends bytes
        │
        ▼
  epoll/kqueue fires "fd readable"
        │
        ▼
  kernel copies bytes → conn inbound ring-buffer
        │
        ▼
  EventHandler.OnTraffic(conn)      ← your code reads & responds
        │
        ▼
  conn.Write(response)              ← gnet queues the bytes
        │
        ▼
  epoll/kqueue fires "fd writable"
        │
        ▼
  gnet flushes outbound buffer → kernel → client
        │
        ▼
  EventHandler.OnClose(conn, err)   ← cleanup
```

---

## 3. Core Concepts

### 3.1 Action

Every callback returns an `Action` that tells gnet what to do next:

| Value      | Meaning                                       |
|-----------|-----------------------------------------------|
| `None`     | Keep going, nothing special                   |
| `Close`    | Close this specific connection                |
| `Shutdown` | Stop the entire engine (all connections, all loops) |

### 3.2 EventHandler interface

You provide a struct that satisfies this interface:

```go
type EventHandler interface {
    OnBoot(eng Engine) Action                        // engine ready
    OnShutdown(eng Engine)                           // engine stopping — cleanup here
    OnOpen(c Conn) (out []byte, action Action)       // new connection
    OnClose(c Conn, err error) Action                // connection closed
    OnTraffic(c Conn) Action                         // data available to read
    OnTick() (delay time.Duration, action Action)    // periodic heartbeat
}
```

`BuiltinEventEngine` is an embeddable no-op implementation — embed it and
override only the methods you care about.

### 3.3 Conn — reading and writing

```
Reading (pull model — you ask for data)
────────────────────────────────────────
conn.Peek(n)       → look at n bytes without consuming them
conn.Next(n)       → consume and return next n bytes
conn.Discard(n)    → discard n bytes
conn.Read(p)       → io.Reader-compatible
conn.InboundBuffered() → how many bytes are waiting

Writing (push model — you hand data to gnet)
─────────────────────────────────────────────
conn.Write(b)           → synchronous write (within same event-loop)
conn.AsyncWrite(b, fn)  → thread-safe write from any goroutine
conn.Writev(bs)         → scatter write (multiple byte slices, one syscall)
conn.Flush()            → force flush outbound buffer immediately
```

### 3.4 Load Balancing

When a new connection arrives, the engine assigns it to one event-loop.
Three strategies are available:

| Constant            | Strategy                                     |
|--------------------|----------------------------------------------|
| `RoundRobin`        | Cycles through loops in order (default)      |
| `LeastConnections`  | Picks the loop with fewest active connections|
| `SourceAddrHash`    | Hashes client IP — same client → same loop   |

### 3.5 Edge-Triggered vs Level-Triggered I/O

- **Level-Triggered (LT, default):** epoll notifies you *as long as* data is available.
  Simpler to use — you don't have to drain the buffer in one shot.
- **Edge-Triggered (ET):** epoll notifies you *only once* when new data arrives.
  You *must* read all available bytes before returning from `OnTraffic`.
  Harder to use, but can reduce syscall overhead.

---

## 4. Codebase Tour — what to read first

Read these files in order. Each one builds on the previous.

```
Step 1 — Public contract (30 min)
  gnet.go              ← all public types, interfaces, Run/Stop
  options.go           ← every configuration knob with comments
  load_balancer.go     ← the three load-balancing algorithms

Step 2 — Connection internals (30 min)
  connection_unix.go   ← conn struct: fd, buffers, addresses, context slot
  pkg/buffer/ring/     ← ring-buffer used for inbound data
  pkg/buffer/elastic/  ← elastic buffer for outbound data

Step 3 — Event loop (30 min)
  eventloop_unix.go    ← the hot loop: poll → callbacks → flush
  pkg/netpoll/         ← epoll_linux.go / kqueue.go syscall wrappers

Step 4 — Engine startup (20 min)
  engine_unix.go       ← wires listeners, event-loops, and load-balancer
  acceptor_unix.go     ← accepts raw TCP connections
  listener_unix.go     ← binds sockets and sets socket options

Step 5 — Tests (read alongside code)
  gnet_test.go         ← comprehensive integration tests; good usage examples
```

---

## 5. Your First gnet Server

This is a complete **echo server** — it reads whatever the client sends and
sends it straight back.

```go
package main

import (
    "log"

    "github.com/panjf2000/gnet/v2"
)

type echoServer struct {
    gnet.BuiltinEventEngine
}

func (s *echoServer) OnTraffic(c gnet.Conn) gnet.Action {
    // Peek at all available bytes without consuming them.
    buf, _ := c.Next(-1)

    // Echo everything back.
    c.Write(buf)

    return gnet.None
}

func main() {
    echo := &echoServer{}
    log.Fatal(gnet.Run(
        echo,
        "tcp://:9000",
        gnet.WithMulticore(true),
    ))
}
```

Run it:
```bash
go run main.go
# In another terminal:
nc localhost 9000
hello        # type something and press Enter
hello        # you get it back
```

---

## 6. Key Interfaces Explained

### Engine (given to you in OnBoot)

```go
type Engine struct { … }

eng.Validate()          error   // nil if healthy
eng.CountConnections()  int     // total active connections across all loops
eng.Stop(ctx)           error   // graceful shutdown
eng.Register(ctx, conn) error   // attach an existing net.Conn to gnet
```

### Conn (given to you in every callback)

```go
// Identity
c.Fd()          int           // raw file descriptor number
c.LocalAddr()   net.Addr
c.RemoteAddr()  net.Addr

// User data — attach any value, retrieve it later
c.SetContext(v interface{})
c.Context()     interface{}

// Reading
c.InboundBuffered()  int
c.Peek(n int)        ([]byte, error)
c.Next(n int)        ([]byte, error)
c.Discard(n int)     (int, error)

// Writing
c.Write(b []byte)                  error
c.Writev(bs [][]byte)              error
c.AsyncWrite(b []byte, cb func(c Conn, err error) error) error

// Control
c.Wake(cb func(c Conn) error)  error  // wake from another goroutine
c.Close()                      error
c.EventLoop()                  EventLoop
```

---

## 7. Practice Tasks

These tasks go from beginner to intermediate. Each one is self-contained and
doable in a couple of hours. All of them involve writing or extending tests —
the primary way to contribute to gnet.

---

### Task 1 — Read the errors package and write unit tests (Beginner)

**File:** `pkg/errors/errors.go`

**Goal:** Understand sentinel errors and write a test file that verifies each
error has the correct message string and that `errors.Is` works correctly.

**Create:** `pkg/errors/errors_test.go`

```go
package errors_test

import (
    "errors"
    "testing"

    errorx "github.com/panjf2000/gnet/v2/pkg/errors"
)

func TestErrorMessages(t *testing.T) {
    cases := []struct {
        err  error
        want string
    }{
        {errorx.ErrEmptyEngine, "gnet: the internal engine is empty"},
        {errorx.ErrEngineShutdown, "gnet: server is going to be shutdown"},
        // TODO: add all remaining errors from errors.go
    }
    for _, tc := range cases {
        if tc.err.Error() != tc.want {
            t.Errorf("got %q, want %q", tc.err.Error(), tc.want)
        }
    }
}

func TestErrorsIs(t *testing.T) {
    wrapped := fmt.Errorf("wrapping: %w", errorx.ErrEmptyEngine)
    if !errors.Is(wrapped, errorx.ErrEmptyEngine) {
        t.Error("errors.Is should unwrap correctly")
    }
}
```

**What you learn:** Go sentinel errors, `errors.Is`, table-driven tests.

---

### Task 2 — Unit test the ring buffer (Beginner)

**File:** `pkg/buffer/ring/ring_buffer.go`

**Goal:** Write tests for the `RingBuffer` data structure. Cover normal reads,
writes, wrap-around, and the empty/full edge cases.

**Hints:**
- Create `pkg/buffer/ring/ring_buffer_extra_test.go`
- Use `require.Equal` from `github.com/stretchr/testify/require`
- Check methods: `Write`, `Read`, `Peek`, `Discard`, `Len`, `IsEmpty`, `Reset`

**Checklist:**
- [ ] Write 10 bytes, read them back — assert equality
- [ ] Write until full, assert `Len()` equals capacity
- [ ] Write past the internal wrap point — assert data is correct
- [ ] Call `Reset()` — assert `IsEmpty()` is true and `Len()` is 0
- [ ] Peek does not advance the read pointer

**What you learn:** Ring-buffer internals, circular buffer wrap-around logic.

---

### Task 3 — Unit test the load balancer (Beginner–Intermediate)

**File:** `load_balancer.go`

**Goal:** Write unit tests for all three load-balancing strategies directly.

**Create:** `load_balancer_test.go`

The load balancers implement the internal `loadBalancer` interface. Look at the
`next()` method — it takes an `*eventloop` per slot and returns the chosen one.

**Checklist:**
- [ ] `RoundRobin`: given 3 loops, assert calls return loop 0, 1, 2, 0, 1, 2, …
- [ ] `LeastConnections`: set connection counts manually, assert the loop with
  the smallest count is always chosen
- [ ] `SourceAddrHash`: assert the same source address always lands on the
  same event-loop (deterministic hashing)
- [ ] Assert `register()` increments the connection count and `unregister()`
  decrements it

**What you learn:** Load-balancing algorithms, how gnet distributes connections.

---

### Task 4 — Unit test Options / functional options (Beginner)

**File:** `options.go`

**Goal:** Verify that every `With*` function correctly mutates the `Options`
struct.

**Create:** `options_test.go`

```go
package gnet

import (
    "testing"
    "time"
)

func TestWithMulticore(t *testing.T) {
    opts := loadOptions(WithMulticore(true))
    if !opts.Multicore {
        t.Error("Multicore should be true")
    }
}

func TestWithNumEventLoop(t *testing.T) {
    opts := loadOptions(WithNumEventLoop(4))
    if opts.NumEventLoop != 4 {
        t.Errorf("got %d, want 4", opts.NumEventLoop)
    }
}

// TODO: add tests for every With* function
```

**Checklist:**
- [ ] `WithMulticore`
- [ ] `WithNumEventLoop`
- [ ] `WithLoadBalancing`
- [ ] `WithReadBufferCap` / `WithWriteBufferCap`
- [ ] `WithTCPKeepAlive`
- [ ] `WithTicker`
- [ ] `WithReuseAddr` / `WithReusePort`
- [ ] `WithEdgeTriggeredIO`

**What you learn:** Functional options pattern, how gnet is configured.

---

### Task 5 — Unit test context helpers (Beginner)

**File:** `context.go`

**Goal:** Verify the context helper round-trips work correctly.

**Create:** `context_test.go`

The file exposes:
- `NewContext() context.Context` + `FromContext(ctx) *Engine`
- `NewNetConnContext(ctx, conn net.Conn) context.Context` + `FromNetConnContext`
- `NewNetAddrContext(ctx, addr net.Addr) context.Context` + `FromNetAddrContext`

**Checklist:**
- [ ] Store a value, retrieve it — assert equality
- [ ] Retrieve from a context that has no value — assert nil / zero value
- [ ] Nest two different context values and assert both are accessible

**What you learn:** Go context package, value propagation, type-safe context keys.

---

### Task 6 — Integration test: count active connections (Intermediate)

**Goal:** Start a gnet TCP server. Open 5 client connections. Assert
`engine.CountConnections() == 5`. Close 2. Assert `CountConnections() == 3`.

**Hints:**
- Embed `BuiltinEventEngine`; override `OnBoot` to save the `Engine` value
- Dial with `net.Dial("tcp", …)` from test code
- Give the server a moment to register connections (`time.Sleep(50ms)` or use
  a channel in `OnOpen` to synchronize)
- Call `engine.Stop(ctx)` at the end

**What you learn:** How to write an integration test against a real gnet server,
`CountConnections`, goroutine synchronization.

---

### Task 7 — Integration test: OnTick fires on schedule (Intermediate)

**Goal:** Implement `OnTick` to increment an atomic counter and return a
10 ms delay. Run the server for 100 ms. Assert the counter is roughly 10
(allow ±3 for timing jitter).

**Hints:**
- Use `sync/atomic` for the counter
- Run the server in a background goroutine; stop it with `engine.Stop`
- `gnet.WithTicker(true)` enables the ticker

**What you learn:** Ticker events, test timing, graceful shutdown.

---

### Task 8 — Improve error coverage (Intermediate)

**Goal:** Look at all the conditions that return errors from `pkg/errors`.
Write tests that trigger each one by passing invalid input to the public API.

For example:
- Call `gnet.Run` with an unsupported protocol string (`"ftp://:9000"`) and
  assert the returned error `== errorx.ErrUnsupportedProtocol`.
- Call `conn.SetReadBuffer(-1)` and assert `errorx.ErrNegativeSize`.

**What you learn:** Error handling in gnet, how to trigger edge cases.

---

## 8. Running Tests

```bash
# Run all tests (takes ~2 min on Linux)
go test ./...

# Run only the fast unit tests in sub-packages
go test ./pkg/...

# Run a specific test with verbose output
go test -v -run TestServer/poll-LT/tcp/1-loop .

# Run with race detector (recommended when modifying concurrent code)
go test -race ./...

# Run tests with the optimised reactor build tag
go test -tags poll_opt ./...
```

> **Note:** The main `gnet_test.go` integration tests bind real ports (9991,
> 9992). Make sure those ports are free before running them.

---

## 9. Where to Get Help

| Resource | Link |
|---------|------|
| Go documentation | `go doc github.com/panjf2000/gnet/v2` |
| Discord community | https://discord.gg/UyKD7NZcfH |
| GitHub issues | https://github.com/panjf2000/gnet/issues |
| CONTRIBUTING guide | [../CONTRIBUTING.md](../CONTRIBUTING.md) |
| Code of conduct | [../CODE_OF_CONDUCT.md](../CODE_OF_CONDUCT.md) |

When opening an issue or PR:
1. Include your Go version (`go version`) and OS.
2. Include a minimal reproducible example if reporting a bug.
3. Reference the relevant source file and line number.
