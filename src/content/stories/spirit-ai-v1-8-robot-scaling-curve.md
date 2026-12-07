---
title: "Spirit AI reports a steeper robot scaling curve instead of a bigger dataset"
dek: "The company reports its scaling exponent rising from 0.0278 to 0.0347 and a 40.4 per cent zero-shot success rate on its in-house Moz1 robot."
channel: "ml"
research: false
publishedAt: "2026-12-08T01:15:00+05:30"
readingTime: 3
tags: ["robotics", "scaling-laws", "embodied-ai", "open-weights"]
sources:
  - title: "Spirit v1.8: Improve the Curve Before Scaling the Data"
    url: "https://www.spirit-ai.com/en/research/spirit-v1-8"
    publisher: "Spirit AI"
    published: "2026-12-07"
  - title: "Spirit-AI-Tech/spirit-v1.8 repository"
    url: "https://github.com/Spirit-AI-Tech/spirit-v1.8"
    publisher: "GitHub"
    published: "2026-12-07"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

Spirit AI released Spirit v1.8 on 7 December, an embodied AI foundation model with a research post titled "Improve the Curve Before Scaling the Data". Weights are on Hugging Face for a Moz1 robot base model and a Franka fine-tune, with code on GitHub.

The title is the argument. Rather than collecting more hours, Spirit AI says it built high-quality UMI and cross-domain robot datasets and combined them in a training mixture. The claim is that each hour of data does more work than it used to.

## The exponent moved

Spirit AI reports that the magnitude of the scaling exponent rises from 0.0278 for Spirit v1.5 to 0.0347 for Spirit v1.8, an increase of about 25 per cent. Under the fitted power laws, a tenfold increase in pretraining data for v1.8 gives the same relative reduction in action prediction error as an approximately eighteenfold increase for v1.5.

At comparable model sizes, Spirit v1.8 pretrained on 500 hours records lower action prediction error than Spirit v1.5 pretrained on 5,000. That is a tenth of the data for a better result.

## Reading the exponent

In a fitted power law, the exponent describes how steeply error falls as data rises. A larger magnitude means the same message lands with less data behind it. The move from 0.0278 to 0.0347 is the whole of the release's claim, and it is a claim about a fitted line through a set of measured points, not a physical constant.

The practical consequence is what the tenfold and eighteenfold comparison says. A team that expects a certain improvement from a given increase in its data budget gets a different answer under v1.8 than under v1.5, and the gap between the two is the one quoted above.

## The curve has not flattened yet

Spirit AI reports that v1.8's action prediction error keeps falling as pretraining data rises to 100,000 hours, with no clear sign of saturation in the range tested. That is a statement about the range tested. It does not settle where the curve bends.

The post extrapolates v1.5's fitted scaling law to estimate that v1.5 would need about 2.2 million hours of pretraining data to match the error v1.8 reaches with 5,000 hours. That figure is the company's own extrapolation from a fitted line, not a measurement anyone has run.

## Zero-shot on Moz1

In zero-shot tests on its in-house Moz1 robot, Spirit v1.8 recorded a 40.4 per cent success rate. Spirit AI describes that as a 153 per cent relative improvement over other open-source models. On a Franka arm, a different embodiment, the same model recorded 66.2 per cent, 25.8 percentage points above the Moz1 figure.

The gap between the two is worth sitting with. A model that performs better on a Franka arm than on the robot its base checkpoint was built for suggests the fine-tune, the task set or the evaluation conditions do real work. Neither number is bad. They are not the same measurement.

## Long-horizon tasks in real homes

Fine-tuning a single Spirit v1.8 model with 100 demonstrations per task across six categories of household tasks was enough to run long-horizon work. Making a salad. Cleaning a table. Retrieving a bottle from a crowded refrigerator. Those runs took place in real homes, not a set.

One hundred demonstrations per task is the load-bearing detail for anyone who downloads the weights. It is a fine-tuning recipe, not a promise of zero-shot competence on a task the model has never seen. The release does not say how many demonstrations a new task would need before the success rate is acceptable.

## Where the evidence stops

All success rates and comparisons with other open-source models are vendor-reported. The scaling result is the more durable half of the release, because an exponent and a data mixture are claims another lab can reproduce on the open weights. A success rate on an in-house robot is harder to check without the same hardware and the same rooms.

Spirit AI's framing invites a specific test: hold the hardware and the task set fixed, vary only the data mixture, and see whether the exponent moves again. Until someone outside the company runs that, the 25 per cent improvement in the exponent is a reported number from a party with an interest in it being large.
