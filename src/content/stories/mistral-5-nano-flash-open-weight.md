---
title: "Mistral releases previews of two open-weight models built with Nvidia"
dek: "Mistral 5 Nano and Flash have 95 billion and 422 billion total parameters, under a modified MIT licence with a revenue condition."
channel: "llm"
research: false
publishedAt: "2026-12-18T06:00:00+05:30"
readingTime: 3
tags: ["mistral", "nvidia", "open-weight", "llm"]
sources:
  - title: "Mistral 5. Nano and Flash"
    url: "https://mistral.ai/news/mistral-5/"
    publisher: "Mistral"
    published: "2026-12-17"
  - title: "Mistral announces Nano and Flash, the first two Mistral 5 AI family models"
    url: "https://siliconangle.com/2026/12/17/mistral-announces-nano-and-flash-the-first-two-mistral-5-ai-family-models/"
    publisher: "SiliconANGLE"
    published: "2026-12-17"
  - title: "Mistral takes aim at China's open AI dominance with two new models"
    url: "https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/"
    publisher: "TechCrunch"
    published: "2026-12-17"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

## Two preview models arrive

Mistral AI announced the preview of the Mistral 5 model family on 17 December 2026, starting with Mistral 5 Nano and Mistral 5 Flash. Mistral nicknamed the two models the NemoChonks. Both are available through Hugging Face, OpenRouter, the Mistral platform and Mistral Vibe.

Mistral 5 Nano has 95 billion total parameters (7 billion active). Mistral says it delivers frontier-class intelligence at about one tenth the size of the average frontier model. Mistral 5 Flash has 422 billion total parameters (24 billion active).

## Built with Nvidia

Both models were developed with NVIDIA and the Nemotron Coalition. Mistral says they were pre-trained in partnership between the Mistral and Nemotron pretraining teams on the NVIDIA DSX AI Factory Platform, and post-trained by Mistral. The split matters to the company's account of the release: the pretraining was shared, while the post-training was done by Mistral. TechCrunch reports both models were pre-trained from scratch in collaboration with Nvidia, which Pierre Stock, Mistral's vice-president of science, said was necessary for the novel architecture.

Mistral says Mistral 5 Nano can run on a single NVIDIA Hopper GPU. TechCrunch reports Stock said Nano can run on a single NVIDIA H100 GPU, while Flash 5 needs eight H100s, four H200s, or two newer generation B200s or B300s. Stock said Mistral put a lot of emphasis on the models' attention mechanism to make them more suited for long and agentic sequences, according to TechCrunch.

## Vendor scores and comparisons

Mistral says Mistral 5 Flash scored 40.4 on the Artificial Analysis Intelligence Index. The company says Flash matches the performance of the latest models from DeepSeek, GLM and Qwen at a significantly smaller size. SiliconANGLE reports that on the Artificial Analysis index benchmark Mistral 5 Nano scores 35.6, one point above Anthropic's Claude Haiku 5.5.

TechCrunch reports Stock said Flash 5 is on par with DeepSeek's latest model but not yet as capable as Moonshot's Kimi K3.1. Stock said Flash 5 at 422 billion parameters is seven times smaller than Kimi, according to TechCrunch.

Mistral says preliminary refusal rates are 97.7% to 100% across several cyber benchmarks for malicious cyber requests, at or above Kimi K3.1 Pro and DeepSeek V4.1 Flash 1214. The company says Nano ties for the highest score among open models on the Artificial Analysis Cyber Index. Mistral also says external red teaming is ongoing and more safety results will follow in early January.

The Flash figure of 40.4 is Mistral's own score on the Artificial Analysis Intelligence Index, while the 35.6 figure for Nano reaches the article through SiliconANGLE's report. Both sets of numbers should be read as claims from the companies involved rather than independent findings.

## Pricing and the open-weight licence

Mistral 5 Flash is priced at $0.21 per million input tokens, $0.025 per million cached input tokens and $0.60 per million output tokens. Mistral 5 Nano is priced at $0.105 per million input tokens, $0.0125 per million cached input tokens and $0.30 per million output tokens.

Both models are available under the Mistral Ecosystem Open-Weight 5 licence. Mistral describes it as a modified MIT licence: free to use unless someone is making a lot of money from them, such as model hosters or big companies. The company's wording leaves the commercial line tied to revenue, with model hosters and large companies named as examples of users who would face the condition. Mistral says both are preview releases and that more improvement is coming.

## Where the two models fit

TechCrunch reports Stock said Nano is best suited for high-frequency work such as document analysis, while Flash 5 is best for finance, agentic engineering and cyber defence. Stock's comments separate the two use cases, with the smaller model aimed at repeated document work and the larger one at finance, agentic engineering and cyber defence. Mistral is pitching the pair as frontier-class models at a fraction of the parameter count and price of rivals.

The performance and safety figures published by Mistral are vendor numbers, and some of the comparisons come through third-party interviews rather than independent evaluation. The company says both are previews, with more improvement promised.
