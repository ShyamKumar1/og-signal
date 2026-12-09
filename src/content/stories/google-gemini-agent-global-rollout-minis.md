---
title: "Google opens its Gemini agent to every business and adds minis"
dek: "The phased rollout starts with self-service Workspace customers, and administrators can opt in to Anthropic's Claude models inside the same agent."
channel: "ai"
research: false
publishedAt: "2026-12-09T22:30:00+05:30"
readingTime: 3
tags: ["google cloud", "gemini", "enterprise ai", "agents"]
sources:
  - title: "Scaling the Gemini agent for every business"
    url: "https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent/"
    publisher: "Google Cloud Blog"
    published: "2026-12-09"
  - title: "Google looks to close AI agent gap with Gemini 'minis' virtual co-workers"
    url: "https://www.cnbc.com/2026/12/09/google-gemini-minis-ai-agents.html"
    publisher: "CNBC"
    published: "2026-12-09"
  - title: "Exclusive: Google's business AI agent can tap OpenAI, Anthropic models"
    url: "https://www.axios.com/2026/12/09/google-gemini-agent-openai-anthropic"
    publisher: "Axios"
    published: "2026-12-09"
timeline: []
claimsChecked: 0
lead: true
draft: false
---

Google Cloud began a phased global rollout of its Gemini agent on 9 December, opening the product to organisations of every size. Thomas Kurian, the division's chief executive, announced it in a company blog. Google had introduced the agent two months earlier at its Gemini at Work event, describing a single universal agent that takes an objective rather than step-by-step instructions and draws on business context, memory and reusable skills.

## The agent picks between three Gemini models

The agent is optimised for Gemini 4 Neon, Google's frontier model, and routes work dynamically across Gemini 4 Argon and Gemini 4 Hydrogen. Routine, high-volume steps go to the cheaper models, while complex synthesis goes to frontier reasoning.

## Claude arrives behind an administrator switch

Administrators can opt in to Anthropic's Claude Opus 5.5 and Claude Sonnet 5.5 on Google Cloud from 9 December. OpenAI models roll out inside the agent in preview the following week and expand over the coming weeks. Google says that once live it will be the only hyperscale provider offering all three leading closed-source model families inside a single enterprise AI platform and security boundary. External models are controlled by administrator opt-in rather than switched on by default.

## Minis work for one person or a whole team

Google introduced specialised agents called minis in two forms. Personal minis run on an individual's behalf, reach only the systems that person grants them and interact exclusively with that person. Team minis serve a group and run continuously across shared workflows. A team mini gets its own verified corporate identity, a dedicated Workspace account and an address in the form name@agents.yourcompany.com. It has no default access to private email, chats or files, and sees only the folders, threads and Chat spaces explicitly shared with it.

Both forms are in preview and will roll out over the next 10 days. They inherit the same governance controls as the Gemini agent: an agent badge, a designated human owner, registry tracking, scoped least-privilege access and human approval checkpoints before sensitive actions.

## The work continues after the laptop closes

The agent runs continuously in the cloud rather than in a browser tab, so a multi-step objective or a scheduled job keeps going after the user shuts a laptop. It is available on web and mobile, with a native desktop app coming soon, and is invoked inside Google Workspace, Slack, Microsoft 365, Salesforce and ServiceNow.

New Google Workspace Business customers get the agent built into Workspace apps with no separate deployment. Google also sells self-serve Team Standard and Team Premium plans online, with Team Standard starting with a 30-day free trial for up to 5 seats.

## Vendor benchmarks, and a method Google did not publish

Google says that in its own benchmarks, agents grounded in its Knowledge Catalog were nearly 4 times more accurate, with up to 33 per cent lower latency and up to 75 per cent fewer tokens. Those are vendor numbers, and Google did not publish the benchmark method.

The company also says launch token volume for Gemini 4 Neon was 2.8 times that of Gemini 3 Pro over the same first four days, with tools enabled on 80 per cent of requests. For Gemini 4 Hydrogen the figure was 2.37 times, with tools enabled on 75 per cent of requests. The Neon multiple is about 18 per cent above the Hydrogen one on the same four-day measure.

## Data stays out of training, and the rollout stays staged

Google says enterprise data is not used to train or fine-tune its foundation models, and that every agent task runs in an ephemeral, unprivileged sandbox with tool calls logged against the agent identity. Those are policy statements rather than independently audited guarantees.

The rollout is staged. New self-service Workspace customers get the agent now, existing Workspace customers over the coming weeks, and large enterprises through their account teams. Additional residency and compliance controls for regulated industries expand in early 2027. Google also expanded its partnership with Salesforce and lists more than 20 validated partner plugins and 300 or more Model Context Protocol connectors at launch, from Adobe, Atlassian, Box, GitHub, HubSpot, Linear, MongoDB, Oracle, ServiceNow, Slack, Stripe, Workday and others.

The next checkpoint is the OpenAI preview, due the following week.
