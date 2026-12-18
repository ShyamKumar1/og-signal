---
title: "EvoKernel gives coding agents a GPU sandbox and a time budget"
dek: "An explainer on Infinigence AI's Apache-licensed framework for optimising GPU kernels with coding agents, from install commands to the limits of a fresh repository."
channel: "open-source"
research: false
publishedAt: "2026-12-18T14:00:00+05:30"
readingTime: 5
tags: ["open-source", "gpu-kernels", "coding-agents", "infinigence"]
sources:
  - title: "infinigence/EvoInf-EvoKernel"
    url: "https://github.com/infinigence/EvoInf-EvoKernel"
    publisher: "GitHub"
    published: "2026-12-16"
  - title: "infinigence/EvoInf-EvoInfer"
    url: "https://github.com/infinigence/EvoInf-EvoInfer"
    publisher: "GitHub"
    published: "2026-12-16"
  - title: "Infinigence AI Launches EvoInf Open-Source Community With Four Chinese Chip Platforms"
    url: "https://pandaily.com/infinigence-ai-evoinf-open-source-community-ascend-metax-hygon-moore-threads"
    publisher: "Pandaily"
    published: "2026-12-18"
  - title: "NVIDIA/SOL-ExecBench"
    url: "https://github.com/NVIDIA/SOL-ExecBench"
    publisher: "GitHub"
    published: "2026-12-16"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

EvoKernel is an open-source framework for optimising GPU kernels with coding agents, published by Infinigence AI at github.com/infinigence/EvoInf-EvoKernel. A GPU kernel is a program that runs on a graphics processing unit, or GPU, and a coding agent is an AI system given a programming task and tools to work on it.

The repository is public under the Apache License 2.0 and was created on 16 December 2026. A GitHub reading on 18 December 2026 shows 9 stars, 0 forks, 0 releases and 0 tags.

## One of three EvoInf projects

EvoKernel is one of three projects launched on 17 December 2026 with the EvoInf open-source community, alongside EvoInfer for end-to-end inference pipeline optimisation and EvoEngine for custom inference engines. Infinigence says the community launched with Day0 adaptation for four Chinese chip platforms: Huawei Ascend, MetaX, Hygon and Moore Threads.

## Why it exists

Optimising a kernel means rewriting code so it runs faster on the GPU. EvoKernel coordinates coding agents in an isolated workspace for each run, tests and profiles kernels on real GPUs, and tracks the best submitted commit for each task. A commit is a saved snapshot of code, and a profile is a measurement of how the code runs on the hardware.

The hiker command-line tool chooses a benchmark task or supplies a custom operator, configures one or more coding agents and sets a time budget for each task. A benchmark is a standard task set used to compare performance, and an operator is the kernel operation a task asks the agent to improve. A Python flow is the script that decides who works next, what context they receive and when to stop. EvoKernel uses the NVIDIA SOL-ExecBench benchmark, evaluator and recorded baselines, and thanks the SOL-ExecBench project for them.

## How it works

The workspace has no GPU or Docker socket. Docker is a tool for running software in containers, and a container here is a short-lived isolated runtime for one GPU job. The host assigns GPUs and each GPU job runs in a short-lived container with the Docker backend. By default hiker submit returns a ticket once the snapshot passes the pre-check and the host queues the submission. The agent can keep optimising while the host evaluates, then check the result with hiker status <ticket>.

This split keeps the agent away from direct GPU access while still giving it real hardware results. Fresh Claude Code, Codex or Antigravity (agy) sessions have no built-in knowledge of round deadlines, handoffs or which GPU results count. The repository therefore includes a hiker-framework skill that explains these rules to the agent inside the sandbox. EvoKernel mounts the skill for all three coding agent CLIs and points to it in the task brief; whether the agent reads it depends on the session.

The agent learns the task interface, local hardware, metric and quota from a generated task/SPEC.md, and exact command arguments from hiker <command> --help. The task brief points the agent to the skill, but the repository does not guarantee that the agent opens it.

