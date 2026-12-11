---
title: "OpenSpec turns the specification into the contract with your coding agent"
dek: "The MIT-licensed framework keeps what the software should do as plain Markdown specs and makes every change a reviewed delta. Here is the whole loop, from install to archive."
channel: "open-source"
research: false
publishedAt: "2026-12-08T02:20:00+05:30"
readingTime: 5
tags: ["openspec", "spec-driven-development", "coding-agents", "developer-tools"]
sources:
  - title: "Fission-AI/OpenSpec"
    url: "https://github.com/Fission-AI/OpenSpec"
    publisher: "GitHub"
    published: "2025-08-05"
  - title: "OpenSpec — the spec framework for building the right thing"
    url: "https://openspec.dev/"
    publisher: "OpenSpec"
    published: "2026-12-08"
  - title: "Installation — openspec CLI"
    url: "https://openspec.dev/docs/installation"
    publisher: "OpenSpec"
    published: "2026-12-08"
  - title: "@fission-ai/openspec on npm"
    url: "https://www.npmjs.com/package/@fission-ai/openspec"
    publisher: "npm"
    published: "2026-11-09"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

Most coding agents work in one direction: you describe a feature in a chat, the agent edits files, and the description disappears when the window closes. The next session starts from the code and has to guess why it looks the way it does. OpenSpec, a framework from Fission AI, inverts that order. You and the agent write down what the software should do, agree on it in a file under version control, and only then does code change.

The project is MIT-licensed and lives at github.com/Fission-AI/OpenSpec. It was created on 5 August 2025 and has drawn 76,623 stars and 5,255 forks across 63 releases, with roughly 1,271,329 npm downloads a week. The current release is `2.3`.

The idea is old, in the way that version control is old: an agreement written down survives the person who made it. What is new is who the second party is.

## The problem: the code moves, the agreement does not

A requirement usually exists twice. Once in someone's head, and once, later, in the shape of the code. Between those two states sit a prompt, a few thousand tokens of context, and a review that sees a diff with no statement of intent attached.

That works while the change is small. It stops working when an agent can produce a working branch in twenty minutes, because the failure mode is no longer slow code. It is fast code that solves the wrong problem, and a reviewer who has to reverse-engineer intent from an implementation before they can disagree with it.

OpenSpec's bet is that the cheapest place to catch that is a paragraph, reviewed before any file is touched.

## What OpenSpec puts in the repository

After `openspec init`, a project has three things under one folder.

- `openspec/specs/<capability>/spec.md` holds how the system behaves today. This is the truth, not a plan.
- `openspec/changes/<name>/` holds one proposed change: `proposal.md` for why and what, a `specs/` folder for the changes to behaviour, an optional `design.md` for the technical approach, and `tasks.md` for the implementation checklist.
- `openspec/changes/archive/` holds changes that are finished.

There is also `openspec/config.yaml`, which carries the project's schema, context lines that every agent reads before it starts, and optional rules per artifact.

The detail that matters is that a change is a delta, not a rewrite. Its spec files say which requirements are added, modified or removed. The main specs stay untouched while the change is open, so two people can propose conflicting changes without either overwriting the other. When the change is archived, the deltas merge into the specs, and the specs now describe the system including the work just done.

Requirements are written in a deliberately small vocabulary. Every requirement has the word SHALL or SHOULD, and every requirement carries at least one scenario written as WHEN and THEN.

```markdown
## ADDED Requirements

### Requirement: Theme selection
The app SHALL let users switch between light and dark themes,
defaulting to the system preference.

#### Scenario: User toggles dark mode
- **WHEN** the user clicks the theme toggle
- **THEN** the app switches to dark mode and persists the choice
```

That is the entire format. No schema, no DSL, no validation service. A reviewer can read it without knowing the codebase, and a test can later be traced back to it.

## How one change moves through the loop

The lifecycle has five steps, and only the third one writes code.

