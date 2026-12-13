<p align="center">
  <img src="docs/assets/athena-engine-logo.png" alt="Athena's Engine — AI for everyone" width="320">
</p>

<h1 align="center">Athena's Engine</h1>

<p align="center">
  <b>AI for everyone.</b><br>
  Frontier language models, running on your desk.
</p>

In the myth, Athena — goddess of wisdom and knowledge — gave humanity the olive
tree, a gift that feeds generation after generation and asks only to be
tended. Our logo is that tree, with roots made of circuits. It stands for the
commitment behind this project: to use knowledge with wisdom, so that its
fruits belong to everyone.

## Why Athena's Engine exists

The most capable language models live in someone else's data center. Using
them means an account, a bill that grows with every word, a usage policy you
did not write — and every prompt, document and line of code leaving your
hands. Running them yourself has meant racks of GPUs that almost nobody owns.

Athena's Engine exists to change that. It runs frontier-class models on a
single NVIDIA GB10 — a DGX Spark or an ASUS Ascent GX10, a computer that fits
on a desk — fast enough for real work: reading long documents, holding long
conversations, driving coding agents. Today it runs **DeepSeek V4 Flash**,
its **Vision-Exp** checkpoint that reads images, **Qwen3.8 Flash Next**,
**Qwen4-35B-A3B**, and **DeepSeek V4.1 Flash**, a model larger than the
machine, read from its SSD.
Beside whichever of them answers, the same engine speaks and listens,
searches text, pictures, video and sound, paints pictures, and makes video
clips with their sound — on the same machine, at the same time.

**Local.** Your prompts, your documents and your code stay on your machine.
No cloud account, no per-token bill, no one else's terms between you and the
model.

**Within reach.** Advanced AI should not be the privilege of whoever owns a
data center. One desktop machine is enough, and the engine is free for
personal use, research, education, non-profits, and small companies at work.

