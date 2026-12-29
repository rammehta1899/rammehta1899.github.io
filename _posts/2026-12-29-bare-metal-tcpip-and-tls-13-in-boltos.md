---
title: "Bare-Metal TCP/IP and TLS 1.3 in BoltOS"
description: "An engineering breakdown of BoltOS's zero-dependency TCP/IP stack, TLS 1.3 engine, and 180 KB bare-metal kernel architecture."
categories: ["Engineering", "Systems"]
tags: ["networking", "operating-systems", "tls", "security", "c", "assembly"]
labels: ["modularity-and-modeling", "security"]
---

When production systems break under heavy load or exhibit unexplained latency spikes during TLS negotiation, platform engineers quickly find themselves peeling back layers of leaky abstractions. For decades, the industry has treated Linux kernel sockets, OpenSSL, and standard C library wrappers as untouchable primitives. Yet, hiding wire-level mechanics behind thousands of transitive dependencies makes it harder to reason about deterministic packet handling and memory allocations. A project named BoltOS challenges this status quo by implementing an operating system written completely from scratch in C and x86-64 assembly. By providing an end-to-end TCP/IP stack and a native TLS 1.3 engine without calling an external libc or Linux kernel helper, BoltOS reveals precisely how bare-metal systems manage stateful network protocols.

## The Mechanics of Zero-Dependency Networking

