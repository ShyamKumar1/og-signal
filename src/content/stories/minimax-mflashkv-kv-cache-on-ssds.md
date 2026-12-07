---
title: "MiniMax moved its KV cache from HBM to NVMe SSDs and kept 99 per cent of throughput"
dek: "The MIT-licensed MFlashKV repository ships a kernel module that takes over an NVMe controller, and its timings depend on a model trained for it."
channel: "llm"
research: true
publishedAt: "2026-12-08T02:00:00+05:30"
readingTime: 4
tags: ["minimax", "kv-cache", "nvme", "sparse-attention"]
sources:
  - title: "MFlashKV: LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving"
    url: "https://github.com/MiniMax-AI/MFlashKV/blob/main/docs/MFlashKV-MiniMax.pdf"
    publisher: "MiniMax"
    published: "2026-12-06"
  - title: "MiniMax-AI/MFlashKV"
    url: "https://github.com/MiniMax-AI/MFlashKV"
    publisher: "GitHub"
    published: "2026-12-05"
  - title: "MiniMax Sparse Attention 2: Hardware-Efficient Long-Context Modeling at Frontier Scale"
    url: "https://arxiv.org/abs/2612.07395"
    publisher: "arXiv"
    published: "2026-12-04"
  - title: "MiniMax on X: MFlashKV, 39 per cent higher output throughput"
    url: "https://x.com/MiniMax_AI/status/2129781908368441380"
    publisher: "MiniMax"
    published: "2026-12-07"
  - title: "SemiAnalysis on X: M4 spent just 0.8 per cent of decode time waiting on reads"
    url: "https://x.com/SemiAnalysis_/status/2129754315351052398"
    publisher: "SemiAnalysis"
    published: "2026-12-07"
timeline: []
claimsChecked: 0
lead: true
draft: false
paper:
  title: "MFlashKV: LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving"
  venue: "MiniMax technical report"
  url: "https://github.com/MiniMax-AI/MFlashKV/blob/main/docs/MFlashKV-MiniMax.pdf"
---

## MiniMax put the repository on GitHub

MiniMax published MFlashKV on GitHub under the MIT licence. The repository was created on 5 December 2026 and the technical paper was added a day later. It ships a C++17 library and a kernel module named mflashkv_target.ko. The module runs on the SSD host, takes exclusive control of the selected NVMe controller, creates I/O queues for the initiator and exposes a control interface at /dev/mflashkv_target.

## The controller changes hands

Operators must first unmount the filesystems on that controller, disable swap and stop I/O to all its namespaces. Once the native nvme driver is unbound, Linux loses block-device access to those namespaces. MiniMax says the data survives: startup and shutdown reinitialise the controller and its in-memory queues without formatting or erasing the media. The README's write example overwrites the targeted blocks without going through the file system, and MiniMax asks that it be run on a dedicated, offline SSD whose contents can be lost.

## One selected block, one 4 KiB read

Each missing KV block costs exactly one 4 KiB SSD read. Keeping shared keys and values, aligning blocks to a page and compressing the index are what make one selected block equal one SSD read.

## Selection is trained, not predicted

MFlashKV is a model-storage co-design, and its central choice is to make the timing of KV selection a modelling decision rather than a prediction problem. A trained two-layer lookahead produces the selections attention actually consumes, so the system never corrects a wrong guess at the last moment. That creates separate windows for choosing blocks and fetching them. A cache planner shares one exact-LRU HBM pool per GPU across layers and requests, and warms it from the prefill selections, to bound misses in each fetch window.

## The index stays in memory

Compression keeps selection off the SSD. The index uses FP4 keys and a learned softmax pooling that folds four consecutive tokens into one pooled key, leaving 18 bytes per token and layer. Index storage per 16-token block falls from 4,096 bytes in FP16 to 288 bytes, a 14.2-fold reduction. The compressed index keys of active sessions stay resident in HBM, so block selection never reads the SSD.

## What the replay measured

The evaluation replays 429 DeepSWE agent sessions through MiniMax-M4, which the paper calls a 3-trillion-parameter-class production model: 51,225 requests with an average prompt of 114,400 tokens. At 768 concurrent sessions, where the cache still fits in HBM, MFlashKV reached 38,500 output tokens per second against 38,800 for all-HBM, at a median 14.2 ms per output token. At 1,152 sessions, where the cache overflows HBM, it reached 47,600 output tokens per second, and M4 spent 0.8 per cent of decode time waiting on reads. Under a cap of 25 ms median time per output token, the highest throughput measured was 53,800 output tokens per second, which MiniMax states is 1.39 times the all-HBM figure and the qualifying throughput of HiCache. Against Janus, which MiniMax calls a state-of-the-art speculative prefetching system, the paper reports 1.5 to 1.8 times the output throughput and 48 to 52 per cent lower latency per output token. These are vendor numbers.

## Cheaper capacity, and the conditions on it

The cost table gives HBM at about $220 per gigabyte, host DRAM at $10 to $34 per gigabyte and SSD at $1.25 per gigabyte, so SSD capacity costs roughly 176 times less per gigabyte. MiniMax's post on X on 7 December 2026 says that with its MSA2 optimisations only about 0.2 per cent of a long agent run goes into attention, that the KV cache still takes too much room, and that the replay gave 39 per cent higher output throughput than keeping the cache entirely in HBM. SemiAnalysis wrote the release up the same day and MiniMax quoted the post. That write-up notes that the extra room lets operators add SSDs to serve more long-running sessions on GPUs they already own.

The repository is the transport layer, not a complete serving stack. The lookahead comes from continued training of M4, so another model needs that adaptation before these timings hold. The MSA2 paper behind the attention design, arXiv 2612.07395, was submitted on 4 December 2026. Its abstract states that the Main Branch uses a shared-KV MQA with expanded query heads and larger head dimensions, and that the Index Branch scores blocks by a maximum over multi-head logits, compresses keys with a learned softmax pooling and runs a two-layer lookahead. In every attention layer of MiniMax-M4, it states, the design cuts per-token, per-layer KV cache by 4 times against MiniMax-M3 and reaches 4.48 times the FP8 prefill and 8.00 times the FP8 decoding sparse attention TFLOP/s of MSA. The next test is whether another model can inherit the lookahead without the same training.
