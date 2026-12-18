---
title: "Anthropic publishes several hundred Claude-generated biology conjectures"
dek: "The company is offering up to $100 million in grants, while its technical paper says none of the catalog's claims is confirmed."
channel: "ai"
research: true
publishedAt: "2026-12-18T06:00:00+05:30"
readingTime: 3
tags: ["anthropic", "claude", "biology", "research"]
sources:
  - title: "Introducing Claude Conjectures"
    url: "https://www.anthropic.com/conjectures"
    publisher: "Anthropic"
    published: "2026-12-17"
  - title: "Claude Conjectures catalog"
    url: "https://conjectures.claude.com/"
    publisher: "Anthropic"
    published: "2026-12-17"
  - title: "Scaling agentic discovery reveals anomalous biological phenomena"
    url: "https://anthropic.com/document/scaling-agentic-discovery-reveals-anomalous-biological-phenomena"
    publisher: "Anthropic"
    published: "2026-12-17"
  - title: "Claude Conjectures grant terms"
    url: "https://conjectures.claude.com/grant-terms"
    publisher: "Anthropic"
    published: "2026-12-17"
  - title: "anthropics/via-align"
    url: "https://github.com/anthropics/via-align"
    publisher: "GitHub"
    published: "2026-12-17"
paper:
  title: "Scaling agentic discovery reveals anomalous biological phenomena"
  venue: "Anthropic technical paper"
  url: "https://anthropic.com/document/scaling-agentic-discovery-reveals-anomalous-biological-phenomena"
timeline: []
claimsChecked: 0
lead: true
draft: false
---

## Claude Conjectures opens with several hundred ideas

Anthropic introduced Claude Conjectures on 17 December 2026, an open catalog of biology ideas found with Claude agents. The catalog sits at conjectures.claude.com and contains a curated list of several hundred candidates. Anthropic is also offering up to $100 million in grants for scientists to pursue them.

Anthropic says its molecular biology team worked with teams of Claude agents over the past two months. It says those campaigns produced tens of thousands of candidate discoveries from public genomics data. The company uses the term conjectures for statements it says are supported by strong evidence but have not been confirmed by experiment.

## A paper reports millions of leads

The technical paper, "Scaling agentic discovery reveals anomalous biological phenomena", reports that the campaigns produced approximately 2.3 million unique leads. About 331,000 of those were flagged as promising and further reviewed and extended by other agents. Agents posted about 60,000 leads to a forum for human review, according to the paper.

Anthropic scientists engaged with about 2,000 leads and curated 270 conjectures for reporting in the study. Each catalog entry puts forward a specific claim, describes the evidence for it, explains why it could be important and suggests ideas for further research.

## None of the claims is confirmed

Anthropic says it has begun testing some conjectures in its own lab and has preliminary evidence supporting four of them. It also says none of the catalog claims is confirmed. Some conjectures will undoubtedly prove false, the company says, and others may already be known to scientists.

The company says the four conjectures it tested in its lab involve a new family of RNA-guided enzymes that cut DNA named FRIDGE, a bacterial enzyme that has puzzled scientists for 50 years, a DNA-cutting enzyme in corals, and what it describes as the first described self-splicing proteins in animals. Separately, the paper reports that Claude agents verified four conjectures experimentally, including a new family of RNA-guided nucleases and self-splicing inteins in animal genomes.

## Genome gazing and model changes

Anthropic says its methods included genome gazing, in which Claude was given up to 64,000 letters of raw DNA from public databases and asked to identify noteworthy patterns without specialist software. The paper reports genome gazing sampled 15.4 million windows of up to 64 kb, covering 601 billion distinct bases from 533,564 prokaryotic, eukaryotic and viral genomes and contigs.

The campaigns mainly used internal models called Model 4 for seven weeks and then Model 7 for an additional four weeks, the paper states. It reports that top-rated leads rose about tenfold per billion output tokens after the switch to Model 7. About 75% of curated conjectures were first found after that switch, and agentic discovery efficiency rose about 50-fold across recent model generations.

## Tools and examples in the catalog

Anthropic released VIA-align, a rapid protein structure search and alignment program written by Claude, under the Apache 2.0 licence at github.com/anthropics/via-align. VIA-align was used to compare 2.6 trillion pairs of protein structures covering 2.27 million structures. Anthropic also said it is releasing a public version of its metagenomic database mgdb as a connector for Claude at conjectures.claude.com/methods/mgdb.

Examples in the catalog include a genetic code read eight letters at a time rather than three, a previously overlooked gene active in the human brain, naturally occurring gene editors, a possible new family of olfactory receptors in sharks, and signs that hummingbirds may lack killer T cells.

## How the grants work

Each accepted grant project gets an initial award of $120,000 in cash, which includes up to $20,000 for indirect costs, plus an additional $100,000 in Claude credits. Applicants must be affiliated with an academic or nonprofit institution with institutional approval to apply, and must have access to Claude through a Claude Enterprise or Team plan. One grant will be awarded per conjecture.

Grantees who share their progress publicly within six months, for example in a paper, preprint or publicly available dataset, can apply for additional funding. Anthropic says labs design and run their own experiments, all results belong to them, and Anthropic has no say over what they publish, though it asks grantees to share results including null results within six months.

Applications are open with no fixed deadline, and Anthropic starts reviewing in the first week of January. The company also said it is reopening its guest investigators program, in which researchers spend eight to 12 weeks working with its scientists and Claude.