**With Athena Logos.** The engine runs the models; **[Athena Logos](https://github.com/xangel82/Athena-Logos)**
is the assistant built on top of it. Talk to her, bring your documents and
your ideas, work on a project together: she has a voice, a memory, a Library
and tools, on your own machines and from your phone. Athena Logos works with
any OpenAI-compatible server, and Athena's Engine is the one it is made for.
Download Athena Logos 1.1.0 for Windows (x64), macOS (Apple silicon) and
Linux (arm64) from its [latest release](https://github.com/xangel82/Athena-Logos/releases/latest).

## What it does

- **Long context that stays fast.** Prefill holds 860–4,261 tokens/s from 8k
  all the way to the full 256k context, and generation does not slow down as
  the conversation grows.
- **A conversation is not read twice.** Every model keeps its context on
  disk and restores it instead of reading it again: a 141,519-token
  conversation comes back in 1.7 seconds, against two minutes and eighteen
  seconds to read it the first time.
- **Agents that keep their place.** Tool-calling conversations resume from
  the cached prefix turn after turn, and pick up from disk after a server
  restart.
- **Speculative decoding without a quality trade.** DSpark drafts ahead and
  verifies exactly: the output is the same as ordinary decoding, only faster.
- **It reads pictures and documents.** Qwen3.8 Flash Next, Qwen4-35B-A3B and
  DeepSeek V4 Flash Vision-Exp take images, and PDF, DOCX, Markdown, HTML
  and plain text files, the way the OpenAI API sends them — alongside the text of the
  conversation.
- **Drop-in API.** OpenAI- and Anthropic-compatible endpoints with streaming
  and tool calls, so the tools you already use work unchanged.
- **One name, whichever model is behind it.** The API serves the model as
  `Athena`: configure your clients once, and they keep working when you swap
  DeepSeek for Qwen and back.
- **Every model at hand, if you want them.** Start the engine with two or
  more of them and a conversation can call another in — `%switch visio`
  when it needs eyes, `%switch deepseek` to go back — watching the release
  and the load as they happen.
- **A model larger than the machine.** DeepSeek V4.1 Flash takes 340 GiB on
  disk, on a computer with 128 GB. The engine keeps in memory what every
  token reads and fetches the rest from the SSD as it runs: the experts a
  token is routed to, and the rows of V4.1's Engram memory it looks up.
- **It speaks and listens.** OpenAI's audio routes, beside whichever model
  answers: speech from text, streamed as it is made (the first audio leaves
  in 0.06 s), and transcription.
- **It searches.** Embeddings and rerank: Google's EmbeddingGemma 2 puts
  text, pictures, video and sound in one vector space, so a search in words
  finds a photograph, a clip or a recording.
- **It makes pictures.** Describe a picture and Lightricks' LTX 2.5 paints
  it, through OpenAI's image API: any size up to 1920 pixels a side, portrait
  or landscape, about 24 seconds for 768x1280. And in a style of your own: an
  LTX 2.5 LoRA dropped in a folder becomes a style any request can ask for.
- **It makes video.** The same model makes clips with their sound, from
  a description or from a picture, through OpenAI's video API — up to Full HD,
  portrait or landscape.
- **One machine, every service.** A memory guardian shares the 128 GB between
  the conversations, the voice, search, pictures and video: nothing is taken from a
  conversation that is working, and a video gives its memory back at its
  next step when someone more important needs it.

## Supported models

| Model | Weights | Context | Speculative decoding | Images and documents |
|---|---|---|---|---|
| DeepSeek V4 Flash | IQ2_XXS mix, Q8 projections and shared experts, DeepSeek's FP8 dense projections beside them | 262,144 tokens | DSpark sidecar | — |
| DeepSeek V4 Flash Vision-Exp | IQ2_XXS mix, Q8 projections and shared experts, DeepSeek's FP8 dense projections beside them | 262,144 tokens | DSpark drafter | images with `DeepSeek-V4-Flash-Vision-Encoder.gguf`; PDF, DOCX, Markdown, HTML, text |
| Qwen3.8 Flash Next | Athena Logos: NVFP4 experts and n-gram table, MXFP8 projections | 262,144 tokens | MTP head | images with `mmproj-F16.gguf`; PDF, DOCX, Markdown, HTML, text |
| Qwen4-35B-A3B | NVFP4 experts and n-gram table, MXFP8 projections | 262,144 tokens | MTP head | images with `mmproj-Qwen4-35B-A3B-F16.gguf`; PDF, DOCX, Markdown, HTML, text |
| DeepSeek V4.1 Flash (1017) | IQ2_XXS gate/up and Q2_K down experts with imatrix, Q8 attention, shared experts and head, FP8 Engram tables | 16,384 tokens | — | — |

Athena Logos is our own quantization of the Qwen Team's weights, made for the
tensor cores of the GB10 and published at
[xangel82/Qwen3.8-Flash-Next-NVFP4-Athena-Logos-GGUF](https://huggingface.co/xangel82/Qwen3.8-Flash-Next-NVFP4-Athena-Logos-GGUF)
with the model's MTP head and vision encoder: the routed experts and the
per-layer n-gram table in NVFP4, weighted by an importance matrix the engine
collected while serving about 800,000 tokens of calibration prompts, tool
calls included, and the dense projections in MXFP8. It runs on Athena's
Engine 1.0.5 or later only.

Qwen4-35B-A3B is quantized the same way from the Qwen Team's newer model and
published at
[xangel82/Qwen4-35B-A3B-NVFP4-Athena-GGUF](https://huggingface.co/xangel82/Qwen4-35B-A3B-NVFP4-Athena-GGUF),
with its MTP head and vision encoder. Of its 35 billion parameters, 3 billion
work for each token, and its file is 34 GB: it is the fastest of the models
here, and the lightest beside voice, search and video. It runs on Athena's
Engine 1.3.0 or later only.

Vision-Exp is DeepSeek's experimental checkpoint that reads images. On text
it scores a little below DeepSeek V4 Flash (see
[Doing what it is told](#doing-what-it-is-told)), so the two are best
installed side by side, with a conversation switching to Vision-Exp when it
has pictures to look at.

DeepSeek V4.1 Flash is DeepSeek's 1017 checkpoint, in antirez's GGUF. It does
not fit the machine: its file is 340 GiB, 189 of them the tables of its
Engram memory. It runs from a fast local SSD, which
sets its pace (see [A model larger than the machine](#a-model-larger-than-the-machine)),
and it reads 16,384 tokens of context for now: its candidate
layer covers that much, and the engine refuses a longer prompt rather than
answer from rows the model never sees.

Beside whichever of them answers, the engine serves these, each loaded the
first time it is asked for:

| Service | Model | Install with |
|---|---|---|
| Speech | Qwen3-TTS-12Hz-1.7B-Base, with the voice the release ships | `--voice` |
| Transcription | Qwen3-ASR-1.7B | `--voice` |
| Embeddings | Google's EmbeddingGemma 2 (text, pictures, video, sound), and Qwen3-Embedding-0.6B by name | `--rag` |
| Rerank | Qwen3-Reranker-0.6B | `--rag` |
| Pictures | Lightricks' LTX 2.5, pictures up to 1920 pixels a side, in the styles you add | `--video` |
| Video | Lightricks' LTX 2.5, clips with their sound | `--video` |

Model weights are not distributed with the engine. `install.sh` fetches them
— those beside the language model from their authors, converted on your
machine by tools that come with the engine — and where they come from and the
exact files the release is validated with are listed in
[docs/requirements.md](docs/requirements.md).

## Performance

Every figure below comes from one NVIDIA GB10 with 128 GB of unified memory,
one request at a time, each model in the configuration the launcher ships:
the full 262,144-token context, KV checkpoints on disk, and the model's own
draft — the DSpark sidecar for DeepSeek, the DSpark drafter published with
Vision-Exp, the MTP head for Qwen. The raw data, and the machine and binary
they were taken on, are in [docs/benchmarks/data](docs/benchmarks/data).

The columns and charts below are 1.1.0, measured on 2026-11-12: DeepSeek V4
Flash and Vision-Exp with their authors' FP8 dense projections, Qwen3.8 Flash
Next as Athena Logos, each started alone by the launcher of the release.
Qwen4-35B-A3B, new in this release, was measured the same way on
2026-12-11, with the engine at source 08978cb26 and the MTP head the Qwen
Team updated on 2026-12-08, twice at each length: the tables and charts show
the second run, and the data both.
Against 1.0.5, on the same machine and the same way:

| | 1.1.0 | 1.0.5 |
|---|---|---|
| Athena Logos, prefill of an 8k-token prompt | **2,440 tokens/s** | 1,763 tokens/s |
| Athena Logos, prefill of a 256k-token prompt | **2,137 tokens/s** | 1,562 tokens/s |
| DeepSeek V4 Flash, prefill of an 8k-token prompt | **1,303 tokens/s** | 1,171 tokens/s |
| DeepSeek V4 Flash, generation after an 8k prompt | **27.3 tokens/s** | 22.5 tokens/s |
| Vision-Exp, prefill of an 8k-token prompt | **1,308 tokens/s** | 1,127 tokens/s |
| Vision-Exp, generation after an 8k prompt | **21.2 tokens/s** | 16.6 tokens/s |

### Reading a long document

<p align="center">
  <img src="docs/benchmarks/prefill-speed.svg" alt="Prefill speed by prompt length" width="760">
</p>

The prefill phase as the server times it, on a fresh prompt nobody has asked
before. Athena Logos reads a 256k-token prompt at 2,137 tokens/s, 12 per cent
below its 8k rate: thirty-two times the context for an eighth of the speed.
Qwen4-35B-A3B reads it at 3,419 tokens/s, 20 per cent below its 8k rate of
4,261: the attention a token pays grows with the text before it, and in a
model this small it weighs more against the rest of the work.

| Prompt | DeepSeek V4 Flash | DeepSeek V4 Flash Vision-Exp | Qwen3.8 Flash Next (Athena Logos) | Qwen4-35B-A3B |
|---|---|---|---|---|
| 8k | 1,303 tokens/s | 1,308 tokens/s | 2,440 tokens/s | 4,261 tokens/s |
| 32k | 1,343 tokens/s | 1,346 tokens/s | 2,439 tokens/s | 4,194 tokens/s |
| 64k | 1,324 tokens/s | 1,325 tokens/s | 2,375 tokens/s | 4,048 tokens/s |
| 128k | 1,230 tokens/s | 1,222 tokens/s | 2,311 tokens/s | 3,901 tokens/s |
| 196k | 935 tokens/s | 946 tokens/s | 2,142 tokens/s | 3,685 tokens/s |
| 256k | 858 tokens/s | 871 tokens/s | 2,137 tokens/s | 3,419 tokens/s |

A quarter of a million tokens — a 700-page book — is read in about five
minutes, by Athena Logos in under two, and by Qwen4-35B-A3B in seventy
seconds.

### Generating an answer

<p align="center">
  <img src="docs/benchmarks/decode.svg" alt="Generation speed by context length" width="760">
</p>

Generation speed, 256 tokens at temperature 0, measured from the first token
so the reading of the prompt is not counted. What matters here is the shape:
it stays close to flat. A conversation thirty times longer is answered at
nearly the same pace.

| Context | DeepSeek V4 Flash | DeepSeek V4 Flash Vision-Exp | Qwen3.8 Flash Next (Athena Logos) | Qwen4-35B-A3B |
|---|---|---|---|---|
| 8k | 27.3 tokens/s | 21.2 tokens/s | 46.0 tokens/s | 63.8 tokens/s |
| 32k | 24.9 tokens/s | 19.9 tokens/s | 43.2 tokens/s | 63.9 tokens/s |
| 64k | 25.2 tokens/s | 18.9 tokens/s | 41.1 tokens/s | 64.1 tokens/s |
| 128k | 23.0 tokens/s | 19.4 tokens/s | 41.2 tokens/s | 69.7 tokens/s |
| 196k | 22.2 tokens/s | 20.5 tokens/s | 37.6 tokens/s | 68.6 tokens/s |
| 256k | 24.6 tokens/s | 17.6 tokens/s | 38.6 tokens/s | 65.9 tokens/s |

The two Qwen models are the fastest because they are the smallest, and
Qwen4-35B-A3B most of all: its file is a third of Athena Logos', and it
writes sixty-four to seventy tokens a second at every length. Its MTP head is
the one the Qwen Team updated on 2026-12-08: the engine keeps 1.32 of its
drafted tokens a step, against 0.95 with the first head, and writes 4 to 22
per cent faster with the same text, token for token. Their lines move by a
few tokens a second with how many of their MTP drafts each text accepts; DeepSeek V4 Flash
answers at twenty-two to twenty-seven tokens a second whether the
conversation holds eight thousand tokens or a quarter of a million.
Vision-Exp writes at about twenty, and its line moves more: speculative
decoding gains only the drafted tokens that turn out right, and its drafter
guesses some answers better than others. The text is the same either way — every draft is
verified.

### Doing what it is told

Speed is worth nothing if the answers are worse. Every model was put through
[tool-eval-bench](https://github.com/SeraphimSerapis/tool-eval-bench): 69
deterministic scenarios across 15 categories — picking the right tool out of
fifty-two, getting units and dates right, chaining calls, knowing when *not*
to call anything, recovering from tool errors, resisting text that tries to
hijack them, and returning JSON that fits a schema.

<p align="center">
  <img src="docs/benchmarks/tool-quality.svg" alt="Tool-calling quality: Qwen3.8 Flash Next 92, DeepSeek V4 Flash 92, DeepSeek V4 Flash Vision-Exp 87, DeepSeek V4.1 Flash 87 out of 100" width="760">
</p>

**92 out of 100 — ★★★★★ Excellent — for Qwen3.8 Flash Next and for
DeepSeek V4 Flash with its FP8 projections, 87 — ★★★★ Good — for
Vision-Exp**, on a desktop machine, from models quantised to two and four
bits. Qwen3.8 Flash Next passed 59 scenarios, half-passed 9 and failed 1.

DeepSeek V4.1 Flash scored **87 — ★★★★ Good** in its earlier checkpoint:
56 passed, 8 half-passed, 5 failed, read from the SSD and writing 10.8 tokens
a second over the run. It was given 1,800 seconds a request instead of the
tool's 120, which a 4,096-token answer at that pace needs; no scenario took
more than 470 seconds in all. The 1017 checkpoint this release installs has
not been scored yet.

Every score here is taken at temperature 0, tool-eval-bench's default, one
scenario at a time unless `--parallel` is named: the same run gives the same
answers, so a score that moves is an engine that changed. A request that
names its temperature is served at it, so the sampling each model's authors
recommend, which the engine applies to a request that names none, does not
enter these scores. It is also the strictest setting, stricter than the sampling the
models' authors recommend, and the one where a reasoning model can think in
circles: DeepSeek V4.1 Flash fails TC-05 at temperature 0, going over the
same two names until it runs out of tokens, and passes it three times out of
three at 0.6.

The same holds with several agents at once. Four conversations in parallel,
each with a worker lane of its own, and Qwen3.8 Flash Next scored **93 out
of 100** on the tool-eval-bench 2.7.0 run with `--parallel 4` (0.2.4). On
0.3.0 the copy of the tool at hand scores 91 — and so does 0.2.4 run with it
the same night, on the same scenarios. 0.3.4, which drafts three tokens when
a conversation writes alone, scores 92 with that copy: the same scenarios,
one more passed in full.

The full reports, scenario by scenario, are in
[docs/benchmarks/data](docs/benchmarks/data).

### Coming back to a conversation

A conversation the engine has already read is kept on disk and restored
instead of being read again. A 141,519-token conversation comes back in
**1.7 seconds** after a restart, against the two minutes and eighteen seconds
its first reading took — the file is 619 MB, and it is written while the
session is idle, so the answer in progress pays nothing for it.

### A model larger than the machine

DeepSeek V4.1 Flash fetches from the SSD whatever memory cannot hold, and
keeps in memory the experts it reads most, learned from its own use: it
counts every expert it reads, lets one that turns hot take the place of the
coldest, rebalances between requests, and carries the counts into its next
run. On the same GB10, from its internal NVMe drive, with the experts of its
usual work in memory:

| DeepSeek V4.1 Flash (1017) | |
|---|---|
| Reading a 6,361-token prompt | 513 tokens/s, 12.4 seconds |
| Generating an answer | 14.8 tokens/s |

The first run after installing it is slower — about 3 tokens a second — while
the engine learns which experts the model uses; the counts it keeps make the
next runs start where it left off. With the earlier V4.1 checkpoint a
4,900-token conversation came back after a restart in 9.9 seconds from its
disk checkpoint (54 to read it again), and `%switch deepseek4.1` from DeepSeek
V4 Flash took 55 seconds.

## Quick start

1. Get the engine. It is published as a container image, and the same
   files run without a container once copied out of it:

   ```bash
   docker pull ghcr.io/xangel82/athena-engine:1.3.0
   docker create --name athena-copy ghcr.io/xangel82/athena-engine:1.3.0
   docker cp athena-copy:/opt/athena-engine ./athena-engine
   docker rm athena-copy
   ```

   That leaves `./athena-engine` with the engine, its launcher and its
   installer. To run the container itself instead, see
   [In a container](#in-a-container).

2. Get the model files. The installer that came with the engine fetches them
   and writes the environment that points the engine at them:

   ```bash
   ./athena-engine/install.sh                 # asks which model, downloads into ./models
   ./athena-engine/install.sh --model qwen --dir /data/models
   ./athena-engine/install.sh --model both    # Qwen and DeepSeek, so a chat can switch between them
   ./athena-engine/install.sh --model all     # Qwen, DeepSeek and DeepSeek Vision-Exp
   ./athena-engine/install.sh --model deepseek,visio   # any list; the first is the one that starts
   ./athena-engine/install.sh --model qwen,deepseek4.1 # DeepSeek V4.1 Flash comes only when named
   ./athena-engine/install.sh --model qwen435b         # Qwen4-35B-A3B, the fastest and the smallest
   ./athena-engine/install.sh --model qwen --voice --rag --video   # and speech, search, pictures and video
   ```

   It downloads about 108 GB for Qwen3.8 Flash Next, 93 GB for DeepSeek V4
   Flash, 100 GB for DeepSeek V4 Flash Vision-Exp, 201 GB for Qwen and
   DeepSeek or 301 GB for all three. DeepSeek V4.1 Flash is 366 GB more, and
   Qwen4-35B-A3B 37 GB, each only when you name it: `all` means the first
   three, and the menu offers the other two as choices of their own. The
   installer checks each file against the checksum the repository publishes, and **resumes**: stop it at any point, run the
   same command again, and it carries on from where it stopped rather than
   starting over.

   `--voice` (9.3 GB to download), `--rag` (3.9 GB) and `--video` (71 GB) add
   the models beside the language model, fetched from their authors and
   converted on the machine. LTX 2.5's weights are published behind an
   agreement: accept its license on its Hugging Face page with your own
   account, sign in on the machine (`hf auth login`, or `HF_TOKEN`), and the
   installer fetches them; it tells you so if you have not. Pictures, video
   and compressed audio also need FFmpeg on the machine (`sudo apt install
   ffmpeg`); the container image carries its own.

   If the files are already on the machine, point the installer at them
   instead of downloading anything:

   ```bash
   ./athena-engine/install.sh --model qwen --from /mnt/ggufs
   ```

   It looks for each file by name anywhere under that directory, uses it
   where it lies, and fetches only what is missing. Add `--verify` to check
   what is already there against the published checksums.

   DeepSeek V4 Flash's DSpark draft head is not published as a file: the
   installer builds it on the machine, out of the three official weight
   shards, with the converter that came with the engine. It takes a few
   minutes and needs no compiler of yours. Vision-Exp's drafter and image
   encoder are published beside it.

   DeepSeek V4 Flash and Vision-Exp run with DeepSeek's own FP8 dense
   projections beside the GGUF's. The installer downloads those tensors
   (5.9 GB each, published unchanged in
   [xangel82/DeepSeek-V4-Flash-Dense-FP8](https://huggingface.co/xangel82/DeepSeek-V4-Flash-Dense-FP8))
   and writes the `-densefp8.gguf` file the engine runs: antirez's GGUF, every
   byte of it, with those tensors appended. It takes about a quarter of an
   hour and 87 GB more disk while it is written, and the result is checked
   against the file the release was validated with; the plain GGUF can then
   be deleted. A machine that installed DeepSeek with 1.0.5 runs the same
   command and downloads only the 5.9 GB.

3. Start the engine:

   ```bash
   source models/athena.env
   ./athena-engine/athena-engine.sh
   ```

   Or point it at the files yourself. For DeepSeek V4 Flash:

   ```bash
   export ATHENA_MODEL=/models/DeepSeek-V4-Flash-IQ2XXS-w2Q2K-AProjQ8-SExpQ8-OutQ8-chat-v2-imatrix-0731-densefp8.gguf
   export ATHENA_DRAFT=/models/DeepSeek-V4-Flash-DSpark-IQ2XXS-Q2K-Q8.gguf
   ./athena-engine/athena-engine.sh
   ```

   For DeepSeek V4 Flash Vision-Exp, with its image encoder:

   ```bash
   export ATHENA_MODEL=/models/DeepSeek-V4-Flash-Vision-Exp-IQ2XXS-w2Q2K-AProjQ8-SExpQ8-OutQ8-densefp8.gguf
   export ATHENA_DRAFT=/models/DeepSeek-V4-Flash-Vision-Exp-DSpark-support.gguf
   export ATHENA_MMPROJ=/models/DeepSeek-V4-Flash-Vision-Encoder.gguf
   ./athena-engine/athena-engine.sh
   ```

   For Qwen3.8 Flash Next, point at the first part of the model:

   ```bash
   export ATHENA_MODEL=/models/Athena-Logos/Qwen3.8-Flash-Next-NVFP4-Athena-Logos-00001-of-00003.gguf
   export ATHENA_DRAFT=/models/MTP/mtp-Qwen3.8-Flash-Next-shared-Q8_0.gguf
   export ATHENA_MMPROJ=/models/MMPROJ/mmproj-F16.gguf
   ./athena-engine/athena-engine.sh
   ```

   For Qwen4-35B-A3B:

   ```bash
   export ATHENA_MODEL=/models/qwen4/Qwen4-35B-A3B-NVFP4-Athena.gguf
   export ATHENA_DRAFT=/models/qwen4/mtp-Qwen4-35B-A3B-Q8_0.gguf
   export ATHENA_MMPROJ=/models/qwen4/mmproj-Qwen4-35B-A3B-F16.gguf
   ./athena-engine/athena-engine.sh
   ```

   For DeepSeek V4.1 Flash, which has neither a draft head nor an image
   encoder:

   ```bash
   export ATHENA_MODEL=/models/DeepSeek-V4.1-Flash-1017-IQ2_XXS-Q2_K-imatrix.gguf
   ./athena-engine/athena-engine.sh
   ```

   The launcher recognises the model from the file and picks its settings,
   streaming from the SSD included for V4.1. `ATHENA_DRAFT` is optional: it
   enables speculative decoding.

4. Send a request:

   ```bash
   curl http://localhost:30007/v1/chat/completions \
     -H 'Content-Type: application/json' \
     -d '{"model": "Athena", "messages": [{"role": "user", "content": "Hello!"}]}'
   ```

The launcher reads its settings from the environment: listen address and
port, context length, the directory and disk budget of the KV cache, and
more. They are all described at the top of `athena-engine.sh`.

### Images and documents

Qwen3.8 Flash Next, Qwen4-35B-A3B and DeepSeek V4 Flash Vision-Exp look at
pictures and read documents. Both travel the way the OpenAI API sends them
— an
`image_url` part with a `data:` URI, a `file` part with the document's
bytes — alongside the text of the conversation. Each model needs its own
image encoder:

```bash
export ATHENA_MMPROJ=/models/MMPROJ/mmproj-F16.gguf                     # Qwen3.8 Flash Next
export ATHENA_MMPROJ=/models/qwen4/mmproj-Qwen4-35B-A3B-F16.gguf        # Qwen4-35B-A3B
export ATHENA_MMPROJ=/models/DeepSeek-V4-Flash-Vision-Encoder.gguf      # Vision-Exp
```

Without that variable the model runs text-only, and `GET /v1/models` says so:
`input_modalities` lists `image` only when the encoder is loaded.
`ATHENA_IMAGE_TOKENS` sets how much of the context one picture may take with
Qwen (1024 by default); Vision-Exp's encoder sets its own bound, at most 384
tokens a picture.

A picture costs little: on a short question it adds about 0.7 seconds to the
first token with Vision-Exp and 0.9 to 1.3 seconds with Qwen, a full-size
screenshot included. A conversation that shows the same picture again is not
read again — the cached prefix is reused past it.

Documents need no extra file: PDF, DOCX, Markdown, HTML, JSON and plain text
are read by the engine itself and handed to the model as text. A PDF gives up
its text layer, so a page that is only a scanned photograph yields nothing —
there is no OCR.

### Speech, search, pictures and video

`install.sh --voice --rag --video` writes the variables that turn them on;
by hand they are:

```bash
export ATHENA_TTS_MODEL=/models/voice/Qwen3-TTS-12Hz-1.7B-Base-Q8_0.gguf
export ATHENA_ASR_MODEL=/models/voice/Qwen3-ASR-1.7B-Q8_0.gguf
export ATHENA_EMBEDDING_MODEL=/models/retrieval/embeddinggemma-2-mm-BF16.gguf:/models/retrieval/Qwen3-Embedding-0.6B-Q8_0.gguf
export ATHENA_RERANK_MODEL=/models/retrieval/Qwen3-Reranker-0.6B-Q8_0.gguf
export ATHENA_VIDEO_MODEL_DIR=/models/video
```

- **Speech** (`POST /v1/audio/speech`): WAV or raw PCM, whole or streamed as
  it is made; a twelve-second sentence is ready in 2.7 s. The release ships an
  Italian voice designed from a text description, with no real speaker behind
  it, and a lexicon of how words are said.
- **Transcription** (`POST /v1/audio/transcriptions`): twelve seconds of
  speech in 0.6 s.
- **Embeddings** (`POST /v1/embeddings`) and **rerank** (`POST /v1/rerank`):
  the first embedding model listed is the default; another is asked for by
  name (`"model": "qwen3-embedding"`). Pictures, video and recordings travel
  as parts of the input, as Jina and vLLM send them.
- **Pictures** (`POST /v1/images/generations`, OpenAI's image API): a PNG
  painted from a description, in the answer itself (`b64_json`). Any even
  size up to 1920 pixels a side (`"size": "768x1280"`), 1024x1024 by default;
  a 768x1280 picture takes about 24 seconds. One picture a request: the answer
  carries its `seed`, which paints the same picture again, and a request
  without one gets a new picture each time.
- **Styles for the pictures**: a style is an LTX 2.5 LoRA in a folder of its
  own under `styles/` in the video folder, beside a `style.json` that names
  it — `name` and `file`, and if you like a `description`, the `trigger`
  words the LoRA was trained on (put before every prompt) and a
  `default_strength`. `GET /v1/images/styles` lists them; a request asks for
  one with `"style"` and, if it wants, `"style_strength"` (up to 1.5). The
  folder is read at every request: a style added is there for the next
  picture, without restarting anything.
- **Video** (`POST /v1/videos`, OpenAI's video API): a clip with its sound
  from a description, or from a picture (`input_reference`). Jobs are queued,
  followed with `GET /v1/videos/{id}` and downloaded from
  `/v1/videos/{id}/content`. Any even size from 64 pixels a side up to 1920,
  portrait or landscape, 1024x576 by default; four seconds take about 100 s
  at 1024x576 and 140 s at 720p beside a running Qwen. Full HD needs the chat
  model's weights lent while it rests, which Qwen3.8 Flash Next can do and
  DeepSeek cannot yet: beside DeepSeek the engine refuses it at once and says
  720p is the largest size.

Each of them is loaded the first time it is asked for and given back when it
has rested a while. One guardian shares the memory between them and the
conversations, by priority — the voice, then the conversations, then search,
then video — and `GET /internal/memory` shows the map.

### Several models, one engine

You choose what the engine runs: Qwen3.8 Flash Next, Qwen4-35B-A3B, DeepSeek
V4 Flash, DeepSeek V4 Flash Vision-Exp, DeepSeek V4.1 Flash, or several of
them, up to five. With
one model it behaves as any server does. With more, a conversation can ask
for another one and watch it arrive:

```
%switch visio
```

```
Switching to visio.
Flushing checkpoints still being written.
Releasing qwen.
Memory returned: 26.6 GiB (available now 118.3 GiB).
visio needs 87.2 GiB on disk; 118.3 GiB available.
Loading visio.
Ready in 45.1 s.
```

Those lines arrive as each one becomes true, in the reasoning channel of a
streaming reply, so the minute a switch takes is a minute you can watch
rather than a minute of silence. `%switch qwen`, `%switch qwen435b`,
`%switch deepseek` and `%switch deepseek4.1` call the others in; each name is the checkpoint it loads, and asking for the model
already running says so rather than loading it again. A machine that holds
one model of its size cannot hold two, so the engine releases before it
loads, and it checks that the room is really there: if it is not, nothing is
allocated, the model you had comes back, and the answer tells you both
numbers.

A model keeps its own deployment across a switch — DeepSeek device-resident
with its small KV ring, Qwen mapped with the whole context, V4.1 read from
the SSD with its 16,384 tokens — because a switch changes the model, not the
machine it runs on. Requests that arrive mid-switch
wait for the new model rather than failing.

`./athena-engine/install.sh --model qwen,deepseek,visio,deepseek4.1` writes
all of this for you; by hand, it is the other models named alongside the
first:

```bash
export ATHENA_MODEL=/models/Athena-Logos/Qwen3.8-Flash-Next-NVFP4-Athena-Logos-00001-of-00003.gguf
export ATHENA_DRAFT=/models/MTP/mtp-Qwen3.8-Flash-Next-shared-Q8_0.gguf
export ATHENA_MMPROJ=/models/MMPROJ/mmproj-F16.gguf
export ATHENA_MODEL_2=/models/DeepSeek-V4-Flash-IQ2XXS-w2Q2K-AProjQ8-SExpQ8-OutQ8-chat-v2-imatrix-0731-densefp8.gguf
export ATHENA_DRAFT_2=/models/DeepSeek-V4-Flash-DSpark-IQ2XXS-Q2K-Q8.gguf
export ATHENA_MODEL_3=/models/DeepSeek-V4-Flash-Vision-Exp-IQ2XXS-w2Q2K-AProjQ8-SExpQ8-OutQ8-densefp8.gguf
export ATHENA_DRAFT_3=/models/DeepSeek-V4-Flash-Vision-Exp-DSpark-support.gguf
export ATHENA_MMPROJ_3=/models/DeepSeek-V4-Flash-Vision-Encoder.gguf
export ATHENA_MODEL_4=/models/DeepSeek-V4.1-Flash-1017-IQ2_XXS-Q2_K-imatrix.gguf
./athena-engine/athena-engine.sh
```

A fifth one, Qwen4-35B-A3B for example, goes in `ATHENA_MODEL_5`, with
`ATHENA_DRAFT_5` and `ATHENA_MMPROJ_5`.

The API still serves one name, `Athena`, whichever model is behind it, so
nothing in your clients changes when the model does.

### In a container

The image carries the engine, the CUDA runtime it is validated against, and
an FFmpeg built for it under the LGPL with the GPU's video encoder (its
license and source are in `/opt/ffmpeg`); the model files stay on the host
and are mounted read-only.

```bash
ATHENA_MODELS_DIR=/path/to/models docker compose -f docker/docker-compose.yml up -d
```

It starts DeepSeek V4 Flash. The `environment:` block in
`docker/docker-compose.yml` chooses what runs: Qwen3.8 Flash Next,
Vision-Exp or DeepSeek V4.1 Flash instead, or several of them, and then the
container answers `%switch` like any other deployment. Two named volumes keep what should outlive the container:
`/kv`, where conversations are checkpointed, and `/state`. If you mount a
directory of your own at `/kv` instead, it must belong to root, the user the
engine runs as in the container: checkpoints carry what your conversations
said, so the engine closes its directory to everyone else and refuses one
that another user owns, keeping the cache off and saying so in its log
(`DURABLE_KV off`). A path that does not exist yet is created by Docker the
right way. The container
needs the NVIDIA runtime and all GPUs (`--gpus all`), and `memlock`
unlimited.


## API

| Endpoint | Compatible with |
|---|---|
| `POST /v1/chat/completions` | OpenAI Chat Completions, with streaming and tool calls |
| `POST /v1/completions` | OpenAI Completions |
| `POST /v1/responses` | OpenAI Responses |
| `POST /v1/messages` | Anthropic Messages |
| `POST /v1/messages/count_tokens` | Anthropic token counting |
| `GET /v1/models`, `GET /v1/models/{id}` | model list, in a shape both protocols read |
| `POST /v1/audio/speech` | OpenAI speech: WAV, PCM, streamed or whole |
| `POST /v1/audio/transcriptions` | OpenAI transcription |
| `POST /v1/embeddings` | OpenAI embeddings, with Jina's and vLLM's media parts |
| `POST /v1/rerank`, `POST /v2/rerank` | Jina and Cohere rerank |
| `POST /v1/images/generations` | OpenAI image generation |
| `GET /v1/images/styles` | Athena: the styles a picture can be painted in |
| `POST /v1/videos`, `GET /v1/videos/{id}`, `GET /v1/videos/{id}/content` | OpenAI video jobs |
| `PUT /v1/openings/{name}`, `GET /v1/openings[/{name}]`, `DELETE /v1/openings/{name}` | Athena: an opening kept ready on disk |
| `DELETE /v1/conversations/{id}` | Athena: let a named conversation go |
| `GET /health` | readiness probe |

For the system companion and administrators, the engine also answers
`GET /internal/memory` (the memory map), `GET /internal/models` and
`POST /internal/models/switch` (every model it was started with, and a switch
of the chat model).

Any client that talks to these APIs can use Athena's Engine by changing its
base URL — chat front-ends, coding agents and benchmark tools alike.
[Athena Logos](https://github.com/xangel82/Athena-Logos) is the assistant
made for it: it uses the chat, the voice, search and video, and the system
companion's model switch.

### Naming a conversation and its opening

Both are optional; a client that sends neither is served as before.

- `X-Athena-Conversation: ID` (letters, digits, `.`, `_`, `:`, `-`, up to
  128 characters) and `X-Athena-Turn: N` on a chat request send the
  conversation back to the lane that served it and keep that lane from new
  prompts for 30 minutes; the start of each turn is kept, so an edited
  question resumes there. `DELETE /v1/conversations/{id}` lets it go. The
  name only chooses where: what is resumed is still proved token by token.
- `PUT /v1/openings/{name}` with a chat request without its question, plus
  a `"version"` of your own, registers an opening: the engine prepares it
  when idle and keeps it on disk until another version replaces it or a
  `DELETE` lets it go. A new chat that starts with it reads only its
  question. Names are `[a-z0-9-]`, up to 64 characters, and belong to the
  API key that registered them.
- `"reasoning_trim": true` in a chat request says that the assistant turns
  sent back without their reasoning were cut on purpose.

### An API key

The engine answers anyone who can reach its port. To have it ask every
client for a key, set one before starting it:

```bash
export ATHENA_API_KEY=$(openssl rand -hex 32)
./athena-engine/athena-engine.sh
```

Clients send it the way OpenAI's and Anthropic's APIs take it,
`Authorization: Bearer KEY` or `x-api-key: KEY`, which is what their SDKs do
with the API key they are given; a request without it is answered `401`.
Several keys, one per client, are separated by commas, and
`ATHENA_API_KEY_FILE` names a file of them instead, one per line, that only
its owner may read (`chmod 600`). `GET /health` stays open, for supervisors.
Without a key, nothing is asked, as before. The key travels as plain text:
across a network you do not trust, put an HTTPS proxy in front of the
engine. [docs/https.md](docs/https.md) shows how, step by step, with Caddy.

### The system companion

`athena-sentinel` runs beside the engine and tells an administrator how the
machine is doing: memory, GPUs, disks, the engine's state and its log, and
the engine's memory map. It stops, starts and restarts the engine, lists
every model the engine was started with, of every kind, and switches the
chat model over HTTP. It has a token of its own and is installed with
`./install-sentinel.sh`; in the container it is what starts, and it starts
the engine. [docs/sentinel.md](docs/sentinel.md) describes it.

### One model name for every model

Whatever model the engine runs, the API serves it as **`Athena`** by default.
Configure your clients once with that name and they keep working when you
switch from DeepSeek to Qwen or back.

If you prefer the real name, set `ATHENA_API_MODEL=model` to serve the model
as `deepseek-v4-flash`, `deepseek-v4-flash-vision`, `qwen3.8-flash-next` or
`deepseek-v4.1-flash`,
or `ATHENA_MODEL_NAME` to choose any name you like. The name is matched exactly, capital letters
included: a request for any other model is answered with `404 model_not_found`.

## Requirements

An NVIDIA GB10 with 128 GB of unified memory, DGX OS, and about 99 GB
(DeepSeek V4 Flash), 100 GB (DeepSeek V4 Flash Vision-Exp), 108 GB (Qwen3.8
Flash Next), 37 GB (Qwen4-35B-A3B) or 366 GB (DeepSeek V4.1 Flash) of disk
for each model's files — V4.1's on a fast local SSD, since the engine reads
from it as it runs. Speech takes about 14 GB more, search about 7 GB and
pictures and video, one model for both, 71 GB; pictures, video
and compressed audio need FFmpeg (the container image carries it). The
driver and CUDA library versions the release is validated with are in
[docs/requirements.md](docs/requirements.md).

## A special thanks to antirez

Athena's Engine would not exist without **Salvatore Sanfilippo (antirez)**.
His [ds4](https://github.com/antirez/ds4) — now DwarfStar — showed that an
excellent large language model can run well on hardware a person can own, and
it lit the spark for this project.

Athena's Engine builds on ds4 and on
[DS4-GB10-GX10-DSpark-CUDA](https://github.com/xangel82/DS4-GB10-GX10-DSpark-CUDA),
the fork that brought it to the GB10 with DSpark speculative decoding.
Thank you, Salvatore.

## Privacy

The engine and its system companion connect to nothing outside your machine
while they run: no telemetry, no usage statistics, no update or licence
checks. `install.sh` contacts only Hugging Face, to download the model files
you asked for. Conversations stay on the machine, in the engine's KV cache on
disk. Where each kind of data goes is on the
[EULA and Privacy page](https://www.palaferri.com/athena/en/privacy.html).

## Licenses and contributions

Athena's Engine is distributed as binaries under the
[PolyForm Strict License 1.0.0](LICENSE.md), with an additional permission for
small companies. In short:

- **Free for noncommercial use** — personal use, research, study, hobby
  projects, and use by schools, public research institutions, charities and
  government bodies.
- **Free for small companies at work** — use inside your own business, as a
  coding assistant, for your agents and your internal tools, if your company
  has fewer than 30 people and less than 500,000 USD in yearly revenue.
- **No redistribution, no modified versions, and no offering it to others as a
  product or service.** Get the engine from this project's container image.
- **Any other commercial use needs a separate license.** Open an issue in this
  repository to get in touch.

This summary is for convenience; the [license text](LICENSE.md) is what applies.
A plain-language summary and the privacy notice are on the
[EULA and Privacy page](https://www.palaferri.com/athena/en/privacy.html).

If you publish benchmarks or other results obtained with the engine, please
credit **Athena's Engine by Marco Palaferri**.

Before using the engine, please read:

- [LICENSE.md](LICENSE.md) — the terms under which you may use Athena's Engine.
- [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) — the open-source
  components it builds on and the notices their licenses require.
- [CONTRIBUTIONS.md](CONTRIBUTIONS.md) — who and what this engine owes its
  existence to, and how you can help: bug reports, benchmark results on your
  own GB10 and feedback are welcome in the issue tracker.
