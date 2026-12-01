---
title: "NVIDIA names a flagship open model for early 2027 and ships small ones now"
dek: "Nemotron 4 Super leads the family but publishes no scores behind its five-times throughput claim, while the models available this month are compact and industry-specific"
channel: "technology"
research: false
publishedAt: "2026-12-02T01:15:00+05:30"
readingTime: 3
tags: ["nvidia", "open-models", "robotics", "gtc"]
sources:
  - title: "NVIDIA Open Models Advance Frontier for Enterprises and Industries"
    url: "https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Open-Models-Advance-Frontier-for-Enterprises-and-Industries"
    publisher: "NVIDIA"
    published: "2026-12-01"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

NVIDIA announced the Nemotron 4 family of open models at GTC Washington, D.C., on 1 December 2026. The family is described as open, frontier multimodal models built for long-running coding and knowledge-work agents. The first member to debut will be Nemotron 4 Super, expected in early 2027, followed by Ultra and Lightning.

## A throughput multiple with no table behind it

NVIDIA says Nemotron 4 Super achieves up to 5 times higher throughput across coding, math and multilingual benchmarks. The announcement does not name the models it was compared against and publishes no scores behind the figure. The model is not yet available to test. Until it ships, the multiple is a target rather than a measurement, and "up to" carries the usual weight.

The family has a new architecture that NVIDIA says keeps agents running fast as context grows and serves more users per GPU. No context length, batch size or hardware configuration is given for either claim, so neither can be checked from the release.

## The small models are the ones you can run

Nemotron 3.5 Decision is an 8-billion-parameter open decision model, planned for release in mid-December. It is designed to choose from a defined set of options: which tool or model to call, how to classify a ticket, or whether to escalate to a larger model or a person. That is a narrow job, and a narrow model is a sensible way to do it without paying for a frontier model per decision.

CodonFM 5B is available now. It is an open BioNeMo model developed with the Arc Institute, a five-times scale-up from a previous 1-billion-parameter release. Alpamayo 2 Edge, a 2-billion-parameter robotics model, is also on Hugging Face now, extended by a mixture-of-experts training recipe with a learned router for off-road driving and parking.

GR00T 2 is an open world action model built on NVIDIA Cosmos that learns from human video and handheld demonstrations. NVIDIA says a reasoning agent driving it assembled each of three different toys in at least 97 per cent of trials, against 71 to 84 per cent without the reasoning agent. Three toys is a small sample, and the figure comes from NVIDIA.

## Risk evaluation gets a benchmark and a taxonomy

Model Risk Bench was introduced with contributions from NVIDIA, Alice, Cisco, Gray Swan, Hugging Face, Microsoft, MITRE, Reflection and Scale AI among others. It covers cybersecurity, data protection, content, human-AI interaction and bias. Artificial Analysis is aligning its Safety Index to NVIDIA's Enterprise Model Risk Management Taxonomy.

A shared benchmark and a shared taxonomy are the least glamorous part of the announcement and the part with the longest reach. A safety index that maps onto a vendor's own categories is easier for enterprise buyers to use in procurement, and harder to compare across vendors that do not adopt it.

## Partners report gains on their own data

NVIDIA says partners including CrowdStrike, Microsoft, Rockwell Automation and Salesforce reported accuracy gains of up to 60 per cent and up to 3 times faster inference after post-training Nemotron models with their own data. Those are partner results as characterised by NVIDIA, with no per-partner figures, datasets or evaluation methods attached.

The Nemotron Coalition includes Baseten, H Company, Mistral, NAVER, Nous Research and Perplexity. Reversing Labs and Veracode joined for cybersecurity data, and Applied Compute, Cartesia, Cognition, Databricks, Inferact and RadixArk joined for software and data. The list matters because open weights are only as useful as the data and tooling around them.

## The release frames open weights as a national interest

Kari Briski, vice president of open models and software at NVIDIA, put the release in national terms.

> "Open models are essential to American leadership. They give developers the freedom to build with their own data and tailor technology to their needs."

The release carries a caveat that undercuts the schedule. It states that many products described remain in various stages and will be offered on a when-and-if-available basis. For a family whose flagship is due in early 2027, the caveat is the part to hold on to. The 8-billion-parameter decision model in mid-December is the nearest dated item.
