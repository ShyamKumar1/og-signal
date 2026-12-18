---
title: "Anthropic and Arm extend a device-safety standard to robot fleets"
dek: "The Model Hardware Standard remains a research preview, and the two companies have not set a date for making it open source."
channel: "technology"
research: false
publishedAt: "2026-12-18T06:00:00+05:30"
readingTime: 3
tags: ["anthropic", "arm", "robotics", "hardware"]
sources:
  - title: "Advancing the Model Hardware Standard with Arm"
    url: "https://www.anthropic.com/news/model-hardware-standard-arm"
    publisher: "Anthropic"
    published: "2026-12-16"
  - title: "Arm and Anthropic join forces to connect AI agents to the physical world"
    url: "https://newsroom.arm.com/news/arm-anthropic-model-hardware-standard"
    publisher: "Arm"
    published: "2026-12-16"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

## A standard for agents on physical hardware

Anthropic says that for the past year it has worked with HHMI Janelia Research Campus and Arm on the Model Hardware Standard, spelled out as MHS. MHS is a specification that allows AI agents to safely operate physical devices, with safety limits set for each device. It is currently in a research preview.

Arm is a leading co-developer of MHS and contributed a technology called Device Connect to the standard. Anthropic says MHS lets agents control different devices from a single interface and is used by companies across the life sciences, advanced manufacturing, robotics and aerospace.

In plain terms, the specification gives an AI agent a defined way to ask a device to act, while the device checks that request against limits its owner has set. Both companies describe those safety limits as attached to each device rather than left to the agent.

## Device Connect adds discovery and controls

Device Connect brings three foundations: a common way to describe device capabilities, a way to discover and coordinate devices across a network, and security controls that let device owners specify which actions an agent may request. Arm says equipment owners decide which agents can connect and what actions they can request, while devices enforce their own safety limits.

Arm says it helped take MHS from single devices to large fleets, so authorised agents can find and operate many devices across a network. One example Arm gives is coordinating robots and cameras from different manufacturers on a factory floor.

Anthropic says Arm's work extends MHS to devices with limited memory and power. MHS can run on the chip inside a temperature sensor so an agent can take readings without a separate computer to relay them.

## Operators set the rules at each device

Drew Henry, Arm's executive vice president for Physical AI, said:

> As AI agents move beyond the screen, standards will be key to safe and reliable interactions with the physical world. MHS gives agents a common way to request actions and coordinate work across equipment from different manufacturers. Operators decide what agents can ask each device to do, and each device enforces its own safety limits.

The quote sets out the split the standard relies on. An operator chooses which agents may connect and what they may request, while the device itself enforces the safety limits attached to it.

## Hardware and cloud partners

AWS is adding native MHS support to Strands Agents, its open-source toolkit for building AI agents, alongside Amazon Bedrock AgentCore and AWS IoT Core. Infineon is enabling MHS integration on its chips; NXP Semiconductors is exploring integrating MHS into its eIQ AI software ecosystem.

Oracle has joined the MHS research preview to explore building a unified orchestration layer on Oracle Cloud Infrastructure. Universal Robots, part of Teradyne Robotics, has demonstrated AI agents authoring robot programs through MHS and is committed to bringing agentic control as an option in its PolyScope X software.

The partners are at different stages. AWS is adding native support, Infineon is enabling integration, NXP is exploring it, Oracle has joined the preview, and Universal Robots has demonstrated the approach and committed to offering it as an option.

## Open source is promised, not dated

Anthropic, Arm and HHMI Janelia say they are preparing to make the standard open source so anyone building hardware can connect devices to AI agents. Neither company gave an open-source release date. Arm says it will share more in the first half of 2027.

Arm says its ecosystem includes more than 30 million developers and billions of devices built on Arm. Arm says co-development of MHS began after a meeting last March between some of Arm's technical leads and research leads at Anthropic.

## The next date to watch

The substance of the announcement is the extension from single devices to robot fleets and sensor chips, with Arm's Device Connect supplying discovery, coordination and owner-set permissions. It remains a research preview, and the open-source release is promised without a date.

Arm's first-half-of-2027 update is the next milestone to watch. Until then, the standard's reach depends on the named partners building support into their chips, cloud services and robot software.
