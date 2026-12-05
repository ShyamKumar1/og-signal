---
title: "Anthropic publishes its loss curve to argue a loss limit would fail"
dek: "The note answers OpenAI's proposal for common limits and says a loss-based threshold would have blocked GPT-4.5 before o3."
channel: "ai"
research: false
publishedAt: "2026-12-05T06:00:00+05:30"
readingTime: 4
tags: ["anthropic", "openai", "ai-safety", "pretraining"]
sources:
  - title: "Measuring model capabilities for pacing the frontier"
    url: "https://www.anthropic.com/research/measuring-capabilities-pacing-frontier"
    publisher: "Anthropic"
    published: "2026-12-04"
  - title: "Perplexity and intelligence"
    url: "https://openai.com/index/perplexity-and-intelligence/"
    publisher: "OpenAI"
    published: "2026-11-22"
timeline: []
claimsChecked: 0
lead: true
draft: false
---

Anthropic published a research note on 4 December 2026 that places its pretraining loss curve beside OpenAI's and argues that a limit drawn on that curve would have blocked the wrong model. The note is titled 'Measuring model capabilities for pacing the frontier' and is written by co-founder and chief science officer Jared Kaplan.

## A reply to OpenAI's proposal

The note answers OpenAI chief scientist Jakub Pachocki, who published OpenAI's pretraining loss trend back to GPT-3.5 and proposed that labs adopt 'common limits' based on loss and other measurements. Under that proposal, no lab would cross a limit until its ability to understand and monitor AI behaviour had reached a particular milestone.

Kaplan wrote that labs rarely share this kind of data, called Pachocki's article a valuable contribution, and said he was responding in kind by sharing Anthropic's own curve. He added that the uncertainties around alignment leave little room for error.

> "we must avoid recursive self-improvement without human oversight"

## What pretraining loss measures

Kaplan defines pretraining loss, often expressed as perplexity, as a measure of how well a raw pretrained model compresses information in text. It does not depend on the reinforcement learning stage that follows. That distinction sits at the centre of his argument against writing a rule on loss alone.

## Three objections to a loss limit

He lists three drawbacks to using loss as the basis for a limit. It misses what reinforcement learning adds to capability. It is easy to game, or to Goodhart. And limiting pretraining loss would push labs to do more reinforcement learning instead.

The third point is about incentives.

## The model a loss limit would have stopped

On OpenAI's plot, GPT-4o and o1 appear as a single point at a loss of about 0.904. o3 sits just below at 0.902. Across that flat stretch, the AECI score moves from 127 for GPT-4o to 142.5 for o1 and 149 for o3. The 22-point gap between GPT-4o and o3 is about 17 per cent of the GPT-4o score.

GPT-4.5 breaks the ordering. It had a lower loss than o3, about 0.876 against 0.902, but an AECI score of 137 against 149. A limit based on loss would have blocked GPT-4.5 before it blocked o3, according to Kaplan.

Anthropic's own models show the same pattern. Claude 3.5, 3.6 and 3.7 Sonnet have near-identical pretraining losses but AECI scores of 130, 133 and 140.

## Why the two curves cannot be compared

Each lab measures loss on its own codebase, so the heights of the two curves cannot be compared directly. Even so, the two labs' best released models have stayed within about ten points of each other on the AECI.

Kaplan also cites METR's estimate that OpenAI's loss has been falling roughly 4 to 10 times faster since early 2026 without a comparable acceleration in ECI.

Loss is still a far better measure of capability than total training compute, Kaplan argues, because algorithmic progress has dominated the growth in model capabilities over the last few years. He notes that most of the Claude models Anthropic released in 2026, including models that pushed the frontier of capabilities, were trained with less compute than 1e26 FLOPs, and in many cases considerably less.

## Training choices that raise loss

Kaplan lists choices that could raise measured loss without weakening the final model: how the learning rate is brought down at the end of training, training on auxiliary losses or objectives other than cross-entropy, and distribution shifts in the evaluation data. A limit that reads loss alone would treat those models as worse when they are not.

## What Anthropic proposes instead

Anthropic's proposal is to track overall capability after training with something like the Epoch Capabilities Index. It also wants to measure directly whether models can evade monitors, through internal evasion evaluations, and to track how much AI is speeding up AI research and how far humans remain in the loop.

Kaplan writes that embedded evaluators with employee-like access to audit a developer's measures and commitments are one of the most critical things labs can do. He points to a proposal in Dario Amodei's essay 'We must pace the frontier, part 2', in which AI companies would not use frontier-advancing internal models for research and development on AI capabilities for a set number of days after training.

A pacing regime will need to combine several measures and methods, Kaplan writes. The indications he discusses are preliminary and circumstantial, he says. The note also concedes that the Epoch Capabilities Index and Anthropic's internal version, the AECI, combine many capability benchmarks into one scale while many of the benchmarks they include are becoming saturated.

The argument is about which measurement a rule should be written on, not whether to have one.
