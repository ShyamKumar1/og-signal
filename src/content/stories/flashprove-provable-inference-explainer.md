---
title: "FlashProve lets anyone check an AI reply without seeing the weights"
dek: "Anthropic's Apache-licensed research prototype attaches a cryptographic proof to model replies; here is how it works, how to run the checks and where it stops."
channel: "open-source"
research: false
publishedAt: "2026-12-19T22:00:00+05:30"
readingTime: 5
tags: ["open-source", "anthropic", "cryptography", "inference"]
sources:
  - title: "anthropics/FlashProve"
    url: "https://github.com/anthropics/FlashProve"
    publisher: "GitHub"
    published: "2026-12-17"
  - title: "Progress on FlashProve: New features and improved efficiency"
    url: "https://www.anthropic.com/research/progress-on-flashprove"
    publisher: "Anthropic"
    published: "2026-12-17"
  - title: "FlashProve known limits"
    url: "https://github.com/anthropics/FlashProve/blob/main/guide/known-limits.md"
    publisher: "GitHub"
    published: "2026-12-17"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

Anthropic published FlashProve, an open-source research prototype for zero-knowledge proofs of AI inference, at github.com/anthropics/FlashProve. The repository is public under the Apache License 2.0, was created on 30 October 2026, and a GitHub reading on 19 December 2026 shows 1,136 stars, 133 forks, 0 releases and 1 tag. The repository describes itself as a research artifact that is not maintained and not accepting contributions.

## What FlashProve is for

FlashProve lets an AI provider commit to a model's weights in advance and attach a cryptographic proof to each reply that the reply is consistent with the committed model. Anyone can then verify the proof on an ordinary CPU without seeing the weights. A zero-knowledge proof, in this setting, is a cryptographic check that a claim is true without revealing the secret behind it, which here is the model's weights.

Anthropic published the first FlashProve prototype in November 2026 and published an update on 17 December 2026. The project is a prototype, not a finished product, and Anthropic says it has no independent security audit. All performance and cost figures below are Anthropic's own.

## The trust gap it addresses

A provider publishes a commitment ID, which binds it to one set of weights. The weights stay secret, and every published value that depends on them is masked. A reply can then carry a proof that it was produced from those committed weights.

The same design can also cover what the provider says about how it handled a request. A domain-specific language lets a provider prove that safeguards ran on the request and reply. That language is also used for architecture hiding, described below.

## How the proof system works

The design relies only on the BLAKE2b hash function, modeled as a random oracle, and Anthropic says the design is plausibly post-quantum. In the December update, proving throughput reaches up to 3,680 tokens per second per H100 on 1,000-token requests, up from 110 tokens per second, which Anthropic describes as up to 30 times higher. H100 refers to an NVIDIA H100 80 GB GPU.

With architecture hiding switched on, proving throughput is 2,900 tokens per second per H100. Architecture hiding lets a provider publish only a class of architectures written in a domain-specific language; Anthropic demonstrates it with Llama 4 Maverick and NVIDIA's Nemotron 3 Super. Anthropic estimates the proving overhead at 3 to 5 times the cost of vLLM's prefill stage, or 4 to 7 times with architecture hiding. Verifying a proof takes 0.3 to 0.6 seconds on one CPU core for a 1,000-token request.

The update supports requests of up to 8k tokens in short-context mode and up to 256k tokens in long-context mode. It moves from 4-bit integers to 10-bit integers in the fast variant and 12-bit integers in the architecture-hiding variant, and adds a bf16 variant as a proof of concept. The update also adds a fast verifier written in Rust whose core logic is formally verified with Aeneas against the Lean verifier. The Rust verifier compiles to WebAssembly so it can run in a browser.

## How to install the verifier

The README's route 1 builds the verifier and checks a stored example proof on Linux with bash and g++ 13 or later and under 2 GB of RAM. The build takes 1 to 2 minutes and the check takes under 2 seconds. The documented dependency install command for routes 1 and 2 on minimal Ubuntu 24.04, the documented verifier build command, and the documented example verification command are:

