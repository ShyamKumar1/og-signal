---
title: "OpenAI says a model steered a live heap exploit past a busy server"
dek: "An agentic exploit using GPT-6 Cyber reached code execution in every run where a hardcoded version stopped each time, OpenAI reports."
channel: "ai"
research: false
publishedAt: "2026-12-16T14:00:00+05:30"
readingTime: 3
tags: ["openai", "security", "exploits", "nginx"]
sources:
  - title: "Dynamic Weird Machine Programming"
    url: "https://openai.com/index/dynamic-weird-machine-programming/"
    publisher: "OpenAI"
    published: "2026-12-15"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

OpenAI published a research post titled "Dynamic Weird Machine Programming" dated 15 December 2026. It was written by Dave Aitel, a member of technical staff at OpenAI. The post describes letting a reasoning model adjust an exploit while it runs against a live target.

## What dynamic weird machine programming means

Aitel describes "dynamic weird machine programming" as a model customising its payload and exploit technique for the current live target while the exploit is running. That includes taking different actions based on disclosed heap memory contents. In that setup the target is a running server, and the model decides what to send next.

The post is a research write-up rather than a product announcement. The work follows an NGINX HTTP/2 vulnerability. A working remote code execution exploit and proposed fixes were shared with OpenAI by the Japanese security research firm Ikotas Labs, which found the bug using Codex. The HTTP/2 bug gave an exploit a live memory reader. The exploit could use that reader to identify its own objects in the server's heap and recover details from the running binary.

That reader changed what the exploit could see at runtime. Instead of committing to one payload in advance, the model could read disclosed heap contents and choose its next action from them. The post calls that process dynamic weird machine programming.

## A hardcoded exploit stopped every time

In OpenAI's tests on a Rocky Linux test server under heavy load, a conventional hardcoded exploit stopped in every run observed. An agentic exploit using GPT-6 Cyber reached code execution in every run under the same conditions, without knowing the operating system ahead of time.

OpenAI gave the model a local copy of the NGINX source code so it could connect the bytes returned by the live memory reader to the objects and code that use them. The company says the tests showed the vulnerability can yield both information disclosure and remote code execution on machines with and without AVX-512 support, and that the model can determine AVX-512 support at runtime.

These run counts are OpenAI's own and come from its test setup. The post does not cite an independent replication.

## The fix and the disclosure

The vulnerability is tracked as CVE-2026-123007. F5 released fixes for NGINX Open Source in releases 1.31.9 and 1.30.7. OpenAI says it helped connect Ikotas Labs with F5/NGINX's security response team and shared its independent assessment of the vulnerability's impact.

Aitel offers a rough rubric for judging severity: impact is approximately the reliability of exploitation multiplied by the number of vulnerable systems on the internet multiplied by the importance of those systems.

> "No 'final version' of the exploit ever needs to exist."

The line comes from Aitel's description of modern cyber models, which he says can keep working an exploit out while it runs.

## What OpenAI recommends for defenders

OpenAI recommends that defenders incorporate AI-assisted testing into vulnerability triage and revise CVSS scores where the evidence indicates higher exploitability. It says operators should upgrade to the appropriate fixed NGINX release. The company frames that advice as a response to the test result on its own server.

The post also places the work alongside OpenAI's earlier security efforts. It cites Aardvark, which evolved into Codex Security and is now part of Daybreak, plus Patch the Planet and the Daybreak for Frontline Defenders fund.

OpenAI says the best way to avoid complicated heap overflows is to have fewer of them, and that rewriting risky legacy code in a memory-safe language is often the best solution.

## What is still open

OpenAI says it is still exploring how much of exploit portability the exploit can do while it runs. It says it may release open-source skills or test harnesses.

The question left by the post is how far that runtime adaptation travels across different targets and builds. Until then, the practical step in the document is the same for administrators as for defenders: move to the fixed NGINX releases.
