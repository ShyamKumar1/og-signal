---
title: "KANRoute cuts mixture-of-experts energy by skipping experts on easy tokens"
dek: "A learned correction on a frozen router takes Qwen3-30B-A3B from 7.24 to 6.15 experts per token at the same perplexity cost, the authors report."
channel: "ml"
research: true
paper:
  title: "KANRoute: Learned Adaptive Expert Routing for Energy-Efficient Mixture-of-Experts Language Models"
  venue: "arXiv preprint"
  id: "arXiv:2612.06719"
  url: "https://arxiv.org/abs/2612.06719"
publishedAt: "2026-12-08T06:00:00+05:30"
readingTime: 3
tags: ["mixture-of-experts", "energy-efficiency", "arxiv", "inference"]
sources:
  - title: "KANRoute: Learned Adaptive Expert Routing for Energy-Efficient Mixture-of-Experts Language Models"
    url: "https://arxiv.org/abs/2612.06719"
    publisher: "arXiv"
    published: "2026-12-04"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

Walaa Amer and Fadi Kurdahi posted KANRoute to arXiv on 4 December 2026 as arXiv:2612.06719. The method adds a small Kolmogorov-Arnold Network layer to the frozen router of a pretrained mixture-of-experts model and learns a correction to the router scores. The effect is that top-p routing stops earlier on tokens that need fewer experts.

## A correction, not a retrain

Nothing in the base model moves. The selected experts keep their original weights, and the router itself stays frozen; only the added layer learns. A single threshold sets the trade-off between quality and computation at inference time.

That threshold is the whole control surface. An operator picks how much perplexity they are willing to spend and the router skips accordingly, with no fine-tuning of the model and no change to the expert checkpoints. Easy tokens take the shorter path through the experts; difficult ones keep more of the network. Whether that holds outside the models tested is not something the abstract addresses.

## 6.15 experts instead of 7.24

On Qwen3-30B-A3B, interpolated to a matched five per cent perplexity increase, KANRoute ran 6.15 of 8 experts per token against 7.24 for the best training-free baseline. That is 76.9 per cent of the experts the router can choose, against 90.5 per cent for the baseline.

The authors report that KANRoute saved the most decoding energy of all the methods tested at that operating point. The comparison is against training-free baselines, a class the abstract identifies by name.

## Jetson: 12 and 11.3 per cent

The embedded results come from an NVIDIA Jetson AGX Orin at about a two per cent perplexity increase. KANRoute saved 12.0 per cent of the energy per token on Qwen1.5-MoE-A2.7B and 11.3 per cent on OLMoE-1B-7B at batch size 1.

At batch size 8 the savings grew to 23.1 per cent and 13.4 per cent on the same two models. Bigger batches help, which is the opposite of what a latency-bound deployment might assume, and the abstract gives no explanation for the difference.

## A100: up to half the experts removed

On an NVIDIA A100 at a five per cent perplexity increase, KANRoute removed up to 23 per cent, 36 per cent and 50 per cent of the experts on Qwen3-30B-A3B, Gemma-4-26B-A4B and ERNIE-4.5-21B-A3B respectively. The same runs saved up to 13.6 per cent, 19.6 per cent and 32.0 per cent of the decoding energy per token on those three models.

The pattern is consistent: the model that shed the most experts also saved the most energy, and the ranking of the three models by expert reduction matches their ranking by energy saved. The numbers are the authors' own measurements on their own hardware.

## What the abstract does not report

The abstract reports results only as energy per token and expert count under stated perplexity budgets. It does not report wall-clock latency, throughput, or benchmark accuracy scores for the routed models. Energy per token is not the total energy of a serving run; the savings scale with how many tokens are decoded.

That gap matters for anyone reading the jetson figures as a deployment guide. Energy per token on a board is not the same as tokens per second, and a routing scheme that skips experts can save joules while adding a branch that costs time. The paper's own framing is energy, and on energy the case is made.

The other open question is the threshold itself. A fixed perplexity budget chosen in advance assumes the workload is known. Production traffic is not, and the abstract says nothing about how the correction behaves when the mix of easy and hard tokens shifts under it. Until those numbers appear, the result is a credible efficiency claim on three model families and two hardware platforms, and a prompt for someone else to measure the rest.
