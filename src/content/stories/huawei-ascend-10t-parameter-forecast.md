---
title: "Huawei forecasts Chinese models will move from 1T to 10T parameters next year"
dek: "A vice president's remark at the Ascend conference describes a tenfold jump in model size, with no 10T model and no builder named."
channel: "technology"
research: false
publishedAt: "2026-12-13T22:20:00+05:30"
readingTime: 3
tags: ["huawei", "ascend", "china", "model-scaling"]
sources:
  - title: "2026 Ascend Open Source Software Conference: domestic models move from T level to 10T level"
    url: "https://www.jiemian.com/article/15440996.html"
    publisher: "Jiemian News"
    published: "2026-12-12"
  - title: "Huawei says China's AI models will jump from 1T to 10T parameters next year"
    url: "https://mlq.ai/news/huawei-says-chinas-ai-models-will-jump-from-1t-to-10t-parameters-next-year"
    publisher: "MLQ.ai"
    published: "2026-12-13"
  - title: "Ascend Says Its Software Ecosystem Is Now Largely on Par With CUDA as More Model Makers Work With It"
    url: "https://ayar.news/article/e0ab64e1-450c-4c89-949d-7077e3357258"
    publisher: "Ayar News, citing IT Home and CWW"
    published: "2026-12-13"
timeline: []
claimsChecked: 0
lead: true
draft: false
---

Zhang Xiwei, the Huawei vice president who heads the company's computing product line, used a software conference in Beijing to forecast a tenfold jump in the size of Chinese models. He spoke on 12 December at the 2026 Ascend Open Source Software Conference, held at the Zhongguancun International Innovation Center.

> "Next year, the parameter scale of domestic large models will accelerate from T level to 10T level."

Chinese large models are in the region of 1 trillion parameters today, according to the framing of the remark reported by Jiemian and IT Home. A move from the 1 trillion class to the 10 trillion class is a 10x increase in parameter count. Zhang named neither a 10 trillion parameter model nor the companies expected to build one.

## The forecast arrived without a model

What Zhang did claim for the present: trillion-parameter state-of-the-art models have already been trained natively on Ascend and released as open source. That covers the generation shipping now. The 10T generation exists in the speech only as a prediction, with no date beyond next year, no benchmark and no named builder. Most of the rest of the speech was about software.

## The stack, not the silicon

Zhang said the CANN community, Huawei's compute architecture for Ascend, has run as a community project since it was open-sourced. External developers make up more than 70 per cent of monthly active developers and contribute more than half of the code. Li Shouping, general manager of Huawei's Ascend computing basic software business, said the community has open-sourced more than 35 million lines of code over the past year.

Support for new framework versions now ships as official Ascend backends in more than 90 AI communities, according to Zhang, where it previously took one to two months of porting. He said Ascend will work natively with Triton, PyTorch, vLLM, SGLang and verl, and that Huawei plans to offer tens of thousands of development boards and community compute amounting to tens of thousands of cards.

## Six model families named as native

Zhang listed DeepSeek, MiniMax, Kimi, GLM, iFlytek Spark and China Telecom's Xingchen among models built natively on Ascend. Two of the partners then gave their own figures.

Feng Wen, MiniMax's chief architect, said the company's flagship M4 has 2.74 trillion total parameters and a context window of 1 million tokens. He said MSA2 and MFlashKV, developed with Ascend, reduced the KV-cache capacity required per token by 4 times. MiniMax claims throughput gains of 4.48 times in prefill and 8 times in decode. Those are the company's numbers, not independent measurements.

Moonshot AI said its Kimi K3.1 Pro completed day-zero adaptation and LoRA fine-tuning validation on Ascend supernodes. The fine-tuning validation ran on a 128-card Atlas 950 supernode. China Telecom said training throughput for its Xing 4.1-Preview mixture-of-experts model rose 15 per cent to 30 per cent, another vendor figure.

## Agentic AI, physical AI, driving

Zhang said Ascend will keep investing in agentic AI, physical AI and autonomous driving. He gave no targets for any of the three and no schedule, so the commitment is a direction rather than a plan.

## A report and a co-building initiative

Huawei, with the OpenAtom foundation and the China Academy of Information and Communications Technology, released a report on the development of the open intelligent computing ecosystem. The three also launched a co-building initiative for an open AI ecosystem. The conference ran under the theme of building a new ecosystem for AI.

The word ecosystem carried most of the weight. The argument is that model makers should not have to port their work onto a second stack, and that Ascend's software is now close enough that they need not bother. Huawei's case rests on adoption by named partners and on figures those partners supplied.

The next thing to watch is a model, not a forecast. A 10 trillion parameter model, trained natively on Ascend and released with weights, would test the claim. So far nobody has put one on the table.
