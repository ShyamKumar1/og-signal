---
title: "Basel's Basil 1B was trained from scratch on 89 billion tokens"
dek: "The one-billion-parameter diffusion language model reports a 49.71 per cent average across four benchmarks, which the lab says is level with Gemma-3-1B."
channel: "ml"
research: true
publishedAt: "2026-12-10T22:30:00+05:30"
readingTime: 3
tags: ["diffusion-models", "language-models", "research", "basel"]
sources:
  - title: "Basil 1B: An AI large language model from Basel for math and coding"
    url: "https://unibas.ch/en/News-Events/News/Uni-Research/Basil-1B-Basel-AI-Model-for-Math-Code-Diffusion-Reasoning-data-efficient.html"
    publisher: "University of Basel"
    published: "2026-12-10"
  - title: "Basil 1B"
    url: "https://basil.rhinelab.ai"
    publisher: "Rhine AI Lab, University of Basel"
    published: "2026-12-10"
paper:
  title: "Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training"
  url: "https://basil.rhinelab.ai"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

## A model trained from random weights

Researchers in the Rhine AI Lab at the University of Basel developed Basil 1B, a diffusion language model for reasoning, and announced it on 10 December 2026. It has 1,000,251,648 parameters and was trained from random weights, with no pretrained weights in its lineage.

That last detail is the one to hold on to. The compute figures therefore describe the whole model rather than an adaptation of an existing one.

## 1,900 GPU-hours and 89 billion tokens

It was trained from scratch on about 89 billion tokens in about 1,900 GPU-hours, at roughly 2.0 to 2.1 times 10 to the 21st power FLOPs. About 1,500 of those GPU-hours went to pretraining and fine-tuning on the 89 billion tokens, and about 410 to reinforcement learning.

The reinforcement learning share is not small. Roughly a fifth of the compute went to reinforcement learning rather than to the pretraining and fine-tuning that produced the base model.

## Scores on four benchmarks

On the full GSM8K, MATH-500, MBPP and HumanEval test sets the recommended FP8 checkpoint scores 71.6, 47.6, 37.0 and 42.7 per cent respectively. The unweighted average of those four figures is 49.71 per cent, which is the number the lab reports.

The spread matters as much as the average. The model is strongest on grade-school mathematics and weakest on short Python problems, so a single headline figure hides a range of about 35 points between its best and worst benchmark.

That configuration generates 1,185 tokens per second on a single NVIDIA H200 with batch size 1. A companion checkpoint, Basil 1B TSD, reaches 1,459 tokens per second at its fastest setting.

## How the diffusion loop works

The architecture has a 2-block prelude, a 5-block core reused up to four times and a 7-block coda, for 14 physical layers and 29 block executions per forward pass, with a block size of 32 tokens.

Basil generates text left to right in blocks of 32 tokens. Each block starts as random tokens, the model commits the position it is most confident about at every pass and re-predicts the rest. The 5-block core is the part reused up to four times; the prelude and the coda run once.

## The comparison, and its caveat

The lab says the average is level with Gemma-3-1B at 48.2 per cent, and that every model in its comparison was trained on at least 2 trillion tokens, at least 22 times more data than Basil. Two trillion divided by 89 billion is about 22.5, which is where that multiple comes from.

The reported scores are the lab's own measurements and have not been independently audited. The token counts for the comparison models are the lab's estimates rather than figures copied from other developers' training logs. Both caveats are stated in the lab's own material, and both matter: a data-efficiency claim depends entirely on knowing how much data the other models used.

## Weights and code, then partners

The team released the weights and inference code publicly, including on Hugging Face. The lab is looking for partners in pharmaceutical research, chemistry, finance and other fields to build specialised versions trained on each field's own data.

That request follows from the training cost. A model that trains in about 1,900 GPU-hours is small enough to rebuild on a domain's own data rather than adapt from a general-purpose base.

## What the benchmarks do not cover

The benchmarks cover grade-school mathematics, competition mathematics, short Python problems and function-level code generation. The lab's material does not report results on long-horizon agentic tasks, multilingual evaluation or safety testing.

So the claim on offer is narrow and specific: parity with models of similar size on four mathematics and coding tests, at a fraction of the training data. It is not a claim about general capability, and the missing evaluations are the ones that would test it.
