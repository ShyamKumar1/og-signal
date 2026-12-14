---
title: "Tencent releases Hy ASR 3.0, claiming the lowest error rate across 24 public test sets"
dek: "The speech recogniser is built on Tencent's Hy3 language model and is available across Yuanbao, Tencent Cloud and customer service products."
channel: "llm"
research: false
publishedAt: "2026-12-14T22:20:00+05:30"
readingTime: 3
tags: ["tencent", "speech-recognition", "dialects", "llm"]
sources:
  - title: "Tencent Hy — Hy ASR 3.0"
    url: "https://hy.tencent.ai"
    publisher: "Tencent Hunyuan"
    published: "2026-12-14"
  - title: "Hy ASR 3.0 Technical Report"
    url: "https://arxiv.org/abs/2611.14908"
    publisher: "arXiv"
    published: "2026-11-11"
  - title: "腾讯混元发布语音识别模型 Hy ASR 3.0，支持 9 大汉语方言大区的方言识别"
    url: "https://m.ithome.com/html/1041750.htm"
    publisher: "IT之家"
    published: "2026-12-14"
  - title: "Tencent releases Hy ASR 3.0, a speech recognition model covering 9 dialect groups"
    url: "https://ai123.com/newshub/20750"
    publisher: "AI123"
    published: "2026-12-14"
timeline: []
claimsChecked: 0
lead: false
draft: false
---
Tencent Hunyuan released the speech recognition model Hy ASR 3.0 on 14 December 2026. Tencent said the model is built on its Hy3 large language model, with an acoustic encoder, an audio adapter and a language model decoder.

## An LLM decoder sits behind the transcript

The architecture combines an acoustic encoder, an audio adapter and a language model decoder, according to Tencent. The model supports external context including hotword lists, question-and-answer dialogues and summaries, and uses intra-utterance context to disambiguate homophonic and phonetically similar keywords.

That design places language-model context in the recognition path rather than treating transcription as an acoustic task alone. The three components and the context features are the technical details Tencent gives in the release.

## Nine dialect regions and eight Mandarin sub-regions

Hy ASR 3.0 supports nine major Chinese dialect regions, according to Tencent: Mandarin, Cantonese, Min, Wu, Hakka, Xiang, Jin, Gan and Hui. Mandarin support covers eight sub-regions: Southwestern, Northeastern, Jiaoliao, Central Plains, Jilu, Jianghuai, Beijing and Lanyin Mandarin.

The technical report, arXiv:2611.14908, was submitted on 11 November 2026 and says the model supports Mandarin Chinese, English and 13 Chinese dialect groups including Cantonese. Tencent said an internal human evaluation covered 13 Chinese dialects and 91 regional variants. That internal evaluation is separate from the public benchmark results in the technical report.

## The error rates Tencent reports

Tencent said Hy ASR 3.0 recorded the lowest aggregate error rate among evaluated models across Mandarin, English, Cantonese and dialects on 24 public test sets. The technical report reports aggregate error rates of 4.64 per cent for Mandarin Chinese, 5.22 per cent for English and 5.06 per cent for Cantonese on public benchmarks.

The report says those figures correspond to relative error rate reductions of about 2.7 per cent, 3.0 per cent and 11.0 per cent over the strongest non-Hy competitors: FunASR Flash, StepAudio 3 ASR Max and Qwen3 ASR Flash respectively. Those relative reductions compare against a different leading competitor for each language. On the report's aggregate figures, the error rates imply 95.36 per cent accuracy for Mandarin, 94.78 per cent for English and 94.94 per cent for Cantonese.

## Internal tests cover harder audio

Tencent said internal robustness tests gave character error rates of 2.35 per cent for long audio, 6.25 per cent for speech from elderly people and children, and 7.49 per cent for low-volume and noisy audio. The report says the model was evaluated on long-form speech, children's and older adults' speech, low-volume speech and speech in noisy environments.

Those are internal tests reported by Tencent and the paper's authors, separate from the results on the 24 public test sets. The three figures are character error rates, not the aggregate error rates used for the public benchmark comparison.

## The high-recall tier claims a 20-point gain

Tencent offers two hotword boosting tiers, a high-recall tier and a general tier. It said the high-recall tier improved recall by an absolute 20 percentage points over the general tier in real business tests on personal vocabulary sets.

The release states the gain only as an absolute figure. It does not give the general tier's recall rate in those tests, so the result cannot be converted into a relative percentage gain from the published claim. The 20-point figure is therefore a statement about recall on personal vocabulary sets, not a general accuracy score for the model.

## Where Hy ASR 3.0 is available

Tencent said Hy ASR 3.0 is available on Tencent Yuanbao, Tencent Cloud products including TokenHub, Tencent Cloud Speech Recognition, TRTC and Tencent Cloud WAND, as well as WorkBuddy, ima, Tencent Music and Tencent customer service. The model is therefore in Tencent's consumer and cloud products at launch, according to the company.

The next thing to watch is whether the accuracy margins over FunASR Flash, StepAudio 3 ASR Max and Qwen3 ASR Flash hold outside the report's 24 public test sets, particularly on the dialect and noisy-audio conditions that Tencent evaluated internally.