In standard Linux operating environments, sending a single byte over TCP triggers a complex sequence across kernel space and user space. Ring buffers, socket buffers (`sk_buff`), softirq handling, and system call boundaries obscure the exact timing of network frames. When building on bare metal, every step must be handled explicitly. The [BoltOS source repository](https://github.com/adriantips/boltossource) demonstrates how a custom kernel handles packet framing, sliding window accounting, and retransmission timers directly on hardware. Without POSIX socket abstractions or vendor-supplied networking libraries, the kernel interacts directly with Ethernet controllers through raw register reads and memory-mapped IO.

Handling network state machines without third-party frameworks forces explicit choices around buffer management. Standard networking libraries rely on dynamic allocations across process boundaries, which introduces latency jitter during sustained throughput. BoltOS eliminates external allocation wrappers in its net subsystem, managing frame buffers within pre-allocated kernel memory pools. This architectural pattern extends across hardware architectures. The system runs on traditional x86-64 PCs under BIOS or UEFI, as well as ARM single-board computers like the Orange Pi Zero3 and Orange Pi 4 Pro. Writing cross-architecture network drivers without relying on standard C libraries requires precise hardware abstractions at the physical device layer. Frame transmission logic remains identical whether executing on an x86 server or an ARM development board.

The TCP state machine itself demands rigorous state accounting. Handling SYN-ACK exchanges, sequence number validation, out-of-order segment reassembly, and connection teardown without kernel socket helpers requires a deterministic polling and event loop inside the driver layer. When a packet arrives, the Ethernet driver parses the frame header, routes it through IPv4 processing, and updates the corresponding TCP control block. There are no intermediate socket translation layers. Everything happens in a continuous, observable memory context.

## Bare-Metal Cryptography and TLS 1.3

Implementing raw TCP framing is one challenge. Securing those packets with modern cryptography is another entirely. Most embedded systems or custom runtimes opt to vendor OpenSSL, mbedTLS, or BoringSSL. These third-party cryptographic libraries bring millions of lines of code, complex build systems, and implicit dynamic memory requirements. BoltOS takes a radically different route by implementing a custom TLS 1.3 engine inside the operating system tree.

The TLS 1.3 protocol streamlined the classic handshake down to a single round trip, replacing legacy cipher suites with forward-secure algorithms. BoltOS executes key exchange, key derivation using HKDF, and record layer encryption directly within its networking subsystem. During live HTTPS requests, the stack negotiates encrypted parameters, decrypts server certificates, and performs complete certificate chain verification against trusted authority roots. This verification path validates key usage extensions, signature algorithms, and subject alternative names directly in C and assembly without relying on external cryptographic helpers.

To validate protocol correctness beyond web browser traffic, BoltOS features a custom SSH server and client. The implementation achieves full bidirectional compatibility with stock OpenSSH implementations. You can open an OpenSSH terminal on a host machine and start an interactive shell session inside a BoltOS guest, or use the BoltOS SSH client to administer a standard Linux host. Replicating stateful protocol semantics so faithfully highlights the viability of standalone protocol engines.

There is, however, an undeniable tradeoff with custom cryptographic stacks. In production platform engineering, rolling custom TLS engines carries significant risk. The primary concern isn't basic syntax or initial RFC compliance; it's side-channel resistance, subtle timing leaks, and long-term security maintenance. Established libraries like OpenSSL undergo continuous fuzzing, formal verification, and public scrutiny by dedicated security teams. A custom implementation, no matter how clean, lacks those decades of battle testing. While writing a zero-dependency TLS 1.3 engine is an extraordinary educational tool for understanding wire-level security, deploying such implementations in enterprise production environments exposes systems to zero-day edge cases that community-vetted stacks have long since patched.

## Micro-Footprints and Minimalist System Design

The minimalist philosophy of BoltOS extends down to its core execution binaries. The standalone kernel build, known as `boltkernel`, packs process management, memory management, a round-robin scheduler, ring 3 namespaces, and an interactive shell into a single 180 KB binary. Achieving this level of density requires eliminating the cumulative bloat that accumulates in modern software stacks.

This drive for absolute clarity and minimal runtime overhead reflects a broader movement across systems engineering. Developers looking for minimal abstractions without sacrificing speed or visibility often turn to alternative toolchains. For example, the [Pomar systems language](https://bbodi.github.io/pomarlang/) focuses on fast compilation times and total call-site visibility, compiling 50,000 lines of code in roughly 48 milliseconds while explicitly marking memory allocations and mutations. Both projects reject hidden runtime mechanics in favor of explicit, predictable system behavior.

When operating inside a 180 KB footprint, every kernel data structure must justify its existence. In `boltkernel`, ring 3 namespaces separate system processes without requiring the massive overhead of Linux container runtimes or complex virtual memory paging tables. Memory management uses deterministic page tables set up during custom UEFI or 512-byte MBR boot stages. When a network packet arrives via an interrupt on an ARM board, the handler executes within bounded clock cycles, updating TCP sequence numbers without triggering unpredictable garbage collection or memory allocation delays.

This level of control changes how you think about system observability. In standard Linux environments, tracing a dropped frame requires eBPF probes, `tcpdump`, `strace`, and profiling kernel socket drops via `netstat`. In a zero-dependency architecture, packet state transitions are written directly to memory buffers that the kernel shell can inspect immediately. The entire networking subsystem becomes fully transparent to the operator.

## What Platform Engineering Can Learn

Zero-dependency engineering forces us to re-examine the software stacks we rely on daily. Modern enterprise platforms will continue to run on Linux kernels and established cryptographic runtimes for good reason. Yet, analyzing systems like the [BoltOS codebase](https://github.com/adriantips/boltossource) provides essential perspective on protocol overhead and system boundaries. Building a fully functional operating system that negotiates TLS 1.3 handshakes, runs SSH sessions, and compiles across x86 and ARM architectures demonstrates that low-level networking does not have to be an impenetrable black box.

As platform teams face growing requirements for lightweight micro-VMs, edge runtimes, and real-time execution environments, the lessons of clean protocol implementation become increasingly relevant. The key challenge to watch is whether zero-dependency designs can maintain strict protocol compliance as internet standards evolve, or if the sheer maintenance burden of security advisories inevitably pulls developers back toward shared upstream dependencies.

## References

* [BoltOS Source Code Repository](https://github.com/adriantips/boltossource)
* [Pomar Systems Programming Language](https://bbodi.github.io/pomarlang/)