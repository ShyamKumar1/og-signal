---
title: "Google's Gemini Decision 2 returns probabilities at a flat input price"
dek: "Google says the model ties for first at 79 on the Artificial Analysis Decision Index, up 13 points, but migration requires recalibrating thresholds."
channel: "llm"
research: false
publishedAt: "2026-12-16T14:00:00+05:30"
readingTime: 3
tags: ["google", "gemini", "models", "pricing"]
sources:
  - title: "Gemini Decision 2: A frontier decision model"
    url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/"
    publisher: "Google (The Keyword)"
    published: "2026-12-15"
  - title: "Google Releases Gemini Decision 2 for Probability-Based AI Decisions"
    url: "https://unite.ai/google-releases-gemini-decision-2-for-probability-based-ai-decisions"
    publisher: "Unite.AI"
    published: "2026-12-15"
  - title: "Google launches Gemini Decision 2: tied for first on the Decision Index, faster at the same price"
    url: "https://neuralbrew.ai/en/articles/2026/12/google-gemini-decision-2-ties-top-decision-index-nvidia-nemotron-3-5-decision"
    publisher: "Neural Brew"
    published: "2026-12-15"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

Google announced Gemini Decision 2 on 15 December 2026 in a post on its blog. The model is available through the Gemini Decisions API in Google AI Studio and in public preview in Gemini for business. Gemini Decision 2 follows Gemini Decision 1, which launched the Decisions API in November 2026. Google says teams inside Google and external developers have scored more than 30 billion decisions through the Gemini Decisions API since it launched last month.

## A model that returns probabilities

A decision model takes an input together with fixed questions and returns probability scores for each option in one step rather than generating text word by word. The Gemini Decisions API launched with Gemini Decision 1 in November 2026.

Google says Gemini Decision 2 ties for the top spot on the Artificial Analysis Decision Index with a score of 79, up 13 points from Gemini Decision 1. That places the earlier model at 66 by simple subtraction. Google says the model lowers end-to-end API latency to 120 to 170 milliseconds.

These performance figures are Google's own claims about the model's results and latency. The company does not present them as independently measured in its post.

## Price per request, not per token of output

Gemini Decision 2 costs $0.10 per 1 million input tokens with $0 for output tokens, the same price as the first model. There is a no-cost tier in Google AI Studio for prototyping. Google says shared input is billed once per request regardless of how many questions are evaluated, with no output-token charges and no variable thinking-token bills. That structure means a request with many questions does not multiply the input charge as the question count rises.

Google says the model accepts text, images, audio, video and PDFs. Its largest gains, according to Google, are on multi-step reasoning, 256K long-context evaluation, rubric scoring, multilingual understanding and native multimodal tasks.

Unite.AI reports that a single request can contain 1 to 1,000 independent yes or no, fixed-choice or ordered rubric questions within a 262,144-token context window covering the input and all questions. Unite.AI reports that answers include calibrated probabilities and confidence scores. Migrating from Gemini Decision 1 requires recalibrating thresholds because yes or no probabilities now span the full 0 to 1 range.

Google says existing users should update their model code to gemini-decision-2 and follow a calibration migration guide.

## Where Google uses the API itself

Google says YouTube uses the Decisions API to evaluate content quality signals for its recommendation system. Google's Shopping retrieval team uses the Decisions API to prefer reliable, competitively priced offers over listings with high shipping fees or higher total prices. According to Google, that turns a long instruction with more than 10 quality preferences into one decision.

Google lists support through OpenRouter, LangChain, Vercel, LiteLLM, Pydantic AI, Pipecat, LiveKit and OpenCode, alongside Google's own SDKs. Google says an example of the API shows scoring a video across yes or no, multiple-choice and rubric questions in one call, using the google-genai Python client with api_version v1beta.

## Support and examples

Those integration names are Google's own list of supported tooling. The example also shows how the API is meant to be called from Python rather than through a chat interface.

## The limits in the preview

Neural Brew reports that the model has no text generation, function calling, batch API or caching. Neural Brew also reports that the Google Cloud preview offers no fine-tuning and no data residency commitment on the US and EU endpoints for as long as the preview lasts. Neural Brew reports that data sent on the free AI Studio tier may be used to improve Google's products, which is not the case on the paid tier. Those limits come from Neural Brew's report rather than from Google's announcement.

The next thing to watch is whether teams with tuned thresholds can absorb the recalibration, and whether the missing features and data residency terms change when the model leaves preview.
