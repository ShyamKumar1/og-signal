---
title: "Kakao puts a 1.53 billion parameter omnimodal model on Hugging Face"
dek: "kanana-2-o-1.3b reads text, images and audio in one request on the device, under a licence that permits commercial use, with a 4-bit branch alongside."
channel: "llm"
research: false
publishedAt: "2026-12-11T14:20:00+05:30"
readingTime: 4
tags: ["kakao", "open-weights", "omnimodal", "on-device"]
sources:
  - title: "카카오, 온디바이스 옴니모달 AI 모델 오픈소스 공개…기기에서 텍스트·이미지·음성 이해"
    url: "https://www.kakaocorp.com/page/detail/12224"
    publisher: "Kakao"
    published: "2026-12-11"
  - title: "kakaocorp/kanana-2-o-1.3b model card"
    url: "https://huggingface.co/kakaocorp/kanana-2-o-1.3b"
    publisher: "Hugging Face"
    published: "2026-12-11"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

Kakao released kanana-2-o-1.3b as open weights on Hugging Face on 11 December 2026. The model takes text, image and audio input in a single request and responds in text, and supports Korean and English.

The release is about 1.53 billion parameters in total, made up of a 1.29 billion parameter language model, a 98.7 million parameter vision encoder, a 122 million parameter audio encoder, a 6.8 million parameter vision projector and an 11 million parameter audio projector. Those parts add up to 1.5285 billion, which the model card rounds to 1.53 billion. The language model is Kakao's kanana-2-1.3b-instruct, carried over with the vision and audio encoders attached.

## A quantised branch and a draft model

Kakao published a second checkpoint in 4-bit W4A16 form, which it says reduces memory use to about one third. A third, kanana-2-o-1.3b-dflash2, is a draft model of about 259 million parameters for speculative decoding. The 4-bit branch is the variant aimed at constrained memory; the draft model is the one that makes the decoding loop cheaper.

Kakao says inference on the device means photos and audio do not have to be sent to an external server, and the model works where network connections are unstable. That is the whole commercial argument for shipping weights rather than an endpoint.

## Captions arrive while the audio does

The model transcribes and translates between Korean and English while audio is still arriving, emitting text in short blocks for live captions and interpretation. It transcribes conversations of up to 7 speakers and up to 20 minutes with speaker labels and timestamps. Functions can be called from typed or spoken requests through the standard OpenAI tools interface, so a spoken request can trigger the same tool call as a typed one.

## Scores from Kakao's own 52 items

In Kakao's internal evaluation of 52 benchmark items across six categories, the model scored 74.1 on Korean image understanding and 65.6 on Korean audio understanding, the highest averages among the models compared. The Korean image score was 13.1 points above Naver's HyperCLOVAX-SEED-Omni-8B. The Korean audio score was 0.3 points above Krafton's Raon-Speech-9B.

Those are vendor numbers on a vendor-chosen set of items, and the 8.5 point gap between the image and audio scores is the more telling figure than either average on its own. The 0.3 point audio lead over Raon-Speech-9B is barely a lead at all.

## The general benchmarks

On the model card's general benchmarks against LiquidAI's LFM3-Omni-2B, the model scored 45.11 on MMMU, 29.71 on MMMU-Pro, 68.30 on MathVista mini, 92.08 on ScienceQA, 74.23 on MMBench English and 69.80 on RealWorldQA.

On text benchmarks against the same 2 billion parameter comparison model it scored 6.71 on MT-Bench, 6.64 on KoMT-Bench, 36.67 on IFBench, 71.52 on BFCL-v3 live, 66.14 on MBPP, 57.76 on GSM-Plus, 39.44 on KMMLU, 42.61 on HAERAE-Bench and 14.35 on KoSimpleQA.

The spread is wide: 92.08 on ScienceQA and 14.35 on KoSimpleQA are both from the same checkpoint, and on the text side 39.44 on KMMLU sits well below 57.76 on GSM-Plus. A 1.29 billion parameter language model carrying two encoders is not going to be uniform across that range.

## Built in-house, tuned for Korean

Kakao's Noh Byung-seok, who leads performance on its unified foundation models, said the company developed every component in-house, from the vision and audio encoders to the audio tokenizer, decoder and speech synthesis module, and optimised them for Korean.

Kakao said in October 2026 at its if(kakao)26 developer event that it would release the components of its omnimodal model in stages, publishing a vision encoder in October and an audio encoder in December before the combined model. The combined release is the one that closes that sequence.

## What the licence and the card restrict

The model weights are released under the Kanana Open License, which allows commercial use under set conditions. Those conditions are the part a team deploying this has to read, whatever the headline allowance says.

Kakao says safety evaluations were run on the original BF16 model and that the quantised version was not evaluated separately. The model card says the model is not designed for medical, legal or other high-stakes domains, and is not intended for identifying people from images or voice. On a phone, that last restriction is worth repeating to whoever writes the app.

Kakao says it plans to improve real-time transcription, translation accuracy and response latency, and to apply the model in its own services. The next thing to watch is an evaluation of the 4-bit checkpoint on the same 52 items, since that is the checkpoint a memory-constrained deployment would run and the only one Kakao says was not separately tested.
