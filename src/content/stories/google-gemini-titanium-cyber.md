---
title: "Google releases Gemini Titanium cyber model behind vetted access tier"
dek: "Titanium costs $6 per million input tokens and $30 per million output tokens, and its published results are Google's own or partner claims."
channel: "ai"
research: false
publishedAt: "2026-12-18T06:00:00+05:30"
readingTime: 3
tags: ["google", "gemini", "cybersecurity", "benchmarks"]
sources:
  - title: "Advancing frontier cyber defense with Gemini Titanium"
    url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/"
    publisher: "Google"
    published: "2026-12-16"
  - title: "Google launches Titanium, its first dedicated frontier cyber model"
    url: "https://techcrunch.com/2026/12/16/google-launches-titanium-its-first-dedicated-frontier-cyber-model/"
    publisher: "TechCrunch"
    published: "2026-12-16"
  - title: "Google launches Titanium, its first dedicated cyber model, but only for vetted defenders"
    url: "https://thedailystar.net/news/technology/news/google-launches-titanium-its-first-dedicated-cyber-model-only-vetted-defenders-4363376"
    publisher: "The Daily Star"
    published: "2026-12-17"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

## A cyber model with restricted access

Google introduced Gemini Titanium, which it describes as its frontier cybersecurity model, in a blog post dated 16 December 2026. Titanium is available to approved partners through Fairwind Beacon, a new tier of the Fairwind Program that requires additional vetting and the strongest security controls in the program.

Access is reserved for approved critical infrastructure operators, allied governments, and authorised red-team and security research providers. TechCrunch reports Titanium is Google's first dedicated cybersecurity frontier model and follows Gemini 4 Carbon, released in late October.

## Seven capabilities and a place in the pipeline

Google designed Titanium across seven cyber defence capabilities: vulnerability discovery, exploitation, penetration testing, patching, malware reverse engineering, security operations assistance and AI red teaming. The company says Gemini 4 models' safety stack remains in place, with cyber-misuse controls configurable for authorised security testing in Fairwind Beacon.

Google wrote that as attackers begin using agents to automate cyberattacks, standard defence is no longer enough, and that Titanium is built to go beyond what general-purpose models can safely offer.

## Results reported by Google

Google says Chrome's security team used its CodeMender agent to test Titanium on Chromium's multi-process C++ codebase. According to Google, Titanium discovered 140 previously unknown vulnerabilities and found 5x more verified vulnerabilities than competing models in its class. Google says Titanium generated higher-quality patches than other leading models tested in over 97% of cases.

Google says Chrome's pipeline for identifying and patching vulnerabilities landed over 2,000 security fixes in 2026. It says it shared Titanium for 48 hours with five leading cyber researchers and research groups; they reported more than 100 zero-days on critical systems across the internet, all under responsible disclosure.

## Partner tests and benchmark scores

Google says Wiz evaluated Titanium inside its Red Agent. The company says Titanium chained a previously unknown route in a JavaScript file through an internal proxy allowlist bypass to unauthenticated cloud access in 15 minutes, where 370+ prior agent-hours had found zero critical findings.

Google says Mandiant evaluated Titanium in an isolated test environment, where the model rebuilt nearly 99.05% of a standalone program byte-for-byte, compared with under 1% with Google's prior cyber model. On a custom 9-computer, multi-domain test network with 37 vulnerabilities, Google says Titanium achieved all known privilege escalation paths in under two hours.

Google says on seven Security Operations benchmarks Titanium reached 85.2% accuracy on real customer alert benchmarks and 79.9% on simulated root-cause analysis, running more than 2.3x faster than the prior top-scoring model. Google says Titanium achieves a 92.2% pass@1 score on SEC-bench Pro, 63.5% on ExploitBench PLUS and 100% on ExploitBench V8. It also says Titanium delivered a 14.6 percentage point uplift over Gemini 4 Neon on WebExploitBench v1.2 and its internal autonomous pentesting benchmark.

## Comparisons and pricing

Google says Titanium achieves a 0.0% attack success rate on Gray Swan's Indirect Prompt Injection Benchmark 1.0 and 0.3% at 15 attempts on Gray Swan's Indirect Prompt Injection Benchmark 2.0, compared with 2.3% for Gemini 4 Neon. The Daily Star reports that on ExploitBench PLUS Google put Titanium at 63.5%, against 40.4% for OpenAI's GPT-6.2 Astra, 36.5% for Anthropic's Claude Mythos 5.2 and 7.7% for Google's general-purpose Gemini 4 Neon.

Partners named by Google as having tested Titanium include Armadin, Chainguard, CrowdStrike, Fortinet, Menlo Security, Palo Alto Networks, SentinelOne, Snowflake and Zscaler. Titanium is priced at $6 per million input tokens and $30 per million output tokens.

## What the figures cover

Google's published results are its own numbers and claims from partners it named. The outside comparisons in coverage, including The Daily Star's benchmark table, are limited to named scores rather than an independent evaluation of the model.

The security claims also depend on the access tier. Fairwind Beacon is limited to vetted organisations, and Google says the cyber-misuse controls can be configured for authorised security testing. What independent researchers outside that group can measure, and when, is the next thing to watch.
