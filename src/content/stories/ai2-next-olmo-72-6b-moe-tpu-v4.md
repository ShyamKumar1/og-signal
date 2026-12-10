---
title: "Ai2 trained its next Olmo on 3,072 TPU v4 chips in 17.8 days"
dek: "The 72.6 billion parameter mixture-of-experts model ran on a single Cloud TPU v4 slice, and Ai2 says it matches Olmo 3 32B on roughly 70 per cent less compute."
channel: "llm"
research: false
publishedAt: "2026-12-10T22:30:00+05:30"
readingTime: 3
tags: ["ai2", "olmo", "mixture-of-experts", "tpu"]
sources:
  - title: "Training the next Olmo with Google Cloud TPUs"
    url: "https://allenai.org/blog/google-cloud-neurips"
    publisher: "Ai2"
    published: "2026-12-10"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

## An early look at NeurIPS

Ai2 shared an early look at the next version of Olmo at NeurIPS 2026 in Atlanta, in collaboration with Google Cloud. The presentation was at Google's booth, number 316, on 10 December 2026 at 10:00am Eastern time. It was a preview, not a release.

What Ai2 showed was a training run and its numbers. The model itself is not finished, and the benchmarks that would let anyone outside the lab judge it have not been published.

## 72.6 billion parameters, 4.1 billion active

The model is a mixture-of-experts model with 72.6 billion total parameters and 4.1 billion active per token. About 5.6 per cent of the model is active on any given token, from 4.1 divided by 72.6.

Each mixture-of-experts layer routes a token to 8 of its 256 routed experts, plus a shared expert that processes every token. The sparsity holds the active parameter count at 4.1 billion.

## A single slice, 14 trillion tokens, 17.8 days

Ai2 pretrained the model on 14 trillion tokens in 17.8 days using a single slice of 3,072 Cloud TPU v4 chips. That works out at about 786.5 billion tokens a day.

Of 422 wall-clock hours, 406.5 hours went to training steps, 7.0 hours to checkpointing and evaluation and 8.4 hours to recovery from unplanned restarts. Training steps accounted for 96.3 per cent of the run, which is a high number and, read the other way, a small amount of lost time.

Peak model FLOPs utilisation rose from 12 per cent in early October to about 30 per cent on the final pretraining run.

## The parts that are not standard

Every eighth layer uses full attention. The remaining layers use Kimi Delta Attention, a form of linear attention that keeps a fixed-size summary of earlier tokens.

Ai2 converted checkpoints between its PyTorch-based Olmo-core trainer and Google Cloud's MaxText trainer and found matching loss curves and evaluation results before scaling up. The check came before the run, not after it.

## A routing change six days in

Six days into pretraining Ai2 changed its routing strategy. The expert pool for each token was selected only from text the model had already seen. The change followed the team's finding that document-level expert selection hurt performance on early tokens and short documents.

A mid-run correction of that kind is worth noting. It means the configuration that produced these numbers was not fixed before the job started.

## Parity on less compute, by Ai2's account

In preliminary evaluations the model performed on par with or better than Olmo 3 32B while using roughly 70 per cent less training compute, according to Ai2. Those are Ai2's own numbers, from preliminary evaluations. Full benchmark results have not been published.

Ai2 designed the architecture, built the Dolma training data and developed the training recipe and evaluations. Google Cloud supplied the TPU capacity and collaborated on hardware-aware architecture co-design, including ablations on expert granularity and the 7:1 hybrid attention ratio.

> Iz Beltagy, director of AI research at Ai2, said: "Our goal with Olmo has always been to democratize understanding of how language models are built, and allow the community to develop new approaches of their own."

## What is still missing

Pretraining finished on 18 November 2026. Mid-training and supervised fine-tuning ran on the same TPU slice, and reinforcement learning is now underway. Ai2 is targeting an early 2027 release.

The company has not published full benchmark results, context window or serving costs. Researchers can request early access to checkpoints for noncommercial research. Every Olmo release since February 2024 has included its weights, training data and code, according to Ai2.

A 72.6 billion parameter model that activates 4.1 billion parameters per token should be cheaper to serve than its total size suggests. Serving costs are the number that will decide whether the sparsity pays off outside the lab.
