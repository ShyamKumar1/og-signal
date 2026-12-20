---
title: "DwarfStar is a narrow, MIT-licensed inference engine for large models on local hardware"
dek: "The antirez/ds4 project runs a short list of DeepSeek, GLM, Mistral and Qwen models on Macs, DGX Sparks and Strix Halo machines."
channel: "open-source"
research: false
publishedAt: "2026-12-20T20:00:00+05:30"
readingTime: 5
tags: ["dwarfstar", "local-inference", "open-source", "llm"]
sources:
  - title: "antirez/ds4: DeepSeek 4 Flash and PRO local inference engine for Metal, CUDA and ROCm"
    url: "https://github.com/antirez/ds4"
    publisher: "GitHub"
    published: "2026-12-20"
  - title: "Metal on Apple Silicon (ds4 documentation)"
    url: "https://github.com/antirez/ds4/blob/main/docs/METAL.md"
    publisher: "GitHub"
    published: "2026-12-20"
  - title: "Models and Vision (ds4 documentation)"
    url: "https://github.com/antirez/ds4/blob/main/docs/MODELS.md"
    publisher: "GitHub"
    published: "2026-12-20"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

DwarfStar is a native inference engine published at github.com/antirez/ds4 for running a small set of large language models on consumer hardware. An inference engine is the program that loads a model and generates text from a prompt. The repository is public under the MIT License, was created on 6 May 2026 and, when read on 20 December 2026, showed 24,747 stars, 2,441 forks, 175 watchers, 0 releases and 0 tags on the main branch.

The README is written in the first person by its author, who signs the introduction "I (Salvatore)", and the repository sits under the GitHub account antirez. The project supports DeepSeek V4 Flash (including an experimental vision model), DeepSeek V4.1 Flash on Metal with text inference on CUDA, Mistral 5 Nano and Flash, GLM 5.2 and 5.3, GLM 5.3 Flash, DeepSeek V4 PRO, Qwen3.8 Flash Next and Qwen4-35B-A3B.

## The code is deliberately narrow

The README states that the code is deliberately narrow and not a general GGUF runner. GGUF is the model file format the project downloads, and users must use the GGUF files the project produces. The model guide adds that other GGUF files may have unsupported tensor layouts, metadata or quantisation mixes. The README says model support is intentionally opportunistic and that a model may be removed when a better replacement arrives.

The README says the project exists thanks to llama.cpp and GGML, that ds4.c does not link against GGML, and that the GGML authors' copyright notice is kept in the licence file. It discloses that the software is developed with strong assistance from AI coding agents while humans lead the ideas, testing and debugging. It also describes the code as beta quality and very fast changing, with instabilities and regressions possible.

## The hardware it targets

Primary target is Metal on Macs with 64 GB for Qwen Flash next and 96 GB or more for DeepSeek and GLM, with SSD streaming on smaller machines. Metal is Apple's graphics layer for its chips. The Metal guide lists memory starting points: 64 GB runs Flash Q2 with `--ssd-streaming`, 96 GB runs Flash Q2, 128 GB runs Flash Q2 or GLM 5.3 Flash Q2, 256 GB runs Flash Q4 or GLM 5.3 Flash Q4, and 512 GB runs larger models including PRO Q2. The same Metal build supports M3 and M5 Macs, with hardware-specific fast paths selected automatically without environment variables.

On NVIDIA hardware the README names the DGX Spark as the main goal and says the engine supports multi-GPU systems including Ada Lovelace cards. It reports an eight-L40S setup reaching about 126 tokens per second aggregate generation with 16 sessions. ROCm, AMD's GPU compute stack, is supported on Strix Halo systems such as the Framework Desktop. The model guide says GLM 5.3 Flash Q2 is about 90 GiB before runtime allocations and close to a 128 GB machine's memory budget, and that GLM currently requires `--power 100` while DeepSeek V4 Flash and PRO accept `--power 70`.

## How the pieces fit together

The project ships several entry points. `./ds4` is the command-line program. The default model is ds4flash.gguf, a link updated by main-model downloads, and the `-m FILE` flag selects a model explicitly. `./ds4-server --ctx 32768` starts a server, which listens at http://127.0.0.1:8000 by default.

