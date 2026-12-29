<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/Kosar-Raimptech/vocal-pipeline"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Kosar-Raimptech/vocal-pipeline/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Kosar-Raimptech/vocal-pipeline/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="Kosar-Raimptech/vocal-pipeline star, fork and clone history" src="https://opensourceads.com/api/widget/Kosar-Raimptech/vocal-pipeline/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/Kosar-Raimptech/vocal-pipeline"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Kosar-Raimptech/vocal-pipeline/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Kosar-Raimptech/vocal-pipeline/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="Kosar-Raimptech/vocal-pipeline sponsor" src="https://opensourceads.com/api/widget/Kosar-Raimptech/vocal-pipeline/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Kosar-Raimptech/vocal-pipeline/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Kosar-Raimptech/vocal-pipeline/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/Kosar-Raimptech/vocal-pipeline/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->

<h1 align="center">vocal-pipeline</h1>

<p align="center">Speech synthesis, speech recognition and voice activity detection for voice conversation, in C++ on ggml.</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/Kosar-Raimptech/vocal-pipeline?style=social" alt="GitHub stars">
  <img src="https://img.shields.io/github/last-commit/Kosar-Raimptech/vocal-pipeline" alt="Last commit">
  <img src="https://img.shields.io/github/issues/Kosar-Raimptech/vocal-pipeline" alt="Open issues">
  <img src="https://img.shields.io/github/languages/top/Kosar-Raimptech/vocal-pipeline" alt="Top language: C++">
</p>

## Table of contents

- [About this repository](#about-this-repository)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Models](#models)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## About this repository

This repository mirrors the C++ project `speech.cpp` by nyosegawa. The code, documentation and model catalog
describe that project; this README summarizes what is documented in the tree. Read the files under
[docs/](docs/) for the full details.

## What it does

speech.cpp runs speech models on your own computer. It:

- speaks text (synthesis),
- writes the text of recordings and of the microphone (recognition),
- finds where speech occurs (voice activity detection),
- finds who speaks when (speaker diarization),
- removes noise from audio (enhancement), and
- holds spoken conversations with a dialogue model.

It ships as one command, `speech`, and one library, `libspeech`, which has a C API. It runs on the CPU, Metal and
Vulkan through [ggml](ggml/).

## Features

- **Fast first audio.** On an Apple M5, `qwen3-tts-0.6b` sends its first audio 0.029 s after the text, and the rest
  follows while it plays.
- **No Python or CUDA needed to run.** `speech` fetches each model by name as one GGUF file that includes its codec.
- **OpenAI-compatible server.** `speech serve` answers OpenAI's audio API and Realtime transcription, so an OpenAI
  client works by changing its base URL.
- **Live transcription.** The Live mode writes the microphone as you speak.
- **Checked against official code.** Every stage of every model is compared with the official implementation (see
  [checks/](checks/)).
- **Browser builds.** Each release includes a WebAssembly build ([docs/browser.md](docs/browser.md)).

| Platform | Backend |
|---|---|
| macOS on Apple silicon | Metal |
| Linux on x86-64 | Vulkan or CPU |
| Windows on x64 | Vulkan or CPU |
| Browsers | WebAssembly |

## Quick start / Installation

### Install from this repository

Clone the repository and run the installer for your system:

```sh
git clone https://github.com/Kosar-Raimptech/vocal-pipeline.git
cd vocal-pipeline
sh install.sh
```

On Windows x64, from a clone, in PowerShell:

```powershell
.\install.ps1
```

The installer checks the archive's SHA-256, puts `speech` under your home folder and adds it to `PATH`. Running
`speech update` updates it. On Linux the Vulkan build is used when the Vulkan loader is installed, and the CPU build
otherwise. Requirements, uninstalling and building from source are in
[docs/install.md](docs/install.md#build-from-source).

### First run

1. Speak a sentence. The model is fetched the first time (1.21 GB):

   ```sh
   speech tts qwen3-tts-0.6b --voice ryan -o hello.wav "Hello. It will be sunny in Tokyo tomorrow."
   ```

2. Write the text back (0.84 GB the first time):

   ```sh
   speech asr qwen3-asr-0.6b hello.wav
   ```

   ```
   Hello, it will be sunny in Tokyo tomorrow.
   ```

3. Open a page on which to pick models, speak and transcribe:

   ```sh
   speech serve --open
   ```

## Usage

| Command | What it does |
|---|---|
| `speech tts <model> --voice <name> -o <file> "<text>"` | Synthesizes speech to a WAV file |
| `speech asr <model> <file>` | Transcribes an audio file |
| `speech serve --open` | Starts the local server and opens its page |
| `speech models` | Lists every model and, per language, the model to start with |
| `speech update` | Updates an installed `speech` |

The command-line reference is in [docs/cli.md](docs/cli.md). The server is described in
[docs/server.md](docs/server.md), the C API in [docs/c-api.md](docs/c-api.md), and the worker protocol in
[docs/worker.md](docs/worker.md).

## Models

Models are chosen by name from a pinned catalog. The table lists part of it; run `speech models` for the complete
list.

| Task | Model | Names | Languages |
|---|---|---|---|
| Synthesis | [Qwen3-TTS](docs/models/qwen3-tts.md) | `qwen3-tts-0.6b`, `qwen3-tts-1.7b` | de en es fr it ja ko pt ru zh |
| Synthesis | [Irodori-TTS](docs/models/irodori-tts.md) | `irodori-tts-mf`, `irodori-tts`, `irodori-tts-v5`, `irodori-tts-v5-pdd4` and others | ja |
| Recognition | [Qwen3-ASR](docs/models/qwen3-asr.md) | `qwen3-asr-0.6b`, `qwen3-asr-1.7b` | 30 languages |
| Recognition | [ReazonSpeech](docs/models/reazonspeech.md) | `reazonspeech-v2` | ja |
| Recognition | [Parakeet](docs/models/parakeet.md) | `parakeet-tdt_ctc-0.6b-ja`, `parakeet-tdt-0.6b-v3` and others | ja; 25 European languages |
| Detection | [Silero VAD](docs/models/silero-vad.md) | `silero-vad` | any |
| Diarization | [Nemotron 3 Diarization](docs/models/nemotron-diarization.md) | `nemotron-3-diarization` | any |
| Enhancement | [RE-USE](docs/models/re-use.md) | `re-use`, `re-use-laughter` | any |

Model-specific details, including each model's options, are on the linked pages. Design decisions are recorded in
[docs/adr/](docs/adr/).

## Project structure

<details>
<summary>Top-level layout</summary>

```text
.
├── CMakeLists.txt        Build definition
├── include/speech.h      Public C header for libspeech
├── ggml/                 ggml sources used by the build
├── docs/                 Install, CLI, server, worker, C API, browser and model

