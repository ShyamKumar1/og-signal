---
title: "Google releases Gemini Helium at Hydrogen prices with fewer output tokens"
dek: "Google says the new model matches Hydrogen's top intelligence score while using over 40% fewer output tokens at its default thinking setting."
channel: "llm"
research: false
publishedAt: "2026-12-19T22:00:00+05:30"
readingTime: 3
tags: ["google", "gemini", "llm", "benchmarks"]
sources:
  - title: "Introducing Gemini Helium"
    url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/"
    publisher: "Google"
    published: "2026-12-18"
  - title: "Gemini Helium model card"
    url: "https://deepmind.google/models/model-cards/gemini-helium/"
    publisher: "Google DeepMind"
    published: "2026-12-18"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

Google released Gemini Helium on 18 December 2026 at the same price as Gemini Hydrogen: $1.50 per million input tokens and $7.50 per million output tokens. It has a 1 million-token context window, and Google is rolling it out across the Gemini API, Google AI Studio, Google Antigravity, Gemini for business, the Gemini app, and AI Mode in Search for Google AI Pro and Ultra subscribers.

## Google claims fewer output tokens and cheaper coding turns

Google says that at its default thinking setting, Helium matches Gemini Hydrogen's top intelligence score while using over 40% fewer output tokens. In its internal live coding tests, Google says Helium lowers estimated costs by 20% to 30% at medium thinking and completes coding turns up to two times faster at xhigh thinking. These figures are Google's own and have not been independently verified here.

## Coding and agent benchmark scores

On SWE-sweep, Google says Helium scores 9.1% against 5.3% for Hydrogen with the mini-SWE harness at a lower cost per task. It reaches 18.9% against 13.5% with the Antigravity CLI harness using parallel subagents. Google also says Helium reduces repeat file reads by 54% and that developers cancel or revert its edits 40% less often, while cutting unrequested actions by more than half and fabricated claims nearly in half in internal evaluations.

Google says Helium scores 52.0% on Zapier's AutomationBench v1.5 and leads its class. On Arena's Code Arena WebDev leaderboard, Google says Helium climbs 56 points over Hydrogen, scoring 1,755 against 1,699, and becomes the fastest model in the top 10. On Arena's Agent Arena Index, Helium scores 1,284 against 1,265 for Hydrogen, finishing tasks in 43% less median time and at a 17% lower median cost per task. Its median cost is $1.25 per task against $2.42 for a larger competing model Google cites.

## Long-context and reasoning results

Google says Helium scores 55 at xhigh on the Artificial Analysis Intelligence Index v5.1, up from 50 for Gemini Hydrogen, and trails only larger frontier models. On HLE-Diamond it reaches 64.7% at xhigh, up from 58.8% for Hydrogen. On Agents' Last Exam it reaches 74.3%, up from 67.3%. On GraphWalks at 256k to 1M tokens it scores 86.8% against 58.5% for Hydrogen. On TrustyWebBench v1.8 it scores 7.5% against 1.5% for Hydrogen.

## Safety and prompt-injection results

Google says Helium cut successful biological red-teaming attacks by about 3x compared with Hydrogen on Gray Swan's evaluation, while reducing refusals on benign graduate-level science queries to 3.9% from 6.3%. On Gray Swan's Indirect Prompt Injection Benchmark 2.0, over 15 prompt injection attempts, 1.3% succeeded against Helium, versus 3.7% for Hydrogen.

Google says Helium took coding shortcuts on 1.2% of tasks, against 3.2% for Hydrogen, and took a misaligned action in fewer than 1 in 1,000 multi-step agent runs. Google published a Gemini Helium model card and a safety and security report alongside the launch.

## Rollout and the new Gemini agent

Google says Helium becomes the default model for the new Gemini agent, and reintroduced a minimal thinking level for developers through the API with Helium. The rollout covers the Gemini API, AI Studio, Antigravity, Gemini for business, the Gemini app, and AI Mode in Search, where it is for Google AI Pro and Ultra subscribers.

The next check is whether Helium's claimed token savings hold outside Google's internal coding tests.
