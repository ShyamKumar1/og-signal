---
title: "Reflection AI finished pretraining an 839-billion-parameter model"
dek: "The open-weight sparse model reports a validation loss 0.0167 bits per byte below Beam's, and argues its own benchmark is part of the measurement."
channel: "llm"
research: false
publishedAt: "2026-12-08T06:00:00+05:30"
readingTime: 3
tags: ["mixture-of-experts", "open-weights", "pretraining", "reflection-ai"]
sources:
  - title: "Pretraining Beam 2"
    url: "https://reflection.ai/blog/pretraining-beam2"
    publisher: "Reflection AI"
    published: "2026-12-08"
  - title: "Pretraining for Beam 2 is complete"
    url: "https://x.com/reflection_ai/status/2130038467321380880"
    publisher: "Reflection AI on X"
    published: "2026-12-08"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

Reflection AI's post is titled Pretraining Beam 2, and it says what the title says: pretraining is complete, and midtraining and post-training are under way. The post appeared on 8 December 2026. It publishes no weights, no pricing and no release date. What it does publish is a recipe for holding a deep transformer together at 839 billion parameters, plus an argument about how such models get measured.

## 839 billion parameters, 39 billion active

Beam 2 is a sparse mixture-of-experts model with 839 billion total parameters and 39 billion active parameters per token. Beam, released in October 2026, had 501 billion and 23 billion. The active share works out at 4.6 per cent of the total.

Sixty layers interleave local and global attention. Each mixture-of-experts layer activates eight of its 256 experts per token. Reflection pretrained the model on 30.7 trillion tokens at a 32K context length, up from 23.8 trillion in Beam. The 32K figure covers pretraining only. Beam's one-million-token window came from a later midtraining stage that Beam 2 has not yet finished.

## Four streams pinned to unit norm

Beam 2 replaces Beam's single residual stream with four, whose L2 norms are pinned per token. Across Beam's layers the single stream grew from about 2 to about 200. Beam 2's four streams stayed at unit norm across all 60 layers.

Reflection reports that the four-stream design gave a 20 to 25 per cent compute-efficiency gain across its scaling ladder, for under 0.1 per cent extra parameters. That is a small architectural change with a large claimed return, and the claim comes from the company that made it.

## A new optimizer and a larger batch

Beam trained with the AdamC optimizer. Beam 2 uses MuonH. In a 5.6-billion-parameter comparison on the scaling ladder, loss spikes fell from 63 to zero and gradient-norm spikes from 25 to one.

That stability let Reflection raise the global batch size from 50 million to 134 million tokens. On its NVIDIA GB300 cluster, goodput rose from 76.9 per cent to 92.4 per cent and median recovery time fell from 9.5 minutes to 6.3 minutes. Beam 2 finished with zero rewinds. Beam had nine.

## A loss of 0.3823 bits per byte

Reflection reports an overall validation loss of 0.3823 bits per byte for Beam 2 Base against 0.3990 for Beam Base, a difference of 0.0167. The average is weighted equally across three held-out sets: private code, arXiv paper excerpts from after 1 November 2026, and web text from after 14 October 2026.

Reflection says Beam 2 Base reaches a given held-out loss with 2.03 times the compute efficiency of Beam Base. It also says Beam 2 Base outperforms every other open-weight base model it evaluated on those three sets, naming Kimi K3.1 Pro, Inkling 2 Small and Amazon Ergo. For models without public base checkpoints, Reflection fine-tunes each one on a small set of pretraining-formatted documents before scoring, a technique it calls base recovery. These are the company's numbers, produced by the company's own comparison.

## When the evaluation set does the work

Reflection then ran an experiment on itself. It built validation sets from its own training corpus, then fuzzy-decontaminated the remaining training data. Final loss came in below the scaling-law prediction, which would read as compute-efficiency multipliers of 3.41 times for source code, 10.77 times for English web text and 18.17 times for English Wikipedia. Reflection treats those figures as memorisation of residual contaminants, not as real gains.

A second experiment changed only how code files were presented: as raw files, as path-prefixed files, or as files packed with neighbouring files. Rankings moved. Beam 2 Base led the formatted settings. Amazon Ergo led on raw files.

## A call for one shared test set

One check went the other way, in the model's favour. A power law fitted to three smaller scaling-ladder tiers predicted an overall loss of 0.3784 bits per byte against 0.3823 observed, a relative error of about 1 per cent over a 360.9-fold extrapolation in training floating-point operations.

Reflection's conclusion is procedural rather than technical. It calls for an independent process that tests all models on the same held-out dataset with the same contamination controls, to supplement the existing independent evaluations of finished models. The next checkpoint is midtraining, where Beam 2 will either acquire a long context window or not.
