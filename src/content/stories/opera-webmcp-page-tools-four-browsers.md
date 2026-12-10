---
title: "Opera lets its built-in AI call tools that websites declare on the page"
dek: "WebMCP support arrives in Opera One, GX, Air and Neon, letting the built-in chat use tools a site declares rather than only reading the page."
channel: "technology"
research: false
publishedAt: "2026-12-10T22:30:00+05:30"
readingTime: 3
tags: ["browsers", "webmcp", "opera", "ai-agents"]
sources:
  - title: "Opera is the first browser company to let its built-in AI work with websites' AI tools through WebMCP"
    url: "https://prnewswire.com/news-releases/opera-is-the-first-browser-company-to-let-its-built-in-ai-work-with-websites-ai-tools-through-webmcp-302963470.html"
    publisher: "PR Newswire"
    published: "2026-12-10"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

## Four browsers, one draft standard

Opera announced on 10 December 2026 that its built-in AI can work with AI tools that websites provide, through WebMCP, in Opera One, Opera GX, Opera Air and Opera Neon. Opera AI and Neon Chat are the built-in AI chats in those browsers.

WebMCP is a draft standard proposed for standardisation in the World Wide Web Consortium. It is not an Opera technology, which makes this an implementation announcement rather than a product launch in the usual sense.

## What WebMCP does that MCP does not

WebMCP differs from the Model Context Protocol used to connect AI systems to company backends. With WebMCP, the website declares tools on the page and the AI uses them in the page the user has opened.

The distinction is about where the tool lives. MCP connects an assistant to a service behind an API. WebMCP puts the tool in the document the user is already looking at, and the assistant calls it there. The site declares the tools; the browser hands them to the chat on the page rather than through a backend integration.

Until now, the built-in chat could read page content. It can now interact with the site's own declared tools instead, which is a different kind of access.

## Permission each time

Opera says the AI does not get access to the user's login or cookies through WebMCP. Tools that act on the page rather than read it request the user's permission each time by default, according to the release.

Each time is the important phrase. The default is per-action consent rather than a session-wide grant, so permission given for one task does not carry to the next.

When a page offers WebMCP tools, Opera's browsers show an indication in the chat. Users can ask what the page can do, or ask it to perform a task such as searching for a product.

## Where it works and where it does not

Opera says WebMCP is still early and not many web pages support it yet, though a growing number of e-commerce sites have declared tools. A list of live sites is tracked at webmcp.com.

That makes coverage the binding constraint. A page without declared tools behaves as it did before, and the chat falls back to reading content, so the feature arrives site by site rather than with the browser update.

Neon users can also use page tools with voice mode. Using page tools with Local AI requires turning on Web AI first, and local AI performance depends on the user's hardware.

All four browsers get the support, so what differs for a user is which chat they have open, not whether page tools are available.

## Eleven examples to try

Opera published 11 interactive examples and games at next.opera.com for users and developers to try. That is a demonstration set, not a measure of coverage, and it sits alongside the live-site list rather than replacing it.

The claim in the announcement, that Opera is the first browser company to do this, is Opera's. The release names no other browser maker.

> Monika Kurczynska, AI research and development lead at Opera, said: "WebMCP changes how AI works with a page. Instead of guessing from what's on the screen, it uses the tools the site itself provides, with both cloud and local models."

## What comes next

Opera described this as its first step with WebMCP and said more is to come. The larger test is on the other side of the arrangement: whether sites beyond e-commerce declare tools, and whether the W3C process keeps the shape the draft now has.

A browser feature that depends on sites opting in spreads only as fast as those sites choose to. Opera's four browsers can ship support today; the standard's usefulness is not Opera's to decide.
