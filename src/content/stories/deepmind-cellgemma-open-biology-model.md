---
title: "DeepMind's CellGemma is one-sixth the size and points at a CAR T combination"
dek: "The open model predicts how cells respond to drugs and gene edits; in thyroid cancer cell lines, drugs it prioritised made CAR T therapy work where it alone did not"
channel: "ai"
research: false
publishedAt: "2026-12-02T01:15:00+05:30"
readingTime: 3
tags: ["deepmind", "biology", "open-models", "cancer-research"]
sources:
  - title: "CellGemma: Predicting cell responses to help accelerate cancer research"
    url: "https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma"
    publisher: "Google DeepMind"
    published: "2026-12-01"
  - title: "google/cellgemma-e4b model weights"
    url: "https://huggingface.co/google/cellgemma-e4b"
    publisher: "Hugging Face"
    published: "2026-12-01"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

Google DeepMind introduced CellGemma on 1 December 2026, an open foundation model that predicts how human cells respond to candidate treatments. It is built on the Gemma 4 E4B architecture and released under the Apache 2.0 licence, with weights on Hugging Face, plus a Colab notebook, a demo Space and an entry in Google AI Studio.

## Small enough for one workstation GPU

DeepMind says the model's small footprint lets researchers run large-scale virtual screens on a single modern workstation GPU rather than on cloud clusters. That is the practical claim of the release: not a better score at any price, but a screen a single lab can afford to run and repeat.

CellGemma is one-sixth the size of DeepMind's 27-billion-parameter model from the previous year. It was trained on more than 564 million cell states and predicts responses across four kinds of intervention: small-molecule drugs, cytokines, CRISPR genetic perturbations and real-world treatments from patient tumour datasets.

## Each gene is one token

The model uses nearly 20,000 dedicated tokens so that each human gene is treated as a single unit rather than split into fragments. CellGemma also predicts deviation from the expected average response, listing only the genes that shift up or down rather than reconstructing thousands of unchanged background genes.

Both choices cut the work the model has to do. One token per gene means a gene is not split into fragments. Predicting only the difference from the average turns a full reconstruction into a short list of shifts, which is also the form a researcher reads.

## The evidence is vendor-run

DeepMind says CellGemma captures nearly 50 per cent more true biological signal than a simple statistical average, and was the only model in its study to beat the population average across all 32 benchmark evaluations it ran on predicting changes in gene activity. Those are DeepMind's numbers on DeepMind's evaluations, and the headline comparison is against an average rather than against a named competing model.

The stronger claim is the 32-for-32 sweep, because it is a claim about consistency rather than a single peak. It is still a claim chosen and scored by the group that built the model.

## A million simulations aimed at one antigen

In an oncology test with academic partners, DeepMind ran more than a million virtual simulations across a genome-wide screen of nearly 20,000 human genes and a chemical screen of 15,000 drugs. The target was an antigen called GPNMB, which CAR T cells can attack. The screen looked for ways to raise its expression.

Researchers then tested prioritised drugs in thyroid cancer cell lines with low or undetectable GPNMB. Several raised GPNMB protein expression. Pretreating the cells with those drugs before adding human GPNMB CAR T cells eliminated the tumour cells, while CAR T cells alone could not.

## The result stops at cell lines

DeepMind describes that as a laboratory proof-of-concept in cell lines. It is not a trial, not an animal study and not evidence that the combination works in patients. The finding is narrower and still useful: a model's shortlist contained drugs that changed a measured protein level and then changed a cell line's susceptibility to a therapy.

The work was published alongside a report titled "Predicting Transcriptional Responses to Diverse Perturbations with CellGemma". DeepMind is inviting research teams to apply for collaboration on further uses.

## The licence allows commercial use without a negotiation

The distribution is as interesting as the result. Apache 2.0 allows commercial use without a negotiation, and the notebook, demo Space and AI Studio entry mean a researcher can try the model before committing a GPU. Open weights plus a cheap first experiment is a different adoption path from a hosted endpoint behind an agreement.

The wager is architectural. A year ago the same group's cell model was 27 billion parameters; this one is one-sixth of that and carries a permissive licence. If a model this size holds up in real screens, the bottleneck in computational biology moves from compute to experimental validation.
