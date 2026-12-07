---
title: "A controlled study finds latent reasoning vectors collapse without their own loss"
dek: "Fine-tuning GPT-2 on synthetic arithmetic, the authors report 99 per cent accuracy when every latent gets a training signal, and silent failure when it does not."
channel: "ml"
research: true
publishedAt: "2026-12-08T01:15:00+05:30"
readingTime: 3
tags: ["latent-reasoning", "representation-collapse", "arxiv", "research"]
sources:
  - title: "When Continuous Latent Reasoning Fails: A Controlled Study of Representation Collapse"
    url: "https://arxiv.org/abs/2612.06444"
    publisher: "arXiv"
    published: "2026-12-03"
timeline: []
claimsChecked: 0
lead: false
draft: false
paper:
  title: "When Continuous Latent Reasoning Fails: A Controlled Study of Representation Collapse"
  venue: "IEEE BigData 2026"
  id: "arXiv:2612.06444"
  url: "https://arxiv.org/abs/2612.06444"
---

A preprint submitted to arXiv on 3 December finds that continuous latent reasoning works only when each latent vector receives its own training signal. The paper is by Khashayar Alavi, Moritz Lange and Rafet Sifa. It appeared in the arXiv computation and language listings on 7 December, and the comments field lists IEEE BigData 2026.

The setting is a model that feeds a continuous vector, such as its last hidden state, back as its next input instead of generating a reasoning token. That avoids the cost of chain-of-thought text. The question the paper asks is whether the vector carries anything.

## Four ways a latent can collapse

The authors organise continuous reasoning methods by strategy, separating compression, superposition and recurrence, and by architecture and training stage. They then define four modes in which latent vectors can collapse, and test their predictions.

The study is deliberately small: GPT-2 with 124 million parameters, fine-tuned on synthetic arithmetic problems of four and six steps. A controlled setting with generated problems and a model that size can isolate one variable at a time, which a frontier model cannot.

## The result that held

Compression with a loss on every latent keeps 99 per cent accuracy on four-step problems and runs up to 3.2 times faster than chain-of-thought. Without that loss, compression and recurrence through a learned projection collapse. The model ignores its latents and does no better than with pause tokens, which carry no input-specific content.

That is the paper's central claim, and it is stated as a condition rather than a tuning detail. The training signal on each latent is what makes the vector mean something. Remove it and the architecture still runs; the accuracy simply falls back to what a model with no extra computation achieves.

## Recurrence learns slowly

Recurrence on raw hidden states learns to use its latents only slowly. With four times the training it reaches 61 per cent on four-step problems, but only 35 per cent on six-step problems.

That pair of numbers is the useful one for anyone reading a claim about recurrence. A method that passes at four steps has not thereby been shown to work at six, and the drop is large enough that extrapolating further would be unsafe.

## Superposition is not collapse

Under superposition, which feeds back a weighted mix of token embeddings, the latents become more similar. The authors attribute that similarity to averaging, which keeps the direction that all embeddings share. It is not collapse.

The distinction matters because vector similarity is the easy thing to measure and here it would have produced the wrong diagnosis. Two latents that look alike because they share a common mean are not the same failure as latents that have stopped carrying input-specific information.

## The failure is detectable

Simple statistics over a batch of latents, which need no labels, detect a collapsed model. That is the practical contribution. A collapsed run can be caught without a held-out accuracy set, provided someone looks at the latents rather than the outputs.

The paper's framing is that the failure is invisible from outside. A collapsed model still produces transcripts, still returns answers, and still scores whatever an unprobed evaluation scores. The probe is what separates a method that reasons in latent space from one that has quietly stopped.

## What the study does not cover

The paper does not test models larger than 124 million parameters. It does not use natural-language reasoning tasks. It does not show that the label-free detection statistics hold at production scale. The authors state those limits, and they bound what the result can be used for.

What remains is a design rule with a test attached: budget a loss for each latent, then probe the latents rather than trusting the output. Whether the rule survives at a scale where latent reasoning would actually save money is the open question.
