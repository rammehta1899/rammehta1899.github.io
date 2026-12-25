---
title: "Bare-Metal OS Design: x86-64 and AArch64 Single-Tree"
description: "Examining single-tree OS architecture across x86-64 and AArch64, stripping bootloader and libc abstractions for clean hardware isolation."
categories: ["Engineering"]
tags: ["operating-systems", "architecture", "c", "assembly", "bare-metal"]
labels: ["modularity-and-modeling", "engineering-leadership"]
---

Modern platform engineering spends most of its time stacking abstractions. We run virtualized nodes inside container orchestrators, wrapped in cloud management APIs, backed by Linux kernels running enterprise distribution builds. This convenience conceals how hardware operates underneath. When you strip away GRUB, the Linux kernel, and standard glibc runtimes, you face a raw hardware boundary where every pointer reference, register touch, and packet byte must be explicitly crafted.

The [BoltOS project codebase](https://github.com/adriantips/boltossource) presents a fascinating case study in single-tree system architecture. It builds and boots across x86-64 desktop PCs and AArch64 single-board computers like the Orange Pi Zero3 and Orange Pi 4 Pro from a unified C and assembly codebase. It includes its own bootloaders, network stack, driver interfaces, desktop environment, and userland without external libc dependencies. Analyzing this architectural posture highlights the concrete trade-offs of building software straight to bare metal.

## Bootstrapping Dual Architectures Without External Loaders

Most modern operating systems delegate early system initialization to third-party bootloaders like GRUB or U-Boot. These tools handle memory mapping, device tree parsing, and processor state switching before passing execution control to a kernel. Removing this layer forces an OS tree to handle dual-architecture boot paths directly at the hardware layer.

On x86-64, initialization requires supporting two distinct legacy and modern entry points. For legacy BIOS target builds, the system must execute from a 512-byte Master Boot Record (MBR). That tiny sector must set up real-mode segment registers, transition into 32-bit protected mode, establish initial page tables, and jump into 64-bit long mode. For modern hardware, the system must expose a native EFI application binary that interfaces with UEFI boot services, acquires system memory maps, and exits boot services cleanly.

AArch64 presents a completely different execution context. Booting on ARM hardware like the Orange Pi Zero3 or Orange Pi 4 Pro bypasses classic PC BIOS semantics entirely. The architecture relies on device tree blobs, initial execution at ARM Exception Level 2 (EL2) or Exception Level 1 (EL1), and board-specific memory mapped registers. Managing both architecture paths inside one source repository demands absolute isolation of target-specific assembly glue code from kernel subsystems.

The kernel entry point must remain thin. Architecture-specific startup assembly handles initial stack configuration, control register tuning, and CPU page table construction before handing execution over to generic C functions. BoltOS achieves this by organizing low-level entry paths into strict per-architecture directories while exposing uniform interfaces for memory allocation and thread scheduling. Furthermore, the repository includes a custom live installer capability. The running kernel can inspect its own active block structure and duplicate the complete running system directly onto a secondary unformatted disk. This disk can subsequently boot natively across x86-64 MBR or UEFI targets without reliance on external partition tooling.

## Rebuilding Protocol Stacks Straight to Bare Metal

Stripping away standard runtimes means losing access to standard socket abstractions, libc string primitives, and POSIX signal handling. Building an operational networking layer requires writing a standalone network stack from the network interface card driver up through application layer protocols.

Building a custom TCP/IP stack from scratch reveals the complexity standard operating systems hide behind system calls. The stack must handle ARP resolution, ICMP control messages, TCP state machines, window scaling, and packet retransmission mechanisms manually. Higher layer security adds another level of rigor. In BoltOS, the custom TLS 1.3 implementation handles cryptographic handshakes, certificate chain validation, and record layer encryption for HTTPS traffic entirely in native C without external cryptographic libraries.

Protocol-level interoperability is the ultimate test of custom network runtimes. BoltOS implements an SSH server and client that natively interoperate with standard OpenSSH binaries. A stock OpenSSH client on a Linux host can start an interactive shell session on a custom BoltOS machine. Achieving this requires precise implementation of key exchange algorithms, packet framing, payload decryption, and terminal session multiplexing.

This approach to explicit, dependency-free code aligns with modern low-level system design patterns. For instance, systems like the [Pomar programming language](https://bbodi.github.io/pomarlang/) optimize for fast compile times and explicit memory effects without heavy solver machinery. Similarly, single-header libraries such as [rriftt_ai.h](https://github.com/Rriftt/rriftt_ai.h) illustrate the push toward zero-dependency C implementations that run straight on bare metal without host OS assumptions. When you remove hidden memory allocations and runtime overhead, hardware behavior becomes deterministic and predictable.

## Engineering Trade-Offs of the Unified Tree

Building a single-tree operating system that compiles across x86-64 and AArch64 yields distinct architectural benefits, but it also introduces stiff engineering costs. Evaluating these trade-offs requires separating educational and custom system design value from enterprise production needs.

The primary advantage of a unified codebase is architectural clarity. When the entire platform (kernel, drivers, networking, filesystem, and userland) resides within one repository, interface boundaries remain crisp. Refactoring a kernel system call interface allows immediate, atomic updates to userland libraries in a single commit. Shared data structures maintain binary compatibility across subsystem boundaries. Compiler optimizations can optimize across traditional OS boundaries because no dynamic library interfaces hide call sites.

However, the maintenance cost of supporting diverse hardware variants is severe. Modern hardware ecosystems are wildly heterogeneous. Operating without third-party device drivers limits hardware support to specific controllers and reference boards. Supporting x86-64 desktop systems alongside ARM-based boards requires maintaining separate graphics drivers, interrupt controller logic, and peripheral access patterns. In commercial environments, relying on Linux kernel driver infrastructure is precisely what makes broad device compatibility economically viable.

Furthermore, omitting standard libc APIs creates an isolated software ecosystem. Standard open-source software cannot be easily compiled for the platform without porting efforts or shim layers. While maintaining a lightweight custom C runtime keeps binary footprints minuscule (such as standalone kernel builds under 200 KB), it isolates the platform from the broader open-source ecosystem.

## What Platform Engineers Should Take Away

No engineering team building cloud-native infrastructure should abandon Linux in favor of a custom bare-metal operating system for production microservices. The device ecosystem, vendor driver support, and operational maturity of enterprise Linux remain essential for enterprise platform engineering.

Yet, studying single-tree bare-metal projects provides invaluable lessons in system boundaries. When software fails in production, whether due to memory fragmentation, packet drop under high load, or mysterious latency spikes, the root cause often lies in the interaction between software runtimes and raw hardware interfaces. Engineering teams that understand hardware registers, boot protocols, and wire-level protocol specs diagnose distributed system issues faster than teams who treat the kernel as an opaque black box. Clean architectural isolation remains a timeless design principle, regardless of how many layers of virtualization sit on top of it.

## Further Reading
* [BoltOS Repository](https://github.com/adriantips/boltossource)
* [Pomar Systems Programming Language](https://bbodi.github.io/pomarlang/)
* [Rriftt AI Bare-Metal Engine](https://github.com/Rriftt/rriftt_ai.h)