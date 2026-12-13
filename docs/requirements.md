# Requirements

Validated configuration for release 1.3.0.

## Hardware

- NVIDIA GB10 (DGX Spark, ASUS Ascent GX10) with 128 GB unified memory.
- Disk for the model you run (see below), plus the durable KV cache budget
  (16 GB by default).
- For DeepSeek V4.1 Flash, a fast local NVMe SSD: the engine reads the model
  from it as it runs, and the drive sets how fast it answers.

## Software

| Component | Validated version |
|---|---|
| Operating system | DGX OS (Ubuntu 24.04, arm64) |
| NVIDIA driver | 580.159.03 |
| CUDA runtime | 13.0.3 |
| cuBLAS | 13.1.1.3 |
| Docker (container release) | 29.2.1 |
| NVIDIA Container Toolkit | 1.19.1 |
| FFmpeg (pictures, video, compressed audio) | 6.1.1, the Ubuntu 24.04 package |

FFmpeg is needed only for pictures and video (`/v1/images/generations`,
`/v1/videos`) and to embed a video or a compressed recording: the engine runs
`ffmpeg` and `ffprobe` as programs.
Without them everything else works, and those requests say what is missing.

Copied out of the image and run without a container, the engine uses the CUDA
libraries installed on the host. A different cuBLAS version can change speed
and numerical results; the container itself pins the validated one.

## Models

The engine runs one model at a time. Model weights are published by their
authors and are not distributed with the engine; the installer that comes
with it fetches them, resuming if it is interrupted, and checks each file
against the checksum its repository publishes.

### DeepSeek V4 Flash — about 99 GB

