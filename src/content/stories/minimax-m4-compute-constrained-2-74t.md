---
title: "MiniMax built a 2.74-trillion-parameter model for Huawei chips and has not released it"
dek: "The M4 technical report describes SSD-offloaded KV caches and a 1M-token context, but there is no licence and no download yet."
channel: "llm"
research: false
publishedAt: "2026-12-04T14:15:00+05:30"
readingTime: 3
tags: ["minimax", "mixture-of-experts", "huawei", "open-weights"]
sources:
  - title: "MiniMax-AI/MiniMax-M4 repository and technical report"
    url: "https://github.com/MiniMax-AI/MiniMax-M4"
    publisher: "MiniMax"
    published: "2026-12-03"
  - title: "MiniMax M4 technical report (PDF)"
    url: "https://github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf"
    publisher: "MiniMax"
    published: "2026-12-03"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

MiniMax published a GitHub repository and a technical report for MiniMax M4 on 3 December 2026. The repository says the weights will be released soon. No licence had been announced, and no weights were on Hugging Face at the time of publication.

The model is described as an open-weight, natively multimodal mixture of experts with 2.74 trillion total parameters, 66 billion active per token and a 1-million-token context window. The active share works out to about 2.4 per cent of the total: 66,000 divided by 2,740,000.

Two numbers carry the design. The first is 2.74 trillion, the size the model is built at. The second is 66 billion, what each token actually pays for. The distance between them is capacity that can be addressed without being active on any given step.

## The report is about compute, not scale

The report is titled "Scaling Intelligence Under Compute Constraints". It describes deep model-system co-design intended to raise compute utilisation across a broader range of accelerators. The frame is hardware supply, not data or parameter count, and the accelerator claims later in the document follow from it.

Read one way, that title describes the training run. Read another, it describes the deployment target, and the changes MiniMax lists serve both readings: an attention variant, a cache that leaves HBM, and a merge step that turns many specialists into one model.

## An attention variant and an SSD cache

M4 introduces MiniMax Sparse Attention 2 and MFlashKV. MiniMax says MFlashKV enables runtime KV caches to be offloaded directly to SSDs, which mitigates HBM capacity limits across hardware.

The claim is about capacity. A 1-million-token context is where KV cache growth usually decides whether a model fits on a given accelerator at all, so moving that cache out of HBM widens the set of machines the model can run on. MiniMax does not present the offload as a latency win.

## Specialists trained in parallel and merged by distillation

MiniMax says it scaled across multiple clusters to train specialised models in parallel with domain experts, then consolidated them into one model through multi-teacher on-policy distillation.

That description puts the parallelism in the training run rather than in the serving stack. Separate clusters train separate specialists, and the merge happens afterwards, through distillation from several teachers into one student. It is the kind of recipe that suits a company working within a fixed pool of accelerators, which is the constraint the report's title names.

## The Ascend comparison sets the target

On the Huawei Ascend 950DT accelerator, MiniMax says M4 achieves higher throughput and lower latency than many smaller open-weight models running on NVIDIA GB300.

That is a vendor comparison, and the two sides are not the same size: a 2.74-trillion-parameter model against what the report calls smaller open-weight models. Throughput per accelerator on a large model is a different measurement from throughput on a small one, and the claim is about the former.

## The capability claims are MiniMax's

The repository claims M4 advances the intelligence frontier of open-weight models on long-horizon coding and agentic tasks. Those are vendor claims from MiniMax's own technical report.

Long-horizon work is also where a 1-million-token window matters most, since the tasks that run for many steps are the ones that accumulate context. The connection between the two is MiniMax's argument.

## The 1M-token window is the load-bearing claim

A context window of 1 million tokens is a statement about what the model can accept. What it can use at that length is a separate property, and the mechanism MiniMax offers for it here is MFlashKV, which keeps the runtime cache out of HBM and on SSDs.

Capacity and speed are different questions. Offloading to flash widens the set of accelerators that can hold a long context; it does not, on its own, say what the model retrieves from the far end of that context or what the offload costs per token. Those are the figures a follow-up report would need.

## What you can use today

M4 is listed through MiniMax's own API, its M Plan subscription and its MiniMax Code product under the model identifier MiniMax-M4. Those three channels are live. The downloadable version, which the repository promises, is not.

Until the weights appear, M4 is an open-weight model by description. The report exists, the identifier resolves, the API answers, and the download does not.
