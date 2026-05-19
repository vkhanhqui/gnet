# Security, Performance & Code Audit

> **Scope:** Full static analysis of `github.com/panjf2000/gnet/v2` — all Go source files across `pkg/`, `internal/`, and the root package.
> **Date:** 2026-05-19

---

## Priority Legend

| Priority | Label       | Description                                                   |
|----------|-------------|---------------------------------------------------------------|
| P1       | Critical    | Panic / data corruption / security exploit possible           |
| P2       | High        | FD leak, memory unsafety, or incorrect algorithm output       |
| P3       | Medium      | Race condition, DoS vector, or behavioural surprise           |
| P4       | Low         | Pool efficiency, subtle API contract, or minor correctness gap|

---

## P1 — Critical

### 1. Integer overflow → negative index → panic in `SourceAddrHash` load balancer on 32-bit platforms

**File:** `load_balancer.go:129–134`

```go
func (*sourceAddrHashLoadBalancer) hash(s string) int {
    v := int(crc32.ChecksumIEEE(bs.StringToBytes(s)))
    if v >= 0 {
        return v
    }
    return -v   // ← overflow possible
}

func (lb *sourceAddrHashLoadBalancer) next(netAddr net.Addr) *eventloop {
    hashCode := lb.hash(netAddr.String())
    return lb.eventLoops[hashCode%lb.size]  // ← panic if hashCode < 0
}
```

