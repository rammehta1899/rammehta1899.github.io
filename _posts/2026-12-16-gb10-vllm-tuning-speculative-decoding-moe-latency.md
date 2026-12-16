---
title: "GB10 vLLM Tuning: Speculative Decoding & MoE Latency"
description: "Profiling MoE GEMM kernels and speculative draft verification on unified memory to hit 101 tok/s in vLLM on NVIDIA GB10."
categories: ["Engineering", "AI/ML"]
tags: ["vllm", "gb10", "moe", "speculative-decoding", "unified-memory"]
labels: ["llm-serving", "client-side-llm"]
---
Running modern Mixture-of-Experts (MoE) architectures on single-chip hardware breaks many default assumptions developed for multi-GPU clusters. When running Inkling 2 Mini inside vLLM on an MSI EdgeXpert powered by a single NVIDIA GB10 chip with 128 GB of shared CPU and GPU memory, standard scaling strategies do not apply. Instead of spreading execution across NVLink topologies, performance hinges on managing kernel step latency and memory layout within one memory architecture. Optimizing this setup yielded 101 tokens per second for a single request, as documented in the benchmark log [Getting 101 tok/s from Inkling 2 Mini in vLLM on one GB10](https://runtimenotes.com/blog/getting-101-tok-s-from-inkling-2-mini-in-vllm-on-one-gb10/). Under concurrent load across four active streams, aggregate throughput reached 195.7 tokens per second while maintaining room for an idling 27B parameter model on the same device.

Achieving these execution numbers required systematically diagnosing where hardware cycles were spent during generation. Inference on unified memory behaves differently from discrete GPU memory pools. System builders often fall back on scaling out rather than analyzing individual kernel executions. Yet in single-chip edge and workstation environments, understanding the raw execution cost of every step is the only way to eliminate bottlenecks without buying additional hardware.

## Kernel Profiling: Where MoE Latency Goes

A look at GPU kernel execution logs reveals why Mixture-of-Experts models behave differently during decode steps compared to standard dense transformers. Inkling 2 Mini employs 128 feed-forward expert blocks per layer, routing 8 experts for each token. Profiling GPU kernel execution shows that routed expert General Matrix Multiplications (GEMMs) account for 53% of total decode step latency. During a 32,768-token prefill phase processed in 4,096-token chunks, those same routed expert GEMMs consume 44% of processing time.

The initial prefill latency measured 9.7 seconds to the first token on a 32K prompt. In dense models, attention matrix computations typically dominate long-context prefill steps. On MoE architectures, expert routing and non-contiguous matrix operations create persistent overhead regardless of context length. Every decode step must dispatch tokens to dynamic expert pathways. When memory bandwidth is shared across a unified architecture, dispatch overhead directly throttles token throughput.

This behavior forces platform engineers to reconsider low-level execution paths. In lean systems engineering, such as building custom software runtimes like [pomarlang](https://bbodi.github.io/pomarlang/), explicit resource tracking and zero hidden allocations are key to predictable speed. Deep learning runtimes like vLLM demand a similar mindset. Replay techniques like CUDA graphs capture recorded sequences of kernel launches with fixed tensor shapes, removing CPU launch overhead during execution. Without CUDA graph capture, dispatching 128 separate expert pathways on every decode step introduces latency that degrades overall token delivery.

## Speculative Verification with Draft Models

To push beyond baseline generation speeds without modifying model weights, speculative decoding alters how tokens pass through the neural network. Rather than executing the heavy target model for every generated token, vLLM pairing utilizes a lightweight draft model to propose multiple future tokens in advance. Inkling originally shipped with DSpark, but switching to the DFlash2 draft model improved execution flow. DFlash2 proposes 7 candidate tokens per iteration.

During each execution step, Inkling verifies all 7 proposed tokens in a single parallel target pass. The system runs rejection sampling across the verification rows, accepting anywhere from 1 to 8 tokens per step depending on how accurately the draft model predicts the target output. If the first proposed token is accepted along with three subsequent proposals before a divergence occurs, four tokens are emitted in the time it normally takes to compute a single forward pass.

Speculative decoding shifts the computational burden. It trades additional parallel verification compute during decode for fewer sequential model invocations. On unified memory systems, this trade is favorable because sequential memory bandwidth reads are often the primary bottleneck during single-token generation. By evaluating 8 positions simultaneously (the verified base token plus 7 candidate tokens), GPU matrix units operate at higher utilization while reading weights from memory fewer times per generated output token.

## Balancing Context Windows, Memory Co-Location, and Footprints

High generation speeds mean little if a model cannot hold context or forces other critical services out of system memory. System hardware budgets require strict allocation between weights, working buffers, and the KV cache. In this GB10 configuration, Inkling was allocated a maximum context length of 131,072 tokens. To prevent out-of-memory crashes while serving long prompts, vLLM was configured to use FP8 precision for the KV cache.

Enabling FP8 KV caching reduced Inkling's memory footprint to 36% of the GB10's 128 GB shared memory. This memory control made it possible to keep Qwen3.8-27B concurrently resident in memory, occupying 34% of system RAM. Having a secondary 27B model co-located and ready for downstream agent tasks without unloading weights eliminates swapping penalties across unified memory buses.

Platform engineers balancing inference servers must treat memory as a strict zero-sum budget. Projects designed from scratch for tight execution budgets, like the bare-metal OS [BoltOS](https://github.com/adriantips/boltossource), prove how much capability can fit in limited hardware when components stay co-located without bloated runtime abstraction layers. Achieving 195.7 tok/s across four concurrent streams proves that single-socket unified hardware can handle real enterprise workloads when memory parameters and batch limits are tuned together.

## What to Watch Next in Local MoE Runtimes

Optimizing vLLM on unified hardware shows that software tuning can unlock substantial performance from single-chip devices. However, alternative inference engines continue to push different trade-offs on the same benchmark suite. While this vLLM setup hit 101 tok/s single-request speed, alternative configurations achieved 105.5 tok/s using TensorFold and 112.0 tok/s using SGLang recipes. Furthermore, subsequent vLLM iterations raised Inkling performance from 101 to 112 tok/s.

The remaining question for platform engineering teams is how these localized MoE optimizations scale when adding custom LoRA adapters or running dynamic multi-agent loops. When secondary models wake up to perform specialized tool calls, memory contention on shared hardware buses will test the limits of current speculative decoding strategies. Engineers should monitor kernel execution latency as draft model architectures evolve to handle specialized domain adapters without breaking verification efficiency.

## Further reading

* [Getting 101 tok/s from Inkling 2 Mini in vLLM on one GB10](https://runtimenotes.com/blog/getting-101-tok-s-from-inkling-2-mini-in-vllm-on-one-gb10/)
* [pomarlang: Fast-compiling systems language](https://bbodi.github.io/pomarlang/)
* [BoltOS x86-64 Operating System](https://github.com/adriantips/boltossource)