`./ds4-agent` runs inference directly without a separate HTTP server, keeps token history and live model state together, shows prefill progress and uses the model's native tool format. The command `/hints on` turns on brief explanations of programming choices. Chat logs are kept under `~/.ds4/chatlogs/`, one file per chat, recording each line with a turn number and speaker while omitting private reasoning and tool output; they are readable only by the user by default. Sessions are stored in `~/.ds4/kvcache` and managed with `/save`, `/list`, `/switch <sha>`, `/del <sha>` and `/strip <sha>`. The documentation says sessions containing images cannot yet be saved.

## How to install it

The Metal guide says to install Apple's command-line developer tools with `xcode-select --install`, then from the repository root run `make`, `./download_model.sh ds4f-q2` and `./ds4`. The documented sequence is:

```sh
git clone https://github.com/antirez/ds4.git
cd ds4
xcode-select --install
make
./download_model.sh ds4f-q2
./ds4
```

Build commands are documented per platform: `make` for Metal on Apple Silicon, `make cuda-spark` for DGX Spark, `make strix-halo` for Strix Halo and `make cuda-generic` for one or more CUDA cards. Choose the one that matches the machine instead of running all four. The first-run model command `./download_model.sh ds4f-q2` downloads DeepSeek V4 Flash Q2, about 81 GiB, described as the starting point for 96 and 128 GB systems. Downloads go into `gguf/`, and repeating the command resumes an interrupted download. The model guide says some downloads need the Hugging Face CLI and that authentication is optional for public weights.

## How to run it once

Everyday commands documented in the README are `./ds4`, `./ds4 -p "Explain Redis streams in one paragraph."`, `./ds4-agent` and `./ds4-server --ctx 32768`. Inside the command-line program, the documented session commands are:

```
/save
/list
/switch <sha>
/del <sha>
/strip <sha>
/hints on
/read image.png
```

Vision works by passing an encoder with `--vision FILE` and using `/read image.png` in the CLI. The documentation warns that the encoder must match the model and that V4 Flash vision encoders do not work with V4.1.

## A worked example with measured speeds

The README's worked example for Qwen4-35B-A3B Q4 uses `./download_model.sh qwen4-35b-q4k` followed by `./ds4 -m gguf/Qwen4-35B-A3B-Q4_K-Routed-BF16.gguf`. In that Q4 version only the routed experts are quantised; its n-gram table takes 38 GiB of the 62 GiB GGUF file and can be left on the SSD.

The README reports prompt reading of 1,832 tokens per second on an M5 Max (40 GPU cores, Metal), 2,300 on a DGX Spark (CUDA) and 1,445 on a Gorgon Halo (Radeon 8065S, ROCm). Generation on that example is 69.2 tokens per second on the M5 Max, 35.7 on the DGX Spark and 25.5 on the Gorgon Halo, rising with `--mtp` to 79.3, 40.5 and 30.1 respectively. The README says the gain from `--mtp` depends on the text: on 1,024 tokens of C the Mac went from 71 to 105 tokens per second, the Spark from 36 to 50 and the Gorgon from 26 to 38. These are the project's own measurements.

The model guide's Qwen3.8 Flash Next section offers another example of scale. `./download_model.sh qwen38-q2` downloads one 137.10 GiB file holding 41.73 GiB of main weights and 95.37 GiB of original BF16 n-grams kept on disk, and starts at 8K context with `./ds4 --ctx 8192 --prefill-chunk 1024`.

## What changes for someone who adopts it

For a reader with one of the named machines, DwarfStar offers a way to run a short list of large models locally with commands the project documents. The README also asks users with access to coding agents to consider using them as an interface to discover the project and create personalised hardware setups. Those are the project's claims and description.

## Where it stops helping

The limits are explicit. It is not a general GGUF runner, other GGUF files may have unsupported tensor layouts, metadata or quantisation mixes, and models can be removed when a better replacement arrives. The README calls the code beta quality and very fast changing, with instabilities and regressions possible.

Platform support is uneven for specific models. The model guide says DeepSeek V4.1 Flash text and vision run on Metal, CUDA supports text with Q2 SSD streaming on one Spark, ROCm supports single-host text with SSD streaming, pipeline execution is not implemented for V4.1 and vision requires Metal. The QA notes say scalar, batched and tensor-parallel execution are not numerically identical, and that Q4 batched prefill shows a small probability-score loss on the short official continuation test with unchanged top-token agreement. The Metal guide advises not bypassing the memory guard to make an oversized resident model start.

For anyone who needs an unlisted model, uniform execution across backends or a stable release, the README points away rather than toward a workaround. The repository had no releases or tags.
