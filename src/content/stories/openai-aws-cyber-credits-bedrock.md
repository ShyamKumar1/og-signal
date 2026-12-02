---
title: "OpenAI puts its cyber models on Bedrock with $25 million in credits"
dek: "Eligible essential-services customers can claim $50,000 each, and a GPT-6.2 Cyber update is promised without published benchmarks or a price."
channel: "ai"
research: false
publishedAt: "2026-12-02T14:40:00+05:30"
readingTime: 3
tags: ["openai", "aws", "bedrock", "security"]
sources:
  - title: "OpenAI and AWS expand partnership at re:Invent"
    url: "https://openai.com/index/openai-aws-reinvent-2026/"
    publisher: "OpenAI"
    published: "2026-12-01"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

OpenAI published the terms of its AWS expansion on 1 December 2026: eligible AWS customers get GPT-6 Cyber through Daybreak Red, and GPT-6 Sol and GPT-6 Luna through Daybreak Blue, on Amazon Bedrock. It is also putting up to $25 million of its own money into AWS credits for customers in essential services industries.

At $50,000 per eligible customer, that pool covers at most 500 customers in full. The credits go toward qualifying Daybreak models on Bedrock and expire 31 March 2027.

## A cyber model that is not there yet

OpenAI said GPT-6.2 Cyber is coming soon to Bedrock, with stronger performance on cyber tasks and more efficient token use. The post gave no benchmark scores or price for it.

That silence matters in security tooling. A buyer is being asked to route vulnerability work through a model whose failure modes are the product's risk, and no comparison figure is offered.

OpenAI also said its models have grown faster than any other provider in less than six months of running on Bedrock. That is a vendor claim. The post does not say on what measure it is made.

## Continuum findings land in Codex

The concrete change is a connection between AWS Continuum, which handles code vulnerabilities, and Daybreak, so that findings and their evidence can be brought into Codex.

Continuum uses evidence from the customer's AWS environment, including network paths and access permissions, to validate which vulnerabilities are exploitable before prioritising them. When it proposes a patch, a developer can adapt it to the affected code and test whether it closes the vulnerability while preserving existing behaviour.

The testing step is the interesting one. A patch that fixes a bug and breaks a workflow is not a fix, and the workflow here is whatever the customer runs in production.

## JPMorgan Chase is already running it

JPMorgan Chase is putting OpenAI cyber models to work on Amazon Bedrock for red teaming and penetration testing. The bank's security team decides what changes to make.

That division of labour, model proposes and humans dispose, is the same shape as the Continuum workflow, and it is the only shape OpenAI describes. Nothing in the post suggests the models take actions on their own.

## Engineers inside the customer's account

OpenAI and AWS introduced a joint engineering programme, with forward-deployed engineers from AWS, OpenAI and OpenAI Deployment Company working inside the customer's own AWS environment.

OpenAI said AWS and OpenAI are the first cloud provider and AI lab to jointly staff and deliver forward deployed engineering inside a customer's own environment. Being first is a claim about an arrangement, not about results.

Amazon Bedrock Managed Agents for OpenAI is available in public preview. AWS engineering teams are using Codex to build internal tools, OpenAI said, a dogfooding detail offered without numbers.

## What the credits actually buy

The credit figure deserves a plain reading. Twenty-five million dollars is a finite pool aimed at one class of customer.

Fifty thousand dollars per customer covers a pilot, not a migration. The expiry date does the rest of the work: anyone who takes the money has until the end of March 2027 to show a result on Bedrock before the subsidy stops.

The two Daybreak routes also split the catalogue in a way the post does not explain. Cyber sits on Red; Sol and Luna sit on Blue. Whether that is a packaging decision or a difference in the models themselves is not stated.

## The next comparison point

GPT-6.2 Cyber will arrive with the first opportunity for a published number, if OpenAI chooses to publish one. Until then the security case rests on named customers, a joint staffing programme and a vendor's account of its own growth.

The first quarter of next year is when that test lands.
