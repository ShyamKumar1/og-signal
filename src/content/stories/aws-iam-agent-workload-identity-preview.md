---
title: "AWS gives each AI agent its own identity, with no password to leak"
dek: "The preview binds a credential to an attested workload and writes the agent's name, not just its role, into the audit trail."
channel: "technology"
research: false
publishedAt: "2026-12-05T06:00:00+05:30"
readingTime: 3
tags: ["aws", "iam", "security", "agents"]
sources:
  - title: "AWS IAM now gives each AI agent and workload its own identity (preview)"
    url: "https://aws.amazon.com/blogs/security/aws-iam-now-gives-each-ai-agent-and-workload-its-own-identity-preview"
    publisher: "AWS Security Blog"
    published: "2026-12-04"
  - title: "Agent and workload identity (Preview)"
    url: "https://docs.aws.amazon.com/IAM/latest/UserGuide/agent-workload-identity.html"
    publisher: "AWS Documentation"
    published: "2026-12-04"
  - title: "AWS Identity and Access Management (IAM) announces support for agent and workload identity (preview)"
    url: "https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity"
    publisher: "AWS"
    published: "2026-12-04"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

AWS introduced IAM agent and workload identity in preview, described on the AWS Security Blog and in an AWS what's-new entry filed under December 2026. Under the preview, AWS Identity and Access Management acts as an identity provider for AI agents and workloads, and each one gets a verifiable identity in a namespace the customer owns.

## An identity added to the role, not instead of it

No password or API key backs the identity. AWS issues it only after the service running the workload attests where it runs, which version of it runs, and which instance or session it is.

The identity is added to the workload's IAM role session rather than replacing the role. The role still defines what the workload can do. The identity says which workload is using the role. The two are separate questions, and the preview keeps them separate.

## Attestation comes before issuance

Attestation is configured by attaching an attestation policy to each workload identity template. The policy is a resource-based policy naming the attesting service, such as Amazon EKS, and the facts that the service must report.

On Amazon EKS the facts are supplied by the pod and cannot be changed by it. AWS Security Token Service evaluates them against the template's attestation policy and refuses an identity when they do not match. The check happens before any credential exists, not after a call has been made.

## Two credential formats

Outside AWS the workload presents the same identity as a JSON Web Token or an X.509 certificate, following the Secure Production Identity Framework for Everyone, or SPIFFE. Any SPIFFE or OpenID Connect service can verify it without AWS credentials.

The JSON Web Token form, called a JWT-SVID, is requested with sts:GetWebIdentityToken. It lives from 60 to 3,600 seconds and never longer than the remaining role session, signed by an IAM-managed key using ES384 or RS256. The 60-second floor makes it the short-lived option for a single call, while the 12-hour certificate suits a longer job that cannot return to STS.

The X.509 form, an X.509-SVID, is requested with sts:GetCertificate. It lives from 1 to 12 hours with a default of 12 hours, and requires the customer to attach their own AWS Private Certificate Authority. At the default lifetime, an X.509-SVID outlives a 60-second JWT-SVID by a factor of 720.

A provider has a trust domain such as corp.example.com. Path prefixes let an organisation give accounts or teams their own part of the identity namespace through templates, so a team can be separated from the rest of an account without a second identity provider.

AWS STS publishes the provider's OpenID Connect discovery document, public JWT signing keys and SPIFFE trust bundle, so services outside AWS can verify a workload's credentials without calling back into the account.

## What the audit trail records

AWS CloudTrail records the workload's identifier next to its role. An audit trail then names the agent that made a call rather than only the role, so two agents that share a role no longer look identical in the log.

## Preview scope and price

The preview covers workloads and agents on Amazon Elastic Kubernetes Service, Amazon Bedrock AgentCore Runtime and Amazon Bedrock AgentCore Gateway. The feature is available in preview at no additional charge in AWS commercial Regions.

AWS says the identity can be set up once per account or organisation and scale to millions of agents and workloads. That is a vendor claim. The release gives no independent measurement.

## The rest of the agent IAM stack

AWS lists two related pieces of IAM for agents alongside this preview. The IAM Credential Broker, also in preview, gets agents credentials for external services. Enterprise-Managed Authorization for AWS Sign-In is the other.

For teams already running agents on EKS or AgentCore, the practical change is narrower than a new permission model. A single role no longer has to stand in for every workload that uses it, and the logs can say which one acted.
