---
title: "SieveTok preprint claims exact GPU tokenisation at 42 to 71 billion tokens per second"
dek: "The authors report throughput and latency gains across seven GPU models, but do not test model accuracy or downstream task quality."
channel: "ml"
research: true
paper:
  title: "SieveTok: Stateless, Exact GPU Tokenization for Batch and Online Workloads"
  venue: "arXiv"
  id: "arXiv:2612.28884"
  url: "https://arxiv.org/abs/2612.28884"
publishedAt: "2026-12-20T20:00:00+05:30"
readingTime: 3
tags: ["tokenisation", "gpu", "inference", "research"]
sources:
  - title: "SieveTok: Stateless, Exact GPU Tokenization for Batch and Online Workloads"
    url: "https://arxiv.org/abs/2612.28884"
    publisher: "arXiv"
    published: "2026-12-17"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

On 17 December 2026, Zhenyu Zhang and Zhichao Cao submitted an arXiv preprint titled SieveTok: Stateless, Exact GPU Tokenization for Batch and Online Workloads. The paper is 23 pages with 10 figures and 11 tables, listed primarily under Distributed, Parallel, and Cluster Computing with cross-lists in Computation and Language, Machine Learning and Performance.

## Exactness is a systems requirement

The authors write that tokenisation maps UTF-8 text to the token IDs consumed by LLM systems, from corpus pipelines to prefix-aware routers, token-indexed KV caches and long-context prefill. Because routers and KV caches hash these IDs, they say a tokenizer must be bit-for-bit exact, sustain corpus-scale throughput and encode megabyte prompts quickly.

Existing fast CPU engines, according to the paper, saturate host memory channels, keep unbounded per-worker caches and take milliseconds on megabyte prompts. Prior GPU tokenizers either alter regex splitting or run slower than CPUs.

## Two observations drive the design

SieveTok is described in the abstract as a stateless, bit-for-bit exact GPU tokenizer serving bulk batches and low-latency requests side by side. Its design rests on two observations. Over 90% of regex-split pieces are already single vocabulary tokens found in one lookup. Skipping merges then lets a GPU tokenise text three times faster than PCIe can feed it, which the authors say leaves two-thirds of the GPU's streaming multiprocessors free for online requests.

To use that headroom, SieveTok splits text with bit-parallel regex masks and resolves hits in one offline-verified L2 lookup. It deduplicates misses per batch for length-grouped warp merges, and assigns feed-idle streaming multiprocessors to request lanes isolated across SMs, work queues and copy engines.

## Reported throughput and latency

The paper says SieveTok matches plain-text reference IDs bit-for-bit across six BPE families. Its kernels are reported to exceed 100 GB/s on modern GPUs, which the authors describe as 13.5 to 19.5 times faster than the prior exact GPU kernel across seven GPU models. They report sub-millisecond median latency up to 1 MiB prompts.

## Batch and online requests share one GPU

An eight-GPU server is reported to deliver 195 to 326 GB/s host-to-host, which the paper equates to 42 to 71 billion tokens per second and 8.1 to 13.5 times a 128-core CPU node. Isolated request lanes on one GPU are reported to serve about 40,000 4 KiB requests per second at sub-millisecond p99 latency beside a full-rate batch stream. These are the authors' reported figures, not independent measurements.

## What the measurements cover

The measurements cover plain-text tokenisation, six BPE families, seven GPU models, an eight-GPU server and one GPU serving batch and online work together. The reported comparisons are against the prior exact GPU kernel and a 128-core CPU node. Nothing in the abstract extends those results to model accuracy or downstream tasks.

## Model quality is not measured

The abstract reports throughput, latency, bit-for-bit ID matching and comparative speed results. It does not report model training runs, model accuracy or downstream task quality for systems built on these token IDs. It also does not claim that evaluation of tokens from prompts with non-plain-text features is complete.

That boundary matters for how the result can be used: it is a claim about an infrastructure step, not evidence that models built on those token IDs perform better. A reader weighing adoption would have to test non-plain-text inputs separately, because the paper does not close that gap.

## Non-plain-text prompts remain open

The authors frame exact tokenisation as a requirement for routers, caches and prefill pipelines, where a changed ID can change a lookup. SieveTok's reported results address the plain-text case across six BPE families. The paper leaves open evaluation of tokens from prompts with non-plain-text features, and its speed comparisons come from the authors' own runs.

Whether the kernels reproduce outside those runs is the next test. For now the result is confined to tokenisation throughput and exact IDs, not to model quality.
