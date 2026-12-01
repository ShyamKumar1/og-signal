---
title: "OpenAI's cyber models reach Bedrock with an offensive variant behind an application"
dek: "GPT-6 Cyber scores 48.5 per cent on ExploitGym against 32.1 for its predecessor, a 51 per cent relative gain AWS reports; access needs two separate approvals"
channel: "ai"
research: false
publishedAt: "2026-12-02T01:15:00+05:30"
readingTime: 3
tags: ["openai", "cybersecurity", "aws", "bedrock"]
sources:
  - title: "Daybreak Red: GPT-6 Cyber and Daybreak Blue: GPT-6 Sol & GPT-6 Luna from OpenAI are now available on Amazon Bedrock"
    url: "https://aws.amazon.com/about-aws/whats-new/2026/12/openai-daybreak-red-6-cyber-blue-6-sol-luna-on-amazon-bedrock"
    publisher: "Amazon Web Services"
    published: "2026-12-01"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

AWS announced on 1 December 2026 that Daybreak Red: GPT-6 Cyber and Daybreak Blue: GPT-6 Sol and GPT-6 Luna from OpenAI are available on Amazon Bedrock to eligible customers. All three are part of Daybreak, OpenAI's cyber defence initiative giving defenders governed access to frontier models for cybersecurity work.

## Red and Blue are separate tiers

Daybreak Blue provides GPT-6 Sol and GPT-6 Luna with safeguards for authorised defensive security work. The stated scope covers vulnerability discovery, secure code review, malware analysis and patch validation.

Daybreak Red: GPT-6 Cyber is a specialised variant of GPT-6 Astra built for advanced security tasks, including vulnerability research, exploit reproduction, exploit chain analysis and mitigation development. Red is the tier with offensive capability, and the name says so.

AWS describes the models generally as having fewer unnecessary refusals, matched by stronger identity verification, monitoring and access controls. Fewer refusals and more verification pull in opposite directions for the buyer. The model is easier to use, and the account is easier to lose.

## GPT-6 Cyber reaches 48.5 per cent on ExploitGym

GPT-6 Cyber scores 48.5 per cent on ExploitGym, which measures whether a model can exploit a specified vulnerability. GPT-5.6 Cyber scored 32.1 per cent. AWS describes the difference as a 51 per cent relative improvement, and that is the arithmetic of the two published figures.

It is also a vendor number on a benchmark the vendor names for a model built for the task. A model that reaches roughly half on an exploit benchmark is not a finished offensive tool. It is a different class of capability from a model that reaches about a third, and the step between those two numbers is why the Red tier is gated.

The split matters for buyers. Sol and Luna are general models offered under defensive safeguards, while Cyber is a variant of a different base model, GPT-6 Astra, tuned for security work. A team that wants both defensive review and exploit analysis is buying from two tiers with two sets of conditions.

## Access takes two approvals

Access requires enrolment in Daybreak access through an OpenAI application form, and then a request through the customer's AWS account team. The models are available in supported AWS Regions only. Neither step is self-service, and neither is described as automatic once the other is complete.

That ordering puts the model vendor first and the cloud vendor second. OpenAI decides who is eligible for Daybreak; AWS decides which accounts get the models in which regions. A customer who clears one gate has not cleared the other.

## Safety review stays in the customer's bucket

GPT-6 Cyber supports Private Safety Processing in preview. Inputs and outputs retained for automated safety review stay in the customer's own Amazon S3 bucket, encrypted with their own AWS KMS key, and AWS and OpenAI personnel do not read them.

That answers the obvious objection to gated access, which is that a monitored model means someone else reads the traffic. Keeping the retained data in the customer's bucket moves the reading to an automated system and leaves the key with the customer.

The models run on Bedrock's inference engine with zero-operator access enforced at the chip during inference. Zero-operator access is a guarantee about operator access during inference, and it is a separate promise from the retention arrangement in S3. One is about the infrastructure operator, the other about the model vendor.

## Defence work moves to the cloud

The practical change is procurement. A security team that already runs on AWS can now reach a cyber-tuned frontier model through the AWS account it already uses, instead of arranging a separate route to a specialised tool.

The unresolved part is the benchmark. ExploitGym is one measure of one capability, the scores are AWS's, and the announcement describes no independent evaluation of GPT-6 Cyber. The next thing to watch is whether the Red tier's users publish results of their own, and whether the two-approval path narrows who is willing to try.
