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
- **kqueue event loop** (macOS) from Phase 1
- **PCAP logging** from Phase 2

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
│   │   │   └── icmp.h            # ICMP echo
│   │   ├── transport/
│   │   │   ├── tcp.h             # TCP state machine
│   │   │   ├── udp.h             # UDP datagrams
│   │   │   └── quic/             # QUIC-lite (Phase 8)
│   │   │       ├── connection.h
│   │   │       ├── stream.h
│   │   │       └── frame.h
│   │   ├── cc/                   # Congestion Control (pluggable)
│   │   │   ├── cc_interface.h    # Abstract CC concept
│   │   │   ├── reno.h
│   │   │   ├── cubic.h
│   │   │   └── bbr.h             # BBRv3
│   │   ├── socket/
│   │   │   └── socket.h          # Coroutine-based socket API
│   │   ├── event/
│   │   │   └── loop.h            # kqueue event loop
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
│   ├── test_arp.cpp
│   ├── test_ip.cpp
│   ├── test_ethernet.cpp
│   ├── test_cc_reno.cpp
│   ├── test_cc_bbr.cpp
│   └── test_quic_stream.cpp
└── scripts/
    ├── setup_tap.sh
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
- `loop.h/.cpp` — kqueue-based event loop
- `log.h/.cpp` — `std::format`-based structured logging
- `pcap.h/.cpp` — PCAP file writer (Wireshark-compatible from day 1)

### Phase 2 — ARP + IPv4 (Week 2)
Address resolution and IP packet handling.

### Phase 3 — ICMP (Week 2-3)
**Milestone**: Your stack responds to `ping`. First proof of life.

### Phase 4 — UDP (Week 3)
Connectionless transport. Foundation for QUIC later.

### Phase 5 — TCP Core (Weeks 3-5)
Full TCP state machine with Reno congestion control.
- Handshake, data transfer, teardown
- Retransmission with RTO + exponential backoff
- Flow control (rwnd, zero-window probing)
- **Congestion control as a pluggable interface from the start** (`cc_interface.h`)
- Reno implemented as the first CC algorithm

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

### Phase 9 — Benchmarking & Analysis (Week 9-10)
- Benchmark harness comparing Reno vs CUBIC vs BBRv3
- Controlled network conditions (packet loss, latency, bandwidth limits)
- Generate throughput/latency/fairness graphs
- Write analysis of results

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
6. **CC benchmark**: Reno vs BBRv3 under controlled loss → graphs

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
