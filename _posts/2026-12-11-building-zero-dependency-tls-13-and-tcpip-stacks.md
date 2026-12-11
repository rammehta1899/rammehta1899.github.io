---
title: "Building Zero-Dependency TLS 1.3 and TCP/IP Stacks"
description: "Examining BoltOS shows how custom TCP/IP, TLS 1.3, and SSH stacks without external dependencies expose core transport mechanics and platform tradeoffs."
categories: ["Engineering", "Systems"]
tags: ["networking", "tls", "tcp-ip", "operating-systems", "security"]
labels: ["security", "production-debugging", "modularity-and-modeling"]
---

Modern platform architecture rests on deep towers of abstraction. We deploy containers inside virtual machines running general-purpose Linux kernels, linked together by heavy runtime dependencies and third-party cryptographic libraries. Most software engineers interact with networking exclusively through high-level sockets or proxy configurations, rarely looking beneath the abstraction boundaries. Examining projects that bypass these layers entirely offers clear insights into protocol design and resource consumption. A compelling example is [BoltOS](https://github.com/adriantips/boltossource), a custom 64-bit operating system built from scratch in C and x86-64 assembly without relying on Linux, GRUB, external libc, or third-party crypto libraries.

Looking closely at zero-dependency implementations of TCP/IP, TLS 1.3, and SSH exposes how protocols function when stripped down to bare primitives. Stripping away external runtime libraries reveals the raw performance overhead of memory allocations, socket state tracking, and cryptographic handshakes. Understanding these mechanics provides platform engineers with a practical foundation for diagnosing transport layer degradation, packet loss patterns, and handshake failures in production edge deployments.

## Transport Protocols Without Operating System Abstractions

In standard Linux environments, network operations go through the kernel's socket layer, netfilter hooks, eBPF programs, and driver queues. These mechanisms add safety and multi-tenant isolation, but they also hide how data moves across the wire. Building a network stack from scratch requires constructing every layer manually: Ethernet frame parsing, ARP resolution, IPv4 packet routing, TCP state management, and buffer management for retransmission queues.

When you do not have a standard library to handle memory allocation or thread synchronization, every network buffer must be explicitly managed. In a minimal architecture, socket buffers cannot arbitrarily grow when a remote host stalls window size updates. The stack must enforce strict backpressure directly inside the TCP state machine. If an incoming packet arrives out of order, the network stack must store it inside a custom segment pool or drop it according to specific TCP congestion control rules.

The footprint reductions achieved by removing traditional operating system overhead are striking. The minimalist build variant of the [BoltOS source code](https://github.com/adriantips/boltossource), known as `boltkernel`, packages a custom boot loader, memory manager, preemptive scheduler, ring 3 namespace enforcement, and an interactive shell into a single binary measuring just 180 KB. 

Comparing this 180 KB kernel binary to typical Linux distribution images demonstrates how much weight standard utility layers add. Most of that size disparity stems from generalized abstractions designed to support every hardware combination imaginable. When networking is tailored directly to target hardware or guest hypervisor virtual NICs, protocol handling becomes remarkably compact and fast.

## Implementing TLS 1.3 and SSH Handshakes from Scratch

Implementing cryptographic transport security without external libraries like OpenSSL, BoringSSL, or rustls is a rigorous exercise in spec compliance. TLS 1.3 simplified the handshake process compared to TLS 1.2 by reducing the standard client-server exchange to a single round trip (1-RTT). However, the underlying cryptographic requirements remain demanding.

A fully zero-dependency TLS 1.3 stack must include custom implementations for key exchange, symmetric ciphers, cryptographic hashing, and certificate parsing. The client sends a Supported Groups extension containing public key shares during the ClientHello phase. The server responds with ServerHello, selects a cipher suite, and completes the key exchange using Ephemeral Elliptic Curve Diffie-Hellman (ECDHE). From that moment forward, traffic switches to encrypted records using authenticated encryption algorithms like AES-GCM or ChaCha20-Poly1305.

The complexity increases when performing native certificate chain validation during the TLS handshake. Loading live HTTPS pages without external libraries requires parsing complex ASN.1 structures encoded in DER format, traversing the chain from the end-entity certificate through intermediate certificate authorities, and validating RSA or ECDSA signatures against local root certificates.

The [BoltOS repository](https://github.com/adriantips/boltossource) demonstrates that a ground-up implementation can validate full public certificate chains while connecting to real HTTPS endpoints. Similarly, its custom SSH server interop handles authentication directly from stock OpenSSH clients, while its native SSH client can open sessions on standard Linux servers running OpenSSH.

Designing an SSH stack from scratch presents distinct challenges from TLS. SSH relies on custom binary packet protocols that require binary packet framing, key re-exchange mechanisms, user authentication requests, and interactive channel multiplexing. Handling these protocols natively forces developers to implement rigorous input validation. A single misplaced offset when reading packet length headers can lead to buffer overflows or fatal kernel panics.

## Microkernel Isolation and Alternative Runtimes

Beyond standard kernel configurations, custom systems often experiment with isolated process boundaries to enhance stability. BoltOS includes a microkernel variant called `boltmicro`, inspired by the classic MMURTL architecture, which moves hardware drivers out of kernel space into isolated ring 3 user environments.

Moving network drivers into ring 3 changes how transport failures impact system availability. In monolithic operating systems, a null pointer dereference inside a network interface card driver causes an immediate kernel panic. In a microkernel setup, the driver operates within its own ring 3 memory space. If the Ethernet driver crashes while handling a malformed frame, the microkernel scheduler isolates the fault, terminates the driver process, and restarts it without dropping the overall system runtime or corrupting TCP socket states.

The adaptability of zero-dependency codebases also simplifies compiling to alternative targets. Because the core stack avoids platform-dependent system calls and external dependencies, the system can be compiled directly to WebAssembly (WASM). This allows the desktop environment, applications, and networking components to execute directly within modern web browsers.

Running a complete system inside a browser sandbox provides a clear testbed for platform architecture. WebAssembly enforces strict linear memory access, which exposes hidden buffer alignment bugs or unaligned memory access patterns in custom network stacks that might pass unnoticed on x86 hardware.

## Production Tradeoffs and Engineering Realities

While building zero-dependency network stacks offers clarity into lower-level protocol behavior, deploying custom cryptographic implementations in production environments carries severe practical risks. Standard production libraries receive continuous scrutiny from security researchers worldwide. They benefit from hardened defenses against subtle side-channel timing attacks, memory safety audits, and rapid patching pipelines for newly discovered vulnerabilities.

Rolling a custom TLS 1.3 stack for production environments is almost always an unnecessary liability. A minor error in constant-time cryptographic comparison logic can expose private keys through side-channel analysis. Similarly, subtle edge cases in ASN.1 certificate parsers have historically produced critical memory safety flaws across major operating systems.

The real value of studying zero-dependency implementations lies in platform debugging and system design judgment. Engineers who understand exact TCP state transitions, window update calculations, and TLS handshake packet flows are far better equipped to solve complex production incidents. When a cloud load balancer drops connections during high-concurrency bursts, or when edge proxies report transient TLS handshake timeouts, the root cause is rarely found in application code. It resides within TCP window exhaustion, cipher negotiation mismatches, or packet fragmentation across network interfaces.

Examining minimal, fully functional implementations reminds platform architects that systems become reliable through simplicity and clear isolation boundaries. Strip away unnecessary dependencies, isolate driver fault domains, and keep memory allocations explicit.

What protocol abstractions in your current production stack could be simplified to improve observability and reliability?

## References

- [BoltOS Source Code Repository](https://github.com/adriantips/boltossource)