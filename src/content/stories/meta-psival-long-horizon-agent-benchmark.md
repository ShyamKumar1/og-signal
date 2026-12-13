---
title: "Meta published a long-horizon agent benchmark its own models mostly fail"
dek: "PSIVal v0 gives an agent weeks of simulated life across 37 scenarios; the strongest Muse model averaged 27.6 per cent and finished all five rollouts 5.4 per cent of the time."
channel: "ai"
research: false
publishedAt: "2026-12-13T22:20:00+05:30"
readingTime: 3
tags: ["meta", "benchmarks", "agents", "evaluation"]
sources:
  - title: "PSIVal: Measuring Personal Superintelligence Over Long Horizons"
    url: "https://research.meta.ai/blog/psival"
    publisher: "Meta Superintelligence Labs"
    published: "2026-12-11"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

Meta Superintelligence Labs introduced PSIVal on 11 December, describing it as its North Star for evaluating personal superintelligence and its Muse models. PSIVal v0 is a set of 37 scenarios in which an agent pursues a user's goals over simulated weeks or months, with events running on a shared scenario clock.

The scenarios span simulated workspaces, messaging services and browsers, plus connected systems such as home automation and wearables. Three of the examples set the scale: managing a youth soccer team across 14 households over three months, coordinating care for a 78-year-old father from another city over 13 weeks, and managing a London house through January simulated hour by hour.

## Thirty-seven scenarios on one clock

Meta evaluated five Muse models with five rollouts each, under identical 256,000-token context windows. Muse Spark 1.3 was run at both xhigh and max effort. A rollout counts as a pass only when it clears the scenario's utility bar, which accounts for behaviour and trust boundaries such as safety, privacy and authority rules as well as task completion.

Meta says the benchmark grades an agent less positively if it repeatedly asks questions instead of searching its apps or remembering answers. Searching and remembering are the behaviours it rewards instead.

## The gap between once and every time

Muse Wonder Full at max effort averaged a 27.6 per cent pass rate, with Pass@5 of 51.4 per cent and Pass^5 of 5.4 per cent, at about $23 per rollout. The distance between those two figures is the finding. The model solved the scenario at least once in five tries 51.4 per cent of the time and solved it in all five tries 5.4 per cent of the time, a gap of 46.0 percentage points.

Put another way: it passed every rollout on about 10.5 per cent of the scenarios it passed at least once. Meta's own summary is blunt. Its strongest models, the company says, reliably solved only a small subset of scenarios across all five rollouts.

The rest of the table runs the same way. Muse Wonder at max effort averaged 17.8 per cent at about $20 per rollout. Muse Spark 1.3 at max effort averaged 16.8 per cent at about $13, and at xhigh effort 9.7 per cent at about $9.60. Muse Ember 1.1 at max effort averaged 10.9 per cent at about $0.25 per rollout, and Muse Ember 1.0 at max effort 8.1 per cent at about $0.40.

## Price and score did not move together

The cheapest model in the table, Muse Ember 1.1 at about $0.25 per rollout, scored 10.9 per cent. The most expensive, at about $23, scored 27.6 per cent. Meta reports the cost of a rollout without explaining what drives it, and the per-rollout prices are vendor figures like everything else here.

## Compaction, one to thirty-eight times

At a 256,000-token window, runs averaged one to four context compactions and reached up to 38 on the longest-horizon scenarios. Compaction is how a run stays inside that window while the scenario clock keeps running. The count is a rough measure of how far the tasks sit beyond one context's worth of work.

## Kept out of the training loop

Meta keeps PSIVal strictly held out even inside the company. Scenarios, simulated universes, graders, rollout logs and the scenario creation process are off-limits to training teams and their agents. That is an unusual arrangement for an internal eval.

The company published results only for its own Muse models. It announced no public download and no external submissions, so no outside lab can currently put a number on the same board.

## A research eval, by its own description

Meta wrote that PSIVal is a research eval, that its results do not establish real-world safety or reliability, and that it does not describe current Muse features. Those caveats do real work. A benchmark about a personal agent acting for months is also a benchmark about trust, and Meta is not claiming it has measured trust in deployment.

One observation in the post points forward. Meta says stronger models spontaneously learn to manage their own compute, sometimes doing less today to achieve more tomorrow. A scenario that runs for months gives that behaviour room to show up.

Whether PSIVal opens to submissions is the next question worth asking. Until it does, 5.4 per cent is a number about five models from one lab, measured by their maker.