```bash
apt-get update && apt-get install -y --no-install-recommends g++ make python3 unzip
verifier/build.sh
bin/cp_verify examples/accepted-proof/config examples/accepted-proof/ivk examples/accepted-proof/example.req examples/accepted-proof/example.y examples/accepted-proof/example.proof -id "$(cat examples/accepted-proof/ID.txt)"
```

The build prints a line starting "THE VERIFIER IS BUILT:" and exits 0.

## How to run it once

The example verification command checks the stored example proof. The expected last line is YES with exit code 0; the example is a small model with synthetic weights, so it shows only that the verifier works. Route 2 runs toy proofs on CPU and needs route 1 plus make and python3, with under 1.5 GB of RAM, and takes about 1 minute. On the toy proof, the third line from the end should start "AS EXPECTED: the honest copy was accepted" with exit code 0.

The expected success lines from the example check and the toy proof are:

```
YES
AS EXPECTED: the honest copy was accepted
```

Full verification accepts exit code 0 and last line YES, or exit code 1 with a last line starting NO for a rejected proof. The documented toy-proof command sequence is `W=$(mktemp -d) && LOOK="$W/look" && echo "LOOK=$LOOK"` followed by `blocks/first_look.sh "${LOOK:?first run the line with mktemp}"`. The CPU test suite is run with `D=$(mktemp -d) && ./run_suite.py cpu "$D/work"`.

## The GPU path, for larger tests

Route 4 downloads a public 4-bit conversion of Llama 4 Maverick (232 GB) and proves one token. It needs 330 GB of RAM, 245 GB of disk and one NVIDIA H100 80 GB. The GPU stack for routes 3 and 4 requires x86-64 Linux 4.14 or later on a CPU with SHA extensions, one NVIDIA H100 80 GB used by nothing else, CUDA 13.2 Update 2 (nvcc 13.2.86) on PATH, gcc and g++ 13 first on PATH, binutils, flock and python3, with the repository and work directories on a local disk.

The documented GPU quickstart command is `examples/quickstart-gpu.sh`. It builds cp_verify, cp_commit and cp_prove, then commits, proves one 64-token request and verifies it; it can be silent for over 15 minutes and logs to quickstart-gpu.log. A real proof is verified with the documented command pattern `bin/cp_verify CONFIG_DIR PUBLIC_KEY_DIR REQUEST_FILE TOKEN_FILE PROOF_FILE -id COMMITMENT_ID`.

## What it changes for someone who adopts it

A provider gets a way to show that a reply came from a committed model and that specified safeguards ran, without publishing the weights or, with architecture hiding on, the exact architecture. For a user checking a provider, verification runs on an ordinary CPU and does not require the weights. Verification takes 0.3 to 0.6 seconds on one CPU core for a 1,000-token request, while Anthropic estimates the proving overhead at 3 to 5 times the cost of vLLM's prefill stage, or 4 to 7 times with architecture hiding.

## Where FlashProve stops helping

Anthropic says FlashProve is a research prototype with no independent security audit. The repository says AI systems, under human direction, wrote nearly all of the software, the Lean proofs and the documentation and ran the tests reported. The example front end's server can be led to send out files if started with sudo, and the repository tells users to run nothing as root.

Under the clipped-gap policy used for serving, an accept says only that the output meets that policy's limits, and the project recommends accepting only exact match if a user cannot assess the limits. A pass covers only the checked tokens, and the commitment ID must come from a party the user trusts, never from the server being checked.

Proofs are about the quantized integer model, not the original floating-point model; in one measurement the top token differed at 6.81% of positions. At full size and default setting, each leaf table serves 688,127 batches, nothing warns before that limit, and a commitment cannot be extended. On an 80 GB card, 64 requests per batch is not to be relied on: all eight recorded attempts on synthetic weights failed with no proof, while three services on a public model's 4-bit weights ran at 64 and reached 80,629 of 81,559 MiB of GPU memory.

The repository is not maintained and not accepting contributions, so anyone testing it is working with a fixed research artifact.
