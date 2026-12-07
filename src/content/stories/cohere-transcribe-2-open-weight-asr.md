---
title: "Cohere releases two open-weight speech models and claims the small one matches the big"
dek: "Transcribe 2 and its 450-million-parameter Nano sibling ship under Apache 2.0, with Cohere reporting a 4.39 per cent English word error rate."
channel: "llm"
research: false
publishedAt: "2026-12-08T01:15:00+05:30"
readingTime: 3
tags: ["cohere", "speech-recognition", "open-weights", "asr"]
sources:
  - title: "Introducing Transcribe 2: the new frontier for open-weight speech recognition"
    url: "https://cohere.com/blog/transcribe-2"
    publisher: "Cohere"
    published: "2026-12-07"
  - title: "CohereLabs/cohere-transcribe-2.0 model weights"
    url: "https://huggingface.co/CohereLabs/cohere-transcribe-2.0"
    publisher: "Hugging Face"
    published: "2026-12-07"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

Cohere released Cohere Transcribe 2 and Cohere Transcribe 2 Nano on 7 December. The weights are on Hugging Face under the Apache 2.0 licence, with managed access through the Cohere API and Model Vault. A technical report accompanies the release.

Transcribe 2 has 2 billion parameters. Nano has 450 million, which is 22.5 per cent of the size. Both were trained from scratch.

## A conformer stack with a faster encoder

Both models use a conformer-based encoder-decoder. The encoder is a new FastConformer variant built with RoPE, RMSNorm and SwiGLU; the decoder uses grouped-query attention.

Fourteen languages are covered. English, French, German, Italian, Spanish, Portuguese, Greek, Dutch and Polish in Europe. Chinese, Japanese, Korean and Vietnamese in APAC. Arabic on its own. That list is narrower than the largest proprietary systems claim, and it is the one Cohere is putting weights behind.

## The headline English number

Cohere reports a word error rate of 4.39 per cent for Transcribe 2 on the seven public English datasets of the Hugging Face Open ASR Leaderboard. The company says that is the lowest of any open-weight model, and 1.87 percentage points better than the original Cohere Transcribe from March 2026.

It is also 3.45 percentage points better than OpenAI Whisper large-v3 on the same English average, which puts Whisper large-v3 at about 7.84 per cent on that measure. These are Cohere's figures, not an independent run.

On FLEURS, Transcribe 2 averages 2.99 per cent word error rate across 14 languages. Cohere says that is within 0.3 percentage points of Microsoft MAI-Transcribe-2 and ElevenLabs Scribe v3, two systems it does not beat.

## Far-field audio is where the gap widens

On CHiME-6, the far-field multi-speaker set, Transcribe 2 records 13.26 per cent word error rate. Cohere says that is 38 per cent lower than ElevenLabs Scribe v3 and 35 per cent lower than Whisper large-v3.

Far-field audio is meetings, rooms and distance from the microphone. It is where recognition usually degrades, so a strong result on clean English does not carry across. On this set the absolute number, 13.26 per cent, is the useful one; the two relative comparisons depend on how the vendor ran its competitors.

## The small model's claim

Nano records 5.22 per cent on English. Cohere says that beats ElevenLabs Scribe v3 and Mistral Voxtral Mini Transcribe 3, and that it matches the accuracy of the original Transcribe at a quarter of its size. Matching a predecessor is a narrower claim than beating a rival, and both are vendor numbers.

On the Open Universal Arabic ASR Leaderboard, Transcribe 2 scores 19.96 per cent and Nano 22.29 per cent word error rate, a gap of 2.33 points between them. Both beat Cohere Transcribe Arabic, which led that leaderboard in July 2026.

## Timestamps, detection and transcript style

The v2 family adds word-level timestamps, produced in the same encoder pass using a Bayes Risk CTC objective. It adds automatic language detection, and a choice between verbatim and clean transcripts.

Cohere says turning on language detection changes word error rate by no more than 0.37 percentage points on any multilingual benchmark it tested. That figure matters because detection is the feature that would otherwise cost accuracy on mixed-language audio.

Cohere also says both models set what it calls a new Pareto frontier for offline processing, and reach state-of-the-art serving throughput on vLLM. The models ship with day-one support in dictation apps including Superwhisper, Handy and Spokenly, which is where most people will meet them before they touch the weights.

## What the release does not settle

Every accuracy and throughput figure here is vendor-reported. Open weights make the English claim testable, and an Apache 2.0 licence removes the usual obstacle to trying it in-house.

The question worth asking is whether 4.39 per cent survives audio that is not in the leaderboard's seven sets: accented speech, overlapping speakers, telephone bandwidth, the sound of a kitchen. The release does not answer it. The weights do let someone else ask.
