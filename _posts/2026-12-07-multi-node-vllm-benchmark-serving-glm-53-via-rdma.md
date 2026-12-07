---
title: "Multi-Node vLLM Benchmark: Serving GLM-5.3 via RDMA"
description: "A practical teardown of serving GLM-5.3 NVFP4 across DGX Stations using vLLM, Tensor Parallelism, and ConnectX-8 RDMA under concurrent load."
categories: ["Engineering", "AI/ML"]
tags: ["vllm", "llm-serving", "rdma", "dgx", "gpu-clusters", "distributed-systems"]
labels: ["llm-serving", "caching", "distributed-systems-theory"]
---
When frontier Mixture-of-Experts (MoE) models outgrow single-GPU VRAM capacities, platform teams must scale horizontally across physical chassis over high-speed networks. The NVIDIA GLM-5.3 NVFP4 checkpoint illustrates this hardware boundary clearly. With 753 billion total parameters and 40 billion parameters activated per token, the quantized model footprint demands approximately 464 GB of GPU memory.

A single NVIDIA GB300 GPU provides 252 GB of HBM3e capacity. The math leaves no room for ambiguity. A single accelerator cannot host the model weights, let alone allocate memory for dynamic key-value (KV) caches. Enabling CPU weight offloading lowers hardware requirements, but generation speeds drop to unusable levels over PCIe buses. Running low-latency production inference without offloading forces us to partition the model across multiple nodes over interconnects like ConnectX-8 RDMA.

## Multi-Node Topology and Tensor Parallelism

To bridge the VRAM gap without sacrificing throughput, the deployment links two DGX Stations using ConnectX-8 RDMA, running vLLM with Tensor Parallelism set to two (TP=2) across both nodes with CPU weight offload turned off. As detailed in the [NVIDIA technical breakdown](https://developer.nvidia.com/blog/when-one-gpu-isnt-enough-serving-glm-5-3-across-two-nvidia-dgx-stations-with-vllm/), each GB300 GPU holds and computes roughly half the weights.

Under TP=2, tensor operations for every attention layer and Feed-Forward Network block split evenly across the two nodes. Both DGX Stations calculate their respective shard of every token in parallel. Station A hosts the primary OpenAI-compatible API endpoint, masking the multi-chassis distribution from downstream applications.

Building reliable low-level infrastructure requires balancing hardware limits against software overhead. Projects like [BoltOS](https://github.com/adriantips/boltossource) show how bare-metal system architecture requires tight coordination between drivers and execution paths to prevent software overhead from bottlenecking hardware capabilities. In distributed model serving, vLLM handles orchestration across the network fabric by pairing tensor parallelism with runtime memory optimizations including multi-token prediction, FP8 KV-caching, and prefix caching.

Quantizing the KV-cache to FP8 cuts context memory footprints in half compared to standard FP16 allocation. Prefix caching reuses attention states across common system prompts and long context histories, which helps coding workloads where repetitive project structures appear across requests. Multi-token prediction outputs multiple candidate tokens per pass, amortizing fixed per-step generation overhead across parallel streams.

## AIPerf Benchmarking: The Concurrency Tipping Point

Running tensor parallelism across separate physical chassis introduces non-trivial network synchronization costs. Every single transformer layer requires all-reduce communication over the ConnectX-8 RDMA link so both GPUs can exchange partial activations before starting the next layer.

Benchmarking this multi-node environment using AIPerf on the SPEED-Bench Coding dataset demonstrates the performance limits of cross-node synchronization under real-world request volume.

At concurrency 16, the cluster reaches its peak aggregate output throughput of 607.8 tokens per second. The balance of FP8 KV-cache storage, prompt prefix hit rates, and low-latency RDMA transfers keeps the generation pipeline fed without stalling.

Pushing concurrency higher changes the performance profile completely. At concurrency 32, total system throughput collapses from 607.8 down to 385.0 tokens per second. Average request latency spikes sharply to 453.5 seconds.

This throughput degradation stems from several overlapping hardware and scheduling bottlenecks.

First, memory bus pressure increases under concurrency. Even with FP8 KV-caching, maintaining active sequence states for 32 long-context code generation requests consumes available HBM3e capacity rapidly, forcing higher memory bandwidth contention during decode steps.

Second, cross-node synchronization barriers amplify tail latency. In a TP=2 configuration across an external network, every layer execution must wait for the slower GPU to complete its computation and transfer its activation tensor across RDMA. As prompt lengths scale and memory bandwidth saturates, slight execution variances turn into multi-second network sync stalls.

Third, internal queueing backpressure compounds latency rapidly. When token throughput degrades, pending requests sit waiting in the vLLM scheduler queue. The execution loop spends more time managing context memory pressure than generating tokens, creating a queueing bottleneck that degrades overall throughput by nearly 37%.

## Production Engineering Trade-offs

Scaling multi-node vLLM deployments requires treating network topology and concurrency limits as primary architectural constraints. Simply allowing clients to submit unlimited concurrent requests against a multi-node endpoint degrades performance for all users.

Engineering teams deploying MoE models across physical chassis should apply three specific constraints:

Set strict admission boundaries. For this two-station setup, capping batch concurrency around 16 yields optimal token delivery. Operating past this knee in the curve degrades total system output while causing request latency to explode.

Quantize context memory aggressively. FP8 KV-caching is essential for maintaining buffer space across concurrent streams. Leaving KV-caches in full FP16 resolution exhausts HBM3e capacity early, forcing premature context swapping.

Evaluate alternative parallelism strategies. While Tensor Parallelism (TP=2) effectively addresses VRAM constraints, running all-reduce steps across external network links for every layer introduces latency overhead. For larger cluster topologies, combining Pipeline Parallelism (PP) or Expert Parallelism (EP) with TP can reduce network synchronization frequency during token generation steps.

As frontier architectures continue expanding parameter counts beyond what single chassis designs can hold, multi-node serving over RDMA will become standard practice. The core challenge is managing interconnect latency and queueing bottlenecks when pushing hardware past its concurrency limits.

## Further reading

- [NVIDIA Technical Blog: Serving GLM-5.3 Across Two DGX Stations](https://developer.nvidia.com/blog/when-one-gpu-isnt-enough-serving-glm-5-3-across-two-nvidia-dgx-stations-with-vllm/)
- [BoltOS Source Code Repository](https://github.com/adriantips/boltossource)