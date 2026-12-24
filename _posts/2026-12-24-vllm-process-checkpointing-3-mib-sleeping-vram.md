---
title: "vLLM Process Checkpointing: 3 MiB Sleeping VRAM"
description: "vLLM's CUDACheckpointExecutor drops sleeping VRAM from 16.7 GiB to 3 MiB, enabling 7% higher training throughput in colocated RL loops."
categories: ["Engineering", "AI/ML"]
tags: ["vllm", "cuda", "gpu", "fsdp2", "rlhf", "deepseek"]
labels: ["llm-serving", "llm-orchestration", "engineering-leadership"]
---
In reinforcement learning pipelines, running rollout generation and PyTorch training on separate GPU clusters wastes enormous amounts of capital. Standard co-location setups try to share GPUs sequentially between inference and training. The problem is that traditional inference engines hang onto gigabytes of VRAM even while sleeping. In recent engineering work published on the [vLLM blog](https://vllm.ai/blog/2026-12-07-sleep-whole-gpu), a team from vLLM, NVIDIA, and Alibaba Cloud demonstrated how to drop sleeping GPU memory overhead from 16,730 MiB per GPU down to just 3 MiB on a GB300 node running DeepSeek-V4.1-Flash with DP4EP4. This capability relies on CUDA driver-level process checkpointing through a component called CUDACheckpointExecutor.

## The Anatomy of Idle VRAM

Why does an idle inference process take up over 16 GiB of memory when it isn't generating tokens?

When vLLM executes standard level-1 sleep, it discards the KV cache and offloads model weight references to host RAM. You might expect the GPU to return to near-zero VRAM consumption. It doesn't.

On a single node setup, several hidden allocations continue to occupy memory. The API server process alone holds onto a dedicated CUDA context. On multi-GPU configurations, this context can consume 3,410 MiB on GPU0. Removing CUDA context creation from the API server process entirely (via pull request vllm#67756) is the first necessary step.

Next, host weight backups need to use pinned allocations. Moving weight backups to `cudaHostAlloc` memory (vllm#72037) and locking host pages (vllm#72093, vllm#67898) prevents swap thrashing during rollout handoffs. After stripping out graph pool references (vllm#59909) and suspending NCCL communicators with `--enable-nccl-comm-suspend`, the baseline worker memory drops from 16.7 GiB to 4,887 MiB.

That remaining 4.8 GiB consists of driver state, CUDA graph executables, and internal context handles. PyTorch training loops cannot use that space if it remains allocated on the hardware. When running large models with data parallelism and expert parallelism (DP4EP4), leaving nearly 5 GiB of VRAM uncollected on every GPU starves PyTorch FSDP2 of the memory needed for activation buffers during backpropagation.

## Driver-Level Checkpointing and Inter-Process Teardown

Clearing that final 4,887 MiB without killing the process requires driver-level intervention.

If you kill and restart worker processes between every RL rollout, you pay a steep latency tax. Reloading model weights takes 135 to 175 seconds. Recapturing CUDA graphs takes another 79 to 118 seconds, consuming up to 9 GiB per GPU just to rebuild graph buffers.

CUDACheckpointExecutor takes a different route. Built on NVIDIA CUDA driver 610, it copies the worker's remaining GPU memory to host RAM while preserving virtual address space reservations. Because virtual memory addresses remain intact across sleep cycles, captured CUDA graphs stay valid when the process wakes back up.

This pattern resembles bare-metal kernel isolation mechanisms seen in projects like [BoltOS](https://github.com/adriantips/boltossource), where state preservation and low-level execution boundaries are managed explicitly without relying on heavy runtime abstractions.

However, CUDA process checkpointing comes with a major architectural constraint. A checkpoint operation fails if any GPU memory points to external processes, remote devices, or network interfaces. Cross-GPU inter-process links must be destroyed prior to memory capture.

To support this, CUDACheckpointExecutor explicitly tears down custom all-reduce buffers, NVLS (NVIDIA Switch) links, and symmetric memory allocations before triggering Checkpoint. It preserves the exact virtual address reservations for those buffers in host memory. When the trainer completes its pass, CUDACheckpointExecutor executes Restore and reconstructs the cross-GPU communication topologies in 4 to 7 seconds.

## Training Throughput and Memory Capacity Tradeoffs

Freeing VRAM is not just an aesthetic achievement for infrastructure metrics. It directly dictates model batching parameters during the training phase.

Consider a concrete production benchmark: training a 46B dense model using the Qwen3 architecture (64 layers, hidden size 6,144, sequence length 8,192) on four GPUs with PyTorch FSDP2. When vLLM leaves 16.3 GiB allocated during sleep, the trainer is forced to run a micro-batch size of 1, achieving 3,041 tokens/s per GPU.

Once vLLM drops its sleeping footprint to 12.6 GiB or below, the trainer gains enough headroom to double the micro-batch size from 1 to 2. Training throughput jumps to 3,235 tokens/s per GPU.

Pushing the sleeping overhead down from 4.8 GiB to the minimal 3 to 129 MiB window yields 3,257 tokens/s per GPU. That represents a 6% to 7% throughput improvement over the unoptimized baseline. Notice, however, that going from 4.8 GiB down to 3 MiB only adds about 21 tokens/s per GPU, which is under a 1% improvement. The big throughput jump happens when crossing the threshold that enables micro-batch size 2. Freeing the final few gigabytes matters primarily for eliminating out-of-memory risks on longer sequence lengths.

Managing memory allocations with explicit lifetime guarantees mirrors broader systems principles. For instance, language experiments like [Pomar](https://bbodi.github.io/pomarlang/) emphasize call-site visibility for allocations and memory transfers to eliminate hidden runtime costs. In platform engineering for AI, applying that same discipline to GPU driver state turns idle VRAM into usable training compute.

## Evaluating Operational Constraints

The operational mechanics of GPU process checkpointing still carry concrete limitations that engineering teams must evaluate carefully.

The initial wake cycle following process checkpointing can take up to 17.1 seconds as driver structures re-initialize. Subsequent wake cycles settle down to 4 to 7 seconds, while sleep execution requires 3 to 6 seconds. Furthermore, while single-node tensor parallelism works out of the box on main, running checkpointing across hybrid topologies like DeepSeek-V4.1-Flash with DP4EP4 currently requires custom patches from the `aoshen02/vllm` fork and unmerged NCCL pull requests.

Key features like locked host backups (vllm#72093), pinned staging buffers (vllm#67899), and strict NUMA node binding for the checkpoint executor (vllm#67900) remain open work in progress. Engineering leaders deploying RL co-location today need to evaluate whether their training loop cadence can absorb multi-second wake delays in exchange for peak micro-batch sizes.

## References

- [vLLM Sleep Now Gives the Trainer the Whole GPU, Leaving Just 3 MiB](https://vllm.ai/blog/2026-12-07-sleep-whole-gpu)
- [BoltOS Source Code Repository](https://github.com/adriantips/boltossource)
- [Pomar Language Specification and Design](https://bbodi.github.io/pomarlang/)