From [antirez/deepseek-v4-gguf](https://huggingface.co/antirez/deepseek-v4-gguf) and
[xangel82/DeepSeek-V4-Flash-Dense-FP8](https://huggingface.co/xangel82/DeepSeek-V4-Flash-Dense-FP8):

| File | Role |
|---|---|
| `DeepSeek-V4-Flash-IQ2XXS-w2Q2K-AProjQ8-SExpQ8-OutQ8-chat-v2-imatrix-0731-densefp8.gguf` | target model, written by the installer |
| `DeepSeek-V4-Flash-DSpark-IQ2XXS-Q2K-Q8.gguf` | DSpark sidecar (speculative decoding) |

The target model is antirez's
`DeepSeek-V4-Flash-IQ2XXS-w2Q2K-AProjQ8-SExpQ8-OutQ8-chat-v2-imatrix-0731.gguf`,
every byte of it, with DeepSeek's own FP8 dense projections appended: the
attention's q_a, q_b, kv and output projections, the indexer's q_b and the
shared expert, 730 tensors from
[deepseek-ai/DeepSeek-V4-Flash-0731](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-0731)
at revision `7872f01b1d1fe23eabc4c98b48bffcef5a386062`, published unchanged
in one 5.9 GB safetensors file. The installer writes it with the converter
that came with the engine (`deepseek4-fp8-dense`), which needs 87 GB more
disk for about a quarter of an hour, and checks it against the file the
release was validated with. The plain GGUF still runs, with its own
projections and more slowly.

The DSpark sidecar is not published as a GGUF. It belongs beside the model
it drafts for, and the installer puts it there: if the file is already next
to the model — or anywhere under the directory given to `--from` — it is
used as it lies, and otherwise it is built from the three official weight
shards that carry the draft layers, published by DeepSeek at
[deepseek-ai/DeepSeek-V4-Flash-DSpark](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-DSpark)
(about 10 GB, downloaded once and quantised to 5.6 GB). Without the sidecar
DeepSeek V4 Flash runs perfectly well, only without speculative decoding.

### DeepSeek V4 Flash Vision-Exp — about 100 GB

DeepSeek's experimental checkpoint that reads images,
[deepseek-ai/DeepSeek-V4-Flash-Vision-Exp](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-Vision-Exp),
quantised the same way as the model above. From
[antirez/deepseek-v4-gguf](https://huggingface.co/antirez/deepseek-v4-gguf):

| File | Role |
|---|---|
| `DeepSeek-V4-Flash-Vision-Exp-IQ2XXS-w2Q2K-AProjQ8-SExpQ8-OutQ8-densefp8.gguf` | target model, written by the installer |
| `DeepSeek-V4-Flash-Vision-Exp-DSpark-support.gguf` | DSpark drafter (speculative decoding) |
| `DeepSeek-V4-Flash-Vision-Encoder.gguf` | vision encoder — without it the model answers text only |

The target model is written as the one above: antirez's
`DeepSeek-V4-Flash-Vision-Exp-IQ2XXS-w2Q2K-AProjQ8-SExpQ8-OutQ8.gguf` with
the FP8 dense projections of
[deepseek-ai/DeepSeek-V4-Flash-Vision-Exp](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-Vision-Exp)
at revision `6821d6ad3681a4b137b066b76094fa82ebd0a380` appended. The drafter
and the encoder are published as files. The encoder belongs to this
checkpoint only; the launcher refuses it beside the model above.

### Qwen3.8 Flash Next — about 108 GB

Athena Logos, our NVFP4 quantization of
[Qwen/Qwen3.8-Flash-Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next) at revision
`de4b8e4d43b917e7706784d8bb445c9af86a3540`, from
[xangel82/Qwen3.8-Flash-Next-NVFP4-Athena-Logos-GGUF](https://huggingface.co/xangel82/Qwen3.8-Flash-Next-NVFP4-Athena-Logos-GGUF):

| File | Role |
|---|---|
| `Qwen3.8-Flash-Next-NVFP4-Athena-Logos-00001-of-00003.gguf` and the two parts that follow it | target model |
| `mtp-Qwen3.8-Flash-Next-shared-Q8_0.gguf` | MTP head (speculative decoding) |
| `mmproj-F16.gguf` | vision encoder — without it the model answers text only |

The three parts are one 104 GB file (sha256 `5ac66e73…`) in llama.cpp's split
layout. Its experts and n-gram table are stored in tensor types the engine
defines for the GB10, so it runs on this engine, 1.0.5 or later, and on
nothing else. The MTP head and the vision encoder are the files earlier
releases fetched: the installer keeps them under `MTP/` and `MMPROJ/` as
before, and a machine that has them downloads only the model.

### Qwen4-35B-A3B — about 37 GB

Our NVFP4 quantization of
[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) at revision
`849378c8db0d4537b7c6731738147378729d8920`, made as Athena Logos is, from
[xangel82/Qwen4-35B-A3B-NVFP4-Athena-GGUF](https://huggingface.co/xangel82/Qwen4-35B-A3B-NVFP4-Athena-GGUF):

| File | Role |
|---|---|
| `Qwen4-35B-A3B-NVFP4-Athena.gguf` | target model |
| `mtp-Qwen4-35B-A3B-Q8_0.gguf` | MTP head (speculative decoding) |
| `mmproj-Qwen4-35B-A3B-F16.gguf` | vision encoder — without it the model answers text only |

One file of 34 GB (sha256 `3943dfb3…`), in the engine's own tensor types like
Athena Logos, so it runs on this engine, 1.3.0 or later, and on nothing else.
The installer fetches it only when it is named (`--model qwen435b`, or its
own entry in the menu).

### DeepSeek V4.1 Flash — about 366 GB

From [antirez/deepseek-v4.1-flash-gguf](https://huggingface.co/antirez/deepseek-v4.1-flash-gguf),
quantised from
[deepseek-ai/DeepSeek-V4.1-Flash-1017](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017):

| File | Role |
|---|---|
| `DeepSeek-V4.1-Flash-1017-IQ2_XXS-Q2_K-imatrix.gguf` | target model |

One file of 340 GiB (sha256 `5296e85f…`): about 152 GiB of weights — IQ2_XXS
gate/up and Q2_K down experts with imatrix, Q8 attention, shared experts and
head — and 189 GiB of FP8 Engram tables. It is larger than the machine, so the engine keeps in memory what
every token reads and fetches the experts and Engram rows a token needs from
the SSD. There is no draft head and no image encoder for it, and its context
is 16,384 tokens. The installer fetches it only when it is named
(`--model deepseek4.1`, or its own entry in the menu).

The engine reads the model family from the file, so the launcher needs no
flag to tell the five apart.

## Beside the language model

The engine serves these beside whichever language model answers, each
loaded when it is first asked for. The installer fetches the authors'
weights at the revisions the release is validated with and converts them on
the machine with the converters that come with the engine.

| Install with | Model | From | On disk |
|---|---|---|---|
| `--voice` | Qwen3-TTS-12Hz-1.7B-Base, speech | [Qwen/Qwen3-TTS-12Hz-1.7B-Base](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-Base) | 2.4 GB |
| `--voice` | Qwen3-ASR-1.7B, transcription | [Qwen/Qwen3-ASR-1.7B](https://huggingface.co/Qwen/Qwen3-ASR-1.7B) | 2.2 GB |
| `--rag` | EmbeddingGemma 2, multimodal embeddings (the default) | [google/embeddinggemma-2](https://huggingface.co/google/embeddinggemma-2) | 1.5 GB |
| `--rag` | Qwen3-Embedding-0.6B, text embeddings (by name) | [Qwen/Qwen3-Embedding-0.6B](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B) | 0.6 GB |
| `--rag` | Qwen3-Reranker-0.6B | [Qwen/Qwen3-Reranker-0.6B](https://huggingface.co/Qwen/Qwen3-Reranker-0.6B) | 0.6 GB |
| `--video` | LTX 2.5, pictures and video with sound | [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) (accept its license first) | 71 GB |

Video takes memory the conversations hold: up to 720p it fits beside any
model; Full HD needs the chat model's weights lent while it rests, which
Qwen3.8 Flash Next can do and DeepSeek V4 Flash cannot yet.
