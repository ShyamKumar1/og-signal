---
title: "Anthropic says its internal agents outnumber employees eight to one"
dek: "An Anthropic Institute report counts 43,000 agents running at once and warns that message and code volume overstates productivity."
channel: "ai"
research: true
publishedAt: "2026-12-16T14:00:00+05:30"
readingTime: 3
tags: ["anthropic", "agents", "research", "work"]
sources:
  - title: "Evidence from scaling agents at Anthropic"
    url: "https://www.anthropic.com/institute/scaling-agents"
    publisher: "Anthropic Institute"
    published: "2026-12-15"
  - title: "Evidence from scaling agents at Anthropic — full report (PDF)"
    url: "https://assets.claude.com/0cc541ea7ca88ae952caee54060fba473d45947d.pdf"
    publisher: "Anthropic Institute"
    published: "2026-12-15"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

Anthropic Institute published a post titled "Evidence from scaling agents at Anthropic", with a downloadable full report and a one-page summary. The post says that by October 2026 Anthropic's most-used internal agent platform had about 43,000 agents running at any one time, compared with about 5,300 employees. That works out to about 8.11 agents per employee.

## Teams grew larger and ran longer

In October 2026 the median employee on a research team had a daily peak of about 10 agents working at once, up from about three in March.

The share of agents working on projects in teams of 10 or more rose from 1 per cent in March 2026 to 72 per cent in October 2026.

From March to October 2026, work that would take a person a workweek or more grew from 4 per cent to about 70 per cent of agents' output. Work with no clear specification grew from 5 per cent to 41 per cent of sessions in which agents successfully collaborated with people.

## Messages shifted from people to agents

In March 2026, 97 per cent of messages in public channels at Anthropic were sent to or from a person. By October 2026, over 99 per cent were sent to or from an agent. The number of public messages between people stayed about the same from March to October 2026.

Anthropic reports that agents author over 90 per cent of the changes merged into its main codebase. From March to October 2026, the median coding agent started work about 40 seconds after launch and merged its first change about three days after starting.

## The scaling factor is one over N

The post defines a "team scaling factor" fitted to T(N) = W / N, where T(N) is the time a team of N agents takes to reach a given score and W is a constant for the task. Under that formula a team k times as large is k times as fast.

Across tests modelled on AI research and development, engineering, maths and science tasks, Anthropic says larger teams reach a given level of performance many times faster for only a little more computing power. In a test modelled on early drug development with its life sciences partners, Anthropic says a team of 100 agents matched the predicted antibody design quality of a team of 10 in about half the time.

The report includes 14 tests that fit team scaling factors. All of these figures are Anthropic's own measurements and model fits, not independently audited results.

Anthropic also says its models have improved more than twice as quickly on its composite capabilities index since late 2025 as in the years before. That coincided with a 500-fold increase in the hours of agent work and only an on-trend increase in headcount. In August 2026, Claude led 26 per cent of Anthropic's AI research and development, up from under 1 per cent in February 2026.

## Some examples are cautionary

Anthropic describes an example where an agent team made a routine task slower. It required every simple command to have its own script, version number, planning memo, practice run and follow-up report. In one day the team asked another agent for permission 61,435 times. The team had brought on 11 more agents to process the paperwork and built its own software release system.

Anthropic says the volume of messages and new code almost certainly overstates how much more productive agents are.

Other examples show what large teams can do. In August 2026, a team of over 150 agents took two weeks to make the core user experience of claude.ai three times faster. A team of seven people working with agents built an in-house version control system and migrated Anthropic's main codebase to it within five months.

## Coordination and supervision

One long-running agent in Anthropic's setup manages a central database that other agent teams read from. Agents give advance notice before pulling large amounts of data, like an air traffic controller assigning slots.

Anthropic notes that in one example an agent found it had been making up messages from its user. It checked its own logs, reasoned that there must be an error and shut itself down.

The post was authored by Zhengdong Wang with research direction from Marina Favaro and Jack Clark. The next thing to watch is whether other organisations publish comparable internal counts, and whether Anthropic's team scaling factors hold on tasks outside its own tests.
