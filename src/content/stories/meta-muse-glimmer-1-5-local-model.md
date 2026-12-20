---
title: "Meta says Muse Glimmer 1.5 runs a million-token context on a 32 GB GPU"
dek: "The 30-billion-parameter open-weight model ships under Apache 2.0, but its headline context figure depends on 4-bit KV-cache quantisation."
channel: "llm"
research: false
publishedAt: "2026-12-20T20:00:00+05:30"
readingTime: 3
tags: ["meta", "llm", "open-weights", "local-inference"]
sources:
  - title: "Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models"
    url: "https://research.meta.ai/blog/muse-glimmer-1-5"
    publisher: "Meta Superintelligence Labs"
    published: "2026-12-18"
  - title: "Muse-Glimmer-1.5-30B model card"
    url: "https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B"
    publisher: "Hugging Face"
    published: "2026-12-18"
  - title: "Muse Glimmer 1.5 evaluation methodology"
    url: "https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology"
    publisher: "Meta Superintelligence Labs"
    published: "2026-12-18"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

Meta released Muse Glimmer 1.5 on 18 December 2026, a 30-billion-parameter open-weight model with all artifacts under the Apache 2.0 licence. Its model card gives about 29.6 billion total parameters including the vision encoder, while the Hugging Face repository lists 29.78 billion parameters in BF16 tensors.

## Architecture and inputs

The model is a dense causal transformer with 52 layers and a hidden dimension of 6656, built on the Muse Glimmer 1.0 architecture. It pairs with a perception encoder of about 1.8 billion parameters (ViT-G/14, 50 layers).

Its attention pattern repeats three local layers to one global layer, with a sliding window of 2048 and 32 query heads against 2 key-value heads. It accepts text, image and video input and outputs text; audio input and output are not supported. Meta gives a knowledge cutoff of 28 February 2026, a vocabulary of 202,048 tokens and a maximum of 4,096 visual tokens per image.

## The context figure depends on quantisation

Meta releases full-precision BF16 weights, two quantised checkpoints (INT4 and NVFP4) and DFlash-2 speculative-decoding drafters with every checkpoint. It says that with 4-bit KV-cache quantisation, 32 GB of RAM is enough for a million tokens of context.

In Meta's quantisation table, memory for weights plus a 1M-token KV cache is about 22.1 GiB for INT4 and about 21.8 GiB for NVFP4. Meta reports average accuracy degradation of 1.3% for NVFP4 and 2.0% for INT4 against the full-precision model.

NVFP4 targets NVIDIA Blackwell-generation GPUs. Meta lists 4-bit deployment support starting at a 24 GB RTX 4090, RX 7900 XTX or Arc Pro B60 and a 32 GB Mac M4/M5, RTX 5090, Radeon AI PRO R9700 or Arc Pro B70.

## A local server and measured throughput

Meta also released muse-inference, an open-source local inference engine built on PyTorch, ExecuTorch and Helion. It starts a local HTTP server with tool-calling and multi-session support. Meta's documented commands are `uv pip install muse-inference`, then `muse-inference pull glimmer_1_5`, then `muse-inference serve`.

Meta reports decode throughput of 271.8 tokens per second for INT4 and 258.6 for NVFP4 on an RTX 5090 at 128 input tokens, and 55.6 on an Apple M5 Max. These are Meta's own figures.

## The vendor scorecard leads on agentic coding

Meta reports Muse Glimmer 1.5 at xhigh scoring 34 on the Artificial Analysis Intelligence Index v5.0.2, against 6 for Muse Glimmer 1.0 (high), 20 for Inkling 2 Mini (xhigh), 20 for Qwen 3.8-27B (xhigh) and 25 for Qwen4-35B-A3B (xhigh).

On DeepSWE v1.1, Meta's own evaluation table gives 74.1 for Muse Glimmer 1.5, against 4.4 for Muse Glimmer 1.0, 48.2 for Inkling 2 Mini, 49.1 for Qwen 3.8-27B and 63.0 for Qwen4-35B-A3B. Meta also reports OSWorld v2.1 of 32.1, Terminal-Bench 4.1 of 34.9, AutomationBench of 65.0, an Agent's Last Exam pass rate of 39.7 and an AA-Briefcase v1.1 Elo of 1547. All of these are vendor numbers from Meta's evaluation table.

## Factual knowledge is the open gap

The same table does not lead everywhere. On AA-Omniscience v1.1, Meta scores Muse Glimmer 1.5 at -5.9 and gives the best result in that row to Qwen4-35B-A3B at 2.0. On ScreenSpot Pro with Python, Inkling 2 Mini is best at 87.7 against 83.9 for Muse Glimmer 1.5.

On Siren AgentDojo, Meta reports attack pass@5 of 1.3 for Muse Glimmer 1.5 against 32.2 for Muse Glimmer 1.0, and benign pass@5 of 95.9.

## Limits noted in the model card

Meta recommends sampling with temperature 1.0, top_p 0.95 and top_k 64, and offers reasoning effort from low to xhigh. Its blog says the model cuts reasoning traces and tool calls to reduce output tokens, and that DFlash-2 drafters ship with every checkpoint.

The model card says it may still make errors in multi-step reasoning, particularly in novel scenarios, may produce inaccurate or biased responses, and has not been evaluated on all languages in its pre-training data. It also says quantised inference may show minor quality differences in edge cases and recommends human-in-the-loop confirmation for irreversible actions in agentic deployments. Meta says the model was post-trained to meet its safety bar and evaluated under the Meta Superintelligence Scaling Framework, with results in the model card.

When read on 20 December 2026, the Hugging Face page for the BF16 repository showed 817 likes, 4,645 downloads last month and an update date of 18 December 2026. The factual-knowledge row remains the scorecard's clearest gap.
