---
title: "A small head lets diffusion language models sample tokens jointly"
dek: "Joint Discrete Diffusion reaches matched quality in half the steps across four frozen backbones, its authors report, using a head of about 100k parameters."
channel: "ml"
research: true
paper:
  title: "Joint Discrete Diffusion"
  venue: "ICLR 2027"
  id: "arXiv:2612.29437"
  url: "https://arxiv.org/abs/2612.29437"
publishedAt: "2026-12-19T22:00:00+05:30"
readingTime: 3
tags: ["diffusion", "language-models", "paper", "iclr"]
sources:
  - title: "Joint Discrete Diffusion"
    url: "https://arxiv.org/abs/2612.29437"
    publisher: "arXiv"
    published: "2026-12-17"
  - title: "yhsure/joint-discrete-diffusion"
    url: "https://github.com/yhsure/joint-discrete-diffusion"
    publisher: "GitHub"
    published: "2026-12-18"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

A preprint submitted on 17 December 2026 adds a small linear-chain conditional random field head to frozen diffusion language models so that tokens in a denoising step are sampled jointly instead of independently. The paper, "Joint Discrete Diffusion", is by Andreas Bjerregaard and Ole Winther of the University of Copenhagen and the Technical University of Denmark. It is arXiv preprint 2612.29437, accepted at ICLR 2027, with code at github.com/yhsure/joint-discrete-diffusion.

## Why independent sampling breaks down

Discrete diffusion language models generate many tokens in parallel, but typically sample each token independently within a step. The authors say quality breaks down drastically at low step counts, motivating tractable models of the joint token distribution. They introduce joint discrete diffusion, or JoDD, which adds a small linear-chain conditional random field (CRF) head to a frozen diffusion backbone.

## How the head works

The CRF models the joint distribution over missing tokens with exact full-vocabulary normalization, marginalization and sampling. Two ideas make it work in practice, according to the authors: a low-rank contextual parameterization of the pairwise transitions that adds little overhead, and a reveal-all objective that scores all missing tokens at once.

Standard small-reveal ELBO training reveals neighbouring tokens together only rarely, so it weakly supervises token dependence. A pair of masked tokens is revealed together at rate r^2 when each token is revealed at rate r. The head adds only 72k to 135k parameters: 135,234 on iLLaDA, 118,338 on Dream, and 71,874 on SDLLM-MDLM and SDLLM-Duo at rank 16.

## Reported results across four backbones

Across four frozen backbones (iLLaDA, Dream, MDLM and Duo), the authors report that a single head of about 100k parameters outperforms native decoding in half the steps, at 1.9 times the throughput and matched token entropy. Figure 1 compares 16 steps against 32 for iLLaDA, Dream and MDLM, and 64 steps against 128 for Duo.

In human text-arena evaluations on iLLaDA, the authors report that reviewers strongly preferred JoDD over both a 1.7 times slower finetuned model and other joint approaches. A single cross-domain shared head extends these gains to math and code, matching finetuned accuracy roughly 1.2 times faster, according to the paper.

These results come from the authors' own experiments. The paper says JoDD outperforms Coupled Discrete Diffusion (CoDD) and tensor-train diffusion (TTD), and the authors formalize their theoretical results in Lean 4.

## What the evaluation covers

Evaluations use 256-token continuations from 1,024 held-out prompts with 32-token prefixes, at batch size 8. The paper studies frozen diffusion backbones; it does not fine-tune the backbones themselves. Human text-arena evaluations in the paper are reported on iLLaDA only.

## What the paper does not show

The evaluation is limited to 256-token continuations and the tested prompt setup, and human judging covers one model. The comparisons with a slower finetuned model and with other joint methods are the authors' own measurements rather than independent replications.

Whether the head helps fully finetuned backbones, or continuations longer than 256 tokens, is not tested in the paper. The results are a controlled comparison on four frozen backbones, not a demonstration that joint decoding scales to production serving or to the longest contexts that diffusion models can produce.
