---
title: "Palantir customers can fine-tune Inkling models on Tinker and keep the weights"
dek: "Thinking Machines' open-weights models and its managed fine-tuning service arrive in Palantir AIP, with decision traces from Foundry feeding the training sets."
channel: "ai"
research: false
publishedAt: "2026-12-10T22:30:00+05:30"
readingTime: 3
tags: ["palantir", "thinking-machines", "fine-tuning", "open-weights"]
sources:
  - title: "Palantir and Thinking Machines Lab Partner to Enable Commercial Customers to Train and Own Their AI Models"
    url: "https://investors.palantir.com/news-details/2026/Palantir-and-Thinking-Machines-Lab-Partner-to-Enable-Commercial-Customers-to-Train-and-Own-Their-AI-Models"
    publisher: "Palantir Technologies"
    published: "2026-12-10"
  - title: "Palantir and Thinking Machines Lab Partner to Enable Commercial Customers to Train and Own Their AI Models"
    url: "https://www.businesswire.com/news/home/20261210962984/en/"
    publisher: "Business Wire"
    published: "2026-12-10"
timeline: []
claimsChecked: 0
lead: true
draft: false
---

## A partner deal announced at AIPCon

Palantir Technologies and Thinking Machines Lab announced on 10 December 2026 a partnership that brings Thinking Machines' Inkling open-weights models and its Tinker fine-tuning platform to Palantir's commercial customers through the Palantir Artificial Intelligence Platform, or AIP. The companies made the announcement at AIPCon, Palantir's flagship customer conference.

The release names two models in the AIP catalogue: Inkling 2 Small and Inkling 2 Mini. Both are available in AIP today, according to the release. Tinker will be offered to commercial customers who opt in.

Palantir Technologies Inc. trades on Nasdaq under the ticker PLTR. Thinking Machines Lab, Inc. is the model developer on the other side of the announcement.

## Two pieces that fit together

Thinking Machines Lab ships open-weights Inkling models. It also runs Tinker, a managed platform for fine-tuning models on customers' own data. Palantir supplies AIP and Foundry, and, more important for this deal, the record of how work actually gets done inside a customer's organisation.

Palantir's Ontology records how people and agents make decisions across an organisation. Those records are what the release calls decision traces. They are the raw material the partnership is built on, and they exist already, before anyone decides to train a model.

That is the logic of the arrangement. The tuned model would work from the customer's own decisions, written down as they happened, rather than from a general model's defaults.

## Traces in, weights out

Under the partnership, customers curate decision traces into training sets in Palantir Foundry. They use that data to fine-tune an Inkling model on Tinker. They then run the resulting model in AIP under the permissions and audit controls they already use.

The customer owns the fine-tuned model weights, along with the underlying data, traces and other assets, according to the release. The ownership term is the centre of the pitch rather than a clause attached to it.

Foundry collects, Tinker trains, AIP runs. The tuned weights stay with the customer rather than passing to a third-party endpoint.

## A utility switching off the power

At AIPCon the companies demonstrated the workflow with a wildfire prevention example. It was built around a utility's public safety power shutoff decisions, the kind of call where a record of past reasoning, and the consequences of getting it wrong, matter more than a generic model's priors.

The release names three other areas where the same workflow applies: clinical operations in hospitals, material allocation in supply chains and underwriting in insurance. Each involves repeated decisions, documented reasoning and a real cost when the reasoning is wrong.

All of them generate the thing the workflow needs, which is a trail of decisions.

## Why ownership is the argument

The release states that Thinking Machines Lab was founded on the belief that people should be able to work alongside AI systems that they adapt and own. The partnership takes that sentence and attaches it to a commercial contract, with a named platform for each half of it.

For Palantir, the appeal is different. A tuned model that stays inside AIP inherits the permissions and audit controls a customer already runs. The arrangement is presented as an extension of governance the customer has already built, not a new system to govern.

Whether that holds depends on details the release does not supply. Ownership of weights is a legal position; control of weights is an operational one, and the release describes the second only in outline.

## What the release leaves out

There is no pricing. There are no customer names. The release gives no number of models trained and no performance figures for the fine-tuned models.

Those gaps matter because the claim being made is operational rather than benchmarked. A customer weighing the deal cannot check it against a score. It has to be tested on its own decision traces, in its own workflow, with its own audit trail.

Treat the workflow as a described process rather than a demonstrated result. The wildfire example was a demonstration at a conference, and the release reports no measurements from it.

## The next thing to watch

The first named customers will be the test. A deployment in a hospital's clinical operations or an insurer's underwriting team would show whether traces collected in Foundry are clean enough to fine-tune on, and whether a model tuned that way clears the same audit controls the customer already applies to its own staff.
