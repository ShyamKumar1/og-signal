---
title: "A 1.1 billion token top-up converts a pretrained LLM to diffusion"
dek: "SC-dLLM reports 63.89 overall for its 7B conversion and 1.27 times the throughput of Fast-dLLM v2 on HumanEval Plus, without stating a training cost."
channel: "ml"
research: true
publishedAt: "2026-12-11T14:20:00+05:30"
readingTime: 3
tags: ["diffusion-llm", "efficiency", "code-generation", "arxiv"]
sources:
  - title: "Into the Continuum: Efficient Semi-Continuous Diffusion LLMs"
    url: "https://arxiv.org/abs/2612.16310"
    publisher: "arXiv"
    published: "2026-12-10"
paper:
  title: "Into the Continuum: Efficient Semi-Continuous Diffusion LLMs"
  venue: "arXiv preprint"
  id: "arXiv:2612.16310"
  url: "https://arxiv.org/abs/2612.16310"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

A preprint submitted to arXiv on 10 December 2026 describes a way to convert an already-trained autoregressive language model into a blockwise diffusion model for about 1.1 billion additional training tokens. The paper is titled Into the Continuum: Efficient Semi-Continuous Diffusion LLMs, and its authors are Xinyang Zhou, Zigeng Chen, Qi Li and Xinchao Wang.

The authors call SC-dLLM the first low-data conversion of pretrained autoregressive language models to blockwise continuous-state generation. The claim rests on the token budget: 1.1 billion tokens, which the paper puts at about one forty-first of the OpenWebText training budget used by ELF, an earlier diffusion language model.

## One predictor for masks, states and context

The method combines joint endpoint reconstruction with interior denoising so that a single predictor handles masked inputs, continuous states and clean-token context. Each block starts from discrete masks, unresolved predictions are refined through stochastic continuous states, and confident predictions are committed to discrete tokens.

The semi-continuous part is the middle step. A block does not have to stay fully discrete or go fully continuous; positions the model is unsure about can sit in a continuous state while the rest are already fixed tokens, and the same network scores both. That is what lets the authors start from autoregressive weights instead of paying for a fresh training run on the scale of ELF's 45.1 billion token OpenWebText budget.

## Scores on seven benchmarks

Across seven benchmarks covering code generation, mathematics, instruction following and knowledge-intensive question answering, the authors report overall scores of 46.8 for their 1.5B model and 63.89 for their 7B model. The gap between the two sizes is 17.09 points, and the paper reports no third size between them.

The authors say those scores beat the autoregressive models they started from, autoregressive fine-tuning controls, Fast-dLLM v2 and Fast-dLLM v2-FT. Beating the initialiser is the least surprising result in the paper, since the conversion adds training the initialiser never saw. Beating the fine-tuning controls is the claim that matters, because it separates the diffusion objective from the extra tokens.

## Two code benchmarks, two throughput numbers

On HumanEval Plus the 7B model beats Fast-dLLM v2 by 1.83 points at 1.27 times the throughput. On MBPP Plus the 7B model beats Fast-dLLM v2 by 8.47 points at 1.14 times the throughput. Both throughput figures were measured on those two benchmarks, and the paper's abstract reports them as the headline efficiency result.

Those are modest multiples. A 1.14 times figure on MBPP Plus is close enough to parity that serving infrastructure and batch size would matter as much as the sampling scheme, and the authors do not report wall-clock cost or training cost in the abstract, only the additional token budget.

## What the abstract does not compare against

The reported comparisons in the abstract are against the autoregressive initialisers, fine-tuning controls and two Fast-dLLM variants. No comparison against production autoregressive models from major labs appears in the abstract.

That leaves the central question open: whether a converted model at 7B is competitive with a strong autoregressive model of the same size that was trained normally, or only with a diffusion baseline that was itself constrained. The paper reports results for two model sizes and no others.

## Why the token budget is the point

Training a diffusion language model is expensive, and the paper's point of comparison is ELF, which worked from an OpenWebText budget of about 45.1 billion tokens. If a usable blockwise diffusion model can be had for 1.1 billion tokens of continued training on weights that already exist, then diffusion decoding becomes something a lab with a spare fine-tuning run can try rather than something that needs a pretraining campaign.

Whether the conversion preserves the base model's knowledge is the part the seven-benchmark average cannot answer. A model that scores 63.89 overall can still have lost long-tail facts the initialiser held, and the abstract reports no forgetting measurement.

## Code and checkpoints are published

The paper links code at github.com/xyangzhou/SC-dLLM and checkpoints at huggingface.co/xyangzhou/SC-dLLM, which puts the method within reach of anyone who wants to test the conversion on their own base model. The paper is listed under computation and language on arXiv and was submitted on 10 December 2026.

The next thing to watch is an independent run of the 7B checkpoint against a production autoregressive model of the same size on the same seven benchmarks, with the throughput measured on stated hardware. Until then the 1.27 times figure is a comparison between one diffusion model and another.
