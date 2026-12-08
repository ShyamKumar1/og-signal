---
title: "Alibaba's HappyWan merges two video models into one 45-second API"
dek: "The Model Studio endpoint takes text, images, clips and audio, returns up to 45 seconds in a single pass, and has no independent benchmark results."
channel: "technology"
research: false
publishedAt: "2026-12-08T06:00:00+05:30"
readingTime: 3
tags: ["video-generation", "alibaba", "api", "multimodal"]
sources:
  - title: "HappyWan - Video Generation API reference"
    url: "https://help.aliyun.com/en/model-studio/happywan-video-generation-api-reference"
    publisher: "Alibaba Cloud Model Studio"
    published: "2026-12-07"
  - title: "Introducing HappyWan"
    url: "https://x.com/alibaba_cloud/status/2129975796445970693"
    publisher: "Alibaba Cloud on X"
    published: "2026-12-07"
  - title: "AlibabaCloud-Official/HappyWan"
    url: "https://github.com/AlibabaCloud-Official/HappyWan"
    publisher: "GitHub"
    published: "2026-12-07"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

Alibaba Cloud announced HappyWan on 7 December 2026, describing it as the next-generation video model from ATH at Alibaba and as a combination of its existing Wan and HappyHorse video lines. The Model Studio documentation puts the same product behind one endpoint, with text-to-video, reference-heavy generation and editing sharing a single parameter set.

## Five tasks behind one endpoint

The documentation lists the supported jobs: text-to-video, image-to-video with a first frame, a last frame or both, reference-to-video generation, video editing and video extension. A caller picks the task and supplies the assets that task needs.

The editing path has its own rules. For a video editing task the ratio must be set to adaptive and the duration to minus one. Alibaba notes that the output can be about 0.2 seconds shorter than the input video, which matters if a clip is being edited in place and then reassembled.

## Forty-five seconds at 24 fps

HappyWan generates videos up to 45 seconds long at a default frame rate of 24 fps, according to the documentation. A requested duration must be a whole number of seconds between 2 and 45. A caller can also set a value of minus one and let the model choose a duration from the prompt and the supplied assets.

Output resolution can be 1080P, 720P or 480P. The default is 1080P. Those three settings are the only resolution choices the documentation gives.

The duration rules are stricter than the ceiling suggests. Two seconds is the floor, whole seconds are the only accepted unit, and a caller who wants part of a second cannot ask for it. The minus-one option moves the decision to the model rather than widening it.

## Seventy references, addressed by order

HappyWan accepts up to 70 reference inputs: 50 images, 10 video clips and 10 audio clips. Each reference video and audio clip must run between 2 and 45 seconds, and each of those two types is capped at 45 seconds in total. The image allowance has no stated per-image duration, since an image has no duration.

Prompts can be written in English or Chinese and run up to 25,000 characters. In reference mode, a prompt addresses assets by their order in the request, as Image 1, Video 1 or Audio 1. That is a plain interface convention, and it puts the burden of bookkeeping on whoever writes the prompt.

## Audio on by default, watermark off

Audio is on by default. The documentation states that the price is the same whether audio is enabled or disabled, so muting a clip is not a way to reduce the bill. A watermark is off by default.

Alibaba Cloud lists two model identifiers: happywan as the standard version and happywan-prime as a faster version with the same capabilities. They are served from endpoints in Beijing, Singapore, Tokyo, Frankfurt, Virginia and Hong Kong.

## The claims are Alibaba's own

Alibaba's announcement claims 45 seconds in a single pass as a first for AI video models. It also describes up to 70 omni-modal references across subjects, scenes, renders and shot grids, the same total the API documents.

Alibaba did not publish independent benchmark results for HappyWan. The length, reference and consistency claims in the announcement are the company's own, and the documentation is a product reference rather than an evaluation. The announcement's numbers describe what the model accepts and produces, not how well it produces it.

What the release does show is the direction of the product line. Wan and HappyHorse now share one name, one schema and one set of reference limits. For teams already calling either predecessor, the migration question is whether their prompts survive the reordering rules and whether a 45-second ceiling covers the shots they were cutting together from shorter clips. No deprecation date for the older identifiers appears in the documentation.