1. **Explore**, optionally. The agent reads the codebase and maps the problem before anything is committed to a plan.
2. **Propose.** The agent writes the four artifacts above into a new folder under `changes/`. You read them and change them while they are still paragraphs.
3. **Apply.** The agent works through `tasks.md` a task at a time, ticking boxes.
4. **Verify**, optionally. The agent checks the implementation against the change and reports where it diverged.
5. **Archive.** The change moves to `archive/` and the specs are updated.

Inside a supported agent these appear as slash commands such as `/openspec-propose` and `/openspec-apply-change`. On the compatibility page OpenSpec names six tools explicitly, Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI and OpenCode, and lists 33 more, which comes to 39 supported tools.

Outside the agent, the CLI answers the questions a repository needs to answer about itself. `openspec list` shows changes in flight; `openspec list --specs` shows the specs; `openspec show <name>` prints one; `openspec validate <name>` checks that its files are well formed; `openspec status --change <name>` says where it stands; and `openspec view` opens a dashboard.

## Install it and run the loop once

On macOS or Linux the installer is a single line:

```bash
curl -fsSL https://openspec.dev/cli/install.sh | sh
```

If you prefer a package manager, the npm route needs Node 22.20 or newer, and Homebrew has a formula:

```bash
npm install -g @fission-ai/openspec@latest
brew install openspec
```

The first command inside a project is `openspec init`. It asks which agent tools you use and writes their instruction files, so the slash commands exist the next time you open the editor. From there the useful first move is `openspec explore`, because it lets the agent look before it claims: it reads your styling setup, your routes, your tests, and only then suggests a scope.

After an upgrade, `openspec update` refreshes the installed skills, since the skills are what carry the workflow into the agent. `openspec doctor` reports configuration problems when a command behaves oddly.

## A worked example, end to end

Suppose you want dark mode and you are not sure where the theme should live.

You ask to explore. The agent reads the styling layer and comes back with a recommendation: CSS variables, a small theme context, detection of the operating system preference, no new dependencies. You agree on the scope.

Then `openspec propose add-dark-mode` writes the change. `proposal.md` explains why and what changes. `specs/` holds the requirement above. `design.md` records the variable names and the provider. `tasks.md` breaks the work into items such as adding the provider, creating the toggle, defining the variables and persisting the choice.

Nothing in the repository has changed except four Markdown files and a folder name. That is the point: you can reject the design here for the price of a comment, instead of after a branch exists.

When you accept it, `openspec apply` walks the checklist. When the code is done, `openspec verify` compares implementation to spec and reports the gaps, and archiving moves the change into `archive/` while folding the requirement into `specs/ui/spec.md`. The next feature starts from a spec that already knows the app has themes.

## What it changes for a team

The spec becomes reviewable at the moment it is cheap. Handoffs survive sessions, because the agreement is in the repository rather than in a chat log. Documentation stops rotting, since the specs are updated by the same act that ends a change. The archive becomes an audit trail: every capability has a list of the changes that produced it, each with its own reasoning and checklist.

It also suits code that already exists. OpenSpec says its philosophy is to be fluid rather than rigid, iterative rather than waterfall, and built for brownfield projects rather than only greenfield ones. You do not need to write specs for a legacy system up front. You write the delta for the next thing you touch, and the specs grow around the work.

## Where it stops helping

The obvious limit is enforcement. Nothing here checks a specification at runtime. Verification is an agent reading code against a requirement and reporting what it finds; archiving is a human deciding that reading was good enough. A team that archives without reading gets the paperwork and none of the protection.

The format is plain Markdown, which means readable diffs and no type system. A misspelled capability name is a folder with a typo in it, not an error.

Small work does not pay for the ceremony. A one-line fix does not need four artifacts, and treating it as if it did trains people to skip the process.

And the ceiling is the quality of the writing. OpenSpec makes the requirement visible and reviewable; it cannot make a vague requirement precise. A spec that says the app should feel fast will produce an implementation that argues about what fast means, one layer later and more expensively.

Used with that discipline, though, the loop answers the question that coding agents made urgent: not whether the code does what the prompt asked, but whether anyone ever wrote down what the prompt should have asked for.
