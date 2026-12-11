---
title: "Google's Gemini Transcribe 1 puts batch word error rate at 2.2 per cent"
dek: "The batch model and its streaming sibling replace the Gemini 3.5 Transcribe names, cover 93 and 88 languages, and now caption every YouTube video."
channel: "ai"
research: false
publishedAt: "2026-12-11T14:20:00+05:30"
readingTime: 4
tags: ["speech-to-text", "google", "gemini", "asr"]
sources:
  - title: "Gemini Transcribe 1: Higher-accuracy AI speech-to-text"
    url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/"
    publisher: "Google"
    published: "2026-12-10"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

Google announced Gemini Transcribe Live 1 and Gemini Transcribe 1 on 10 December 2026. It describes them as the first Gemini Audio models to use a new naming system, replacing the Gemini 3.5 Transcribe names.

The split is by workload. Gemini Transcribe Live 1 handles real-time streaming for cascaded voice agents and live phone calls, including compressed 8 kHz telephony audio. Gemini Transcribe 1 handles batch transcription of pre-recorded audio up to 8 hours long in one request.

## Two models, two shapes of input

Live 1 is aimed at the audio a phone system actually produces. Google says it has stronger recognition for short, noisy spoken replies and for alphanumeric strings such as account codes. Those are two different failure modes: a clipped yes or no, and a string where one wrong digit changes the answer.

Transcribe 1 is aimed at the file. It returns word-level timestamps and can label up to 8 speakers on recordings under 15 minutes. The speaker cap and the duration cap are the sort of detail that decides whether a meeting-transcript product can use the model on its longest recordings or has to chunk them.

## 93 languages, 88, and a thousand custom terms

Transcribe 1 supports 93 languages and Live 1 supports 88. Both models accept up to 1,000 custom terms for contextual biasing, which is how a deployment teaches the recogniser product names, drug names or internal jargon that no general model would spell correctly.

Both models identify and return language tags for the spoken audio, so applications can route calls or apply regional formatting without manual language selection. Google says Transcribe 1 processes pre-recorded audio about 30 per cent faster than Gemini 3.5 Transcribe.

## The published error rates

On Artificial Analysis, Google cites a 2.6 per cent streaming word error rate for Live 1, third overall, and 2.2 per cent for Transcribe 1 on non-streaming audio, down from 2.6 per cent for Gemini 3.5 Transcribe. That is a 0.4 percentage point reduction, a small move at the level of aggregate error but a real one on a number that low.

On Voice Arena, Google says Live 1 ranks first for streaming on both word error rate and entity accuracy, and third for pre-recorded audio. On FLEURS, Google says both models deliver low error rates across 25 major languages, with 19 below 5 per cent word or character error rate, or 76 per cent of the tested languages.

Google says Live 1 holds up on the Simple Voice Queries streaming benchmark across 12 locales, staying close to its clean-speech accuracy under background noise. Google also says the published word error rates come from external benchmarks and its own comparisons; they are vendor-reported figures, as are the Voice Arena and Artificial Analysis placings.

## Where they are already running

Pipecat, Agora, LiveKit and Stream are integrating Gemini Transcribe Live 1, according to Google. Those are four real-time media and voice-agent platforms, so a streaming integration there reaches products that never touch a batch transcription API.

Developers can use both models through the Gemini API and Google AI Studio, and enterprises get general availability in Gemini for business through the API and console. For consumers the models are live in the Gemini app and in YouTube automatic captions on all videos including Shorts, and are rolling out on Chrome and Google Antigravity.

## Captions at YouTube scale

YouTube automatic captions are the largest deployment in the list by a wide margin, and the one where a fraction of a percentage point of word error rate is felt by more people than any benchmark. The same models doing live phone calls are doing the captions on Shorts, which is an unusually short path from an API launch to a consumer surface.

The naming change matters for anyone with Gemini 3.5 Transcribe in a config file. The new models carry new names, and the announcement presents them as replacements rather than aliases.

## The streaming figure is the one to watch

The interesting comparison is not the 2.2 per cent but the 2.6 per cent streaming figure next to it, and how much of the gap survives on the telephony audio Live 1 was built for. Google's own numbers put streaming behind batch, which is the ordinary result and still the one that decides whether a voice agent needs a second-pass batch correction.

The next thing to watch is a non-Google measurement of Live 1 on 8 kHz call audio, since that is the audio the model was built to handle and the one where the vendor's benchmark set is least able to speak for it.
