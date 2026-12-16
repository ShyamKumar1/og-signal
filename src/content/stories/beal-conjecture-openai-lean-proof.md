---
title: "OpenAI posts a claimed Beal proof and a Lean proof that checks out"
dek: "An MIT mathematician reports all Lean checks pass, but the Lean argument differs from the 45-page paper and no prize has been awarded."
channel: "ml"
research: true
publishedAt: "2026-12-16T14:00:00+05:30"
readingTime: 3
tags: ["openai", "mathematics", "lean", "proofs"]
sources:
  - title: "Beal's conjecture and primes of order three — README.md"
    url: "https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/README.md"
    publisher: "OpenAI Math Release (GitHub)"
    published: "2026-12-14"
  - title: "Beal's conjecture and Fermat's Last Theorem: verification status"
    url: "https://math.mit.edu/~drew/beal/"
    publisher: "Andrew Sutherland, MIT"
    published: "2026-12-15"
  - title: "OpenAI says AI proved Beal's conjecture; MIT check passed"
    url: "https://news.littlewolflabs.com/posts/2026-12-15-openai-beal-conjecture"
    publisher: "Littlewolf Labs"
    published: "2026-12-15"
  - title: "OpenAI's proof of Beal's conjecture passes independent checks"
    url: "https://kingy.ai/blog/openai-beal-conjecture-proof"
    publisher: "Kingy AI"
    published: "2026-12-15"
paper:
  title: "Beal's conjecture and primes of order three"
  venue: "OpenAI Math Release preprint"
  id: "OAI:Beals-conjecture-and-primes-of-order-three-December-14-2026"
  url: "https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/paper.pdf"
timeline: []
claimsChecked: 0
lead: true
draft: false
---

OpenAI added four related manuscripts dated 14 December 2026 to its public openai/math repository. GitHub records the merge on 15 December 2026. The lead manuscript is titled "Beal's conjecture and primes of order three" and runs to 45 pages. It is credited only to "OpenAI" and opens with the sentence "We prove Beal's conjecture."

## A conjecture from 1993

Beal's conjecture was posed by Andrew Beal in 1993. It states that if x^i + y^j = z^k in positive whole numbers with all three exponents at least 3, then x, y and z share a prime factor. Setting the exponents equal turns the conjecture into Fermat's Last Theorem.

OpenAI's repository README says Theorem 1.1 proves Beal's conjecture, and that equal exponents give Fermat's Last Theorem. It also says the manuscript solves the Nagell-Ljunggren equation in positive integers and the signed Catalan equation over the rationals. The README says the height bounds used in the proof come from two companion manuscripts dated the same day, and that the proof of Beal's conjecture is independent of the enumeration of powerful pairs.

These are OpenAI's own claims. None of the papers has been peer reviewed.

## Four manuscripts and a marginal update

OpenAI researcher Dan Roberts announced the four manuscripts on X, describing the change as a marginal update to the company's maths repository. The lead paper sits alongside the companion work on height bounds and the separate formal material.

The company's own scope note draws a line between those pieces. It says the Lean proof of Beal's conjecture differs from the proof in the first paper, and that the formal work does not cover the main results of the other three manuscripts. So the machine-checked result and the 45-page argument are not the same argument.

## A verification page reports all passes

MIT mathematician Andrew Sutherland published a verification page whose header says all checks have finished and whose state line says all pass. The page was last updated on 15 December 2026 at 15:21 UTC.

Sutherland reports that the challenge statements match the Beal conjecture entry in Google DeepMind's Formal Conjectures library. The comparison was made as source text, not by compiling the two against each other. He says he ran the checks with Claude Code, on a 192-core AWS machine with an AMD EPYC 9R45 processor. Every step that runs proof code was sandboxed without network access.

## What the build and replays showed

The solution modules for the two challenges, with everything imported from Mathlib and nothing else, come to 925 modules and 176,218 lines of Lean. The Beal solution alone accounts for 924 modules and 176,178 lines, leaving one short module for the Fermat's Last Theorem challenge.

Sutherland's sandboxed build completed in 194 seconds with 0 errors and 0 panics, and the source tree was unchanged afterwards. A Lean kernel replay accepted 925 of 925 modules in 224 seconds. A lean4lean replay accepted 925 of 925 modules in 302 seconds. Sutherland reports that both theorems depend on exactly three standard axioms: propext, Classical.choice and Quot.sound.

## The checks cover statements, not papers

Sutherland attaches a caveat to the pass. He writes that the checks cover the statements in OpenAI's challenge files, and that whether those statements say what the papers claim is a separate question not settled by the checks.

There is also the question of the prize. The Beal Prize is worth US$1 million and is administered by the American Mathematical Society, whose published rules say unpublished manuscripts will not be considered. The Beal Prize has not been awarded.

Sutherland is not new to this exercise. He checked two earlier batches of OpenAI maths claims in December 2026, covering a claimed proof of the abc conjecture and results in the extended Riemann hypothesis family.

## What comes next

The formal verification gives the Lean statements a checked result; the mathematical papers still have to survive review on their own terms. The next thing to watch is whether the manuscripts are submitted for peer review and whether the Lean argument is reconciled with the 45-page paper.
