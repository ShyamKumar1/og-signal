---
title: "AWS moves an agent's rules out of the model and into a separate engine"
dek: "Greenlight turns natural-language policy into deterministic rules, starts every agent deny-by-default and blocks any action that breaks one."
channel: "ai"
research: false
publishedAt: "2026-12-02T14:40:00+05:30"
readingTime: 3
tags: ["aws", "ai-agents", "automated-reasoning", "governance"]
sources:
  - title: "AWS Greenlight lets organizations trust AI agents with their most complex work"
    url: "https://aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents"
    publisher: "Amazon"
    published: "2026-12-01"
  - title: "AWS Greenlight (Preview)"
    url: "https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview"
    publisher: "AWS"
    published: "2026-12-01"
  - title: "AWS Greenlight uses maths to stop AI agents breaking company rules"
    url: "https://thenextweb.com/news/aws-greenlight-automated-reasoning-ai-agents"
    publisher: "The Next Web"
    published: "2026-12-01"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

AWS announced AWS Greenlight in preview on 1 December 2026, an automated reasoning service it describes as first of its kind: an agent is kept within bounds and on task by a checker that sits where the agent cannot reach.

The mechanism is the story. Organisations write the rules their agents must follow in natural language. Greenlight converts them into deterministic rules, deploys those rules to an enforcement engine outside the agent's harness, and checks every action against them, blocking anything that breaks one. The rules are deterministic, so the check is not a second model's judgement.

## Rules the model cannot edit

The placement is the point. A rule the agent can read is a rule it can argue with. A rule in an external engine, invisible and unmodifiable from inside the harness, is not part of the conversation.

Greenlight deploys policies to Strands Box, an open source agent sandbox, and to Amazon Bedrock AgentCore Gateway. Those are the two deployment targets named in the announcement.

Greenlight also starts each agent from a deny-by-default setup, with no access to tools or network destinations that have not been approved. Access is therefore something granted to the agent, not something it starts with.

## Where the rules come from

Writing policy by hand is slow, so Greenlight drafts. It works from a customer's procedures, security standards, AWS Context graphs and past tool calls, and it infers rules that were never written down from the agent's traces.

That last capability is doing a lot of work. A trail of past tool calls shows what an agent has actually done, including actions that no written rule covers. Greenlight proposes the rule the traces imply.

It then uses automated reasoning to find gaps and conflicts in the rule set, including combinations of access that could lead to unintended action. Individual permissions can each look reasonable while their union does something nobody sanctioned.

## Rules move as the agent moves

As an agent takes on new tools and data, Greenlight proposes updated rules from its latest traces, for teams to compare and approve. Approval is a human step, not an automatic adoption of the new rule set.

Greenlight is available in preview as a power for Kiro and as a plugin for Claude Code and Codex. Developers can start by prompting "govern my agent" for Greenlight to begin suggesting rules.

That is a broad placement for a preview, reaching outside AWS's own agent tooling into two third-party coding agents. The announcement gives no date for general availability.

## Seven regions and two named customers

The preview covers seven AWS Regions: US East (N. Virginia), US East (Ohio), US West (Oregon), Europe (Frankfurt), Europe (Ireland), Europe (Stockholm) and Asia Pacific (Sydney).

Delta Air Lines plans to use Greenlight to keep its agents within airline policies. LoanLogics, a mortgage software firm, plans to check loan actions against lending rules. Both are plans, stated as such, and neither comes with a deployment date.

## A decade of proofs, now at the agent layer

AWS says it has used automated reasoning for more than a decade to prove that AWS Identity and Access Management, Amazon VPC and other critical systems work as intended. Greenlight is that technique pointed at a moving target.

Proving a static configuration is one problem. Proving that a sequence of agent actions stays inside a policy, when the agent chooses the sequence, is harder, and the service is being offered in preview rather than general availability.

## The next thing to watch

Whether the drafts are good enough to trust is the open question, and the approval step is where it will be settled. The announcement gives no accuracy figure for the inferred rules, and the two named customers are still at the planning stage.
