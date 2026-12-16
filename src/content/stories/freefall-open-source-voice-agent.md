---
title: "Freefall is a one-day-old MIT-licensed voice and screen agent for macOS"
dek: "The repository asks for Screen Recording, Accessibility and Microphone permissions and plans clicks before it makes them."
channel: "open-source"
research: false
publishedAt: "2026-12-16T14:00:00+05:30"
readingTime: 5
tags: ["open-source", "macos", "voice", "agents"]
sources:
  - title: "walidboulanouar/freefall"
    url: "https://github.com/walidboulanouar/freefall"
    publisher: "GitHub"
    published: "2026-12-15"
  - title: "GitHub REST API — repository metadata for walidboulanouar/freefall"
    url: "https://api.github.com/repos/walidboulanouar/freefall"
    publisher: "GitHub"
    published: "2026-12-16"
  - title: "AI trends 15 December 2026: top repos, models, news"
    url: "https://upcurrent.dev/daily/2026-12-15.html"
    publisher: "Upcurrent"
    published: "2026-12-15"
  - title: "freefall by walidboulanouar — repository analysis"
    url: "https://gitdiscover.org/repositories/walidboulanouar/freefall"
    publisher: "GitDiscover"
    published: "2026-12-16"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

Freefall is a public GitHub repository at walidboulanouar/freefall, created on 15 December 2026 at 00:03:35 UTC under the MIT License. Its description reads: "The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + screen agent for macOS that works with any model." GitDiscover lists the owner as Boulanouar Walid and the language as Python.

## What the repository is and how big it got

A voice and screen agent is software that listens to a spoken request, looks at what is on the screen and carries out steps through the computer's mouse and keyboard. Freefall is a macOS implementation of that idea under the MIT License.

The GitHub REST API returned 11,348 stars, 2,027 forks, 776 open issues and 18 watchers for the repository on 16 December 2026. It listed main as the default branch and a last push at 06:35 UTC that day.

The growth figures depend on when they were taken. Upcurrent's 15 December 2026 daily snapshot recorded freefall as the fastest-rising AI repository, with 6,276 stars, 1,085 forks and a gain of 9,213 stars in 24 hours. Between that snapshot and the GitHub API reading, the star count rose by 5,072.

The GitHub releases API lists one release: tag v0.2.0, not a prerelease, published on 15 December 2026 at 22:21 UTC.

## Why it exists

The repository positions itself against proprietary desktop agents. The README's comparison table lists Freefall as MIT-licensed, supporting any model, running on macOS and free apart from model usage. It lists OpenAI Skydive as closed, OpenAI models only, macOS, and ChatGPT Pro from $100 a month. It lists HeyClicky as closed, with vendor-chosen models, macOS and Windows, a free tier and $20 and $100 plans.

Those comparison claims are the project's own. The README's point is that a user can bring a key from a provider of their choice.

## How the loop works

Freefall splits the work into a planner and an executor. The planner writes one command per line, and each line runs as soon as it is complete. The command vocabulary includes:

```text
click
type
press
drag
scroll
wait
say
done
```

The Freefall brain runs as a local WebSocket server at ws://127.0.0.1:8765/v1/session by default. It is started with `freefall serve`, and the macOS app starts it automatically using the model the user picked.

Freefall has three modes. Dry-run plans the input and posts nothing. Background acts inside the target app through Accessibility while the pointer does not move. Drive uses the real mouse and keyboard and needs to be allowed in Settings. Pressing Esc twice within one second stops everything in every mode. Touching the mouse or keyboard pauses or stops the agent depending on the mode.

The safety gate asks for confirmation before actions such as sending, deleting or buying in live mode. The command line interface runs in dry-run by default and refuses to inject anything unless the user passes --live and confirms.

## What you need before installing

Freefall requires macOS 14 or later, the Command Line Tools installed with `xcode-select --install` and no Xcode. It also requires Python 3.11 or later or uv. The quick start commands in the README are:

```bash
git clone https://github.com/walidboulanouar/freefall && cd freefall
make app
open app/build/Freefall.app
```

The README says `make app` builds the Python brain in .venv and the Freefall.app bundle in one command. `make doctor` reports what is missing and how to fix it, and `make brain-only` builds the Python brain without the app.

Manual installation without make uses these commands:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
pip install -e ".[dev,voice]"
```

The last command adds the voice extras alongside dev.

Onboarding asks for three permissions: Screen Recording, Accessibility and Microphone. It lets the user pick a model and paste its key, which is saved in the login Keychain. It then runs a dry run that plans steps on the real screen and clicks nothing.

There is also a Demo model that is scripted and runs offline with no key and no network. `make demo` runs it from the terminal.

## Running it once

The README's worked example sets OPENROUTER_API_KEY and runs a dry run with OpenRouter as the provider and a separate decision model:

```bash
freefall run --dry-run --text "search for Jev in the browser" --provider openrouter:anthropic/claude-haiku-5.5 --decider openai:gpt-6-luna
```

The same command with --live instead of --dry-run goes live after a confirmation prompt. A voice run uses:

```bash
freefall run --voice --provider gemini:gemini-3.1-flash-lite
```

A recorded file uses:

```bash
freefall run --voice-file hello.wav --provider gemini:gemini-3.1-flash-lite
```

After a run, `freefall replay runs/` prints a timing table of the last run from six logged clocks: observation, transport, inference, dispatch, app response and feedback time.

Provider strings include openai, openai-realtime, anthropic, gemini, gemini-live, gemini-computer-use, openrouter, ollama, lmstudio, vllm and openai-compatible. Decision model options for --decider include openai:gpt-6-luna, structured with any provider, jev for TypeSafe, and local for offline heuristics used when no key is set.

## MCP and automation

Freefall ships an MCP server, which lets another tool call Freefall's capabilities over a standard protocol. The command `freefall mcp` serves over stdio, and Claude Code can add it with:

```bash
claude mcp add freefall -- freefall mcp
```

For HTTP, the MCP server binds to 127.0.0.1:8766 and requires a bearer token generated with:

```bash
openssl rand -hex 32
```

The MCP tools include freefall_observe, freefall_run_task, freefall_task_status, freefall_tasks, freefall_act, freefall_decide, freefall_point, freefall_stop and freefall_set_mode.

## What it changes for a user

The main change is ownership of the stack. A user runs the brain locally, chooses the model provider and can inspect the code under the MIT License. Freefall reports no telemetry. Timing logs stay on the machine under runs/, and screenshots go only to the model providers the user chooses. The README says the optional pointer lane and a separate brain server mean API keys are read from environment variables at call time and never written to disk.

The optional pointer lane uses Dexter-1 0.8B by Steelman Labs under Apache 2.0 and is not bundled. The README says a pointer step took about 0.95 seconds on an M1 Pro with MLX and is built for about 0.13 seconds on a 4090-class GPU. Those are the project's own figures, not published benchmark results across models.

The README reports one single run in which five typed judgments took 736 milliseconds on the OpenAI Decisions API versus 2,619 milliseconds to first text on the Responses API. It notes that this is a single run and not a benchmark.

## Where it stops helping

Live mode is described as a preview. Results with real models are still being measured, and the README says the OpenAI Realtime backend has not been run against the live API yet. Windows and Linux are not supported.

The roadmap includes signed and notarised app downloads so users do not have to build the app themselves, plus published latency benchmarks across models. The repository had 776 open issues on 16 December 2026. The README's boundary is clear: try dry-run and the offline Demo first.
