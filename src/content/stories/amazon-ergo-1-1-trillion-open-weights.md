---
title: "Amazon releases a 1.1 trillion parameter open-weights model built in 11 months"
dek: "The company's first in-house open-weights model uses 55 billion of its 1.1 trillion parameters per token and ships under a licence that is Amazon's own"
channel: "llm"
research: false
publishedAt: "2026-12-02T01:15:00+05:30"
readingTime: 3
tags: ["amazon", "open-weights", "mixture-of-experts", "bedrock"]
sources:
  - title: "Introducing Amazon Ergo"
    url: "https://www.aboutamazon.com/news/aws/amazon-ergo"
    publisher: "Amazon"
    published: "2026-12-01"
  - title: "Amazon-FMR/Ergo model repository and licence"
    url: "https://huggingface.co/Amazon-FMR/Ergo"
    publisher: "Hugging Face"
    published: "2026-12-01"
timeline: []
claimsChecked: 0
lead: true
draft: false
---

Amazon released Amazon Ergo on 1 December 2026, a mixture-of-experts transformer with 1.1 trillion parameters in total and 55 billion used for each token. The company calls it an agentic reasoning model for software engineering and agentic workflows, and it is fully open-weights.

## An Amazon licence, not an OSI one

The weights sit on Hugging Face under the Amazon Ergo Open-Weights License. It is free of charge and permits running, fine-tuning, modifying and redistributing the model and building it into commercial products, subject to an acceptable use policy. That is a broad grant. But the licence is Amazon's own text, not an OSI-approved one, so the terms are set by the party that also sells the hosted version.

## Speed and price per task instead of top scores

Amazon is selling throughput. On Bedrock, served on AWS Trainium3, Ergo runs at more than 400 output tokens per second, which Amazon says is more than twice as fast as comparable models. Pricing is 1 US dollar per million input tokens and 3 US dollars per million output tokens.

A Turbo mode pairs Trainium3 with Trainium3SR, an SRAM-based chip for the token generation phase, and reaches 2,200 output tokens per second, nearly five times the standard speed. Turbo is in limited preview, with pricing to be announced later, so the cheaper-per-token story currently rests on the standard tier.

The company also frames the model around cost per finished task rather than per token. On a benchmark called AI SWE, Amazon says Ergo averages 14.3 minutes and 1.41 US dollars per task, which it describes as 50 per cent faster than Kimi K3.1 Pro at about 10 per cent lower cost.

## The benchmark table belongs to Amazon

Every figure here is a vendor number. Amazon says Ergo ranks first among US open-weights models on all seven coding benchmarks it reports, and first or second among all the open-weights models it compares against. It publishes no independent replication.

Amazon tested the model on held-out tasks drawn from its own businesses, from retail to chip design, with the task data kept out of training. It says Ergo outperforms every open-weights model tested there, as well as the previous-generation proprietary models GPT-5.5 and Opus 4.8. Those are Amazon's tasks, Amazon's scoring and Amazon's choice of baselines.

## Compute efficiency measured on private data

The base-model comparison is more specific and correspondingly harder to check. Amazon estimates Ergo's base model is 19.6 times as compute-efficient as Kimi K2 Base on code and 5.9 times as efficient on documents. Efficiency here means the ratio of compute needed to reach a fixed loss in nats per byte, measured on two held-out datasets that are not public.

On code, Amazon reports lower loss than every model it scored from other labs, including the post-trained Kimi K3.1 Pro and Kimi K3, at 0.1559 against 0.1564 nats per byte. On documents it is 0.0002 behind Kimi K3. A gap that narrow is evidence about a training recipe under a particular measurement, not a demonstration that Ergo answers better in use.

## Built in 11 months, with 96 per cent goodput

Amazon says it built the pretraining infrastructure from scratch in 11 months. The system is fault-tolerant and bitwise deterministic, reached 96 per cent goodput through pretraining, and ran without loss spikes from start to finish. Goodput of that kind is Amazon's own figure.

Before release, Ergo was evaluated on harmful content, agentic behaviour and privacy. Third-party firms tested it under Amazon's Frontier Model Safety Framework, covering offensive cyber operations, chemical, biological, radiological and nuclear capability, loss of control and harmful manipulation. The results of those tests are not published in the announcement.

## The model ships on Bedrock and in Kiro

On Bedrock, Ergo runs with zero data retention, on infrastructure built on the AWS Nitro System with zero operator access. Amazon says prompts and outputs are not stored or used to train models. Ergo was available in Kiro on the day of the announcement, so the coding assistant is the first place developers can meet it.

The open questions are the licence and the benchmarks, not availability. A trillion-parameter model released under a company's own terms, scored entirely by the company that built it, sets a template other labs can copy without adopting an OSI licence.
