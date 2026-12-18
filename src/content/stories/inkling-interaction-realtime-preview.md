---
title: "Thinking Machines opens a limited preview of its real-time Inkling Interaction"
dek: "The model listens, watches and speaks at once, but the US playground caps users at 15 six-minute sessions a day and there are no open weights."
channel: "llm"
research: false
publishedAt: "2026-12-18T14:00:00+05:30"
readingTime: 3
tags: ["thinking-machines", "real-time", "multimodal", "model-preview"]
sources:
  - title: "Introducing Inkling Interaction"
    url: "https://thinkingmachines.ai/news/inkling-interaction/"
    publisher: "Thinking Machines Lab"
    published: "2026-12-17"
  - title: "Interaction Models: A Scalable Approach to Human-AI Collaboration"
    url: "https://thinkingmachines.ai/blog/interaction-models/"
    publisher: "Thinking Machines Lab"
    published: "2026-05-11"
  - title: "Thinking Machines launches its real-time AI model in limited preview, about seven months after first showing it"
    url: "https://techcrunch.com/2026/12/17/thinking-machines-launches-its-real-time-ai-model-in-limited-preview-about-seven-months-after-first-showing-it"
    publisher: "TechCrunch"
    published: "2026-12-17"
timeline: []
claimsChecked: 0
lead: true
draft: false
---

Thinking Machines Lab released Inkling Interaction in a limited public preview on 17 December 2026, about seven months after its May 2026 research preview of interaction models. The playground at playground.thinkingmachines.ai is free in the United States to anyone 18 or older who signs up or uses an existing Tinker account and verifies a payment method. A hold may appear on the card, but no charge is made. The preview is limited to the United States and to that web playground.

## A preview with a six-minute ceiling

Each user gets up to 15 sessions a day, each up to 6 minutes, or 90 minutes a day in total. The cap shapes what the preview can show: a live conversation with a model that listens, watches video and speaks at the same time. Interaction models are designed to take in audio, video and text continuously and to think, respond and act in real time, with interactivity built into the model rather than added by external scaffolding.

Access is a free playground rather than an open release. The company has published no API pricing and no open weights for Inkling Interaction, and the Interaction API is in preview for a small group of design partners with a waitlist. Thinking Machines plans to open it to everyone in the coming months. MCP access will be available through the API, not the playground.

## The model listens while it watches and speaks

Inkling Interaction belongs to the Inkling 2 family and has about 410 billion total parameters and about 11.6 billion active parameters, up from 276 billion total parameters in the May research preview. At any micro-turn it can fork a short-lived branch that calls a tool directly or starts a longer-running backend session, then merges the result back into the main stream. In the playground, it uses Inkling 2 Small, a 594 billion total parameter model at low reasoning effort, as its backend model.

## Audio tokens halved to 10Hz

Thinking Machines halved the audio token rate from 20Hz to 10Hz, so each 200ms frame carries 2 audio tokens each for input and output instead of 4. The full-duplex training data grew 4 times, to 400 billion tokens. After pretraining, the model was mid-trained on 500 billion tokens in a long-context setup.

## Benchmarks come from the company's own table

On Artificial Analysis's Speech to Speech Index, Inkling Interaction scores 86.9 in standalone mode and 87.4 with an Inkling 2 backend, against 86.6 for Gemini 4 Live, according to the company's own table. The same table gives it 80.9 on QIVD against 68.4 for Gemini 4 Live, 52.3 on ProactiveQA against 49.8, and 48.9 on InteractionBench against 31.3. Those are vendor-reported comparisons, not independent evaluations.

Artificial Analysis measurements on Big Bench Audio put the model's time to first audio at about half a second. TechCrunch reports 0.55 seconds against 0.41 seconds for Gemini 4 Live.

## What the playground will not do

The playground samples video at 1 frame per second, so it can miss fast movements. The model and API support higher frame rates. Artefacts created in the playground last only for the session and cannot be exported or downloaded, and web pages it builds are delivered as a single HTML page.

Playground sessions are recorded and stored for trust and safety purposes and are not used to train the company's models.

## Four limits the company lists

Thinking Machines lists four limitations. The model often waits until the user has finished speaking before calling tools. It can lose track of dependencies across chains of dozens of dependent calls when standing alone. The playground's 1 frame per second video rate can miss fast motion. And it may hallucinate roughly legible text rather than say it cannot read it.

The next point to watch is the API waitlist and the wider opening the company says is coming, along with any independent tests of the vendor-reported comparisons.