**Root cause:** `crc32.ChecksumIEEE` returns `uint32`. On a 32-bit system, `int` is 32 bits, so casting a `uint32` value with the MSB set (≥ `0x80000000`) to `int` yields `math.MinInt32 = -2147483648`. The negation `-(-2147483648)` overflows back to `-2147483648` (two's-complement), which is still negative. `hashCode % lb.size` then returns a negative number, and the subsequent slice indexing panics with `index out of range`.

**Impact:** Server panic / crash on 32-bit Linux/BSDs when `SourceAddrHash` is selected.

**Fix:**
```go
func (*sourceAddrHashLoadBalancer) hash(s string) int {
    // uint32 always fits in uint; converting to uint prevents sign issues on 32-bit.
    return int(uint(crc32.ChecksumIEEE(bs.StringToBytes(s))) % uint(math.MaxInt))
}
```

Or, more directly, use `uint64` arithmetic:
```go
v := uint64(crc32.ChecksumIEEE(bs.StringToBytes(s)))
return lb.eventLoops[v%uint64(lb.size)]
```

---

## P2 — High

### 2. Silent FD leak when `connMatrix` is full

**File:** `conn_matrix.go` (`gc_opt` build tag), lines 63–81 / `eventloop_unix.go:214–228`

```go
// conn_matrix.go
func (cm *connMatrix) addConn(c *conn, index int) {
    if cm.row >= gfd.ConnMatrixRowMax {
        return  // silent no-op — c.fd is already in epoll
    }
    ...
}

// eventloop_unix.go
func (el *eventloop) register0(c *conn) error {
    ...
    if err := addEvents(&c.pollAttachment, ...); err != nil { ... }
    el.connections.addConn(c, el.idx)  // may silently fail above
    ...
    return el.open(c)   // still fires OnOpen with a half-tracked conn
}
```

**Root cause:** `addConn` silently returns without any signal when the matrix is at maximum capacity (`ConnMatrixRowMax = 256 rows × ConnMatrixColumnMax = 65536 cols = 16,777,216 connections`). The caller `register0` does not check the return value. By this point the FD has already been registered with epoll, so:

1. The FD is registered in epoll but not in `connections`.
2. `el.open(c)` fires `OnOpen` on a connection that can never receive `OnTraffic` or `OnClose`.
3. I/O events for the FD silently result in a nil lookup and are discarded.
4. The FD is never closed → OS file-descriptor leak.

**Impact:** FD exhaustion when connection count approaches the matrix limit. The server can become unable to accept new connections.

**Fix:** `addConn` should return an error or boolean; `register0` should close the FD and return an error when the matrix is full.

---

### 3. `FloorToPowerOfTwo` is incorrect for 64-bit values > 2^17

**File:** `pkg/math/math.go:42–55`

```go
func FloorToPowerOfTwo(n int) int {
    if n <= 2 {
        return n
    }
    n |= n >> 1
    n |= n >> 2
    n |= n >> 4
    n |= n >> 8
    n |= n >> 16
    // MISSING: n |= n >> 32  ← needed on 64-bit systems
    return n - (n >> 1)
}
```

**Root cause:** The bit-smearing algorithm propagates the highest set bit across all lower bits by cascaded OR-shifts. On 64-bit, after shifting by 1, 2, 4, 8, and 16, the pattern only covers 17 bits total. Any `n` with a set bit above position 17 (i.e., `n > 131072`) produces a wrong result.

**Example:** `FloorToPowerOfTwo(0x100000001)` on a 64-bit system incorrectly returns a value with a mangled high bit instead of `0x100000000`.

**Note:** `FloorToPowerOfTwo` is currently not called in critical execution paths (only exported), but it is part of the public API and `ClosestPowerOfTwo` delegates to it.

**Fix:**
```go
func FloorToPowerOfTwo(n int) int {
    if n <= 2 {
        return n
    }
    n |= n >> 1
    n |= n >> 2
    n |= n >> 4
    n |= n >> 8
    n |= n >> 16
    if bits.UintSize == 64 {
        n |= n >> 32
    }
    return n - (n >> 1)
}
```
Or simply use `bits.Len` analogous to `CeilToPowerOfTwo`:
```go
func FloorToPowerOfTwo(n int) int {
    if n <= 1 {
        return n
    }
    return 1 << (bits.Len(uint(n)) - 1)
}
```

---

### 4. Pool-allocated buffer leaked (never returned) in `itod`

**File:** `pkg/socket/sockaddr.go:164–175`

```go
func itod(v uint) string {
    if v == 0 {
        return "0"
    }
    buf := bsPool.Get(32)      // ← obtained from pool
    i := len(buf) - 1
    for ; v > 0; v /= 10 {
        buf[i] = byte(v%10 + '0')
        i--
    }
    return bs.BytesToString(buf[i:])   // ← unsafe string over pool memory; buf never Put()
}
```

**Root cause:** `itod` obtains a 32-byte slice from `bsPool`, writes decimal digits into it, then converts a sub-slice to a string using `unsafe.String` (via `bs.BytesToString`). The string's backing memory is the pool-allocated buffer; the buffer is **never returned** to the pool via `bsPool.Put(buf)`. The GC will eventually collect the backing array, but the pool loses the allocation permanently, defeating the purpose of pooling and increasing GC pressure under IPv6 connections with numeric zone IDs.

**Additionally**, `bs.BytesToString` over a sub-slice (`buf[i:]`) means the returned string's data pointer is an interior pointer into the 32-byte allocation. The GC correctly keeps the full allocation alive; however, the code relies on the guarantee that the string is not mutated through the original slice — this contract is implicit and fragile.

**Fix:** Copy the digit string out before releasing the buffer:
```go
func itod(v uint) string {
    if v == 0 {
        return "0"
    }
    buf := bsPool.Get(32)
    defer bsPool.Put(buf)
    i := len(buf) - 1
    for ; v > 0; v /= 10 {
        buf[i] = byte(v%10 + '0')
        i--
    }
    return string(buf[i+1:])  // safe copy, no unsafe
}
```

---

### 5. `Next()` leaks pool-allocated buffers

**File:** `connection_unix.go:330–347`

```go
func (c *conn) Next(n int) (buf []byte, err error) {
    ...
    if c.inboundBuffer.IsEmpty() {
        buf = c.buffer[:n]
        c.buffer = c.buffer[n:]
        return
    }
    buf = bsPool.Get(n)     // ← allocated from pool
    _, err = c.Read(buf)
    return                   // ← caller receives pool memory; no corresponding Put
}
```

**Contrast with `Peek()`:**
```go
func (c *conn) Peek(n int) (buf []byte, err error) {
    ...
    buf = bsPool.Get(n)[:0]
    ...
    c.cache = buf      // tracked; Discard() calls bsPool.Put(c.cache)
    return
}
```

**Root cause:** When `inboundBuffer` is non-empty, `Next()` allocates a buffer from `bsPool`, fills it with data, and returns it to the caller. Unlike `Peek()`, the buffer is not stored in `c.cache`, so `Discard()` never returns it to the pool. In high-throughput scenarios with partial inbound buffers, every `Next()` call incurs a pool allocation that is only GC-reclaimed, never pool-recycled — increasing GC pressure and pool pressure simultaneously.

**Fix:** Store the allocated buffer in `c.cache` (same as `Peek`), and return it via `Discard()`, or document clearly that the caller must recycle it via `bsPool.Put`.

---

## P3 — Medium

### 6. `roundRobinLoadBalancer.nextIndex` is not atomic — data race via `Engine.Register`

**File:** `load_balancer.go:106–109`, `gnet.go:92–111`

```go
func (lb *roundRobinLoadBalancer) next(_ net.Addr) (el *eventloop) {
    el = lb.eventLoops[lb.nextIndex%uint64(lb.size)]
    lb.nextIndex++   // ← not atomic
    return
}
```

The `Engine.Register` API documentation itself notes the risk:
> _"you need to switch to another load-balancing algorithm over the default RoundRobin when starting the engine, to avoid data race issue if you plan on calling this method from somewhere later on"_

This is a documented workaround, not a fix. `nextIndex` should be updated with `atomic.AddUint64` to make `RoundRobin` safe regardless of the calling pattern.

**Impact:** Possible torn read/write of `nextIndex` under concurrent `Register` calls with the default `RoundRobin` algorithm; may panic with invalid event-loop index.

**Fix:**
```go
func (lb *roundRobinLoadBalancer) next(_ net.Addr) *eventloop {
    idx := atomic.AddUint64(&lb.nextIndex, 1) - 1
    return lb.eventLoops[idx%uint64(lb.size)]
}
```

---

### 7. CRC32 hash-flooding attack on `SourceAddrHash` load balancer

**File:** `load_balancer.go:128–140`

```go
func (*sourceAddrHashLoadBalancer) hash(s string) int {
    v := int(crc32.ChecksumIEEE(bs.StringToBytes(s)))
    ...
}
```

**Root cause:** CRC32 is a non-cryptographic checksum. An attacker who knows the algorithm (it is open source) can craft source addresses that all hash to the same value, causing all connections to be routed to a single event loop. This concentrates CPU load and effectively provides a single-threaded bottleneck, bypassing the multi-core design.

**Impact:** CPU denial-of-service against the targeted event loop; other event loops remain idle while the attacked one is saturated.

**Fix:** Replace CRC32 with a keyed hash (e.g., `maphash.Hash` seeded with a random value at startup) to make the hash function unpredictable to external attackers:
```go
type sourceAddrHashLoadBalancer struct {
    baseLoadBalancer
    seed maphash.Seed
}

func newSourceAddrHashLB() *sourceAddrHashLoadBalancer {
    return &sourceAddrHashLoadBalancer{seed: maphash.MakeSeed()}
}

func (lb *sourceAddrHashLoadBalancer) next(netAddr net.Addr) *eventloop {
    h := maphash.String(lb.seed, netAddr.String())
    return lb.eventLoops[h%uint64(lb.size)]
}
```

---

### 8. Shared per-event-loop read buffer creates a dangerous implicit contract

**File:** `eventloop_unix.go:254–299`

```go
func (el *eventloop) read(c *conn) error {
    ...
    n, err := unix.Read(c.fd, el.buffer)   // ← el.buffer is shared
    ...
    c.buffer = el.buffer[:n]                // ← c.buffer aliases el.buffer
    action := el.eventHandler.OnTraffic(c) // ← user sees c.buffer pointing into shared memory
    ...
    _, _ = c.inboundBuffer.Write(c.buffer) // ← copy into per-conn buffer
    c.buffer = c.buffer[:0]
    ...
}
```

The shared `el.buffer` is reused on every `read()` call. `c.buffer` is a slice alias into it, valid only for the duration of the `OnTraffic` callback. If `OnTraffic` stores `c.buffer` or any sub-slice beyond the call's return, data will be silently overwritten on the next read event for any connection in the same event loop. This is a **use-after-return** pitfall documented only implicitly.

**Impact:** Subtle data corruption bugs in user code that stores `c.buffer` slices across callbacks. No in-framework bug today, but a latent safety trap.

**Recommendation:** Add an explicit note in the `EventHandler.OnTraffic` godoc that the `Conn` buffer is only valid within the callback, and consider zeroing `c.buffer` before returning from `read()` (already done on line 285 via `c.buffer[:0]`), with a doc warning.

---

### 9. `connMatrix.delConn` worst-case O(rows × columns) compaction

**File:** `conn_matrix.go:83–136` (`gc_opt` build)

```go
func (cm *connMatrix) delConn(c *conn) {
    ...
    // Traverse backward to find the first non-empty point
    for row := gfd.ConnMatrixRowMax - 1; row >= cgfd.ConnMatrixRow(); row-- {
        ...
        for column := gfd.ConnMatrixColumnMax - 1; column > columnMin; column-- {
            ...
        }
    }
}
```

Every connection deletion triggers a backward scan of the matrix looking for the last live connection to compact into the deleted slot. With `ConnMatrixRowMax = 256` and `ConnMatrixColumnMax = 65536`, the worst-case scan is **16,777,216 iterations per deletion**, triggered during high-churn workloads (e.g., many short-lived connections).

**Impact:** CPU spikes during connection teardown under heavy churn; latency increase for all event-loop operations during the scan.

**Fix:** Maintain an explicit pointer or stack to the last-used slot, or use a doubly-linked list of active slots to enable O(1) compaction.

---

### 10. `CeilToPowerOfTwo` panics on inputs close to `maxintHeadBit` without documentation

**File:** `pkg/math/math.go:31–39`

```go
func CeilToPowerOfTwo(n int) int {
    if n&maxintHeadBit != 0 && n > maxintHeadBit {
        panic("argument is too large")
    }
    ...
}
```

The panic is undocumented in the function's godoc. Any user-supplied `ReadBufferCap` or `WriteBufferCap` option that is very large (> `maxintHeadBit`) on 64-bit (= 4611686018427387904) will cause a hard panic in `createListeners`. The condition check is also incorrect: `n&maxintHeadBit != 0` is true for both `n == maxintHeadBit` (valid) and `n > maxintHeadBit` (invalid), and the `&&` with `n > maxintHeadBit` means only the invalid case panics — but this logic is subtle and the combined condition is hard to read.

**Fix:** Document the panic. Simplify the guard:
```go
// CeilToPowerOfTwo panics if n overflows a signed integer when rounded up.
func CeilToPowerOfTwo(n int) int {
    if n > maxintHeadBit {
        panic("argument is too large")
    }
    ...
}
```

---

## P4 — Low

### 11. `unsafe` string↔bytes conversions in `pkg/bs` — implicit mutability contract

**File:** `pkg/bs/bs.go`

```go
func BytesToString(b []byte) string {
    return unsafe.String(unsafe.SliceData(b), len(b))
}

func StringToBytes(s string) []byte {
    return unsafe.Slice(unsafe.StringData(s), len(s))
}
```

These zero-copy conversions are safe only if:
- The byte slice returned by `StringToBytes` is never written to (strings are immutable in Go).
- The string returned by `BytesToString` is not accessed after the underlying slice is mutated or freed.

These contracts are not documented at the call sites (e.g., `crc32.ChecksumIEEE(bs.StringToBytes(s))` in the load balancer). Callers elsewhere (e.g., `ring_buffer.go:WriteString`) hand the result to mutable write operations.

**Risk:** If any call site ever writes to the slice returned by `StringToBytes`, it will corrupt a Go string literal — undefined behaviour.

**Recommendation:** Add `//nolint` or godoc to all call sites explicitly stating the no-mutation guarantee.

---

### 12. `leastConnectionsLoadBalancer.next` O(n) scan on every accept

**File:** `load_balancer.go:114–124`

```go
func (lb *leastConnectionsLoadBalancer) next(_ net.Addr) (el *eventloop) {
    el = lb.eventLoops[0]
    minN := el.countConn()
    for _, v := range lb.eventLoops[1:] {
        if n := v.countConn(); n < minN {
            minN = n
            el = v
        }
    }
    return
}
```

For `k` event loops, each new connection accept is O(k). While `k` is bounded by `gfd.EventLoopIndexMax = 256`, under very high accept rates this can add measurable latency.

**Improvement:** Maintain a min-heap of event loops ordered by connection count, updated on connect/disconnect. Accept-path becomes O(log k).

---

### 13. `connMatrix.loadCount` iterates all 256 atomic counters every call (gc_opt build)

**File:** `conn_matrix.go:56–61` (`gc_opt` build)

```go
func (cm *connMatrix) loadCount() (n int32) {
    for i := 0; i < len(cm.connCounts); i++ {
        n += atomic.LoadInt32(&cm.connCounts[i])
    }
    return
}
```

Called by `el.countConn()` which is invoked on every accept in `LeastConnections` mode. 256 atomic loads per call is harmless in most cases but unnecessary; a single aggregate counter (as used in the non-gc_opt `conn_map.go`) would suffice.

**Fix:** Add a separate `totalCount int32` field updated in `incCount`, and return it directly from `loadCount`.

---

### 14. Deprecated `Stop` leaks engines under `ReuseAddr` / `ReusePort`

**File:** `gnet.go:722–748`

```go
// Deprecated: The global Stop only shuts down the last registered Engine with the same
// protocol and IP:Port as the previous Engine's, which can lead to leaks of Engine if
// you invoke gnet.Run multiple times using the same protocol and IP:Port...
func Stop(ctx context.Context, protoAddr string) error { ... }
```

`allEngines` is a `sync.Map` keyed by `protoAddr`. When `Run` is called twice with the same address and `ReusePort/ReuseAddr`, the second call overwrites the first entry. The first engine is then impossible to stop via the global `Stop`. The `Engine` struct (the returned value from `OnBoot`) is the correct handle to use, but users calling the legacy API have no way to discover that the old engine is still running.

**Recommendation:** Deprecation comment is present but insufficient. Add a `log.Warn` or return an error when `Store` would overwrite an existing live entry.

---

### 15. Bitwise — `FloorToPowerOfTwo` docstring says "next-highest" but returns floor

**File:** `pkg/math/math.go:42–43`

```go
// FloorToPowerOfTwo returns n if it is a power-of-two, otherwise the next-highest power-of-two.
func FloorToPowerOfTwo(n int) int {
```

The comment says "next-highest" (which would be `CeilToPowerOfTwo`) but the function actually returns the **floor** (next-lowest). This is a documentation bug. (The function name is correct; only the godoc is wrong.)

---

### 16. Bitwise — `bitSize` constant uses non-obvious expression

**File:** `pkg/math/math.go:21`

```go
const bitSize = 32 << (^uint(0) >> 63)
```

This is a standard Go idiom for getting the integer word size (32 or 64). On a 64-bit system, `^uint(0) >> 63 = 1`, so `32 << 1 = 64`. On a 32-bit system, `^uint(0) >> 63 = 0` (a 32-bit all-ones shifted by 63 yields 0), so `32 << 0 = 32`. The idiom is correct but opaque. A comment or using `bits.UintSize` would improve readability:

```go
const bitSize = bits.UintSize  // 32 or 64 depending on platform
```

---

### 17. `RingBuffer.ReadFrom` attempts two `Read` calls per iteration — may block

**File:** `pkg/buffer/ring/ring_buffer.go:343–392`

```go
if rb.w >= rb.r {
    m, err = r.Read(rb.buf[rb.w:])  // first Read into tail portion
    ...
    if err != nil { return }
    m, err = r.Read(rb.buf[:rb.r])  // second Read into head portion
    ...
}
```

When `rb.w >= rb.r`, the code makes a second `r.Read` call within a single loop iteration. If `r` is a blocking reader (e.g., a `net.Conn`) that has no more data ready, the second call may block indefinitely even though the first call successfully read data. This breaks the non-blocking expectation in event-driven I/O contexts.

**Impact:** Potential goroutine stall when `ReadFrom` is used with blocking readers.

**Recommendation:** Return after the first successful `Read`, relying on the outer loop to issue the second read in a subsequent iteration.

---

## Summary Table

| # | File(s) | Category | Priority | Title |
|---|---------|----------|----------|-------|
| 1 | `load_balancer.go` | Security / Bitwise | **P1** | Integer overflow → panic in SourceAddrHash on 32-bit |
| 2 | `conn_matrix.go`, `eventloop_unix.go` | Security | **P2** | Silent FD leak when connMatrix is full |
| 3 | `pkg/math/math.go` | Bitwise | **P2** | `FloorToPowerOfTwo` wrong for 64-bit values > 2^17 |
| 4 | `pkg/socket/sockaddr.go` | Performance / Memory | **P2** | `itod` pool buffer never returned to pool |
| 5 | `connection_unix.go` | Performance / Memory | **P2** | `Next()` pool-allocated buffers not recycled |
| 6 | `load_balancer.go` | Security / Concurrency | **P3** | `roundRobinLoadBalancer.nextIndex` data race |
| 7 | `load_balancer.go` | Security | **P3** | CRC32 hash-flooding attack on SourceAddrHash |
| 8 | `eventloop_unix.go` | Security / Safety | **P3** | Shared read buffer — use-after-return trap for users |
| 9 | `conn_matrix.go` | Performance | **P3** | O(rows × cols) compaction in `delConn` |
| 10 | `pkg/math/math.go` | Robustness | **P3** | `CeilToPowerOfTwo` panics without documentation |
| 11 | `pkg/bs/bs.go` | Safety | **P4** | `unsafe` conversions — implicit mutability contracts |
| 12 | `load_balancer.go` | Performance | **P4** | `leastConnectionsLoadBalancer.next` O(n) per accept |
| 13 | `conn_matrix.go` | Performance | **P4** | `loadCount` iterates 256 atomics per call |
| 14 | `gnet.go` | Robustness | **P4** | Deprecated `Stop` leaks engines with ReusePort |
| 15 | `pkg/math/math.go` | Documentation | **P4** | `FloorToPowerOfTwo` godoc says "next-highest" not "floor" |
| 16 | `pkg/math/math.go` | Readability | **P4** | `bitSize` constant uses non-obvious bitwise expression |
| 17 | `pkg/buffer/ring/ring_buffer.go` | Safety | **P4** | `ReadFrom` may block on second `Read` per iteration |
