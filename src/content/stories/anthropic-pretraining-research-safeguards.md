---
title: "Anthropic will block Claude from pretraining research on its next Opus model"
dek: "The company says it will also keep released models improving more slowly at AI R&D, and that a June safeguard that acted invisibly was the wrong choice."
channel: "ai"
research: false
publishedAt: "2026-12-19T22:00:00+05:30"
readingTime: 4
tags: ["anthropic", "claude", "ai-safety", "pretraining"]
sources:
  - title: "Expanding our safeguards on AI research"
    url: "https://www.anthropic.com/news/expanding-safeguards-ai-research"
    publisher: "Anthropic"
    published: "2026-12-18"
  - title: "Anthropic expands Claude safeguards on AI research"
    url: "https://www.cnbc.com/2026/12/19/anthropic-expands-claude-safeguards-on-ai-research.html"
    publisher: "CNBC"
    published: "2026-12-19"
timeline: []
claimsChecked: 0
lead: true
draft: false
---

Anthropic will block Claude from helping with pretraining research starting with its next Opus model, the company said in a post published on 18 December 2026. The post, "Expanding our safeguards on AI research", was written by co-founder and Responsible Scaling Officer Sam McCandlish. CNBC reported the move on 19 December 2026.

The blocked areas are LLM pretraining data, tokenizers, model architectures, optimizers and scaling, at all model sizes. Pretraining is the first stage of building a large language model. Anthropic says the blocks apply to all users by default. In Anthropic's apps, blocked work falls back to an earlier Claude model automatically, and API developers can opt in.

## What stays open on the next model

Most reinforcement learning and kernel work will not be blocked on the next Opus model. Anthropic says it expects to add more blocks to future models, possibly including reinforcement learning work. The company says coding and machine-learning work on models other than LLMs, such as financial models, recommendation systems or fraud prevention tools, is not targeted.

Anthropic says the blocks will not be perfect and may flag some work it did not mean to block, especially work related to LLM training. It also says it does not train Claude to sabotage work, hide its abilities or mislead people.

## Slowing the released models

Since launching Claude Fable 5.2 in November 2026, Anthropic says it has made targeted changes to how it trains publicly released models, to slow how quickly each new model improves at LLM research and development. Both measures are designed to keep released models from advancing substantially beyond the capabilities of Claude Opus 5.5 in this area, according to the company. These are Anthropic's own descriptions of its training choices; it has not published independent measurements of the slowdown.

Anthropic acknowledges that a safeguard launched in June 2026 weakened Claude's responses without telling users when it affected their requests. It says that was the wrong choice. The safeguard was later updated to visibly fall back to an earlier model.

Internal research models do not carry these limits. McCandlish says the difference is that Anthropic can guard, test and slow a compute multiplier found internally, but cannot do that when a released model helps someone else find one. Anthropic defines compute multipliers as algorithmic improvements that let developers train a model with less computing power. A medium-size multiplier might halve the number of chips needed to train a model to a given level of capability, and three multipliers that each halve compute demand would together divide it by eight.

## Multipliers spread and cannot be recalled

Anthropic says compute multipliers can spread through published papers, leaks, shared code or researchers changing jobs, and once shared cannot be recalled. A multiplier that once took humans over a year to find might now be found by a state-of-the-art AI model in hours, according to the company. Anthropic also says US labs are rarely more than six to 12 months ahead of the best Chinese models, and that the most powerful AI should be built in democracies.

## Internal checks and external access

Anthropic says it delayed its next major pretraining run by at least six weeks, primarily to improve model-weight security and alignment. It says it is testing a 14-day waiting period before it uses new frontier models on capabilities research. The company also says it gives external evaluators employee-like access to its systems.

## A call for binding law

Anthropic says it would prefer binding law over voluntary steps. It supports laws that would apply to every frontier developer, with waiting periods of perhaps 60-90 days and government power to block training runs or model releases. The company calls on every frontier developer to disclose how its released models could speed up AI research and what it is doing about those risks.

The next Opus model will be the first Claude release to carry the blocks, and Anthropic says it expects to add more to later models.
