---
title: "Best agent finishes half of 110 simulated physics tasks; open models stay below 12 per cent"
dek: "The Physics First Exam puts agents in code-driven 3D laboratories and finds weaker models fail at perception and control while stronger ones miss measurement errors."
channel: "ai"
research: true
publishedAt: "2026-12-14T22:20:00+05:30"
readingTime: 3
tags: ["benchmark", "ai-agents", "physics", "arxiv"]
sources:
  - title: "Physics First Exam: Can Frontier Agents Complete Foundational Physics Experiments?"
    url: "https://arxiv.org/abs/2612.17605"
    publisher: "arXiv"
    published: "2026-12-10"
paper:
  title: "Physics First Exam: Can Frontier Agents Complete Foundational Physics Experiments?"
  venue: "arXiv preprint"
  id: "arXiv:2612.17605"
  url: "https://arxiv.org/abs/2612.17605"
timeline: []
claimsChecked: 0
lead: false
draft: false
---
Physics First Exam contains 110 foundational experiments from five disciplines, each reconstructed as an interactive 3D laboratory driven by code. The paper is arXiv:2612.17605. Its authors are Zhengzhou Cai, Yuxin Chen, Jiazhou Xu, Shugui Liu, Rui Wang, Xierui Song, Xiangnan He, Xiang Wang, An Zhang and Tat-Seng Chua.

## Agents must design and measure

Given only an experimental goal, agents must design the experiment and obtain a reliable measurement themselves. The authors say each laboratory reproduces the appearance of real apparatus, evolves under its governing laws with realistic measurement errors, and is operated solely through a unified visual interface without privileged access.

In selected laboratories the authors altered known physical constants so that target quantities must be measured and cannot be recalled from textbook knowledge. The setup turns the task from recall into measurement: an agent has to interact with the apparatus and produce a result that withstands the laboratory's own error model.

## Nine model-harness pairs are evaluated

The paper evaluates nine frontier model-harness pairs. The strongest configuration, GPT-6-Astra with Codex, completes 50 per cent of the experiments, which is 55 of the 110 tasks. All open-weight models remain below 12 per cent, meaning a model below that threshold completes at most 13 of the 110 experiments.

The gap between the best pair and the open-weight group is therefore wide in the benchmark's own results. The 110 experiments are grouped into five disciplines, or 22 experiments per discipline on average. Those figures are from the paper, and the model scores are the authors' reported results.

## Where weaker models fail

Failure attribution shows weaker models fail mainly at visual perception and embodied control. That places part of the difficulty in seeing and operating the apparatus, rather than only in reasoning about the physics.

That finding matters for how the benchmark is read. A low completion rate on these tasks is not only a test of textbook physics knowledge, because the agent must operate a simulated laboratory through a unified visual interface without privileged access.

## Stronger models leave errors uncorrected

Stronger models fail at experimental practice, most often by leaving measurement errors uncorrected. The paper's failure analysis separates that weakness from the perception and control problems seen in weaker models.

For the stronger group, the paper identifies a failure of experimental practice rather than of perception or control. The specific lapse it reports is that stronger models most often leave measurement errors uncorrected. The authors' conclusion is that reliable experimentation under real-world constraints, described as a prerequisite for discovering physical laws, remains beyond current agents.

## Earlier tests left real constraints unexamined

The paper states that existing efforts to evaluate LLM agents for physical law discovery largely focus on theory, solving textbook problems or inferring governing equations from pre-collected data. It says earlier experimental evaluations typically relied on idealized simulators accessed through programmatic interfaces, leaving unexamined whether agents can conduct an experiment under real-world constraints.

Physics First Exam is aimed at that gap. Its laboratories are interactive 3D environments operated through a visual interface, and the selected altered constants block an answer that depends only on recalling a textbook value. The paper was submitted to arXiv on 10 December 2026 and lists Computation and Language, Artificial Intelligence and Computational Engineering, Finance, and Science as subjects. In a post on the arXiv new listings for 14 December 2026, it appears in the Computation and Language category.

## The benchmark tests simulated apparatus

The benchmark tests simulated apparatus, not real hardware. Its laboratories are code-driven reconstructions that evolve under governing laws with realistic measurement errors, so the results describe behaviour inside those environments rather than performance with physical instruments.

That limit does not erase the result, but it narrows what the 50 per cent completion rate shows. The best model-and-harness pair still misses half the tasks even in simulation, and the open-weight models stay below 12 per cent. The next thing to watch is whether later agents improve on experimental practice, particularly error correction, rather than only raising the headline completion rate.
