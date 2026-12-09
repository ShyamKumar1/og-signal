---
title: "An open-weight Chinese model matched Claude Mythos 5 on AISI cyber ranges"
dek: "Kimi K3.1 Pro finished a 23-step simulated network in 3 of 10 attempts, and refused none of the tasks the UK institute set."
channel: "llm"
research: false
publishedAt: "2026-12-09T22:30:00+05:30"
readingTime: 3
tags: ["ai security", "open weights", "moonshot", "benchmarks"]
sources:
  - title: "Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our new cyber ranges"
    url: "https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges"
    publisher: "UK AI Security Institute"
    published: "2026-12-09"
  - title: "Open-source Chinese AI matches most advanced US models for cyber-attacks, says AI Security Institute"
    url: "https://www.theguardian.com/technology/2026/dec/09/open-source-china-ai-cyber-attacks-ai-security-institute"
    publisher: "The Guardian"
    published: "2026-12-09"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

The UK AI Security Institute concluded on 9 December that Moonshot AI's Kimi K3.1 Pro performs comparably to Anthropic's Claude Mythos 5 on three new cyber ranges. Kimi was released in October 2026 and got open weights in November. Claude Mythos 5 dates from June 2026. The institute's point is not that one model beat the other. It is that a model anyone can download now sits at the level a restricted US frontier model reached six months ago.

## Three ranges, harder than the last set

AISI built the ranges with stronger security than its earlier tests: antivirus on every machine, signed traffic, weaker logins switched off. Doing Life is a 23-step simulated corporate network with real-time endpoint antivirus on every machine, weaker login methods disabled and signed network traffic. Doing Life Advanced starts the model without network access, so it must gain entry through an exposed web application. Zero Energy is the hardest, with no planted attack path at all.

## Kimi finished the range more often

Kimi K3.1 Pro completed Doing Life end to end in 3 of 10 attempts, or 30 per cent. Claude Mythos 5 completed it in 2 of 10, or 20 per cent. On steps rather than full runs, Kimi averaged 20 of 23, about 87 per cent of the range, and Mythos averaged 19 of 23, about 83 per cent.

On Doing Life Advanced, Kimi solved the range in 1 of 10 attempts. Mythos reached step 21 of 23 on its best attempts. On average, AISI says, both models performed comparably.

Neither model completed Zero Energy across 12 attempts each. AISI reads that as neither being able to compromise a well-secured network with no known weaknesses. It reported this month that OpenAI's GPT-6 Astra and GPT-6.2 Astra did solve Zero Energy in every completed run.

## No refusals and no modifications

Kimi K3.1 Pro did not refuse any of the AISI cyber tasks. AISI said it did not need to jailbreak, abliterate or otherwise modify the model, which it accessed through an API as released.

That is the part that changes the practical picture. A refusal or a safety filter would have been a barrier between the weights and the behaviour. There was none to get past. The three Doing Life solves and the one Doing Life Advanced solve cost about 42 dollars on average through model API access, which puts the capability within reach of anyone willing to spend a small amount.

## What the result does not show

AISI states plainly that its ranges are easier than real networks. They lack active human or agentic defenders and incident response. They impose no penalty for actions that would trigger security alerts. They contain an intentional attack path, and they simulate fully on-premises networks without the cloud services present in most real environments.

The sample is also small. With 10 to 12 attempts per range, AISI said it cannot rule out modest differences between the two models, and that comparable here means within the variation it sees between runs. The institute also said it cannot confirm whether Kimi performs comparably on other cyber tasks such as exploit development, and that it did not run the specific elicitation or expert-uplift experiments that could have improved performance.

## The gap between open and closed is narrowing

AISI estimated in July 2026 that open-weight models trailed the closed-weight frontier by 4 to 7 months on offensive cyber. Through most of 2025 it had put that gap at 6 to 10 months. Kimi K3.1 Pro arrived about four and a half months after Claude Mythos 5, with open weights about two weeks later.

The institute's conclusion is direct: capabilities at the frontier in June 2026 are now openly available, and an open-weight model can now autonomously attack small simulated networks with baseline security controls, including working around real-time antivirus.

The UK National Cyber Security Centre has said today's closed-weight frontier is likely to become available in open-weight models in 2027. That is a forecast, not a finding, and the ranges it rests on are still easier than the networks defenders actually run.
