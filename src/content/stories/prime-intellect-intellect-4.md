---
title: "Prime Intellect's INTELLECT-4 leads its own table and trails a smaller model on DeepSWE"
dek: "The 284-billion-parameter open-weight model was post-trained from DeepSeek's base as a recursive language model under the MIT licence."
channel: "llm"
research: false
publishedAt: "2026-12-20T20:00:00+05:30"
readingTime: 3
tags: ["prime-intellect", "llm", "open-weights", "reinforcement-learning"]
sources:
  - title: "INTELLECT-4"
    url: "https://www.primeintellect.ai/blog/intellect-4"
    publisher: "Prime Intellect"
    published: "2026-12-18"
  - title: "PrimeIntellect/INTELLECT-4 model card"
    url: "https://huggingface.co/PrimeIntellect/INTELLECT-4"
    publisher: "Hugging Face"
    published: "2026-12-18"
  - title: "INTELLECT-4 technical report"
    url: "https://primeintellect.ai/papers/intellect-4.pdf"
    publisher: "Prime Intellect"
    published: "2026-12-18"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

Prime Intellect released INTELLECT-4 on 18 December 2026, a mixture-of-experts model with 284 billion total parameters, 13 billion active parameters and a 1-million-token context window. Prime Intellect post-trained it from DeepSeek-V4-Flash-Base, handling data generation, supervised fine-tuning, asynchronous reinforcement learning and evaluation on its Model Factory platform.

## A recursive model inside Prime Agent

The model was trained as a recursive language model. Inside Prime Agent, Prime Intellect's harness, it writes Python in a persistent kernel, calls tools from code, hands subtasks to sub-agents and compacts its own context. Its weights are on Hugging Face under the MIT licence in MXFP8 precision, with a BF16 copy also released. The model is text-only and lists English as its language.

Prime Intellect released the training stack alongside the weights: prime-rl for asynchronous reinforcement learning and supervised fine-tuning, verifiers, Prime Agent, nano-rlm and renderers, plus a technical report. The model card recommends temperature 1.0 and top-p 0.95, sets reasoning effort through low, high or max, and notes that INTELLECT-4 has no Jinja chat template and uses a custom renderer instead. Prime Intellect published a technical report alongside the model card and blog post.

## One long reinforcement-learning run

The reinforcement-learning run took 1,130 steps over 9.5 days on 456 B200 GPUs, with more than 5 million rollouts and over 20,000 in flight. Prime Intellect says each rollout runs in its own Prime Sandboxes microVM, and that a single agentic rollout can run for up to 48 hours, with more than 60,000 microVMs running at peak. One run trained three reasoning effort settings, low, high and max, with max as the default.

Prime Intellect says its Data Factory produced 5.2 million supervised fine-tuning sequences and about 21,400 reinforcement-learning tasks across software engineering, terminal work, enterprise knowledge work and science. On DeepSWE, it reports that max-effort pass@1 rose from 38.0% to 56.6% during reinforcement learning, and that low effort ended above the starting max score while using 33% fewer tokens.

## Mostly ahead in the vendor table

In Prime Intellect's benchmark table, INTELLECT-4 scores 58.0 on DeepSWE 1.1, against 63.7 for GLM-5.3 Flash, 54.4 for DeepSeek-V4-Flash-0731 and a best-in-table 72.1 for Inkling 2 Small. It scores 81.0 on Terminal-Bench 2.1, where GLM-5.3 Flash is best at 84.3, and 2.35 on SWE-sweep, best in the table.

INTELLECT-4 leads the table on AutomationBench v1.0.6 at 74.5, on APEX-Agents 1.1 pass@1 at 64.3, and on text-only HLE-Diamond at 68.3 against 63.9 for DeepSeek-V4-Flash-0731. Prime Intellect reports a mean benchmark score of 54.3% overall, 43.2% on coding and 62.0% on knowledge work, against 54.0% overall for Inkling 2 Small and 49.3% for GLM-5.3 Flash. That is the 0.3 percentage-point margin shown by the 54.3% and 54.0% overall figures.

## Harness differences shape the comparison

Those results are Prime Intellect's own. The company says every score comes from its own evaluation or the higher of the score published by the model or benchmark authors and its own result. It evaluated INTELLECT-4 in its native RLM harness while running rival models in production harnesses: Claude Code for GLM-5.3 Flash, DeepSeek Harness for DeepSeek-V4-Flash-0731, and Pi for Inkling 2 and Beam 1.0. Two of its benchmark columns are its own audited variants of external benchmarks, PI-AutomationBench and PI-OfficeQA v2, with corrected task specifications.

## Serving options and limits

Prime Intellect documents a serving recipe using vLLM with tensor-parallel-size 4, an fp8 KV cache and the intellect4 tokenizer, reasoning-parser and tool-call parser. It says support is on vLLM main and expected in the next vLLM release. The model can be used through Prime Agent, Prime Inference, an OpenAI-compatible API, and OpenRouter; Prime Intellect also documents serving the weights with vLLM.

The Hugging Face repository showed 593 downloads last month, 74 likes and an update date of 19 December 2026 when read on 20 December 2026. On the vendor's table the overall lead is 0.3 points, while Inkling 2 Small keeps the DeepSWE lead at 72.1 against 58.0.
