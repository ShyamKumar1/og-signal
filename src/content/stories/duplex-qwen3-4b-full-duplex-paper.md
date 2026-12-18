---
title: "A 4B language model that listens and speaks on an 80 ms clock"
dek: "The Duplex-Qwen3-4B preprint trains on synthetic turn-taking conversations and releases weights and datasets, but stops short of speech-to-speech."
channel: "ml"
research: true
publishedAt: "2026-12-18T14:00:00+05:30"
readingTime: 3
tags: ["full-duplex", "speech", "qwen", "arxiv-paper"]
sources:
  - title: "Duplex-Qwen3-4B: A Full-Duplex Language Model That Listens While It Speaks"
    url: "https://arxiv.org/abs/2612.28729"
    publisher: "arXiv"
    published: "2026-12-17"
  - title: "duplex-qwen3-4b model card"
    url: "https://huggingface.co/aradhye/duplex-qwen3-4b"
    publisher: "Hugging Face"
    published: "2026-12-17"
timeline: []
claimsChecked: 0
lead: false
draft: false
paper:
  title: "Duplex-Qwen3-4B: A Full-Duplex Language Model That Listens While It Speaks"
  venue: "arXiv"
  id: "2612.28729"
  url: "https://arxiv.org/abs/2612.28729"
---

A new arXiv preprint presents Duplex-Qwen3-4B, a full-duplex language model that speaks and listens on the same clock. The paper, arXiv 2612.28729, was submitted on 17 December 2026 by author Aradhye Agarwal. Full-duplex here means the model can listen while it speaks, rather than waiting for a turn to end before processing the other side.

## One token in, one token out, every 80 ms

The model is built from Qwen3-4B-Instruct-2507 and runs on an 80 ms clock. In every frame it reads one token from the other side, whose words arrive as they are heard, and writes one of its own, either a word piece or silence. A factored output head separates when to speak from what to say.

The clock gives both sides a shared step: one token arrives from the other side and one token leaves from the model. Silence is an output the model can choose, so deciding not to speak is part of the same step as deciding what to say. That design makes speaking and listening two sides of the same process rather than alternating turns. The 80 ms step is the unit that both the input stream and the output stream advance on.

## Synthetic conversations and two-sided training

The model is trained on 4,237 synthetic conversations totalling 65.8 hours, written from a registry of 397 turn-taking cases, spoken with text-to-speech and force-aligned so that every word has a time. The data also includes 1,000 synthetic collisions. Force alignment gives each word a timestamp, which ties what was said to when it was said in the training conversation. The registry of 397 turn-taking cases supplies the conversation patterns, text-to-speech turns the scripts into audio, and the alignment keeps the timing of every word.

No action in the training data depends on words the speaker could not yet have heard. Every conversation is trained from both sides, so one checkpoint can play the assistant or the user, and two copies can talk to each other in self-play. Training from both sides means the same weights cover both roles in a conversation.

## Speaking first, waiting, and self-play

Told to speak first, the model starts within 1 second in 99-100% of held-out openings. Told to wait, it never does. The two results test opposite timing instructions: one asks the model to begin, and the other asks it to hold back.

In self-play the model settles simultaneous starts with spoken backoffs and follows spoken timing rules. Those results are reported in the preprint by the author, and the figures cited here come from that report rather than from an outside evaluation.

## Why the timing tests matter

The timing tests are the clearest evidence in the preprint for the design. The model does not only produce a plausible reply. It reacts to a cue about when to start and when to wait, and in self-play two copies negotiate simultaneous starts without a third controller. The preprint reports these turn-taking results rather than a full speech-to-speech evaluation, and the paper's contribution is the language-model side of that loop.

## A backbone rather than a finished system

Because its input and output are token streams on a speech-rate clock, the model is designed as the backbone of an open-source full-duplex speech-to-speech model. The paper stops short of a working speech-to-speech system: it presents the language model that handles the turn-taking stream, not an end-to-end system that takes in audio and returns audio.

The author releases the weights and both datasets, and the model is published at huggingface.co/aradhye/duplex-qwen3-4b. The preprint runs to 24 pages with 9 figures and 16 tables.

The next step the paper points to is a full-duplex speech-to-speech model built on this kind of backbone. The weights and datasets are now public for others to test that path, and the preprint gives the training recipe and the timing tests for anyone who wants to reproduce or extend them.
