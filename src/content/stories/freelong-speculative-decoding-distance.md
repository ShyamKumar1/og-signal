---
title: "Long-context speculative decoding fails by distance, not length, a preprint finds"
dek: "FreeLong gives the drafter a 2,000-token working set chosen by the target model's attention, and reports up to 2.6 times the acceptance of the original drafters."
channel: "ml"
research: true
publishedAt: "2026-12-04T14:15:00+05:30"
readingTime: 3
paper:
  title: "Far, Not Just Long: What Limits Long-Context Speculative Decoding"
  venue: "arXiv"
  id: "2612.03576"
  url: "https://arxiv.org/abs/2612.03576"
tags: ["speculative-decoding", "long-context", "arxiv", "inference"]
sources:
  - title: "Far, Not Just Long: What Limits Long-Context Speculative Decoding"
    url: "https://arxiv.org/abs/2612.03576"
    publisher: "arXiv"
    published: "2026-12-02"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

A preprint by Xiaolin Lin, Kai-Chiang Wu, Freddy Gabbay, Shaoyi Huang, Bing Li and Grace Li Zhang was submitted to arXiv on 2 December 2026 as arXiv:2612.03576. Its subject is the drafter models used in speculative decoding, and why they stop helping as inputs get longer.

Speculative decoding uses a small drafter model to propose several tokens that a larger target model verifies in one step. When the drafter is right, the target model does the work of several steps at once. When it is wrong, the proposal is discarded and the target model's own output stands.

The authors report that acceptance of widely used drafters drops sharply on long inputs that the target model handles well. That last clause is the part that makes the finding interesting: the failure is not the target model reaching its limit.

## The drop follows distance, not length

They attribute most of that drop to distance rather than length. A drafter keeps its acceptance while the text it needs lies within its effective range, which the authors define as the farthest distance it met in training and can attend to. It loses much of that acceptance once the text lies farther back.

The distinction matters because the two causes imply different fixes. If length were the problem, a longer-trained drafter or a sparser attention pattern would address it. If distance is the problem, the drafter is fine and the text is simply in the wrong place.

## The pattern held across three drafter families

The authors report observing this proximity law in EAGLE-3, DFlash and DSpark drafters across several target models. They say it holds whether training or an attention window sets the effective range.

Three drafter families and several target models is a broad enough base to make the effect look structural rather than like a quirk of one codebase. The paper does not report results for proprietary drafters, so what the commercial versions do under the same test is unknown.

## FreeLong moves the text rather than the model

The proposed method, FreeLong, is training-free. The authors describe it as lossless, meaning the output text is unchanged and only the speculation path differs.

The mechanism is straightforward in outline. The target model selects the needed sentences with its own attention, and the drafter reads only those sentences plus the most recent tokens, in a 2,000-token working set.

Nothing in that arrangement requires retraining either model. It requires a way to ask the target model which sentences matter before the drafter proposes anything, which is where the cost sits: an extra pass, in exchange for a drafter that sees a short, relevant context instead of a long, mostly irrelevant one.

## Acceptance rose across ten drafters

Across ten released drafters at 32K and 128K token contexts, FreeLong raises acceptance to 1.8 to 2.6 times that of the original drafters on RULER, and 1.2 to 2.6 times on AgentLongBench.

The spread is wide, and the paper reports ranges rather than a per-drafter table in the summary. The upper end of 2.6 times appears on both benchmarks; the lower end falls to 1.2 times on the agentic set, which suggests the gain depends on how much of the needed context is retrievable in whole sentences.

## The SGLang numbers

In SGLang, the authors report decoding 1.6 to 6.6 times faster than the target model alone, and 1.2 to 2.3 times faster than the original drafters.

The gap between those two ranges is the honest part of the result. A drafter that adds nothing still beats no drafter, so the comparison against the target model alone flatters any speculative method. The comparison against the original drafters, 1.2 to 2.3 times, is the one that measures FreeLong itself.

## Where the evaluation stops

The evaluation uses ten released drafters and reports results on RULER and AgentLongBench only, at 32K and 128K token contexts. It does not report results for proprietary drafters, for contexts beyond 128K, or for serving stacks other than SGLang.

The paper also does not report whether the acceptance gains hold on production traffic. That matters because the 2,000-token working set is built from sentences the target model chose, and real requests mix code, tables, logs and prose in proportions a benchmark rarely reproduces.

The method relies on the target model's attention to choose which sentences the drafter sees. That makes it dependent on attention maps being available and cheap to read, which is true of the open stacks tested here and not established for anything else.

The next test is a serving stack other than SGLang, and a context longer than 128K, where the distance effect should be strongest if the proximity law is right.
