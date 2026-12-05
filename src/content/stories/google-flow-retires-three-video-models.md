---
title: "Google retires two Veo 3.1 tiers and Omni Flash 1.1 from Flow"
dek: "From 5 December the tool runs two video models, and the surviving Veo tier costs a tenth of the one being removed."
channel: "llm"
research: false
publishedAt: "2026-12-05T06:00:00+05:30"
readingTime: 3
tags: ["google", "flow", "veo", "video-models"]
sources:
  - title: "Learn about Google Flow models & supported features"
    url: "https://support.google.com/flow/answer/16352836"
    publisher: "Google Flow Help"
    published: "2026-12-05"
  - title: "Manage your Google Flow credits"
    url: "https://support.google.com/flow/answer/16526234"
    publisher: "Google Flow Help"
    published: "2026-12-05"
  - title: "Gemini deprecations"
    url: "https://aistudio.google.com/docs/deprecations"
    publisher: "Google AI Studio"
    published: "2026-12-04"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

Google's Flow help pages state that on 5 December 2026, Veo 3.1 Fast, Veo 3.1 Quality and Omni Flash 1.1 will be retired. The same notice says users could keep generating with the three models until that date at standard credit rates, and recommends switching to Omni Flash 1.2 or Veo 3.1 Lite for future projects.

## Three models leave on the same day

After the retirement, Flow runs two video models: Omni Flash 1.2 and Veo 3.1 Lite. The retirement list names three models but only two Veo tiers, because Omni Flash 1.1 is a Gemini model rather than a Veo one.

The notice covers generating new clips in Flow. It says nothing about deleting videos users have already made.

## What Omni Flash 1.2 can do

Without a Google AI subscription, Omni Flash 1.2 generates clips of 3 to 10 seconds from text, from frames, from reference images Google calls ingredients, or as edits of existing video.

With a Google AI Plus, Pro or Ultra subscription, it generates clips of 3 to 15 seconds. The subscription also adds extending a clip by 3 to 10 seconds and upscaling 360p output to 1080p, or 4K for Ultra subscribers.

Google says Omni models can generate at 360p for one-third of the credit cost of 720p. They also allow a preset voice to be restyled with a written prompt.

## What Veo 3.1 Lite keeps

Veo 3.1 Lite makes 4, 6 or 8 second clips at 720p from text, a first frame, a first and last frame, or ingredients at 8 seconds only. The other inputs work at any of the three lengths. It cannot edit video or extend a clip.

That is a narrower feature set than the Omni model it sits beside. The two surviving models differ in length, resolution and editing, not just in price, and Flow's own guidance points new projects at one of the two survivors.

## The credit gap between the tiers

On the Flow credits page, Veo 3.1 Lite costs 10 credits per generation, or 5 for Ultra subscribers. Veo 3.1 Fast cost 20 credits, or 10 for Ultra subscribers.

Veo 3.1 Quality cost 100 credits for an 8-second clip for every user, and it did not support ingredients, video editing or extending. At those rates, the top Veo tier cost ten times what Veo 3.1 Lite costs on the same plan.

Omni Flash 1.1, the Gemini model also leaving, cost 7, 10, 12 or 15 credits for 4, 6, 8 or 10 second clips at 720p. At 360p the same clips cost 4, 5, 6 or 7 credits, and editing an uploaded or generated video cost 40 credits. The 360p rate was lower for every clip length: three credits less at four seconds and eight less at ten.

## Extending a clip already moved once

Veo Extend was retired on 5 November 2026. Extending a clip now requires a Google AI Plus, Pro or Ultra subscription and Omni Flash 1.2, so the capability survives the 5 December change but only behind a subscription.

## Deprecation dates that do not line up

Google's Gemini deprecations page lists veo-3.1-generate-preview, veo-3.1-fast-generate-preview and veo-3.1-lite-generate-preview as shut down on 22 October 2026, with gemini-omni-1.2-flash as the replacement.

The same page lists gemini-omni-1.1-flash as shut down on 3 December 2026, from which date the endpoint routes requests automatically to gemini-omni-1.2-flash. It lists gemini-omni-1.2-flash as released on 5 November 2026 with no shutdown date announced.

The Flow notice and the API deprecations page therefore describe different calendars. Flow users lose the three models on 5 December; API callers had two separate cutovers, one in October for the Veo preview endpoints and one in December for the Omni 1.1 endpoint.

What the Flow notice does not say is whether projects built on the departing models will be migrated automatically or will need to be rebuilt on Omni Flash 1.2 or Veo 3.1 Lite. Users who want to keep a project on the retired tier have until 5 December to generate it.
