---
title: "Loops in pretrained language models mostly refine an existing prediction"
dek: "An arXiv preprint finds reasoning gains saturate near the default loop count, while extending a chain of thought helps more at matched compute."
channel: "ml"
research: true
publishedAt: "2026-12-18T06:00:00+05:30"
readingTime: 3
tags: ["language-models", "reasoning", "arxiv", "research"]
sources:
  - title: "Do Loops Count as Reasoning Steps? On the Nature of Recurrence in Pretrained Looped Language Models"
    url: "https://arxiv.org/abs/2612.25599"
    publisher: "arXiv"
    published: "2026-12-15"
  - title: "Do Loops Count as Reasoning Steps? — project page"
    url: "https://zhusq20.github.io/LoopMechanism/"
    publisher: "Paper authors"
    published: "2026-12-15"
  - title: "Paper page: Do Loops Count as Reasoning Steps?"
    url: "https://huggingface.co/papers/2612.25599"
    publisher: "Hugging Face"
    published: "2026-12-17"
paper:
  title: "Do Loops Count as Reasoning Steps? On the Nature of Recurrence in Pretrained Looped Language Models"
  venue: "arXiv preprint, cs.LG"
  id: "arXiv:2612.25599"
  url: "https://arxiv.org/abs/2612.25599"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

## A paper looks inside recurrent loops

The paper "Do Loops Count as Reasoning Steps? On the Nature of Recurrence in Pretrained Looped Language Models" was submitted to arXiv on 15 December 2026 as arXiv:2612.25599. Authors are Siqi Zhu, Zhanyang Jin, Suozhi Huang and Jiaxuan You; the Hugging Face paper page lists the University of Illinois at Urbana-Champaign affiliation. The paper is filed under Machine Learning (cs.LG) and cross-listed under Artificial Intelligence (cs.AI).

Looped language models scale test-time computation by repeatedly applying a shared block of Transformer layers. The authors examine the next-token predictions and hidden states of open-weight models after each loop and intervene on the hidden states. The paper's abstract says it studies open-weight models and does not evaluate closed frontier systems.

## Loops refine predictions more than they reason

The paper finds loops do not generally correspond one-to-one to reasoning steps. It reports that a later loop keeps the top-ranked token and raises its probability for 42% to 68% of generated tokens and replaces it for 3% to 22% in every model.

The paper reports reasoning accuracy gains saturate near the default loop count. It also reports that the most likely next token stabilises whether the hidden state converges, drifts or cycles. Late loops still build representations for later tokens, which non-looped models build in their early layers, according to the paper.

The authors' project page says the experiments cover 5 model families and 8 open-weight models. At their last default loop, the project page says six of eight models changed their top token at only 0.5% to 4.0% of generated positions, while Inkling-F and Inkling-B still switched at 18.5% and 23.5%.

## Longer chains of thought helped more

The paper reports that in its experiments extending a chain of thought raised reasoning accuracy more than adding loops at matched compute. The project page says on 128 GSM8K problems with Inkling-V, one loop solved 44 problems and three loops solved 64; with a full chain of thought they solved 120 and 119.

Replacing the written steps with the same number of dots left 43 and 65 correct, according to the project page, so the content of the reasoning explains most of the gain. On 220 fact chains, gains showed no consistent rise from two to four hops; doubling the default count changed accuracy by minus 9 to plus 11 points, with all 95% intervals including zero.

The project page says in a sample of 663 complete Inkling-V solutions, loops two and three still refined 11% and 9% of predictions when a probability gain of at least 5 points was required. Only 6% of the 16,228 switches involved a number or arithmetic operator.

## Some tasks still benefit from recurrence

The paper reports recurrence remains effective when reasoning length is constrained and allows the model to generate fewer tokens without losing accuracy. The project page says Inkling-V's three-hop accuracy rose from 32% to 82% and four-hop accuracy from 19% to 41% when prompt-supplied lookup tables went from one loop to three.

The paper reports speculative decoding from early loops reduces latency and cross-loop KV sharing increases throughput under a memory limit. The project page says with first-loop KV sharing as a reference, retaining loop-two KV lost one answer and loop-four KV lost nine or eight across the tested problems.

Keeping one later loop's KV cache for generated tokens increased throughput in 23 of 24 model-budget pairs, with mean accuracy changing by minus 3.8 to plus 1.0 points across seven models. Self-speculation cut median time per output token by 8% to 37% for a single request but slowed Dory, Parcae and all three Inkling models by 6% to 12% at the highest common concurrency within 120 GiB.

## What the results do not cover

The project page's scope note says the trade-off between more loops and longer chains of thought remains to be tested in other models and domains. The paper's abstract says it studies open-weight models and does not evaluate closed frontier systems.

The practical question for builders of looped models is whether extra loops buy reasoning or more computation on a prediction the model has already made. The paper and project page point to later-loop KV cache reuse and self-speculation as places where recurrence can still save time or tokens.
