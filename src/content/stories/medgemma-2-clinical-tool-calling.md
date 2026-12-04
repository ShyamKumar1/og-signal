---
title: "Google's MedGemma 2 can query health records and still may not be used for diagnosis"
dek: "The Gemma 4-based model adds SQL, FHIR and Python tool calls for clinical work, under terms that bar it from directly informing diagnosis."
channel: "ai"
research: false
publishedAt: "2026-12-04T14:15:00+05:30"
readingTime: 3
tags: ["medgemma", "google", "health-ai", "open-models"]
sources:
  - title: "Introducing MedGemma 2: Our most capable open model for health AI developers"
    url: "https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/"
    publisher: "Google Research"
    published: "2026-12-03"
  - title: "Introducing MedGemma 2: our most advanced open model for healthcare"
    url: "https://blog.google/innovation-and-ai/technology/health/medgemma-2/"
    publisher: "Google"
    published: "2026-12-01"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

Google Research announced general availability of MedGemma 2 on 3 December 2026. The model is built on Gemma 4 and adds native medical tool calling and grounding.

It comes in two bfloat16 base sizes: a 26B mixture of experts that activates 4B parameters per token, and the smaller E4B model. The two are aimed at different machines, and the gap between them is the most practical thing in the release.

## Three memory footprints for one family

The 26B mixture-of-experts model runs at 16-bit precision in about 58 GB of inference memory on a single GPU of 80 GB or more, such as an NVIDIA RTX PRO 6000, an H100 or an A100.

E4B needs about 18 GB at 16-bit precision on a single 24 GB GPU, such as an L4 or an RTX 4090, or a 24 GB or larger MacBook Pro. A mixed-precision 4-bit build of E4B uses about 4 to 5 GB and runs on Android and iOS phones and tablets, on desktops, and on Google's Pixel TPU through LiteRT-LM.

That last figure is the one that changes who can run the model. A hospital that will not send records to a third party can put the small build on hardware it already owns.

## The model calls tools instead of reciting answers

Google says MedGemma 2 can generate SQL and FHIR queries to retrieve and reason over a patient's longitudinal history. It can also write Python that developers run in a sandbox to compute clinical scores and formulas.

Tool calling matters more here than in a general chat model. A clinical score is arithmetic over named inputs, and a model that writes the calculation for a sandbox to execute is doing something a model that states the score from memory cannot verify. Grounding works the same way: the claim is that answers point at retrieved material rather than recall.

## The benchmark gains are relative

On MedAgentBench, a virtual FHIR electronic health record benchmark, Google reports MedGemma 2 improving relative accuracy over Gemma 4 by 6 per cent for the 26B model and 9 per cent for E4B.

On AgentEHR, an SQL-based record benchmark, Google reports an F1 improvement over Gemma 4 of 31 per cent relative for the 26B model and more than 2.5 times the F1 score for E4B.

On the MedCalc-Bench-Verified subset, the reported relative accuracy improvement is 10 per cent for the 26B model and 56 per cent for E4B. On an internal grounded clinical question-answering benchmark, the reported relative grounding accuracy gains are 5 per cent and 11 per cent.

Every one of those figures is a vendor number, measured against Gemma 4 rather than against another medical model, and the grounding benchmark is internal to Google.

## The first MedGemma reached a wide audience

MedGemma, released in 2025, has been downloaded more than 10 million times by more than 60,000 unique users, who have contributed more than 1,000 derivative models, according to Google.

Google also says the research behind MedGemma was published in Nature Medicine, and that the model has been referenced in more than 2,000 publications. Those are Google's counts, and they describe a research community rather than a deployed clinical system.

## The terms stop short of diagnosis

Google's terms state that the models are not intended to be used without validation and adaptation, and that their outputs are not intended to directly inform clinical diagnosis, patient management or treatment recommendations.

MedGemma 2 is available on Hugging Face, LiteRT-LM, llama.cpp, Ollama, Unsloth and MLX, and through Google Cloud Model Garden. It is released under the Health AI Developer Foundations terms of use rather than an open-source software licence.

So the weights are open to download and the use is bounded. A developer can build a record-querying assistant, a coding aid or a triage prototype; the same document that grants the download rules out pointing the output at a diagnosis.

The next thing to watch is validation outside Google. The gains reported here are measured against the previous model, and a hospital deciding whether to adopt MedGemma 2 needs numbers from its own records and its own patient population.
