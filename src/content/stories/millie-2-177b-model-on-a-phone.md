---
title: "A 177 billion parameter model runs on a 12GB phone by streaming what it needs"
dek: "A single-author preprint reports 9.9 tokens per second over a million-token document on an iPhone 18 Pro, with no absolute scores and no comparison to other runtimes"
channel: "ml"
research: true
paper:
  title: "Millie 2: Streaming a 177-Billion-Parameter Language Model on Phones at Million-Token Context"
  venue: "arXiv preprint, cs.CL"
  id: "arXiv:2611.41874"
  url: "https://arxiv.org/abs/2611.41874"
publishedAt: "2026-12-02T01:15:00+05:30"
readingTime: 3
tags: ["research", "on-device", "inference", "phones"]
sources:
  - title: "Millie 2: Streaming a 177-Billion-Parameter Language Model on Phones at Million-Token Context"
    url: "https://arxiv.org/abs/2611.41874"
    publisher: "arXiv"
    published: "2026-11-30"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

The preprint Millie 2 was submitted to arXiv on 30 November 2026 by Ben Krause, in cs.CL with a cross-listing in cs.LG. It describes running a 177-billion-parameter language model with a million-token context on a phone with 12 GB of RAM.

## The memory problem in one number

At a million tokens, the model's compressed weights and attention data together occupy 69.5 GB. The phone has 12 GB. Nothing about the model fits, so the system does not try to hold it. It streams. The 69.5 GB is the compressed size of the weights and attention data, not a working set the system tries to fit.

On an iPhone 18 Pro the system generates 14.1 tokens per second at short context and 9.9 tokens per second when answering a question about a million-token document. That is the trade the paper makes: throughput for capability. The long-context case gives up about a third of the short-context rate. Those two figures are the only performance numbers the abstract gives.

## Choosing which experts to keep

The model streams weights by predicting which experts a layer will use and favouring experts whose weights are already in RAM. Prediction shapes the load rather than waiting on it, so a wrong guess costs bandwidth instead of stalling the layer behind a fetch.

The approach turns a capacity problem into a scheduling problem, which is the version of it a phone can solve. The predictor makes its choice before the memory system is asked for anything.

## Attention that prefers what is already loaded

For attention data the paper proposes Residency-Biased Attention. An earlier layer's state scores a compact index of the full history and gives a bonus to blocks whose keys and values are already resident. Missing blocks are fetched during earlier layers' compute, which hides the fetch behind work the phone is doing anyway.

The bonus is applied through a compact index of the full history rather than by re-reading that history.

## Recovering quality after compression

Compression usually costs accuracy. To recover it, the compressed weights are held fixed and their shared scales are trained under the same expert-selection constraints used on the phone. The author reports that the resulting model scores close to its parent across reasoning, coding, instruction-following and agentic benchmarks. Those are named as categories; no individual benchmark or score is given for either the model or its parent.

Training the scales under the deployment constraint is the part worth noting. The model is fitted to the expert selection it will meet on the phone, not to an unconstrained version of itself.

## The abstract withholds scores and comparisons

The abstract reports no absolute benchmark scores, no comparison with other on-device runtimes, and no measurements of energy, thermal behaviour or battery life. "Close to its parent" is a relative statement, and without the parent's numbers or a named second system it is hard to place.

The omissions matter for the claim that matters most on a phone. The weights and attention data live outside RAM and are brought in as the model runs. A throughput figure describes a steady state. Sustained behaviour over a long session, and what it does to the battery, are not reported.

The paper also evaluates browser and Android agents with inference running on the phones. Those are the workloads the design is aimed at: an agent that needs a long working context on a device that cannot hold the model behind it.

## Streaming moves the constraint to storage bandwidth

The interesting part is not the parameter count. It is the assumption that a phone should run a large model by streaming it, rather than run a small model that fits. If that holds, the constraint on on-device assistants stops being model size and becomes storage bandwidth.

The single-author, no-baseline shape of the evidence is the reason to wait for a second group to reproduce it. A 177-billion-parameter model answering questions about a million-token document on a 12 GB phone is a precise claim, and the measurement that would settle it is missing.
