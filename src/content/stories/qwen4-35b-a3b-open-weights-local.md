---
title: "Alibaba publishes Qwen4-35B-A3B weights under Apache 2.0 with a 1M-token window"
dek: "The first open-weight Qwen4 model is a 35B mixture of experts with 3.8B active parameters, and vLLM had serving support ready the same day."
channel: "llm"
research: false
publishedAt: "2026-12-04T14:15:00+05:30"
readingTime: 3
tags: ["qwen", "open-weights", "mixture-of-experts", "inference"]
sources:
  - title: "Welcome Qwen 4: Cutting-edge intelligence on-device"
    url: "https://huggingface.co/blog/qwen4"
    publisher: "Hugging Face"
    published: "2026-12-04"
  - title: "Qwen/Qwen4-35B-A3B model card"
    url: "https://huggingface.co/Qwen/Qwen4-35B-A3B"
    publisher: "Alibaba Qwen Team on Hugging Face"
    published: "2026-12-04"
  - title: "Qwen4-35B-A3B on vLLM: Day-0 Support"
    url: "https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b"
    publisher: "vLLM Team and Inferact"
    published: "2026-12-04"
timeline: []
claimsChecked: 0
lead: true
draft: false
---

The Alibaba Qwen Team published Qwen4-35B-A3B on Hugging Face on 4 December 2026 under the Apache-2.0 licence. It is the first model in the Qwen4 series with downloadable weights. Qwen4-Max, released in November, stayed closed.

The release post describes a natively multimodal mixture of experts with about 35B main parameters, about 3.8B active per token and about 20.5B in per-layer n-gram embedding parameters, for roughly 56B in total. It accepts text, image and video, and returns text. The native context window is 1,048,576 tokens.

## The decoder repeats a four-layer block

The text decoder has 40 layers, arranged as ten repeats of a four-layer block: three Gated DeltaNet layers, which update a fixed-size memory state, followed by one Qwen Sparse Attention layer.

The sparse attention indexer groups tokens in blocks of four and averages their keys. Each query selects up to 512 blocks, which gives up to 2,048 selected tokens plus any tokens in the last unfinished block. Each token also carries four residual streams of its 2,048-dimensional embedding, and learned gates mix those streams before each attention or expert block and scale the shared output back into each stream.

Routing goes through 256 experts, of which eight are selected per token alongside one shared expert.

## Only ten layers keep a KV cache

Because one layer in each four-layer block is sparse attention, ten of the 40 layers keep a KV cache. vLLM stores that cache in NVFP4 and reports 8 GiB for a 1M-token context, against 80 GiB if all 40 layers used BF16 full attention. The reduction is tenfold.

The second memory decision is about the embedding table. vLLM keeps the 20.5B n-gram table in pinned host memory rather than GPU memory, which is what allows the model and a 1M-token context to fit on a single GPU. The FP8 checkpoint is 39.7 GB plus a 20.5 GB n-gram table. The BF16 checkpoint is 72.7 GB plus 41 GB.

## One B300 returns 514 tokens per second

vLLM reports 514 output tokens per second for a single request on one B300 GPU using the FP8 checkpoint, on SPEED-Bench prompts at temperature 1.0, top-p 0.95 and top-k 20. It reports that 2.25 of three drafted tokens were accepted per step on average. Both figures come from the serving vendor rather than an independent run.

The same post lists day-0 support for NVIDIA Blackwell and Hopper, AMD MI350X and MI355X, and Alibaba T-Head Zhenwu PPUs.

## Serving support arrived with the weights

Hugging Face said it worked with the Qwen team on day-0 support in transformers, llama.cpp, the Llama App, vLLM, SGLang, TRL, MLX, Inference Providers and Inference Endpoints. Checkpoints ship in BF16, FP8, OMLX and GGUF. The model exposes reasoning effort levels named xhigh, high, low and off.

That combination is unusual for a model of this size. A release that lands in a training framework, a local runtime and a hosted endpoint on the same day asks less of the teams that want to try it. For an outfit already running SGLang or llama.cpp, the cost of a first evaluation is a download and a config change.

## The benchmarks come from the model card

The Qwen team published its benchmarks in the model card. Hugging Face reports the model as comparable to the larger Qwen3.8-Flash-Next, or better on some tasks. Neither is an independent evaluation.

The comparison also cuts in one direction only. A 35B model that matches a larger one is a good result for the 35B model; it says nothing about where the larger model still leads.

## The context claim is the one to test

A 1,048,576-token window is a specification, and the serving numbers above are measured on SPEED-Bench prompts, not on a million tokens of input. What the sparse attention indexer costs at that length is not something the published serving figures measure.

Independent runs at the full context are the next thing to watch. So is whether the 8 GiB cache figure holds in serving stacks other than the one that published it.
