---
title: "A 3-billion-parameter model trained across four countries by skipping most backward passes"
dek: "Anticipated Feedback replaces nine of every ten full updates with a predicted error, and the paper's own wall-clock run is slower than four datacentre GPUs."
channel: "ml"
research: true
publishedAt: "2026-12-14T19:10:00+05:30"
readingTime: 3
tags: ["training", "distributed", "preprint", "consumer-gpus"]
sources:
  - title: "Backprop, Occasionally — Anticipated Feedback preprint"
    url: "https://ondrejkuchta.github.io/backprop-occasionally/"
    publisher: "Ondrej Kuchta"
    published: "2026-12-14"
  - title: "OndrejKuchta/backprop-occasionally"
    url: "https://github.com/OndrejKuchta/backprop-occasionally"
    publisher: "GitHub"
    published: "2026-12-14"
timeline: []
claimsChecked: 0
lead: false
draft: false
paper:
  title: "Backprop, Occasionally"
  url: "https://ondrejkuchta.github.io/backprop-occasionally/"
---

## Predict your own gradient

Ondrej Kuchta published a preprint and code repository titled Backprop, Occasionally on 14 December 2026, describing a training method called Anticipated Feedback. The method splits a model into groups of layers and attaches a small decoder network to each earlier group.

On each step the final group passes its prediction error to the other groups, and each decoder learns to predict what that error means for its own layers. Full backpropagation runs every ten steps to update all the decoders at once, and the saved answers are replayed between backward passes. Nine steps in ten, the expensive part is skipped and a prediction stands in for it.

The point of that arrangement is not speed per token. It is that the earlier groups never need the full backward pass, so a model can be spread across machines that do not have to wait for each other on every step. That is what makes the four-country test possible.

## Two runs, slightly worse per token

AF-124M was trained for 7.79 billion tokens at an estimated 82 per cent more compute per token than ordinary backpropagation, with prediction loss 5.09 per cent higher. It reached a validation loss of 1.20411 bits per byte against 1.14575 for ordinary backpropagation, measured on the FineWeb development split. The ratio between them is 1.0509, which matches the reported 5.09 per cent.

AF-3B was trained for 3.04 billion tokens at an estimated 13 per cent more compute per token, with prediction loss 10.46 per cent higher. It reached 1.09142 bits per byte against 0.98809 for ordinary backpropagation.

The compute-per-token estimates are the author's, and so are the losses. Read the pair together: at 124 million parameters the method costs much more per token and loses little quality; at 3 billion it costs much less extra and loses more. Neither number is a win over backpropagation on its own terms.

## Four gaming cards, 76 GiB

Each copy of AF-3B was split across four RTX 4090 cards, with peak memory of 19.09 GiB on the busiest card. Across the four that is 76.36 GiB of weights and state, held on consumer hardware that a person can buy.

The author trained eight copies of AF-3B in one data centre. In a separate test of 150 steps, the model was split across machines in Czechia, Romania, Iceland and the Netherlands. Eight copies in one building and four countries in one run are different claims, and only the second one is about geography.

## The 2.63 times is a projection

The author estimates that 32 RTX 4090 cards trained AF-3B at 2.63 times the projected speed of backpropagation on one B300, extrapolating from four measured B300 cards and assuming linear scaling.

The 2.63 figure is projected rather than measured, and the B300 side of the comparison assumes four cards scale to one card's per-step speed. Linear scaling is where distributed training tends to stop obliging.

## The clock in the same paper disagrees

The four B300 cards finished sooner overall, in 16.39 hours against 25.83 hours for the AF run. The AF run took 1.58 times as long in wall-clock terms, even though its per-step projection was 2.63 times faster.

That is the number to keep. A method sold on speed, measured end to end against four datacentre GPUs, came second by more than half. The projection covers a step. The clock covers everything between steps: the replay, the ten-step sync, the passing of error predictions between groups that no longer share a machine.

The preprint reports both figures, which is to its credit. The first one is the headline and the second one is the result.

## What ships with it

The repository carries the MIT licence, and the AF-124M and AF-3B weights and a training checkpoint are published on Hugging Face. It includes a CPU demo that runs 50 training steps on generated text, and an option to disable replay.

The repository states that the Transformer implementation adapts Andrej Karpathy's llama2.c. A readable single-file implementation with a CPU demo and two published checkpoints is a low bar to reproducing the loss curves, which is what this kind of claim needs.

The useful next test is not another projection. It is the same comparison at a scale where the ten-step sync dominates, run by someone who did not write the method, with the clock as the only reported number.
