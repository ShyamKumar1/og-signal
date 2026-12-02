---
title: "A preprint splits RL mismatch into lag and engine error, then claims one fix"
dek: "GRACE refreshes the sampler only when the lag exceeds a budget and enables truncation when engine discrepancy grows, across nine reported settings."
channel: "ml"
research: true
publishedAt: "2026-12-02T14:40:00+05:30"
readingTime: 3
tags: ["reinforcement-learning", "training-inference-mismatch", "quantization", "preprint"]
paper:
  title: "Refresh or Reweight? Two Kinds of Training-Inference Mismatch in LLM Reinforcement Learning"
  venue: "arXiv"
  id: "2612.02058"
  url: "https://arxiv.org/abs/2612.02058"
sources:
  - title: "Refresh or Reweight? Two Kinds of Training-Inference Mismatch in LLM Reinforcement Learning"
    url: "https://arxiv.org/abs/2612.02058"
    publisher: "arXiv"
    published: "2026-12-01"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

A preprint submitted to arXiv on 1 December 2026 argues that the mismatch between a reinforcement learning trainer and the inference engine generating its rollouts is not one problem but two, and that treating them as one explains why the standard corrections keep trading one failure for another.

The paper is "Refresh or Reweight? Two Kinds of Training-Inference Mismatch in LLM Reinforcement Learning", arXiv:2612.02058, in cs.LG with cross-listing in cs.AI and cs.CL. Its authors are Runguo Li of the University of Illinois Urbana-Champaign, Dezhen Lu of the University of Tübingen and Lingxiang Gao of Swan College, Central South University of Forestry and Technology.

## The gap the trainer cannot see

Reinforcement learning for language models draws rollouts from an inference engine that runs older weights at lower precision than the trainer. Every update is therefore off-policy: the trainer is correcting a policy for actions that a different, staler, coarser model produced.

The engine is not a detail. It is the source of the data, and it drifts.

## Three fixes, three new failures

The authors walk through the existing corrections and argue each one repairs a failure and exposes another. Truncated importance sampling slows learning under quantized rollouts. Score centering over-sharpens the policy late in training. Trust regions on the lag need a second forward pass.

That catalogue is the paper's motivation. Each correction is aimed at a symptom, and the symptoms come from more than one cause.

## Lag is not the same as discrepancy

The split is the contribution. The paper separates the mismatch into a lag, which a weight refresh removes, and an engine discrepancy, which survives every refresh.

A refresh addresses the first. It does nothing for the second, which comes from the engine's own numerics.

## A bias floor set by the leak

The authors prove that every estimator with bounded importance weights has a bias floor set by the leak, which they define as the trainer's probability mass above the weight cap.

The proof is the part that travels beyond this method. If the bound is right, no amount of clever weighting removes the floor, and the only lever is to shrink the leak itself, either by refreshing or by moving the cap.

They show that the leak at a refresh and its growth afterwards separate the two kinds online, using the top-K log-probabilities the engine already returns.

The measurement uses data the engine already returns, so the diagnosis needs no extra forward pass.

## GRACE, and what it does per step

The resulting method, GRACE, centres every update, refreshes the sampler when the lag part of the leak exceeds a budget, and switches on truncation when the engine discrepancy grows.

Each of the three components answers one of the failures above. Centering handles the late-training sharpening. The budgeted refresh handles the lag, but only when the leak says it is needed. Truncation handles the quantized engine, but only while the discrepancy is large enough to require it.

## Nine settings, one winner

Across nine settings spanning stale, quantized and asynchronous FP8 and NVFP4 rollouts with Qwen3 models up to 8B parameters, the authors report GRACE is the only correction that attains the highest accuracy in every one.

The reported margins are specific. GRACE matches on-policy training with 7 to 9 times fewer refreshes under a stale sampler, improves on centered truncated importance sampling by up to 4.4 points under NVFP4 rollouts, and matches the lag-ratio trust region at 11 percent lower cost per step.

The paper is 17 pages with 7 figures and 13 tables, and the authors state that code will be released.

## What the results do not cover

The results cover models up to 8B parameters only, and the comparisons are the authors' own. No independent reproduction is reported in the preprint.

Every figure above is the authors' number, not a third-party measurement, and the settings are theirs to choose. The results stop at 8B parameters. Whether the margins hold at larger scale, or with other engine configurations, is not tested in the preprint.

The useful test is whether the leak-based refresh trigger still saves work on a model large enough that a refresh is costly, and whether the code release reproduces the nine-setting table.
