---
title: "NVIDIA and SpaceX plan a 108-chip orbital rack for launch in 2027"
dek: "Kyber Galaxy pairs 72 Rubin GPUs with 36 Vera CPUs and is billed as matching a terrestrial system's compute density in one-third the size."
channel: "technology"
research: false
publishedAt: "2026-12-02T14:40:00+05:30"
readingTime: 3
tags: ["nvidia", "spacex", "orbital-computing", "data-centres"]
sources:
  - title: "NVIDIA Launches Vera Rubin NVL72 Space Computing Platform in Partnership With SpaceX"
    url: "https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex"
    publisher: "NVIDIA"
    published: "2026-12-01"
  - title: "NVIDIA's Ian Buck: America's SI Infrastructure Is Being Built at Home, and Headed to Orbit"
    url: "https://blogs.nvidia.com/blog/ian-buck-gtc-dc-26/"
    publisher: "NVIDIA Blog"
    published: "2026-12-01"
timeline: []
claimsChecked: 0
lead: true
draft: false
---

The Vera Rubin NVL72 is going to orbit. NVIDIA announced NVIDIA Space Computing on 1 December 2026 at GTC Washington, D.C., and named 2027 for the launch of Kyber Galaxy, its orbital AI infrastructure, installed on SpaceX Starmind satellites.

Kyber Galaxy connects 72 NVIDIA Rubin GPUs and 36 NVIDIA Vera CPUs as one accelerated system over NVLink: 108 chips per unit. NVIDIA says it delivers the same compute density as its terrestrial counterpart in one-third the size, in a compact, cableless design.

## A rack rebuilt for vacuum

The industrial design is the least familiar part. NVIDIA says the system combines radiation tolerance, single-event upset recovery and low-outgas materials. The first two are about charged particles flipping bits in memory and logic. The third is about materials that would otherwise shed volatiles into a sealed environment.

NVIDIA describes Kyber Galaxy as codesigned with SpaceX and as a reference architecture for space-qualified systems, so that partners can build orbital computing infrastructure rather than each solving the same physics alone. A reference architecture is not a product catalogue. It is a pattern others are invited to copy.

## Heat leaves through the radiators

The orbital data centres are to be integrated with SpaceX satellites that are 100 percent solar powered and deployed to low Earth orbit. Cooling runs through liquid loops and deployable radiators that release heat into the vacuum of space. There is no air to carry it.

That is a different engineering budget from a terrestrial hall, where water and air handling are mature and cheap. Every watt of compute in orbit has to be matched by radiator area, and every radiator is mass that has to be launched.

## The same CUDA, above the atmosphere

NVIDIA says developers can use the same CUDA models, libraries and tools to deploy workloads across Earth and orbit. That is the commercial argument: the software stack does not fork, so a model trained and served on the ground can move to a satellite without a rewrite.

NVIDIA frames the purpose in two parts. One is agentic inference capacity beyond the power and cooling limits of Earth-based infrastructure. The other is proximity, bringing accelerated compute closer to where satellite sensor data is collected for faster geospatial AI.

## Two kinds of confidence

> "Designed in partnership with SpaceX, Kyber Galaxy will bring Vera Rubin accelerated computing into orbit."

That is Ian Buck, NVIDIA vice president of hyperscale and high-performance computing. Elon Musk, founder and chief executive of SpaceX, put the economics more bluntly in the same announcement: "The most economically compelling place to put compute will be space."

Musk also said that unlocking full rocket reuse with Starship will make it possible to deliver SpaceX's Starmind satellites with super-compute to orbit at a scale that was once unimaginable. That is a claim about a rocket programme, not about a shipped system.

## The rest of the GTC session

At the same session NVIDIA announced GeoNeMo, an open toolkit for geospatial foundation models and agents, with accelerated libraries including cuGeo and cuRF for geospatial and radar processing. It also said Foxconn will be the first to manufacture NVIDIA DSX POD containers, at its Houston, Texas, campus.

Those announcements are terrestrial. The orbital system carries a year.

## What 2027 has to prove

NVIDIA said it would send its Vera Rubin supercomputer into orbit next year, with the system launching in 2027. The density and tolerance figures behind that plan are NVIDIA's own, stated without measurement data.

Between now and then the open questions are mass, radiator performance and whether radiation tolerance holds over a multi-year mission. None of them is quantified in the announcement, and no independent orbital test is reported. The first real evidence will be a launch date that holds and a payload that runs a production workload after it arrives.
