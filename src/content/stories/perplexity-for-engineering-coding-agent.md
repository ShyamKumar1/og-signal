---
title: "Perplexity's engineering agent switches models mid-task and runs on remote GPUs"
dek: "Perplexity for Engineering pairs a writer model with a reviewer and lets persistent Teammates keep working after the laptop closes."
channel: "technology"
research: false
publishedAt: "2026-12-18T14:00:00+05:30"
readingTime: 3
tags: ["perplexity", "coding-agents", "developer-tools"]
sources:
  - title: "Introducing Perplexity for Engineering"
    url: "https://www.perplexity.ai/hub/blog/introducing-perplexity-for-engineering"
    publisher: "Perplexity"
    published: "2026-12-17"
  - title: "The emerging computer architecture of intelligence"
    url: "https://www.perplexity.ai/hub/blog/intelligence-architecture"
    publisher: "Perplexity"
    published: "2026-12-17"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

Perplexity launched Perplexity for Engineering on 17 December 2026, a coding agent that works across local development environments, remote machines and the cloud. It is available in the Perplexity Mac app and the Perplexity CLI on macOS and Linux for all Pro and Max plans.

## One harness with swappable models

Every task runs on the same harness, Code Mode. An engineer can switch to a model from a different provider between two messages while the task keeps its history. Two models can also work as a pair, with one writing code and the other reviewing it.

That pairing matters for the company's headline benchmark result. On the Artificial Analysis Coding Agent Index v2.1 dated 17 December 2026, the Perplexity CLI ranks at the top with 60.2. Perplexity's top score comes from a multi-model configuration in which Gemini 4 Carbon writes the code and Claude Opus 5.5 reviews it. In their providers' own tools, Gemini 4 Carbon scores 55 and Claude Opus 5.5 scores 58.

The index averages three benchmarks covering 322 tasks. The Perplexity configuration scores 46.3 on FrontierCode-AA 2.0, 67.7 on Terminal-Bench 4.1 and 66.7 on SWE-Atlas-QnA-AA. Those figures are vendor-reported.

The pairing is the point of the top result. Perplexity pairs two vendors' models rather than relying on one model for both writing and review, and the individual scores in each model's own provider's tool sit below the combined 60.2.

## Laptops, workstations and remote GPUs

Connected Devices link a laptop, a workstation and remote Linux or GPU servers to the Mac app and CLI. Existing SSH configs can be imported.

Perplexity Teammates are persistent agents that take on long-running work. The company says they keep going after the laptop closes and do not take consequential actions without approval. Connected Devices can import existing SSH configurations, which gives the Mac app and CLI a way to reach machines that are already set up for remote access.

## Cost claims and a Terminal-Bench table

Perplexity ran Terminal-Bench 4.1, a benchmark of 66 command-line tasks, and says Computer's pass rates landed within 2 percentage points of the native harness on every model tested. Perplexity says Computer runs at cost parity with Antigravity, 21% lower API cost than Codex and 28% lower API cost than Claude Code.

In Perplexity's own table for Claude Opus 5.5 at high effort, Computer passed 56% of Terminal-Bench 4.1 tasks at an average cost of $3.04, against 55% at $4.31 for Claude Code. The company also says the vast majority of pull requests across its repositories are authored, reviewed and merged end to end with Perplexity Computer. These are the company's own figures, separate from the Artificial Analysis index.

## CobbleDB and the internal test

On CobbleDB, the storage system Perplexity uses to retrieve web pages at search time, two engineers worked with hundreds of coding agents to build the core infrastructure in two months. After that, median time to read a batch of pages fell from 31.4 ms to 5.6 ms, a fall of 82.2% calculated from the two figures the company reports.

Perplexity presents CobbleDB as a piece of its own search infrastructure and as an example of its agents working on a real system. The company describes the storage system as the one it uses to retrieve web pages at search time.

## Migration from rival tools

Engineers using Claude Code or Codex can migrate their chats, skills and remote MCP servers into Computer, according to Perplexity's migration documentation. Those are the three items its documentation names, and the claim is the company's own rather than a result in the benchmark table.

Perplexity has put benchmark leadership, remote execution and model choice in one product. Its launch materials present the multi-model score as the headline result and the cost and Terminal-Bench figures as supporting evidence. The next thing to watch is whether independent users reproduce the multi-model score and the cost comparisons outside the company's own harness.
