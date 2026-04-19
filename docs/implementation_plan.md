# Pravaha (प्रवाह) — Userspace TCP/IP Stack + QUIC-Lite Transport

**Pravaha** — *the continuous flow*. A modern, modular userspace networking stack from scratch in C++20 that goes beyond a typical TCP/IP reimplementation. The endgame: a **pluggable transport layer** where TCP (Reno) and a QUIC-lite protocol (with BBRv3 congestion control) run side-by-side, with benchmarking to compare them.

---

## Your Questions — Answered

### 1. Why IPv4 first, not IPv6?

**Start with IPv4, add IPv6 as a second phase.** Here's why:

| Aspect | IPv4 | IPv6 |
|---|---|---|
| Header complexity | Fixed 20 bytes, simple to parse | 40-byte base + variable extension headers |
| Address resolution | ARP (simple request/reply) | NDP — Neighbor Discovery Protocol (much more complex, uses ICMPv6 multicast) |
| Tooling/debugging | Every tool assumes IPv4 first | Harder to debug, fewer TAP examples |
| Learning curve | You learn fundamentals without noise | Extension headers add complexity before you understand the basics |

**The plan**: Build IPv4 → get everything working → then add IPv6 as a **dual-stack extension** (Phase 7). This way you learn the fundamentals cleanly, then demonstrate you can generalize. Having dual-stack support is actually *more* impressive than IPv6-only because it shows architectural flexibility.

### 2. C++20/23 from the start — Yes, absolutely

We'll use modern C++ idioms everywhere. Here's the specific features we'll leverage:

| Feature | Where it's used |
|---|---|
| `std::span<uint8_t>` | Zero-copy buffer views passed between layers (no raw pointer + length pairs) |
| `std::expected<T, Error>` (C++23) | Error handling for packet parsing — no exceptions, no error codes |
| `concepts` | Protocol layer traits (`Parseable`, `Serializable`, `Checksummable`) |
| `std::format` | Structured logging and hex dumps |
| `constexpr` / `consteval` | Compile-time header offset calculations, protocol constants |
| `std::jthread` + `std::stop_token` | Clean thread management for the event loop |
| Coroutines (`co_await`) | Async socket API — `co_await socket.recv()` instead of callbacks |
| Designated initializers | Clean struct construction for headers |
| `std::bit_cast` | Safe type-punning for network byte order conversions |
| `[[nodiscard]]`, `[[likely]]` | Correctness and performance hints |

> [!IMPORTANT]
> **Compiler requirement**: We'll target **GCC 13+** or **Clang 17+** with `-std=c++23`. Confirm you have one of these available on your Mac (`brew install gcc@14` or the Xcode Clang should suffice).

### 3. BBR — Not purely research, and very worth implementing

**BBR is NOT a research project.** It's production software deployed at Google-scale:

- **BBRv1** (2016): Deployed on google.com, YouTube. Available in Linux kernel since 4.9
- **BBRv2**: Internal iteration
- **BBRv3** (2023): Current version. Used internally at Google, **but NOT yet in the Linux kernel mainline** — it's still being upstreamed

**What you gain by implementing it:**

| Benefit | Details |
|---|---|
| **Deep understanding of congestion control** | BBR is fundamentally different from loss-based algorithms (Reno/CUBIC). It models the network bottleneck bandwidth and RTT rather than reacting to packet loss. Implementing both gives you genuine insight into *why* the internet works the way it does |
| **Directly relevant to industry** | Every major CDN (Cloudflare, Akamai) and cloud provider cares about congestion control. This is a high-signal topic in systems interviews |
| **Benchmarking opportunity** | Running Reno vs BBRv3 on the same stack with controlled packet loss → producing throughput/latency graphs is a powerful demonstration |
| **Contributes to an active gap** | BBRv3 is still not mainlined in Linux. A clean, readable, modular C++23 implementation with documentation is genuinely useful to the community |

### 4. Technical Depth — Baked in from day one ✓

Agreed. We won't bolt these on later — they're part of the architecture:

- **Zero-copy buffers** from Phase 1
- **`std::expected` error handling** everywhere
- **Concepts for protocol traits** from Phase 1
- **Dual-backend event loop** (kqueue on macOS, io_uring on Linux/Docker) from Phase 1
- **PCAP logging** from Phase 2
- **ECN support** in IPv4 layer from Phase 2 — required for correct BBRv3 behaviour
- **SYN cookies** in TCP from Phase 5 — adversarial correctness, not an afterthought
- **PMTUD** in UDP and TCP from Phase 4/5 — silent failure prevention
- **Nagle + Delayed ACK** interaction handled explicitly, with `TCP_NODELAY` toggle

---

## The Novel Gap: What Could Be Widely Useful?

After researching current (2026) developments, here are the real opportunities:

### Option A: QUIC-Lite with Pluggable Congestion Control ⭐ Recommended

**The gap**: There is no clean, educational, modular userspace QUIC implementation in C++ with pluggable congestion control algorithms. Existing implementations (quiche, msquic, quinn) are production-focused, complex, and tightly couple their CC algorithms. Meanwhile, BBRv3 is still not mainlined in Linux.

**What we build**: A minimal QUIC-inspired transport protocol on top of our UDP layer with:
- Connection establishment (simplified 1-RTT handshake)
- Stream multiplexing (no head-of-line blocking — QUIC's killer feature)
- Pluggable CC interface: swap between Reno, CUBIC, and BBRv3
- Benchmark harness to compare them under different network conditions

**Why this matters**: Researchers and students studying congestion control have no good testbed. You'd be creating one. A clean C++23 implementation with swappable CC algorithms and built-in benchmarking could genuinely attract attention.

### Option B: Zero-Trust Transport Layer

**The gap**: Embedding mutual authentication and encryption into the transport layer itself (not as an overlay like TLS) with near-zero latency impact. This aligns with the industry push toward "security baked into the stack."

### Option C: AI-Context-Aware Scheduling

**The gap**: Standard TCP congestion control fails for distributed AI training traffic patterns ("incast" — many-to-one bursts). Building a transport that can accept application-level hints (e.g., "this is a priority gradient update" vs "this is a checkpoint blob") to adjust scheduling is an active research area.

> [!IMPORTANT]
> **My recommendation**: Go with **Option A (QUIC-Lite + Pluggable CC)**. It builds naturally on top of the TCP/IP stack (you learn TCP first, then improve on it with QUIC concepts), produces benchmarkable results, and fills a real gap. Options B and C can be layered on top later.
>
> **What's your preference?**

---

## Updated Architecture

```mermaid
graph TB
    subgraph "Applications"
        CHAT["Chat Client/Server"]
        BENCH["Benchmark Harness"]
        HTTP["HTTP/1.1 Server"]
    end

    subgraph "NetForge Stack"
        SOCKET["Socket API (coroutine-based)"]
        
        subgraph "Transport Layer"
            TCP["TCP (Reno CC)"]
            UDP["UDP"]
            QUIC["QUIC-Lite (pluggable CC)"]
        end

        subgraph "Congestion Control (pluggable)"
            RENO["Reno"]
            CUBIC["CUBIC"]
            BBR["BBRv3"]
        end

        ICMP["ICMP / ICMPv6"]
        
        subgraph "Network Layer"
            IPV4["IPv4"]
            IPV6["IPv6 (Phase 7)"]
        end
        
        ARP["ARP / NDP"]
        ETH["Ethernet Frame Layer"]
    end

    subgraph "Virtual Interface"
        TAP["TAP Device"]
    end

    CHAT --> SOCKET
    BENCH --> SOCKET
    HTTP --> SOCKET
    SOCKET --> TCP
    SOCKET --> UDP
    SOCKET --> QUIC
    QUIC --> UDP
    QUIC --> RENO
    QUIC --> CUBIC
    QUIC --> BBR
    TCP --> RENO
    TCP --> IPV4
    UDP --> IPV4
    ICMP --> IPV4
    ICMP --> IPV6
    IPV4 --> ARP
    IPV6 --> ARP
    IPV4 --> ETH
    IPV6 --> ETH
    ETH --> TAP
```

---

## Updated Project Structure

```
pravaha/
├── CMakeLists.txt
├── Dockerfile
├── README.md
├── include/
│   ├── pravaha/
│   │   ├── core/
│   │   │   ├── buffer.h          # Zero-copy buffer with std::span
│   │   │   ├── checksum.h        # RFC 1071 internet checksum
│   │   │   ├── error.h           # Error types for std::expected
│   │   │   ├── log.h             # Structured logging (std::format)
│   │   │   ├── concepts.h        # Protocol concepts (Parseable, Serializable)
│   │   │   └── endian.h          # constexpr byte-order helpers
│   │   ├── device/
│   │   │   └── tap.h             # TAP device abstraction
│   │   ├── link/
│   │   │   └── ethernet.h        # Ethernet frame layer
│   │   ├── net/
│   │   │   ├── arp.h             # ARP table + request/reply
│   │   │   ├── ipv4.h            # IPv4 parsing/construction
│   │   │   ├── ipv6.h            # IPv6 (Phase 7)
│   │   │   ├── icmp.h            # ICMP echo
│   │   │   └── ecn.h             # ECN bit handling (Phase 2) — required for BBRv3
│   │   ├── transport/
│   │   │   ├── tcp/
│   │   │   │   ├── tcp.h         # TCP state machine
│   │   │   │   ├── syn_cookies.h # SYN flood DoS protection (RFC 4987)
│   │   │   │   ├── nagle.h       # Nagle algorithm + delayed ACK interaction
│   │   │   │   └── pmtud.h       # Path MTU Discovery (RFC 1191)
│   │   │   ├── udp.h             # UDP datagrams + PMTUD (Phase 4)
│   │   │   └── quic/             # QUIC-lite (Phase 8)
│   │   │       ├── connection.h
│   │   │       ├── stream.h
│   │   │       ├── frame.h
│   │   │       ├── path.h        # Per-path state (RTT, bandwidth, loss)
│   │   │       └── multipath.h   # MPQUIC packet scheduler (novel)
│   │   ├── cc/                   # Congestion Control (pluggable)
│   │   │   ├── cc_interface.h    # Abstract CC concept (takes ECN CE marks)
│   │   │   ├── reno.h
│   │   │   ├── cubic.h
│   │   │   └── bbr.h             # BBRv3
│   │   ├── socket/
│   │   │   └── socket.h          # Coroutine-based socket API (TCP_NODELAY toggle)
│   │   ├── event/
│   │   │   ├── loop.h            # Abstract event loop interface
│   │   │   ├── kqueue_loop.h     # macOS backend
│   │   │   └── uring_loop.h      # Linux backend (io_uring, used in Docker)
│   │   └── diag/
│   │       ├── pcap.h            # PCAP file writer
│   │       └── stats.h           # Live protocol statistics
│   └── ...
├── src/                          # Implementation files (mirrors include/)
├── apps/
│   ├── echo_server.cpp
│   ├── chat_server.cpp
│   ├── chat_client.cpp
│   ├── http_server.cpp
│   └── benchmark.cpp             # CC algorithm comparison harness
├── tests/
│   ├── test_checksum.cpp
│   ├── test_tcp_state.cpp
│   ├── test_syn_cookies.cpp
│   ├── test_nagle.cpp
│   ├── test_pmtud.cpp
│   ├── test_arp.cpp
│   ├── test_ip.cpp
│   ├── test_ecn.cpp
│   ├── test_ethernet.cpp
│   ├── test_cc_reno.cpp
│   ├── test_cc_bbr.cpp
│   ├── test_quic_stream.cpp
│   └── test_quic_multipath.cpp
└── scripts/
    ├── setup_tap.sh
    ├── netem_setup.sh            # tc netem network emulation for benchmarks
    └── benchmark.sh              # Automated benchmark runner
```

---

## Updated Phased Plan

### Phase 1 — Foundation & Ethernet (Week 1)
Core infrastructure + TAP + Ethernet frame layer.
- `buffer.h` — Zero-copy `std::span<uint8_t>` buffer management
- `concepts.h` — `Parseable`, `Serializable`, `Checksummable` concepts
- `error.h` — Error types used with `std::expected`
- `tap.h/.cpp` — TAP device open/read/write
- `ethernet.h/.cpp` — Parse/construct Ethernet II frames
- `checksum.h/.cpp` — RFC 1071 internet checksum (constexpr where possible)
- `event/loop.h` — Abstract event loop interface
- `event/kqueue_loop.cpp` — macOS backend (kqueue)
- `event/uring_loop.cpp` — Linux backend (io_uring, used in Docker container)
- `log.h/.cpp` — `std::format`-based structured logging
- `pcap.h/.cpp` — PCAP file writer (Wireshark-compatible from day 1)

> **io_uring note**: The Docker container you already planned for TAP testing runs Linux, so the io_uring path is exercised automatically during normal development. Two backends behind one abstract `EventLoop` interface makes the project genuinely cross-platform and reflects how production userspace stacks (DPDK alternatives, Cloudflare internals) are structured.

### Phase 2 — ARP + IPv4 (Week 2)
Address resolution and IP packet handling.
- ARP table, request/reply
- IPv4 parsing, construction, fragmentation
- **ECN (Explicit Congestion Notification) — RFC 3168**: Set ECT bits in outgoing IP headers; expose CE (Congestion Experienced) marks to the CC layer. This is a 2-day addition that makes the BBRv3 implementation complete — BBRv3 is designed to react to CE marks as congestion signals *before* packet loss occurs. Without ECN, comparing BBRv3 to Reno is scientifically weaker because you're removing one of BBR's core feedback mechanisms.

### Phase 3 — ICMP (Week 2-3)
**Milestone**: Your stack responds to `ping`. First proof of life.

### Phase 4 — UDP (Week 3)
Connectionless transport. Foundation for QUIC later.
- UDP datagram parsing and construction
- **PMTUD (Path MTU Discovery) — RFC 1191**: Implement for UDP so that QUIC-Lite inherits it. Send with DF (Don't Fragment) bit set, handle ICMP "fragmentation needed" responses to discover path MTU. PMTUD failures are a real cause of QUIC deployment problems in the wild — having it from the UDP phase means your QUIC-Lite benchmarks are valid across diverse network configurations.

### Phase 5 — TCP Core (Weeks 3-5)
Full TCP state machine with Reno congestion control.
- Handshake, data transfer, teardown
- Retransmission with RTO + exponential backoff
- Flow control (rwnd, zero-window probing)
- **Congestion control as a pluggable interface from the start** (`cc_interface.h`)
- Reno implemented as the first CC algorithm
- **PMTUD for TCP**: Respect the path MTU discovered in Phase 4; dynamically adjust MSS
- **SYN Cookies — RFC 4987**: DoS protection against SYN flood attacks. Every production TCP stack requires this. Absence signals the stack hasn't been designed with adversarial conditions in mind. The implementation is not complex but the signal it sends is high.
- **Nagle's Algorithm + Delayed ACKs**: Implement both, and explicitly handle their infamous interaction (Nagle + delayed ACK = latency bug). Add a `TCP_NODELAY` toggle to the socket API so applications can opt out of Nagle (as latency-sensitive apps like SSH and HTTP/2 do). Any serious TCP code review will ask about this.

### Phase 6 — Socket API + Demo Apps (Week 5-6)
Coroutine-based socket API. Echo server, chat app.
**Milestone**: Working chat application over your TCP stack.

### Phase 7 — IPv6 Dual-Stack (Week 6-7)
Add IPv6 support alongside IPv4.
- NDP (Neighbor Discovery) replacing ARP for IPv6
- ICMPv6
- Dual-stack routing

### Phase 8 — QUIC-Lite Transport (Weeks 7-9) ⭐ The differentiator
Build a minimal QUIC-inspired transport on top of your UDP layer.
- Simplified 1-RTT connection handshake
- Stream multiplexing (multiple independent streams per connection)
- Loss detection and recovery
- Pluggable CC: add CUBIC and BBRv3 alongside Reno
- ECN integration: read CE marks from IP layer and feed them into the CC interface
- **Multipath transport (MPQUIC-inspired) ⭐ Novel**: QUIC connection IDs are not tied to IP addresses — this is exactly the property that makes multipath clean. Add:
  - Multiple UDP sockets bound to different interfaces
  - Per-path state: RTT, bandwidth estimate, loss rate (`path.h`)
  - Packet scheduler that routes streams across paths (`multipath.h`)
  - Failover when a path goes down
  
  > **Why this is genuinely novel**: Multipath QUIC (MPQUIC) is an active IETF working group. Clean, educational C++ implementations don't exist. This is the kind of addition that gets GitHub stars and is relevant to ongoing IETF standardization work. MPTCP achieves the same goal for TCP but is far more complex because TCP connections are tied to (src IP, dst IP, src port, dst port) tuples — QUIC's connection ID abstraction makes multipath elegant instead of retrofitted.

### Phase 9 — Benchmarking & Analysis (Week 9-10)
- Benchmark harness comparing Reno vs CUBIC vs BBRv3
- **Reproducible network emulation via `tc netem`** (Linux, in Docker):
  ```bash
  tc qdisc add dev eth0 root netem loss 1% delay 20ms
  ```
  Parameterised by `scripts/netem_setup.sh`. Without this, benchmark graphs are not scientifically valid — you need deterministic, reproducible network conditions to make Reno vs BBRv3 comparisons meaningful. Vary: packet loss %, RTT, bandwidth cap, burst loss patterns.
- Generate throughput/latency/fairness graphs across all three CC algorithms
- Write analysis of results — include ECN's impact on BBRv3 vs loss-only signalling

### Phase 10 — Advanced Features (Ongoing)
- HTTP/1.1 server over your TCP stack
- Terminal dashboard (ncurses) showing live stats
- Fuzzing with libFuzzer
- DNS resolver over UDP

---

## Verification Plan

### Automated Tests
```bash
cmake -B build -DCMAKE_BUILD_TYPE=Debug -DCMAKE_CXX_STANDARD=23
cmake --build build
cd build && ctest --output-on-failure
```

### Integration Tests
1. **Ping test**: `ping <stack_ip>` from host → ICMP replies
2. **Wireshark capture**: Open PCAP files, visually inspect handshakes
3. **Echo server**: `nc <stack_ip> <port>` → verify echo
4. **Chat demo**: Multi-client message broadcast
5. **Retransmission**: Artificial packet drop → verify recovery
6. **SYN flood**: Send malformed SYN storm → verify SYN cookie protection, no state exhaustion
7. **Nagle interaction**: Verify `TCP_NODELAY` eliminates the Nagle + delayed ACK latency bug
8. **PMTUD**: Set MTU mismatch in `netem`, verify MSS negotiation adjusts
9. **ECN**: Enable ECN in `netem`, verify CE marks reach CC layer and affect cwnd
10. **CC benchmark**: Reno vs CUBIC vs BBRv3 under controlled loss via `netem` → graphs
11. **Multipath**: Bind two interfaces, kill one mid-transfer → verify failover

### Manual Verification
- Wireshark inspection of every protocol layer
- Side-by-side comparison with kernel TCP behavior

---

## Decisions — Finalized

| Decision | Choice |
|---|---|
| **Project name** | Pravaha (प्रवाह) — "the continuous flow" |
| **Novel gap** | Option A — QUIC-Lite with Pluggable Congestion Control |
| **Compiler** | Apple Clang 17.0.0 — targeting `-std=c++20`, cherry-pick C++23 features |
| **TAP environment** | Docker container (Linux) for TAP device testing |
| **User approved** | ✅ April 6, 2026 |
