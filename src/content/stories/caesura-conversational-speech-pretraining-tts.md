---
title: "A 515M speech model learned conversation before it learned to read"
dek: "Caesura's single-author preprint reports that pretraining on unscripted talk lowers validation loss and raises naturalness scores."
channel: "ml"
research: true
paper:
  title: "Learning to Speak Before Learning to Read: Conversational Speech Pretraining for Text-to-Speech"
  venue: "arXiv"
  id: "2612.05410"
  url: "https://arxiv.org/abs/2612.05410"
publishedAt: "2026-12-05T06:00:00+05:30"
readingTime: 4
tags: ["speech", "tts", "pretraining", "arxiv"]
sources:
  - title: "Learning to Speak Before Learning to Read: Conversational Speech Pretraining for Text-to-Speech"
    url: "https://arxiv.org/abs/2612.05410"
    publisher: "arXiv"
    published: "2026-12-03"
  - title: "Manifestro/caesura repository and model card"
    url: "https://github.com/Manifestro/caesura"
    publisher: "Manifestro on GitHub"
    published: "2026-12-03"
  - title: "manifestro/caesura-0.6B model weights"
    url: "https://huggingface.co/manifestro/caesura-0.6B"
    publisher: "Hugging Face"
    published: "2026-12-03"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

The preprint 'Learning to Speak Before Learning to Read: Conversational Speech Pretraining for Text-to-Speech' by Bagzhan Karl was submitted to arXiv on 3 December 2026 as arXiv:2612.05410. It presents Caesura, an English text-to-speech model built in two stages, with code and weights released under the Apache-2.0 licence.

## Conversation first, text later

The first stage pretrains a 515M speech language model without any text on about 96k hours of conversational speech, represented as Mimi codec tokens. No transcript enters this stage. The model learns the shape of spoken turns before it is asked to produce speech from a script.

The second stage fine-tunes the same model on 7,053 hours of transcribed speech. It places the script, a voice prompt and an optional turn of the other speaker before the target speech in one sequence. New inputs are initialised at zero, so fine-tuning starts exactly from the pretrained model rather than from a partly reset one.

## What the pretraining bought

With equal reading budgets, starting from the pretrained model gives a validation loss 0.19 nats lower on the first codebook and 0.86 nats lower on the acoustic codebooks than starting from scratch. Predicted naturalness measured by UTMOS is 0.9 higher. Single takes, though, are not read more accurately.

The conversational stage buys naturalness and a better fit to speech, not diction. The authors find that text normalisation, rather than phoneme input or model changes, fixes most reading errors on hard words.

## The other speaker is hardly used

The voice prompt is used strongly. The other speaker's turn is hardly used, so the generated reply does not yet take its manner from the other speaker. The dialogue framing is in the input format, but the model has not learned to mirror an interlocutor.

A manner level from calm to lively, applied with classifier-free guidance at inference, sets how many fillers the model adds. In the README, filler counts are 0.1, 2.4 and 3.3 per 100 words at manner levels 0, 1 and 2, with word error rates of 0.053, 0.043 and 0.066 on 30 held-out texts.

## The architecture in brief

The temporal transformer runs 2 prelude layers, a 4-layer core repeated 4 times with shared weights, and 2 coda layers at width 2048 with 16 heads. It predicts the first of 8 Mimi codebooks one frame at a time at 12.5 frames per second.

A separate 6-layer depth transformer of width 1024 predicts codebooks 1 to 7 from the temporal state and the codebooks before them, with the acoustic codebooks running one frame behind the first.

Each text token also carries the ARPAbet phonemes of its word, encoded by a small transformer and added to the token embedding, so that rare words and names are read from how they sound rather than from byte-pair pieces. Silence is masked after 7 silent frames in a row, which is 0.56 seconds at 12.5 frames per second. The mask removes the long dead air that sampling otherwise produces without changing the word error rate.

Long texts are spoken in pieces of up to 25 words at sentence boundaries, each continuing the previous piece's audio so that intonation and tempo run on across the boundary.

## Word error rates against commercial systems

On a 30-text comparison set, with the best of five takes chosen by a different recogniser than the one that scores it, and with no manner level, Caesura reached a word error rate of 0.016. With a single take it reached 0.025, against 0.014 and 0.002 for single takes of two commercial systems at the same speaking rate.

At 0.025 against 0.002, Caesura's best single take has 12.5 times the error rate of the better commercial single take. The best-of-five figure narrows the comparison but relies on a selector the scoring recogniser does not share.

The released checkpoint is about 620M parameters and the text-free pretrained model is 515M, both on Hugging Face. The README reports that 16 seconds of speech take about 5.5 seconds to generate on one NVIDIA RTX PRO 6000 with level guidance on. The package is installable from PyPI as caesura-tts, and the voice prompt is a 3 to 10 second 24 kHz mono WAV.

## Limits the authors name

The stated limitations are that the model is English only, that one voice per checkpoint works best and zero-shot voice cloning is not part of the release, that liveliness comes mostly from fillers and pauses because pitch and tempo vary less than in real speech, and that rare proper names remain the main source of errors.

The paper also reports what did not work, including an earlier line built on a full-duplex dialogue model. Both weights and code are permissively licensed, which makes the claims checkable by anyone with the hardware.
