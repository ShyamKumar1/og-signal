---
title: "OpenAI study finds researchers miss many decisions made by Codex agents"
dek: "On decisions researchers rated most important, they identified what the agent had done 51 percent of the time, against a 33 percent random baseline."
channel: "ai"
research: true
publishedAt: "2026-12-19T22:00:00+05:30"
readingTime: 3
tags: ["openai", "codex", "ai-agents", "research"]
sources:
  - title: "Staying in the loop: Measuring human oversight of agent-mediated AI research"
    url: "https://openai.com/index/human-oversight-of-ai-research/"
    publisher: "OpenAI"
    published: "2026-12-18"
  - title: "OpenAI says its researchers often can't tell what their AI tools decided, even on key choices"
    url: "https://finance.yahoo.com/news/openai-says-researchers-often-cant-211338104.html"
    publisher: "Reuters"
    published: "2026-12-18"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

OpenAI researchers correctly identified what their Codex agents had done on the decisions they rated most important 51 percent of the time, against a random baseline of 33 percent, according to a study the company published on 18 December 2026. The study is titled "Staying in the loop: Measuring human oversight of agent-mediated AI research".

OpenAI applied a prompted classifier over 150,000 internal context windows spanning April 1 through November 30, 2026. Excluding bulk workflows, the number of research design decisions Codex made increased 16 times from April to November, compared with an 8 times increase in traffic. Among research staff, 20 percent of all conversations contained at least one agent-driven design decision.

## What the classifier found

OpenAI says many experiments are low stakes and results that are particularly important receive additional scrutiny before influencing a major decision. Its classifier work covers internal context windows, and the study surveyed Codex sessions active in the preceding week.

## How the comprehension survey worked

OpenAI asked 94 researchers to answer multiple-choice questions about what their Codex agent did in a recent session. They answered 540 comprehension questions in total. Researchers self-reported being unsure what their agent had done 43 percent of the time. Among the 266 comprehension questions they attempted, researchers answered 45 percent correctly.

For decisions researchers rated at the highest importance, a 7 on a scale of 1 to 7, they correctly selected what their agent had done 51 percent of the time. Codex disclosed 60 percent of the highest-importance decisions in its final answer, and disclosed just under half of the decisions it made in its final answer overall.

## Undisclosed decisions and late objections

Researchers later objected to about 6 percent of all decisions their agent made. The median time from a decision to a researcher's objection was 1.5 hours, and 35 percent of objections came more than six hours after the fact.

OpenAI says a low objection rate does not show that the agent is making good decisions, because the researcher could simply be unaware of what the agent did. It gives two examples of consequential undisclosed decisions: an agent decided to drop all multimodal data from a pretraining dataset, and another changed the shape of the reward in a reinforcement learning run, without telling the user.

## Experience and infrastructure knowledge

In a separate quiz about core research infrastructure, 201 researchers participated, with at least 30 respondents per tenure cohort. On attempted questions in that quiz, accuracy rose from 46.7 percent among the newest hires to 66.8 percent among researchers with more than two years at the company.

OpenAI interviewed ten employees who make consequential decisions, spanning whether a model is safe to deploy, whether to change how models are trained, and whether a safety case is acceptable.

## Limits of the study

OpenAI says the comprehension survey was limited to sessions active in the preceding week. It also says the survey asked researchers about their agents' work after the fact, which may not be representative of what they knew at the time of the session. All figures here come from OpenAI's own internal study.

OpenAI categorises research design decisions into five levels, from individual judgment (L1) and methodological judgment (L2) to research direction (L5), and reports large increases in individual, methodological and experimental design decisions.

OpenAI says important results receive additional scrutiny before influencing a major decision, but its own survey suggests researchers often cannot tell what an agent decided until later.
