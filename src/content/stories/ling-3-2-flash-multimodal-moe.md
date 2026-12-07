---
title: "InclusionAI releases a 560-billion-parameter multimodal model under the MIT licence"
dek: "Ling-3.2-flash activates 25 billion parameters per token, takes text, image and video, and reports 72.1 per cent on DeepSWE against 59.7 for its predecessor."
channel: "llm"
research: false
publishedAt: "2026-12-08T01:15:00+05:30"
readingTime: 3
tags: ["inclusionai", "mixture-of-experts", "multimodal", "open-weights"]
sources:
  - title: "inclusionAI/Ling-3.2-flash model card"
    url: "https://huggingface.co/inclusionAI/Ling-3.2-flash"
    publisher: "Hugging Face"
    published: "2026-12-07"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

InclusionAI published Ling-3.2-flash on Hugging Face on 7 December under the MIT licence. The weights are also on ModelScope.

The model is a native multimodal mixture-of-experts with 560 billion total parameters and 25 billion active per token. It accepts text, image and video inputs in a context window of up to 1 million tokens.

## The architecture in numbers

Hybrid-linear MoE with 63 KDA layers and 9 gated MLA layers in a 7:1 ratio, plus 4 dense layers. It has 512 routed experts with 1 shared expert, of which 8 are activated. Hidden size is 4,096. Vocabulary is 157,184 tokens.

The model card reports 572.57 billion parameters for the released checkpoint, slightly above the headline figure, in BF16, F32 and FP8 E4M3 tensor types. The difference between 560 billion and 572.57 billion is the sort of gap that shows up between a design target and a shipped file.

## A large model that activates a fraction of itself

Twenty-five billion active parameters against 560 billion total is the number that decides where this model can run. Each token routes through 8 of 512 routed experts, so the compute per token is much closer to a 25-billion-parameter dense model than to the full checkpoint. Memory still has to hold the whole thing.

The 1-million-token window and the video input point at the same kind of customer: one that wants to hand over a long recording, a scanned document set or a repository and get work back. InclusionAI describes the model as natively multimodal rather than a text model with an adapter bolted on, and the architecture is consistent with that description.

## Agentic engineering gains

On DeepSWE, the model solves 72.1 per cent of multi-step engineering tasks in existing codebases. Ling-3.1-flash-1019 solved 59.7 per cent, so the gain is 12.4 points.

On Terminal-Bench-Science 0.1 it completes 19.1 per cent of terminal-based scientific workflows, against a 4.3 per cent pass rate for the earlier model. That is about 4.4 times as many workflows completed, from a low base.

On GDP.pdf its all-pass rate on professional document tasks rises from 12.6 per cent to 24.8 per cent, roughly 1.97 times. The absolute figure is still under a quarter. A model that fails three document tasks in four is useful for triage and not for unattended work.

## Documents and briefs

It scores 92.1 on OmniDocBench 1.5, which InclusionAI says is the highest of the seven models in its comparison. On AA-Briefcase v1.1, where agents turn source files into spreadsheets, presentations and memos, it earns an Elo rating of 1,534 against 1,448 for GLM-5.3-Flash at maximum effort. An 86-point Elo gap is a real separation on that kind of scale, though it is measured on the task family the benchmark was built for.

Its score on the Artificial Analysis Intelligence Index v5.0.2 rises from 30 for the previous model to 33. That is a smaller move than the engineering benchmarks show, and the index is one number standing in for many capabilities.

## Serving it

Multi-token prediction is disabled by default during inference, although the checkpoint still carries the MTP weights. Turning it on is a configuration choice rather than a retraining job.

The recommended recipe for the full 1-million-token context uses YaRN with a factor of 4 on 8 GPUs of 141GB or 4 Blackwell nodes, served through SGLang or vLLM with the ling3 reasoning and tool-call parsers. That is a datacentre deployment, not a single workstation. The parsers are named in the card because tool calls and reasoning traces only parse correctly if the serving stack knows their format.

## What the numbers are worth

All benchmark figures are reported by InclusionAI and were not independently reproduced. The MIT licence, the published architecture and the serving recipe together give an outside team everything it needs to rerun the agentic benchmarks on its own harness.

That is the test this release invites, and it is the one that matters for a model whose headline gains are on engineering and document work rather than on chat. On those tasks a benchmark score is a claim about a workflow, and workflows are where vendor harnesses and customer harnesses diverge most.
