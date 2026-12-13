---
title: "Thinking Machines released Inkling 2 Mini Base with no benchmarks and no chat template"
dek: "The Apache 2.0 checkpoint carries 26.4 billion parameters, about 20GB of weights, a pruned mixture-of-experts and no safety post-training."
channel: "llm"
research: false
publishedAt: "2026-12-13T22:20:00+05:30"
readingTime: 3
tags: ["thinking-machines", "open-weights", "mixture-of-experts", "base-model"]
sources:
  - title: "Inkling 2 Mini Base"
    url: "https://thinkingmachines.ai/news/inkling-2-mini-base"
    publisher: "Thinking Machines Lab"
    published: "2026-12-11"
  - title: "Inkling 2 Mini Base model card"
    url: "https://thinkingmachines.ai/model-card/inkling-2-mini-base"
    publisher: "Thinking Machines Lab"
    published: "2026-12-11"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

Thinking Machines Lab released Inkling 2 Mini Base on 11 December 2026. It is the base checkpoint from which the company's Inkling 2 Mini assistant was post-trained, published under an Apache 2.0 licence on Hugging Face and on the lab's Tinker platform.

The model has 26.4 billion total parameters. It is a 24-layer decoder-only transformer with sparse mixture-of-experts feed-forward layers. The middle 12 layers run three times with shared weights, which gives 48 layer applications per token out of 24 layers of stored weights. In each layer, each token is routed to 8 of 128 experts.

## Twenty-four layers, forty-eight applications

Attention is a hybrid of local and global layers, and a vision transformer encodes images into the same hidden space as text. The model accepts text and images and returns text. It was trained with a context window of up to 512,000 tokens.

The looping is the unusual part. Reusing the middle block three times buys depth without storing more weights, and the lab's own accounting makes the trade visible: 48 applications from 24 layers, with 8 of 128 experts active per token per layer.

## Active parameters climb with each pass

Active parameters are 3.4 billion per token on a single pass and rise to 5.4 billion across the three passes, because each extra pass adds about 1 billion. Against 26.4 billion stored, that works out to about 4.9 total parameters for every parameter active on a token. The model is sparse in the ordinary mixture-of-experts way and looped on top of it.

## Pruned, then healed from a teacher

After initial pretraining, the lab pruned two-thirds of the model's experts and recovered the lost capacity in a healing phase, distilling from a larger internal base model. Inkling 2 Mini Base is the checkpoint at the end of that healing phase, which the lab states plainly: its token probability distribution partly reflects the teacher model rather than only the pretraining data.

That matters for anyone planning to compare it with a model trained from scratch on the same data. A comparison would measure the teacher's contribution along with the pretraining corpus.

## One file, about twenty gigabytes

The checkpoint ships as a single file of about 20GB in mixed NVFP4 and MXFP8 precisions. Thinking Machines supports it on one NVIDIA DGX Spark and recommends 32GB or more of video memory on other hardware, with SGLang, vLLM or Hugging Face as the serving framework.

## No chat template, no safety training

The release has no chat template and no safety post-training. It continues prompts rather than following instructions, and Thinking Machines says it should not be deployed directly to end users. The company publishes no standalone benchmark suite for the model, so the usual table of scores does not exist.

A base checkpoint without a chat template is not an assistant. What the lab says it is: a starting point for work on the layer between pretraining and a finished product.

## What the release is for

Thinking Machines says the checkpoint is intended for research on how character training shapes the personas models adopt, and for controlled experiments on midtraining and post-training methods. Tinker supports raw completion sampling through the completions endpoint and LoRA fine-tuning on the base checkpoint.

That combination, weights plus a fine-tuning endpoint, is the part with a practical edge. A lab that wants to test how a persona forms during post-training can now start from the same checkpoint the company used for its own assistant, under an Apache 2.0 licence.

The next thing to watch is whether Thinking Machines publishes evaluations of the assistant built on top of this checkpoint, since none accompany the base model. Until then the architecture and the file size are the whole public record.