## What it needs before you start

EvoKernel targets Linux hosts with an NVIDIA GPU, Python 3.9 or later, Docker with Buildx, the NVIDIA Container Toolkit, Git and the uv package manager, plus an API key for a model provider. The setup guide asks for about 40 GB for images plus space for datasets and run artefacts.

## Installation

The documented installation commands are below, in order. They clone the repository with its submodules, create the Python environment, download the benchmarking data and build the infrastructure.

```bash
git clone --recurse-submodules https://github.com/infinigence/EvoInf-EvoKernel.git
cd EvoInf-EvoKernel
uv sync --no-dev
source .venv/bin/activate
uv pip install datasets huggingface-hub
(cd bench_repo && bash scripts/download_data.sh)
ls bench_repo/data/benchmark bench_repo/data/flashinfer-trace
bash infra/build.sh
```

Start the GPU daemon in a separate step. The documented command creates a runs directory and launches the daemon:

```bash
mkdir -p runs
hiker-gpud --allow "$PWD/runs" --gpus 0
```

## A first run

A single-agent run is created with this command:

```bash
hiker new ralph_loop_variants/basic
```

The example run configuration uses the flow ralph_loop_variants/basic. It defines an agent named writer with driver claude, model deepseek-flash, api_key_env DEEPSEEK_API_KEY and base_url https://api.deepseek.com/anthropic, and sets budget 2h, gpus [0], max_submissions 12, min_interval_seconds 180, abab true and memory_sharing off. The fields are shown below in the form the repository lists them.

```yaml
flow: ralph_loop_variants/basic
agent: writer
driver: claude
model: deepseek-flash
api_key_env: DEEPSEEK_API_KEY
base_url: https://api.deepseek.com/anthropic
budget: 2h
gpus: [0]
max_submissions: 12
min_interval_seconds: 180
abab: true
memory_sharing: off
```

## Running and inspecting a task

The documented run and inspection commands are:

```bash
hiker run "$RUN"
hiker report "$RUN"
cat "$RUN/summary.tsv"
```

The gate compares official host scores and checks the flow's exit reason to decide whether a task is complete. Selftests let the agent iterate, but the gate does not use them.

The README's comparison workflow is to give one model two hours to optimise a kernel, then try a two-model relay with the same task, budget and GPU pool. The repository documents run configuration in docs/run_config.md, pitfalls in docs/pitfalls.md, accelerator backends in docs/accelerators.md and the design in DESIGN.md. Codex and recent versions of Claude Code can read the repository's AGENTS.md directly, and CONTRIBUTING.md lists version requirements for coding agents. The repository has a hermetic pytest suite and sets a coverage threshold of 85% in its contributing guide.

## What changes for a team

An adopting team gets a repeatable run wrapper around its coding agents. Each run gets an isolated workspace, kernels are tested and profiled on real GPUs, and the best submitted commit is tracked for each task. The hiker tool sets a time budget, the Python flow decides who works next, and the ticket queue lets an agent keep optimising while the host evaluates a submission. The trade is that the team must supply Linux hosts with NVIDIA GPUs, Docker, the NVIDIA Container Toolkit and a model API key, and must read host scores through the gate rather than trusting an agent's own selftests.

## Where it stops helping

EvoKernel targets Linux hosts with NVIDIA GPUs, so that hardware and software stack is a precondition rather than something the framework supplies. Its sandbox deliberately has no GPU or Docker socket, which means agents depend on the host queue and the ticket flow to get results. The repository also had no releases or tags at the reading on 18 December 2026.

Memory handling is another boundary. By default each Claude Code task keeps its own auto-memory, and a flow can pass notes between rounds of the same task through the state/ directory. Setting memory_sharing: on at the top level of run.yaml makes all Claude Code sessions in opt-in runs share a writable shared-memory/ directory; for independent comparisons the guide says to leave sharing off.

The README's workflow gives a starting point for comparing agents rather than a guarantee about how any one session will use the skill or its memory.
