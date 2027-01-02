# Strix Halo + ROCm: 128GB Unified Memory LLM Setup

<!-- TOC -->

- [Strix Halo + ROCm: 128GB Unified Memory LLM Setup](#strix-halo--rocm-128gb-unified-memory-llm-setup)
  - [The Unified Memory Model (Read This First)](#the-unified-memory-model-read-this-first)
    - [Prefill Is the Part You'll Actually Feel](#prefill-is-the-part-youll-actually-feel)
  - [BIOS Configuration](#bios-configuration)
  - [Kernel / GRUB Configuration](#kernel--grub-configuration)
    - [Sizing the GTT Aperture for 128GB](#sizing-the-gtt-aperture-for-128gb)
  - [ROCm Installation](#rocm-installation)
    - [Verifying the GPU Is Visible](#verifying-the-gpu-is-visible)
  - [Building llama.cpp for gfx1151](#building-llamacpp-for-gfx1151)
  - [Running a Model](#running-a-model)
  - [ROCm vs Vulkan: Which Backend?](#rocm-vs-vulkan-which-backend)
  - [Quantization Strategy: Why "4-bit" Isn't One Thing](#quantization-strategy-why-4-bit-isnt-one-thing)
    - [Four Concepts That Get Mixed Up](#four-concepts-that-get-mixed-up)
    - [KV Cache Math on Hybrid-Attention Models](#kv-cache-math-on-hybrid-attention-models)
    - [What Actually Works on Strix Halo (and What Doesn't)](#what-actually-works-on-strix-halo-and-what-doesnt)
    - [Dynamic GGUF: the Right Default Here](#dynamic-gguf-the-right-default-here)
  - [A New Architecture to Watch: NVIDIA Dory 2.0 (Not Yet Usable)](#a-new-architecture-to-watch-nvidia-dory-20-not-yet-usable)
  - [Recommended Models for a 128GB Strix Halo](#recommended-models-for-a-128gb-strix-halo)
    - [A Note on Pricing (Checked 2027-01-02)](#a-note-on-pricing-checked-2027-01-02)
  - [Which Model for Which Purpose, at a 96GB GPU Budget](#which-model-for-which-purpose-at-a-96gb-gpu-budget)
    - [Measured on This Box](#measured-on-this-box)
    - [Everything Else Recommended for LM Studio, by Purpose](#everything-else-recommended-for-lm-studio-by-purpose)
    - [Working Out Memory at Full Context Yourself](#working-out-memory-at-full-context-yourself)
  - [Models Built or Tuned Specifically for This Hardware](#models-built-or-tuned-specifically-for-this-hardware)
    - [Worked Example: A 763B-Class Model via Colibri (DeepSeek-V4.1-Flash-1214-Uncensored)](#worked-example-a-763b-class-model-via-colibri-deepseek-v41-flash-1214-uncensored)
  - [Perplexity's Open Models](#perplexitys-open-models)
  - [Fine-Tuning with Unsloth](#fine-tuning-with-unsloth)
  - [Combining with a Second Machine (e.g. a Mac Mini)](#combining-with-a-second-machine-eg-a-mac-mini)
    - [How Many Agents Fit on This Box Alone First](#how-many-agents-fit-on-this-box-alone-first)
    - [Option 1: More Agents, No Extra Tooling (Recommended Starting Point)](#option-1-more-agents-no-extra-tooling-recommended-starting-point)
    - [Option 2: Asymmetric Task Routing (Small Model on the Mac, Big Model on Strix Halo)](#option-2-asymmetric-task-routing-small-model-on-the-mac-big-model-on-strix-halo)
    - [Option 3: Model Sharding Across Both Machines (llama.cpp RPC)](#option-3-model-sharding-across-both-machines-llamacpp-rpc)
  - [vLLM on ROCm (for Concurrent/Throughput Workloads)](#vllm-on-rocm-for-concurrentthroughput-workloads)
  - [Strata on gfx1151 (Strix Halo)](#strata-on-gfx1151-strix-halo)
    - [Building It](#building-it)
    - [What's On by Default, and What Isn't](#whats-on-by-default-and-what-isnt)
    - [Measured (Ryzen AI Max+ 395, 128GB, gfx1151)](#measured-ryzen-ai-max-395-128gb-gfx1151)
  - [hipEngine on gfx1151 (Strix Halo)](#hipengine-on-gfx1151-strix-halo)
  - [Magnitude on gfx1151 (Strix Halo)](#magnitude-on-gfx1151-strix-halo)
  - [Gufo on gfx1151 (Strix Halo)](#gufo-on-gfx1151-strix-halo)
  - [faf on gfx1151 (Strix Halo)](#faf-on-gfx1151-strix-halo)
  - [Talus on gfx1151 (Strix Halo)](#talus-on-gfx1151-strix-halo)
  - [llama-halo-hybrid (Strix Halo + Discrete GPU)](#llama-halo-hybrid-strix-halo--discrete-gpu)
  - [Using the NPU (XDNA2)](#using-the-npu-xdna2)
    - [Requirements](#requirements)
    - [Installing FastFlowLM via Lemonade](#installing-fastflowlm-via-lemonade)
    - [What the NPU Is Actually Good For Here](#what-the-npu-is-actually-good-for-here)
    - [Rougher, More Experimental Alternatives](#rougher-more-experimental-alternatives)
  - [Troubleshooting and Gotchas](#troubleshooting-and-gotchas)
  - [Sources](#sources)
  <!-- TOC -->

This is a hardware-specific companion to [RUNTIMES.md](./RUNTIMES.md) — that document covers local LLM runtimes in general (LM Studio, Ollama, MLX, EXO, Lemonade, Unsloth Studio, llama.cpp, vLLM); this one is about getting the most out of an **AMD Ryzen AI Max+ 300-series ("Strix Halo") APU with 128GB of unified LPDDR5X memory** (this repo's own BosGameM5 box), on Linux, via ROCm — plus how to put a second machine (e.g. a 16GB Mac Mini M4) to work alongside it.

## The Unified Memory Model (Read This First)

Strix Halo has no discrete VRAM. The Radeon 8060S iGPU (gfx1151, RDNA 3.5, 40 compute units) shares the same LPDDR5X pool as the CPU. Linux will often report something absurd like **1 GiB of "VRAM"** — that is _not_ your ceiling. That 1 GiB is a small BIOS-carved framebuffer; the GPU actually reaches the rest of system memory through a much larger **GTT/TTM aperture**, sized by kernel boot parameters, not the BIOS framebuffer setting. Don't panic at `rocm-smi` showing 1 GiB — check the GTT limit instead.

This matters because it's the whole reason "how much VRAM do I have" is a _kernel config_ question on this hardware, not a hardware spec question — and it's the first thing every setup guide gets wrong if you skip it.

### Prefill Is the Part You'll Actually Feel

Decode speed (tokens/sec while a model is writing) on Strix Halo is roughly competitive with Blackwell-class hardware like NVIDIA's DGX Spark — but **prefill** (reading everything you hand the model before it writes a single word) is where the gap is real: one head-to-head measured Strix Halo-class hardware taking over **2x longer** to start answering on a large prompt (~130K tokens: roughly 3+ minutes here versus ~80 seconds on a Spark). The Spark's advantage comes from NVFP4-tuned Blackwell tensor cores accelerating exactly this step — a trick with no AMD equivalent today (see [What Actually Works on Strix Halo](#what-actually-works-on-strix-halo-and-what-doesnt)).

**Prefix caching is what hides this most of the time.** Once an engine has processed a prompt once, it keeps the resulting KV state (in RAM, or on NVMe for some engines — see [faf](#faf-on-gfx1151-strix-halo) and [Talus](#talus-on-gfx1151-strix-halo) below) and only reprocesses what's new on the next turn. A follow-up question in an otherwise-unchanged chat can start answering in about a second, regardless of how big the original prompt was. You pay the full prefill cost specifically when: starting a **new chat** with a large paste or codebase, **switching models** (evicts the cache), **restarting the server**, or **running out of memory** under load (the engine has to evict cached state to make room). Keep long-lived sessions where you can — the first message in a new chat is the one that's slow, not every message in it.

## BIOS Configuration

1. **UMA/Graphics memory allocation:** set to **512MB, or `Auto`** — not the vendor's larger fixed options.

   Many Strix Halo boards, including BOSGAME's M5, expose this as **Advanced → GFX Configuration → iGPU Configuration → UMA_SPECIFIED**, which then unlocks a **UMA Frame Buffer Size** slider — on a 128GB board this typically tops out at **96GB**. That 96GB ceiling is a _fixed, static_ carve-out aimed at Windows (where AMD Adrenalin's own "Variable Graphics Memory" slider works the same way, also capped around 96GB on this class of hardware) — it permanently reserves that much RAM for the GPU whether you're using it or not, and 96GB is the hard maximum the BIOS will ever hand out, full stop.

   **On Linux this setting works against you.** Leave `UMA_SPECIFIED` off entirely (back to `Auto`, or the smallest explicit option if `Auto` isn't offered) and let the kernel's TTM/GTT mechanism do the real allocation instead, in [Kernel / GRUB Configuration](#kernel--grub-configuration) below — it can exceed the BIOS's 96GB ceiling (up to ~124GB is realistic, see the sizing table below), costs nothing when idle since it's demand-mapped rather than permanently reserved, and — per AMD's own ROCm docs — carries no performance penalty versus a BIOS-reserved framebuffer, because it's all the same physical LPDDR5X either way.

2. **IOMMU:** leave enabled unless you have a specific reason not to. Fully disabling it (`amd_iommu=off`) is reported to give a small (~6%) throughput bump on some setups, but it also disables IOMMU-based isolation **and the NPU** — the `amdxdna` driver refuses to initialize without IOMMU (it needs carveout memory that only exists when IOMMU is on), so `amd_iommu=off` and [using the NPU](#using-the-npu-xdna2) below are mutually exclusive. A middle ground some ROCm/vLLM setups use instead is **IOMMU passthrough** (`iommu=pt`, set at the kernel/GRUB level below) — keeps IOMMU nominally on (so the NPU still works) while avoiding most of the translation overhead. This is also what the GRUB line in [Kernel / GRUB Configuration](#kernel--grub-configuration) below already uses, so if you've followed this document's own setup, the NPU's IOMMU requirement is already satisfied. Pick disable-entirely only if this box is a dedicated inference appliance you don't otherwise care about isolating — and don't plan to use the NPU.
3. **TDP / power mode:** optional — some guides bump this to 85W for sustained inference throughput on APUs that ship with a lower default.

## Kernel / GRUB Configuration

**Yes, this is the "dynamic" part of the answer:** once the BIOS UMA setting is out of the way, how much memory the GPU can use becomes a Linux kernel parameter, changeable any time by editing GRUB and rebooting — no trip back into BIOS setup required, and no permanent commitment the way the BIOS slider is. It's not a _live/hot_ change without a reboot (see the `amd-ttm` tool below for the closest thing to that), but it's a normal `reboot`, not a firmware reconfiguration.

You need a reasonably recent kernel — **6.18+ is recommended** for the current two-parameter approach below (older guides used `amdgpu.gttsize` alone; that parameter is now considered deprecated in favor of the `ttm.*` pair). Check yours:

```bash
uname -r
```

Edit `/etc/default/grub`:

```bash
sudo nano /etc/default/grub
```

Add (or extend) `GRUB_CMDLINE_LINUX_DEFAULT` — **both `ttm.pages_limit` and `ttm.page_pool_size` must be set to the same value**:

```text
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash iommu=pt ttm.pages_limit=<pages> ttm.page_pool_size=<pages>"
```

Then regenerate GRUB and reboot:

```bash
# Debian/Ubuntu
sudo update-grub

# Fedora/RHEL
sudo grub2-mkconfig -o /boot/grub2/grub.cfg

sudo reboot
```

**A friendlier alternative to hand-editing GRUB:** AMD ships an `amd-ttm` helper as part of `amd-debug-tools`:

```bash
sudo apt install pipx
pipx ensurepath
pipx install amd-debug-tools

amd-ttm                # query current setting
sudo amd-ttm --set <NUM>    # set pages_limit + page_pool_size together
sudo amd-ttm --clear        # revert
```

It still requires a reboot to take effect, same as editing GRUB directly, but it handles the arithmetic and keeps both parameters in sync for you.

### Sizing the GTT Aperture for 128GB

`ttm.pages_limit` and `ttm.page_pool_size` are both in **4KiB pages**: `pages = GB × 262144` (1 GB = 262,144 4KiB pages).

Published guides for 128GB Strix Halo boxes allocate anywhere from ~115GB (conservative, ~13GB left for the OS) to ~124GB (aggressive, ~4GB left) to the GPU — leave a headroom amount that matches how you actually use this machine, not a fixed percentage:

| Profile                                        | GPU allocation | Host headroom | `ttm.pages_limit` = `ttm.page_pool_size` |
| ---------------------------------------------- | -------------- | ------------- | ---------------------------------------- |
| Desktop (browser, IDE, etc. running alongside) | 112 GB         | 16 GB         | `29360128`                               |
| Balanced (recommended default)                 | 120 GB         | 8 GB          | `31457280`                               |
| Dedicated inference box (headless)             | 124 GB         | 4 GB          | `32505856`                               |

(The Dedicated row matches a real published 128GB Strix Halo config verbatim — a useful independent sanity check on the formula above. Note this comfortably exceeds the BIOS's 96GB UMA_SPECIFIED ceiling — that's the whole point of using this mechanism instead.)

Start with **Balanced**. Push toward Dedicated only once you're confident nothing else on the box needs headroom — an out-of-memory GPU allocation under ROCm on this platform tends to manifest as a KFD driver hang (spinning, unresponsive), not a clean error, so don't be aggressive on a machine you also use for daily work.

**Verify after reboot:**

```bash
cat /sys/module/ttm/parameters/p* | awk '{print $1 / (1024 * 1024 / 4)}'
```

Both lines printed should match, and the number is your effective GPU-accessible memory in GB.

## ROCm Installation

Pin **ROCm 7.2.2** for llama.cpp — it's the version multiple independent Strix Halo build guides confirm has working gfx1151 device libraries. Newer official ROCm point releases have been reported to _drop_ gfx1151 support in some intermediate builds, so don't blindly `apt upgrade` ROCm packages later without checking. Follow AMD's [ROCm install docs](https://rocm.docs.amd.com/projects/install-on-linux/en/latest/) for your distro to get it installed to `/opt/rocm-7.2.2`.

Make sure your user is in the right groups (log out/in, or reboot, after this):

```bash
sudo usermod -aG render,video $USER
```

### Verifying the GPU Is Visible

```bash
/opt/rocm-7.2.2/bin/rocminfo | grep -m1 -A2 gfx1151
/opt/rocm-7.2.2/bin/rocm-smi --showmeminfo vram | head
```

Don't be alarmed if `rocm-smi` reports only ~1 GiB of VRAM here — see [The Unified Memory Model](#the-unified-memory-model-read-this-first) above. What matters is that `gfx1151` shows up at all.

## Building llama.cpp for gfx1151

```bash
sudo apt update
sudo apt install build-essential cmake ninja-build git curl libcurl4-openssl-dev

export ROCM_HOME=/opt/rocm-7.2.2
export HSA_OVERRIDE_GFX_VERSION=11.5.1
export PYTORCH_ROCM_ARCH=gfx1151

git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp

cmake -B build -G Ninja \
  -DGGML_HIP=ON \
  -DAMDGPU_TARGETS=gfx1151 \
  -DCMAKE_BUILD_TYPE=Release \
  -DGGML_HIP_ROCWMMA_FATTN=ON \
  -DGGML_HIP_NO_VMM=ON \
  -DGGML_HIP_MMQ_MFMA=ON \
  -DLLAMA_CURL=ON

cmake --build build -j --target llama-server
```

`HSA_OVERRIDE_GFX_VERSION=11.5.1` is required — without it, ROCm doesn't correctly recognize gfx1151 hardware. `-DAMDGPU_TARGETS=gfx1151` is mandatory too — don't rely on cmake's default target detection. `-DGGML_HIP_NO_VMM=ON` is specifically called out by community testing as important for stability on this platform, and `-DGGML_HIP_MMQ_MFMA=ON` improves matmul performance. Export both `ROCM_HOME` and `HSA_OVERRIDE_GFX_VERSION` in every shell (or a systemd unit's `Environment=`) that runs `llama-server`, not just the build shell.

## Running a Model

```bash
export ROCM_HOME=/opt/rocm-7.2.2
export HSA_OVERRIDE_GFX_VERSION=11.5.1
export AMD_SERIALIZE_KERNEL=3   # helps surface real errors instead of silent corruption, small perf cost

./build/bin/llama-server \
  -m /path/to/your-model-Q4.gguf \
  -ngl 99 -c 32768 --host 0.0.0.0 --port 8080 -dio \
  --no-mmap --flash-attn on --cache-type-k q8_0 --cache-type-v q8_0
```

Notes on the flags:

- `-ngl 99` — offload all layers to GPU.
- `-dio` (direct I/O) — reported as effectively required for models larger than ~6GB on this HIP build; without it, loading a large model can hang rather than fail cleanly. Given every model in [Recommended Models](#recommended-models-for-a-128gb-strix-halo) below is well past that threshold, treat this as non-optional here.
- `--no-mmap` — recommended on Strix Halo for GPU backends, and close to mandatory for MoE/hybrid models under memory pressure; without it (and without a cgroup memory budget), overflowing the GTT aperture has been observed to cause KFD driver thrashing rather than a clean failure.
- `--flash-attn on` — required if you use `--cache-type-v q8_0` (quantized V-cache needs flash attention).
- `--cache-type-k q8_0 --cache-type-v q8_0` — 8-bit KV cache; see the [quantization](#kv-cache-math-on-hybrid-attention-models) section below for why this matters more than the weight quant on a long-context hybrid model.

Rough expectations on this hardware: a 26-27B dense/hybrid model at Q4 cold-loads in roughly 20-40 seconds; expect single-digit-to-teens tokens/sec on 70B-class dense models fully resident in the unified memory pool, faster on MoE/hybrid architectures where only a fraction of parameters are active per token.

## ROCm vs Vulkan: Which Backend?

Everything above builds the **HIP/ROCm backend**. llama.cpp also has a **Vulkan backend** (`-DGGML_VULKAN=ON`) that works on gfx1151 through the open-source RADV/Mesa driver — no ROCm install, no version pinning, no `HSA_OVERRIDE_GFX_VERSION` at all. It's worth knowing about because the performance story between the two is genuinely workload-dependent, not a clean win for either side, and it's changed as both stacks have matured:

| Workload                                                                       | Winner       | Rough margin (varies by model/build) |
| ------------------------------------------------------------------------------ | ------------ | ------------------------------------ |
| Prompt processing / prefill (long input: RAG, codebase context, summarization) | **ROCm/HIP** | ~20-48% faster                       |
| Token generation / decode (long output: chat, creative writing)                | **Vulkan**   | ~13-28% faster                       |

In other words: if your workload is "feed it a lot of context, get a short answer," ROCm wins. If it's "short prompt, long generated response," Vulkan wins. Coding agents tend to do a lot of both (large context ingestion _and_ long generated diffs/explanations), so there's no universal answer — benchmark your actual workload if it matters to you, or just pick ROCm as the default this document builds around (since the rest of this guide, and [vLLM below](#vllm-on-rocm-for-concurrentthroughput-workloads), is ROCm-based) and reach for a Vulkan build if decode speed on long generations is your bottleneck.

**Building the Vulkan alternative** (much simpler — no ROCm dependency at all):

```bash
sudo apt install libvulkan-dev glslc

cmake -B build-vulkan -G Ninja -DGGML_VULKAN=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build-vulkan -j --target llama-server
```

Run it the same way as the HIP build (same `llama-server` flags); no `ROCM_HOME`/`HSA_OVERRIDE_GFX_VERSION` needed. Keep the two builds in separate directories (`build` vs `build-vulkan`) if you want both available.

**If you're running LM Studio rather than a hand-built llama.cpp**, it manages its own backend downloads separately from everything above — `lms runtime ls` / `lms runtime get -l` lists them (`lms` is at `~/.lmstudio/bin/lms`, not on `$PATH`). On this box, LM Studio offers a `llama.cpp-linux-x86_64-amd-rocm-avx2` backend as **compatible** (it shows up without `--allow-incompatible`) alongside its default Vulkan one, but doesn't install it by default — only AVX2-CPU, NVIDIA-CUDA (unused here), and Vulkan are installed out of the box. Install it with `lms runtime get llama.cpp-linux-x86_64-amd-rocm-avx2`, then `lms runtime select` to make it the default. Community benchmarks on gfx1151 specifically are mixed, matching the prefill/decode split in the table above: Vulkan is the safer, more commonly-used default for Strix Halo in LM Studio; tuned ROCm has shown an edge at longer context in some tests (one benchmark set: 36.4 vs 31.5 tok/s on gpt-oss-120b at 32K context); and gfx1151 carries a known rocBLAS/hipBLAS regression relative to other RDNA3 chips, so ROCm isn't a guaranteed win even where it loads correctly. Benchmark both yourself on a model you actually use before switching LM Studio's default — see [RUNTIMES.md — LM Studio's ROCm Backend](./RUNTIMES.md#lm-studios-rocm-backend-linux-gfx1151) for the exact commands.

## Quantization Strategy: Why "4-bit" Isn't One Thing

This section distills the technical substance of [a YouTube deep-dive on quantization](https://www.youtube.com/watch?v=vW0KY_8z4q0) (channel: RepoCad), cross-checked against independent sources — its core claims about Qwen3.8-27B's architecture and the Bonsai 27B ternary model both check out against current documentation, so the framework below is trustworthy, not just a transcript summary.

### Four Concepts That Get Mixed Up

A "4-bit quant" download can mean four different things, and mixing them up is why two files both labeled "4-bit" can have wildly different quality and speed:

1. **Numeric representation** — the actual data type: FP8, INT4, NVFP4, ternary, etc.
2. **Quantization algorithm** — the math used to decide how to round weights with minimal error: AWQ, GPTQ, importance-matrix (imatrix) calibration.
3. **Container format** — how it's packaged on disk: GGUF, EXL3, safetensors.
4. **Inference kernel** — the actual code executing the matmuls on _your_ hardware: a ROCm/HIP kernel, a CUDA kernel, Metal.

**GGUF is a container, not a quantization method.** Two GGUF files can use completely different algorithms and bit depths per tensor. This is also why quantization _quality_ is a representation+algorithm question, while quantization _speed_ is a representation+hardware+kernel question — a format tuned for one architecture (Nvidia Blackwell's native FP4 tensor cores, Apple Silicon's affine 4-bit via MLX) tells you nothing about how it'll run on ROCm/gfx1151.

### KV Cache Math on Hybrid-Attention Models

Modern mid-size models (Qwen3.8-27B and similar) are **hybrid**: most layers use cheap linear attention (Gated DeltaNet — O(1) per token, no growing KV cache), while a minority of layers use full attention (which does need a KV cache that grows with context). For Qwen3.8-27B specifically: 64 total layers, only 16 use full gated attention, the remaining 48 use Gated DeltaNet.

For the full-attention layers, per-token KV cache size is:

```text
layers × kv_heads × head_dim × 2 (K and V) × bytes_per_element
```

For Qwen3.8-27B's 16 full-attention layers (4 KV heads, head dim 256), that's `16 × 4 × 256 × 2 = 32,768` values/token — 64 KiB/token at 16-bit precision. That scales to:

| Context                  | KV cache @ FP16 | KV cache @ 8-bit | KV cache @ 4-bit |
| ------------------------ | --------------- | ---------------- | ---------------- |
| 32K tokens               | ~2 GB           | ~1 GB            | ~0.5 GB          |
| 128K tokens              | ~8 GB           | ~4 GB            | ~2 GB            |
| 262K tokens (native max) | ~16 GB          | ~8.5 GB          | ~4.5 GB          |

**The takeaway that matters most for a fixed-memory unified-memory box:** a quant that "fits" at a short prompt can blow your budget the moment you feed it a long document or codebase, because the KV cache — not just the weights — grows with context. On Strix Halo there's no PCIe spillover to fall back on gracefully; you're sharing one memory pool, so an overflow degrades everything on the box, not just the model. This is exactly why `--cache-type-k q8_0 --cache-type-v q8_0` in the [Running a Model](#running-a-model) command above is not a minor detail — quantizing the KV cache is often a bigger lever on usable context length than shaving another bit off the weights.

### What Actually Works on Strix Halo (and What Doesn't)

The video (correctly) surveys several 4-bit approaches — but most of them are tied to specific hardware you don't have:

- **ExLlamaV3 / EXL3** (vector + trellis quantization, derived from QTIP) — Nvidia CUDA only. Not usable on ROCm/gfx1151.
- **NVFP4** — requires Nvidia Blackwell's native FP4 tensor cores. Not usable on any AMD hardware, including Strix Halo.
- **MLX 4-bit affine quantization** — Apple Silicon only, via the unified-memory-but-different `mlx-lm` runtime (see [RUNTIMES.md — MLX](./RUNTIMES.md#mlx-installation-macos-only)). Not usable here.
- **AMD's own low-precision path is MXFP4 via Quark** — the AMD-side answer to Nvidia's NVFP4, but tooling and model availability for it lags; treat it as emerging rather than the safe default today.
- **Calibrated INT4 (AWQ/GPTQ/AutoRound), served via vLLM** — this _does_ work on ROCm, and is the right choice once you're serving concurrent requests rather than a single interactive session (see [vLLM on ROCm](#vllm-on-rocm-for-concurrentthroughput-workloads) below).
- **Bonsai 27B (ternary, ~1.71 bits/weight)** — a genuinely different category: it's a from-scratch low-bit _retraining_ of Qwen3.6-27B by PrismML (not a post-training quant of Qwen3.8), using custom ternary kernels, at ~5.9GB. It recovers math ability well but shows a real drop in tool-calling and complex instruction-following — worth trying as a curiosity for a phone/tiny-footprint use case, not as your daily driver on a 128GB box that doesn't need to compress that hard.

### Dynamic GGUF: the Right Default Here

For llama.cpp on ROCm, **GGUF with per-layer ("dynamic") quantization is the correct default** — specifically Unsloth's Dynamic 3.0 recipes. Instead of applying one bit depth uniformly, it uses importance-matrix calibration (Unsloth's current sets run thousands of calibration chunks across agentic coding, chat, and multilingual text) to keep sensitive layers (attention projections, embeddings) at higher precision while compressing the bulk feed-forward matrices harder. The result is measurably better quality at the same file size than a naive uniform quant — Unsloth's own testing claims >10% better top-1% accuracy at matched size versus older uniform recipes.

Look for the `UD-` prefix on Hugging Face (e.g. `UD-Q4_K_XL`, `UD-Q4_K_M`, `UD-Q3_K_XL`) under the `unsloth/` org — these are exactly the [Recommended Models](./RUNTIMES.md#recommended-models-for-lm-studio) already called out elsewhere in this repo for LM Studio, and they work identically well through `llama-server` on ROCm.

## A New Architecture to Watch: NVIDIA Dory 2.0 (Not Yet Usable)

[Dory 2.0](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16) (NVIDIA Nemotron Labs, released 2026-12-22) is a 4B "looped"/recurrent-depth model — a single shared transformer block rerun 1-4 times per token instead of more unique layers — with NVIDIA reporting large accuracy gains at higher loop counts (their own figure: AIME25 rising from ~75% at 1 loop to ~95% at 4). Published in BF16, NVFP4, and GGUF.

**Not runnable on this box's llama.cpp (or LM Studio) today.** The GGUF's `general.architecture` is `dory2` — unsupported by upstream llama.cpp; the feature lives in an unmerged PR (`ggml-org/llama.cpp#32766`) and a maintainer fork (`shan18/llama.cpp@nemotron-academia`). A third-party abliterated build (`javiermtinez/NVIDIA-Nemotron-Labs-Dory2.0-4B-abliterated-GGUF`, refusal behavior removed via orthogonal weight projection) exists and is heavily downloaded, but its own model card requires that same unmerged PR/fork plus custom `--override-kv dory2.num_loops=...` flags — the generic "Use in llama.cpp / LM Studio / Ollama" buttons Hugging Face auto-generates on every model page do **not** mean those apps can actually load it. Confirmed directly on this box: LM Studio's own Hub search (`lms get`) returns no match under either `nvidia/dory2.0` or `nemotron-labs/dory-2.0-4b` — it isn't in the catalog yet.

Worth rechecking once PR #32766 merges upstream — at 4B, this would be a tiny, fast model on this hardware if/when it's supported.

## Recommended Models for a 128GB Strix Halo

This complements — and updates — the hardware-specific recommendations already in [RUNTIMES.md — Recommended Models from Claude](./RUNTIMES.md#recommended-models-from-claude), which targets this exact class of hardware (Ryzen AI Max 300-series / Radeon 8060S, 128GB). With the memory budget from [Sizing the GTT Aperture](#sizing-the-gtt-aperture-for-128gb) above (112-124GB usable), reasonable picks:

| Model                                                                          | Size on disk (approx.) | Notes                                                                                                                                                                                                      |
| ------------------------------------------------------------------------------ | ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `unsloth/Qwen3.8-27B-GGUF` (`UD-Q6_K_XL` or `UD-Q8_K_XL`)                      | ~22-29 GB              | Hybrid attention, 262K native context — see the KV-cache math above. Huge headroom for context at this size on a 128GB box; a good default for interactive agent use.                                      |
| `unsloth/Qwen3-Coder-Next-GGUF` (`UD-Q8_K_XL`)                                 | ~85 GB                 | MoE (80B total, 3B active) — fast decode despite the large total size; comfortable fit at any GTT profile, still leaves real room for a long context.                                                      |
| `Qwen/Qwen3.6-35B-A3B` (MoE, 3B active)                                        | ~24 GB in BF16         | Good middle ground; also the model the vLLM/ROCm toolbox guide below defaults to.                                                                                                                          |
| GLM-4.5-Air (~106B, MoE)                                                       | Varies by quant        | Repeatedly recommended elsewhere in this repo as a strong "daily driver" for 96-128GB-class hardware; even more comfortable at 128GB.                                                                      |
| GPT-OSS-120B (`UD-` GGUF, MXFP4)                                               | ~65 GB                 | High-end pick; at 128GB there's real headroom left for context — check the actual file size against your chosen GTT profile before committing.                                                             |
| Qwen3-235B-A22B (MoE, 22B active) at a low-bit UD quant (~88 GB, `UD-Q2_K_XL`) | ~88 GB                 | Only realistically fits once you're past 96GB — the extra 32GB on this box specifically opens the door to this one. Tight on context at any GTT profile; use the "Dedicated" profile if you go this route. |

Always check the actual on-disk size and context-length trade-off for the _specific_ quant file you pick against the KV-cache table above — "it downloaded" isn't the same as "it fits with the context length you actually need."

### A Note on Pricing (Checked 2027-01-02)

128GB-class Strix Halo boards got noticeably more expensive through late 2026 — one pricing tracker cited in a recent hardware-comparison video put the rise at **70%+ since mid-2026**, and TrendForce (an independent memory-market research firm) isn't projecting LPDDR5X price relief before **2028**. If 128GB is genuinely the right fit for what you're doing, "wait for it to come down" doesn't look like good advice right now. This is a single, fast-moving secondhand claim, not something verified against a live pricing tracker here — recheck before leaning on it.

## Which Model for Which Purpose, at a 96GB GPU Budget

Everything above sizes for the full 128GB box (112-124GB via the GTT/TTM parameters). This section instead targets the **96GB carve-out this repo's BosGameM5 actually runs day-to-day** (the figure [ORCHESTRATION.md](./ORCHESTRATION.md) calls the "96 GiB GPU carve-out" throughout its LM Studio sections) — tighter than the 112GB "Desktop" profile above, so a model whose weights alone approach 90GB leaves little to no room for KV cache or the OS, regardless of how comfortably it fits at 120GB+.

### Measured on This Box

These three are the only entries here with numbers actually taken from this hardware, not estimated from param count:

| Model                                                                         | Purpose                                                                                                                | Architecture                               | Prompt tok/s  | Output tok/s | Weights                                                    | KV cache @ full context                                 | Total @ full context | Fits in 96GB?                                                                                                                                                                                                                                        |
| ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ | ------------- | ------------ | ---------------------------------------------------------- | ------------------------------------------------------- | -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `qwen3-coder-next` (Q6_K)                                                     | **Agentic coding / tool-calling** — the daily driver for Claude Code and every other harness in [CLI.md](./CLI.md)     | 80B total, 3B active MoE, hybrid attention | ~650-720      | 42-50        | ~66 GiB                                                    | ~6 GiB @ 262144 ctx                                     | **~72 GiB**          | ✅ comfortable — ~24 GiB left for OS/other sessions                                                                                                                                                                                                  |
| `qwen3.8-27b`                                                                 | **Heavy reasoning** — the better choice for a hard problem that needs careful chain-of-thought, at the cost of speed   | 27B dense, hybrid attention                | ~197 (median) | ~16          | ~17 GiB                                                    | ~16 GiB @ 262144 ctx                                    | **~33 GiB**          | ✅ very comfortable — leaves room to run alongside a second small model                                                                                                                                                                              |
| `Qwen3.8-Flash-Next` via [Strata](#strata-on-gfx1151-strix-halo), `UD-IQ4_XS` | **Heavy reasoning at higher throughput** than the dense 27B, when Strata's experimental engine is worth the setup cost | 125B total, 24,576 experts, 10 active, MoE | ~1,290-1,320  | ~51-54       | ~80 GiB (Strata's own recommendation floor for this quant) | not separately broken out by the project's measurements | **~80 GiB+**         | ⚠️ tight — Strata's "~80GB of memory" guidance already consumes most of the 96GB budget; see [Strata's unified-memory handling](#strata-on-gfx1151-strix-halo) note on `--expert-cache` sizing before trying this at 96GB rather than the full 128GB |

`qwen3-coder-next` and `qwen3.8-27b` **don't fit together** at full context — see [ORCHESTRATION.md's note on this](./ORCHESTRATION.md#choosing-the-model-reading-the-prompt-is-the-bottleneck) — so treat the table above as "pick one per session," not a combined budget.

### Everything Else Recommended for LM Studio, by Purpose

None of the rows below have been run on this box; sizes are calculated from params × a standard bytes-per-parameter figure for the stated quant (Q4_K_M ≈ 0.58 B/param, Q5_K_M ≈ 0.68, Q6_K ≈ 0.79, Q8_0 ≈ 1.02, F16 ≈ 2.0, MXFP4 ≈ 0.5 — the same method [STRIX-HALO.md's own 128GB table](#recommended-models-for-a-128gb-strix-halo) and [RUNTIMES.md's Claude-recommended table](./RUNTIMES.md#recommended-models-from-claude) use), and speed is this document's own established rule of thumb — **dense models in the teens of tok/s for 70B-class, faster for MoE, scaling roughly with active-parameter count** — not a per-model benchmark. Verify the real on-disk size before committing; see [Quantization Strategy](#quantization-strategy-why-4-bit-isnt-one-thing) for why two files both labeled the same bit depth can still differ.

| Purpose                    | Model                                                                                                                     | Params (total/active)                                                                     | Quant · approx. weights                                                                                          | Est. decode tok/s                                                            | Fits in 96GB @ full context?                                                                                                                                                                                                                                                                                                                              |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Agentic coding             | [Qwen3 Coder 30B A3B Instruct](https://huggingface.co/unsloth/Qwen3-Coder-30B-A3B-Instruct-GGUF)                          | 30B / 3B active, MoE                                                                      | UD-Q8_K_XL · ~30 GiB                                                                                             | ~45-60 (smaller MoE, similar family to `qwen3-coder-next`)                   | ✅ comfortable                                                                                                                                                                                                                                                                                                                                            |
| Agentic coding             | [Devstral Small 2507](https://huggingface.co/lmstudio-community/Devstral-Small-2507-GGUF) (vision)                        | 24B dense                                                                                 | Q4_K_M · ~14 GiB                                                                                                 | ~18-22 (dense, between the 27B and smaller dense tiers)                      | ✅ comfortable                                                                                                                                                                                                                                                                                                                                            |
| Agentic coding             | Devstral Small 2507 (unsloth)                                                                                             | 24B dense                                                                                 | UD-Q8_K_XL · ~24 GiB                                                                                             | ~18-22                                                                       | ✅ comfortable                                                                                                                                                                                                                                                                                                                                            |
| Agentic coding             | [Qwen 2.5 Coder 32B](https://huggingface.co/lmstudio-community/Qwen2.5-Coder-32B-GGUF)                                    | 32B dense                                                                                 | Q8_0 (upgrade) · ~34 GiB                                                                                         | ~14-18                                                                       | ✅ comfortable                                                                                                                                                                                                                                                                                                                                            |
| Agentic coding             | [Qwen 2.5 Coder 14B Instruct](https://huggingface.co/lmstudio-community/Qwen2.5-Coder-14B-Instruct-GGUF)                  | 14B dense                                                                                 | Q4_K_M · ~8 GiB                                                                                                  | ~30-45 (small dense, fast)                                                   | ✅ comfortable                                                                                                                                                                                                                                                                                                                                            |
| Agentic coding             | [CodeLlama 70B Instruct](https://huggingface.co/TheBloke/CodeLlama-70B-Instruct-GGUF)                                     | 70B dense                                                                                 | Q5_K_M · ~48 GiB                                                                                                 | ~10-15                                                                       | ⚠️ tight at full context — see the Llama-3-70B-family KV-cache math below                                                                                                                                                                                                                                                                                 |
| Agentic coding             | [Devstral 2 123B Instruct 2512](https://huggingface.co/bartowski/mistralai_Devstral-2-123B-Instruct-2512-GGUF)            | 123B dense                                                                                | Q4_K_M · ~75 GiB                                                                                                 | ~6-10                                                                        | ❌ unlikely at full context — weights alone leave little room; better suited to the 112-124GB profiles above                                                                                                                                                                                                                                              |
| Heavy reasoning            | [QwQ 32B](https://huggingface.co/lmstudio-community/QwQ-32B-GGUF)                                                         | 32B dense, reasoning-tuned                                                                | Q8_0 (upgrade) · ~34 GiB                                                                                         | ~14-18                                                                       | ✅ comfortable                                                                                                                                                                                                                                                                                                                                            |
| Heavy reasoning            | [DeepSeek R1 0528 Qwen3 8B](https://huggingface.co/lmstudio-community/DeepSeek-R1-0528-Qwen3-8B-GGUF)                     | 8B dense distill                                                                          | Q4_K_M · ~4.6 GiB                                                                                                | ~35-50                                                                       | ✅ comfortable                                                                                                                                                                                                                                                                                                                                            |
| Heavy reasoning            | [DeepSeek R1 Distill Llama 70B](https://huggingface.co/lmstudio-community/DeepSeek-R1-Distill-Llama-70B-GGUF)             | 70B dense                                                                                 | Q8_0 · ~75 GiB                                                                                                   | ~10-15                                                                       | ⚠️ tight — Llama-3-70B architecture; see the KV-cache worked example below                                                                                                                                                                                                                                                                                |
| Heavy reasoning            | [Qwen3 235B A22B Instruct 2507](https://huggingface.co/unsloth/Qwen3-235B-A22B-Instruct-2507-GGUF)                        | 235B / 22B active, MoE                                                                    | UD-Q2_K_XL · ~88 GiB                                                                                             | ~15-25 (MoE, but huge weight footprint)                                      | ❌ **does not fit at 96GB** — this is the exact model [the 128GB table above](#recommended-models-for-a-128gb-strix-halo) already flags as "only realistically fits once you're past 96GB"                                                                                                                                                                |
| General-purpose chat       | [Llama 3.3 70B Instruct](https://huggingface.co/lmstudio-community/Llama-3.3-70B-Instruct-GGUF)                           | 70B dense                                                                                 | Q8_0 (upgrade) · ~75 GiB                                                                                         | ~10-15                                                                       | ⚠️ tight — same Llama-3-70B KV-cache math as the two rows above                                                                                                                                                                                                                                                                                           |
| General-purpose chat       | [Qwen 2.5 72B Instruct](https://huggingface.co/lmstudio-community/Qwen2.5-72B-Instruct-GGUF)                              | 72B dense                                                                                 | Q8_0 · ~77 GiB                                                                                                   | ~10-15                                                                       | ⚠️ tight                                                                                                                                                                                                                                                                                                                                                  |
| General-purpose chat       | [Mistral Large Instruct 2411](https://huggingface.co/lmstudio-community/Mistral-Large-Instruct-2411-GGUF)                 | 123B dense                                                                                | Q5_K_M (upgrade) · ~87 GiB                                                                                       | ~6-10                                                                        | ❌ unlikely at full context                                                                                                                                                                                                                                                                                                                               |
| General-purpose chat       | [GPT-OSS 120B](https://huggingface.co/lmstudio-community/gpt-oss-120b-GGUF)                                               | 120B total, MoE                                                                           | MXFP4 · ~65 GiB                                                                                                  | ~20-35 (MoE)                                                                 | ⚠️ tight — fine at shorter context, less room than the figures above suggest once KV cache is added                                                                                                                                                                                                                                                       |
| Vision / multimodal        | [Gemma 3 12B IT](https://huggingface.co/lmstudio-community/gemma-3-12b-it-GGUF)                                           | 12B dense                                                                                 | Q4_K_M · ~7 GiB                                                                                                  | ~35-50                                                                       | ✅ comfortable                                                                                                                                                                                                                                                                                                                                            |
| Vision / multimodal        | [Gemma 3 27B IT QAT](https://huggingface.co/lmstudio-community/gemma-3-27B-it-qat-GGUF)                                   | 27B dense                                                                                 | QAT-Q4_0 · ~14 GiB (QAT/embedding overhead can push this higher — verify the actual download)                    | ~14-18                                                                       | ✅ comfortable                                                                                                                                                                                                                                                                                                                                            |
| Vision / multimodal        | [Llama 4 Scout 17B 16E Instruct](https://huggingface.co/lmstudio-community/Llama-4-Scout-17B-16E-Instruct-GGUF)           | 17B active / 16 experts, MoE (total param count not verified here — check the model card) | Q3_K_L · size not verified here                                                                                  | not estimated — architecture not confirmed                                   | unknown — verify before relying on this one                                                                                                                                                                                                                                                                                                               |
| Vision / multimodal        | [Mistral Small 3.2 24B Instruct 2506](https://huggingface.co/lmstudio-community/Mistral-Small-3.2-24B-Instruct-2506-GGUF) | 24B dense                                                                                 | Q4_K_M · ~14 GiB                                                                                                 | ~18-22                                                                       | ✅ comfortable                                                                                                                                                                                                                                                                                                                                            |
| Language learning (French) | [Mistral Small 4 119B 2603](https://huggingface.co/lmstudio-community/Mistral-Small-4-119B-2603-GGUF) (vision)            | 119B, MoE (confirmed via GGUF metadata; active-expert count not confirmed here)           | Q4_K_M · ~69 GiB (estimated via this doc's own Q4_K_M factor)                                                    | not benchmarked head-to-head here                                            | ✅ fits, but **its stock chat template crashes and silently drops messages until patched** — see [RUNTIMES.md's case study](./RUNTIMES.md#diagnosing-and-patching-a-broken-chat-template-mistral-small-4-119b-2603-case-study); recommended over Kolibri-1 below and over Mistral Small 3.2 24B for this use case (newer, French-company provenance, MoE) |
| General-purpose chat       | [Kolibri-1](https://huggingface.co/bartowski/Kolibri-1-GGUF) (Aleph Alpha)                                                | MoE, confirmed via GGUF metadata (384 experts, 6 routed + 1 shared active per token)      | Q4_K_M · 46.3 GiB (measured, this repo's own download)                                                           | not benchmarked here                                                         | ✅ comfortable, but **German/English only per Aleph Alpha's declared scope — does not support French**, despite being downloaded; not a fit for the row above                                                                                                                                                                                             |
| Lightweight / fast         | [GPT-OSS 20B](https://huggingface.co/unsloth/gpt-oss-20b-GGUF)                                                            | 20B total, MoE                                                                            | F16 · ~40 GiB (full precision — unusually large for a "lightweight" pick; a quantized GGUF would be far smaller) | ~25-40                                                                       | ✅ comfortable, but check whether a quantized build suits you better                                                                                                                                                                                                                                                                                      |
| Agentic coding / general   | [Agnes 3.1 Flash](https://huggingface.co/analogalok/Agnes-3.1-Flash-GGUF)                                                 | not confirmed here                                                                        | Q4_K_M · 35.1 GiB (measured, this repo's own download)                                                           | ~49 measured on this box                                                     | ✅ comfortable, but as commonly configured (`--ctx-size 1048576 --parallel 4`, uncompressed f16 KV cache) wastes ~23 GiB of VRAM that `--cache-type-k/v q8_0` or a lower `--parallel` would reclaim; also confirm `powerprofilesctl` isn't stuck on `power-saver`, which caps sustained APU clocks and directly slows generation                          |
| Embeddings / RAG retrieval | [`perplexity-ai/pplx-embed-v2-late-9b`](https://huggingface.co/perplexity-ai/pplx-embed-v2-late-9b)                       | 7.4B active                                                                               | safetensors                                                                                                      | not applicable — throughput isn't the relevant metric for an embedding model | ✅ comfortable; **not servable through LM Studio's own endpoint** — see [Perplexity's Open Models](#perplexitys-open-models) above for why (late-interaction, needs `sentence-transformers`)                                                                                                                                                              |
| Embeddings / RAG retrieval | [`perplexity-ai/pplx-embed-v2-late-0.6b`](https://huggingface.co/perplexity-ai/pplx-embed-v2-late-0.6b)                   | 340M active                                                                               | safetensors                                                                                                      | not applicable                                                               | ✅ comfortable; same Python-only caveat as above                                                                                                                                                                                                                                                                                                          |

### Working Out Memory at Full Context Yourself

For the handful of rows above flagged ⚠️/❌, "weights" is only part of the budget — the KV cache can add tens of GB at long context on a model that uses standard (non-hybrid) attention throughout, unlike `qwen3-coder-next` and `qwen3.8-27b` above. The **Llama-3.1/3.3-70B architecture** (which covers both `DeepSeek R1 Distill Llama 70B` and `Llama 3.3 70B Instruct` in the table above — it's a published Meta spec, not an estimate: 80 layers, 8 KV heads, head dim 128) works out to:

```text
2 (K+V) × 80 layers × 8 kv_heads × 128 head_dim × bytes_per_element = per-token KV cache
```

- At FP16: 2×80×8×128×2 = 327,680 bytes ≈ **320 KiB/token** → ~41 GiB at a 128K context, ~84 GiB at 262K.
- At `--cache-type-k q8_0 --cache-type-v q8_0` (halves it, same flags as [Running a Model](#running-a-model) above): ~160 KiB/token → **~20 GiB at 128K**, ~42 GiB at 262K.

Add that to the ~75-77 GiB of weights for any of the three Llama-3-70B-family rows above and a 128K context already exceeds 96GB at FP16 KV cache, and is right at the edge even quantized — which is why they're flagged ⚠️ rather than ✅. **Use a shorter context (32K-64K) or accept the quantized KV cache as mandatory, not optional, for this architecture class at 96GB.** For any other model not covered by this worked example, read its `config.json` on Hugging Face for `num_hidden_layers`, `num_key_value_heads`, and `head_dim`, and apply the same formula — or use the [KV Cache Math on Hybrid-Attention Models](#kv-cache-math-on-hybrid-attention-models) section above if the model card says it uses hybrid/linear attention instead (far cheaper, like the two measured models above).

## Models Built or Tuned Specifically for This Hardware

Beyond generic Dynamic GGUF quants, four genuinely distinct categories of "AMD/Strix-Halo-specific" models and quants exist — ordered from safest/most official to most experimental:

**1. AMD's own Quark MXFP4 checkpoints** (the `amd/` organization on Hugging Face — Qwen3.8-27B, DeepSeek-R1, MiniMax-M2.1, and others), quantized with AMD's own [Quark](https://quark.docs.amd.com/) toolkit specifically for AMD hardware. On Strix Halo specifically: these run through llama.cpp's **Vulkan** backend (not the ROCm/HIP build this document centers on), and **not** through vLLM-ROCm — gfx1151 (RDNA 3.5) has no working MXFP4 kernel there yet, so vLLM falls back to CPU or refuses to compile. In one direct benchmark on this hardware, MXFP4 didn't clearly beat a standard Q4_K_M GGUF (54.5 vs 59.8 tok/s) — worth knowing exists, not an obvious upgrade over what's already in [Recommended Models](#recommended-models-for-a-128gb-strix-halo) above (which already includes an MXFP4 pick, GPT-OSS-120B).

**2. AMD's Instella-MoE** — a model AMD trained from scratch (not just quantized) on their own Instinct MI300X/MI325X hardware using ROCm, Primus, and Miles; 16B total / 2.8B active MoE, with weights, data mixtures, training configs, and inference code all published. The closest thing to a genuinely "AMD-native" model. Two caveats: it ships under a **Research RAIL license** (academic/non-commercial use only — fine to experiment with personally, not something to build a service around), and AMD hasn't published a GGUF or consumer-inference path for it — running it on this box today means converting/quantizing it yourself.

**3. Community "ROCmFP4" GGUF quants + speculative decoding, tuned specifically for gfx1151** — the most eye-catching numbers of the three. Repos like `kingjones777/Qwen3.8-27B-ROCmFP4-STRIX-MTP-GGUF` pair a ROCmFP4-quantized model with a small multi-token-prediction (MTP) draft model for speculative decoding, benchmarked at **30.30 tok/s decode versus ~10.70-13.46 tok/s for a standard Q4_K_M build** — tested on a Ryzen AI Max+ 395, this repo's own hardware. That's a real, substantial speedup, but it comes with two costs worth weighing honestly rather than just chasing the headline number:

- It requires [**ROCmFPX**](https://github.com/charlie12345/ROCmFPX) — a non-mainline fork of llama.cpp (MIT, 440+ stars) adding experimental 2/3/4/6/8-bit AMD-specific GGUF formats via HIP and Vulkan kernels; `ggml types 100-106` used by these files don't exist in upstream llama.cpp, which rejects them outright. gfx1151 is ROCmFPX's own primary tested target (RDNA2/3/4 are also covered), so it's more established than "community patch" suggests, but adopting it still means giving up the officially-maintained build in [Building llama.cpp for gfx1151](#building-llamacpp-for-gfx1151) above, with the usual fork risks: it may lag upstream features, may not stay maintained, and has a much smaller community to troubleshoot with.
- **No prompt caching** — the fork forces full prompt reprocessing on every turn ("forcing full prompt re-processing due to lack of cache data" is the reported llama.cpp log line) because of how it handles this architecture's hybrid attention. For a single long generation that barely matters. For the **multi-turn, growing-context agentic workflows this whole document — and the CLI harnesses in [CLI.md](./CLI.md) — are built around**, reprocessing the entire conversation from scratch every turn is a real regression, not a footnote. Whether the decode-speed win is worth that trade-off depends entirely on your actual usage pattern: a single big one-shot generation, sure; a long agent session with growing context, probably not.

A smaller, separate project worth knowing about rather than relying on: [**Super Roc**](https://github.com/kingjones30/superroc) (MIT) packages the same ROCmFP4 idea as its own gfx1151-only engine rather than a llama.cpp patch, adding an OpenAI- _and_ Anthropic-compatible server and a drop-in [Lemonade](./RUNTIMES.md#lemonade-installation) backend — useful if you want the ROCmFP4 speedup without hand-rolling the `/v1/messages` translation [LiteLLM](./PROVIDERS.md#litellm) would otherwise do. It's considerably less established than ROCmFPX (11 stars, effectively a one-person project at the time of writing), and its companion [`strix-halo-quant-lab`](https://github.com/kingjones30/strix-halo-quant-lab) model/benchmark repo has internally inconsistent numbers (it advertises "118 models" in one place and "187 repositories" in another on the same page) — treat both as something to try, not something to depend on.

**4. A different axis entirely: [Colibri](./RUNTIMES.md#colibri-installation)**, not a Strix-Halo-tuned quant but a runtime that changes what "fits" even means here. Rather than choosing a smaller quant of a model that fits in 128GB, Colibri streams a Mixture-of-Experts model's inactive parameters from disk on demand, so models with total sizes far beyond 128GB (GLM-5.2/5.3 at 744B, Kimi K3 at 2.8T) run with as little as 16-25GB of RAM. On this box, 128GB of unified memory clears every model Colibri currently supports with room to spare — the actual constraint becomes NVMe disk space (GLM-5.2 alone is ~372GB on disk) and disk throughput, not RAM. AMD GPU acceleration is via Vulkan, same as category 3 above but without the fork/cache trade-offs — it's a separate engine, not a llama.cpp variant.

Treat categories 1, 2, and 4 as low-risk to try alongside your existing setup. Category 3 is a genuinely different (forked, cache-less) stack from everything else in this document — worth trying if raw decode speed on short, one-shot generations matters more to you than agentic multi-turn efficiency, but go in knowing the trade-off rather than discovering it mid-session.

### Worked Example: A 763B-Class Model via Colibri (DeepSeek-V4.1-Flash-1214-Uncensored)

A concrete case for category 4 above: [`OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored`](https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored), a third-party abliterated finetune of DeepSeek's own `DeepSeek-V4.1-Flash-1214`. Worth walking through because it shows exactly which engine on this box can even attempt a model this size, and where the real blocker ends up being — not compute, but a missing file format.

**What makes this model a fit for Colibri and nothing else here:** a 552B MoE backbone plus ~196B of "Engram" hash-table memory (763B total footprint), but only **8B active at prefill / 16B active at decode** — 384 routed experts + 1 shared expert, 6 routed activated per token ([Raschka's architecture gallery](https://sebastianraschka.com/llm-architecture-gallery/models/deepseek-v4-1-flash-1214/); [NVIDIA model card](https://build.nvidia.com/deepseek-ai/deepseek-v4.1-flash/modelcard)). That's the same "huge total, tiny active slice" shape as `GLM-5.2/5.3` and `DeepSeek V4 Flash (284B)` already in the table above — exactly what Colibri's disk-streaming design targets, and exactly what rules out every other engine in this document: vLLM supports the `deepseek_v41` architecture upstream since ~v0.30.0, but it still needs the full backbone resident — over 550GB at FP8 alone, nowhere near 128GB of unified memory — and a plain llama.cpp GGUF load has the identical problem.

**The actual blocker: this specific repo ships no GGUF.** The uploader's files are safetensors only (BF16/F32/F8_E4M3/I8, 510GB across 48 shards) — nothing to point `llama-server` or Colibri's direct-read path at yet. Colibri added DeepSeek V4.1 Flash support in v1.11.0 and, as of v2.1.0, reads "published DeepSeek V4.1 Flash GGUFs with their DSpark [MTP] head" directly, no `coli convert` step needed — but that path assumes a GGUF exists. This information comes from third-party release-note aggregators (`ai-tldr.dev`, `newreleases.io`), not Colibri's own GitHub release page, so confirm the exact flag/behavior against your installed Colibri version before relying on it.

Steps to actually try this, in order:

```bash
# 1. The base repo has no GGUF — check its model tree for one of the
#    (as of writing) 7 separate "Quantizations" repos instead, e.g.:
#    https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored
#    -> "Quantizations" panel on the model page. Look for a repo whose
#    README names GGUF + a DSpark/MTP head, not a plain safetensors mirror.

# 2. Once you have a candidate GGUF repo, pull only what you need with
#    the hf CLI (see PREREQUISITES.md -- Hugging Face Hub CLI) rather than
#    git-cloning 100s of GB of shards blind:
hf download <quant-org>/<quant-repo> --include "*IQ4*" --local-dir /nvme/ds41-flash-uncensored

# 3. Point Colibri straight at the downloaded GGUF -- no conversion, per
#    the v2.1.0 behavior described above:
COLI_MODEL=/nvme/ds41-flash-uncensored ./coli doctor   # readiness check first
COLI_MODEL=/nvme/ds41-flash-uncensored ./coli chat

# 4. If the only thing you find is safetensors (no GGUF at all), the
#    generic conversion path exists but is UNCONFIRMED for this
#    architecture -- Colibri's documented deepseek_v41 support is the
#    GGUF-read path above, not `coli convert` against this model family:
./coli convert --model /nvme/ds41-flash-uncensored-safetensors
```

**Sizing it before you download 300GB+:** Colibri's own table above lists the smaller `DeepSeek V4 Flash (284B)` at ~167GB disk / 16GB RAM minimum. This checkpoint's backbone is roughly double that (552B vs the 284B figure), so budget disk space accordingly — plausibly 300-400GB even at an aggressive quant — and don't assume the 167GB/16GB row applies unchanged. Nothing in this section has been run on this repo's own BosGameM5 box; treat it as a reasoned path to try, verified with `coli doctor` on your own hardware before the download, not a confirmed result.

For the generic Colibri install/CLI/API, see [RUNTIMES.md — Colibri Installation](./RUNTIMES.md#colibri-installation).

## Perplexity's Open Models

Perplexity publishes open weights under [`perplexity-ai`](https://huggingface.co/perplexity-ai) on Hugging Face. Checked against the repositories and model cards on 2026-10-15; news reports about the October releases got several details wrong, so go by the cards.

**Recommended: the late-interaction embedding models.** This fills the gap in this setup: a strong retrieval model for RAG (see [ORCHESTRATION.md — Embeddings](./ORCHESTRATION.md#the-more-realistic-role-embeddings-and-speech-to-text)).

| Model                                            | Size                     | What it's for                                                                                                                                          |
| ------------------------------------------------ | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `perplexity-ai/pplx-embed-v2-late-9b`            | 7.4B active, safetensors | Best quality. Multimodal: text, images and visual documents (PDF pages, slides). ViDoRe v3 nDCG@10: 65.2% (images), 64.7% (Markdown). MIT license.     |
| `perplexity-ai/pplx-embed-v2-late-0.6b`          | 340M active              | Same family, much smaller: 62.3% / 61.2% on the same benchmark. Good enough for most text search, and cheap enough to run next to any main model. MIT. |
| `perplexity-ai/pplx-embed-v2-context-9b-preview` | 9B, preview              | Context-aware variant, marked preview. MIT.                                                                                                            |

How to run them, and the catches:

- They are **late-interaction (ColBERT-style)** retrievers built on Qwen3.5: one 128-dimensional vector **per token**, compared with MaxSim, not one vector per document. LM Studio's and llama.cpp's embedding endpoints return a single vector, so they **can't serve these**. Use Python instead: `pip install 'sentence-transformers>=6.0.0' 'transformers>=5.4.0'`, then `MultiVectorEncoder("perplexity-ai/pplx-embed-v2-late-9b", device="cuda")` with `encode_query`, `encode_document` and `similarity`. With the ROCm build of PyTorch, `device="cuda"` runs on this box's GPU.
- The vector store has to support multi-vector documents (a plain cosine-similarity index won't do), and storage grows with document length, since every token keeps its vector.
- The 9B model shares GPU memory with whatever LM Studio has loaded: with `qwen3-coder-next` at ~72 GiB of the 96 GiB carve-out, check headroom first, or use the 0.6B model.

**Worth a try: Perplexity's Qwen3.8-27B as GGUF with speculative-decoding drafts.** `perplexity-ai/pplx-computer-qwen-3-8-27b-dflash2-gguf-20260826` is a llama.cpp build of Perplexity's own Qwen3.8-27B checkpoint (the "pplx-computer" model; same hybrid architecture as `unsloth/Qwen3.8-27B-GGUF`):

- `qwen38-27b-Q4_K_M.gguf` (16 GB) is the model; `draft/qwen38-27b-mtp-Q8_0.gguf` (3 GB) is a draft from the checkpoint's own multi-token-prediction (MTP) head and **works with stock llama.cpp** (`-md draft/qwen38-27b-mtp-Q8_0.gguf --spec-type draft-mtp`); `draft/Qwen3.8-27B-DFlash2-Q4_K_M.gguf` (1.1 GB) needs an unmerged llama.cpp pull request (#27342). An optional vision tower is included.
- That is the same speed-up idea as category 3 above, without the fork. LM Studio 0.4.26's `lms load` has a `--speculative-draft-mtp` option; whether it accepts this separate draft file is untested.
- The repository has no license tag; its sibling `perplexity-ai/pplx-computer-qwen-3-8-27b-dflash2-20260824` says `license: other`. Read the terms before using it for anything beyond personal experiments.
- It's still a dense 27B: decode speeds up only as far as the draft is right, and prompt reading stays at the 27B's ~197 tokens/s (see [ORCHESTRATION.md — Choosing the Model](./ORCHESTRATION.md#choosing-the-model-reading-the-prompt-is-the-bottleneck)). For Claude Code, `qwen3-coder-next` remains faster.

**Not usable here:**

- `perplexity-ai/pplx-decider-v1.1-27b` and `perplexity-ai/pplx-decider-v1-27b` (Apache 2.0, fine-tuned from `Qwen/Qwen3.8-27B`) are **classifiers, not chat models**: a decision head over 255 candidates instead of a vocabulary output, with noncausal full-attention layers and Perplexity's own inference code. LM Studio and chat servers can't run them as published.
- `perplexity-ai/pplx-computer-qwen-3-6-35b-a3b-mlx-20260709` and `…-nvfp4-20260709` are MLX (Apple only) and NVFP4 (NVIDIA Blackwell only) builds — see [What Actually Works on Strix Halo](#what-actually-works-on-strix-halo-and-what-doesnt).
- R1-1776, Perplexity's 2025 retraining of DeepSeek-R1, is no longer on Hugging Face under `perplexity-ai/r1-1776`; at 671B parameters it wouldn't fit anyway.
- `perplexity-ai/PII-Tracer` (also as `-GGUF`, `-MLX`, `-vLLM`) is a small model that tags personal data in text. Not a chat model, but a possible building block for scrubbing prompts before they're logged.

## Fine-Tuning with Unsloth

Everything above this point is about _running_ models. This box's ROCm setup and 128GB memory budget also make it a legitimately good machine for _training_ — and [Unsloth](./RUNTIMES.md#fine-tuning-training--the-one-thing-this-tool-does-that-the-others-cant) is the tool for it, since none of the inference runtimes above (llama.cpp, Ollama, LM Studio, vLLM) can train at all.

**This is officially supported, not an experimental stretch:** Unsloth's own AMD documentation names "Strix Halo powered Ryzen AI Max systems" explicitly, with a published collaboration-with-AMD claim of up to 2x faster training and 70% less VRAM usage versus a naive baseline (benchmarked 1.39x faster / 1.33x less memory on a Llama-3.1-8B LoRA run, no accuracy loss). QLoRA, LoRA, and RL workflows are all covered. Install it the same way as [Unsloth Studio](./RUNTIMES.md#unsloth-studio-web-ui--server) or [Unsloth Core](./RUNTIMES.md#unsloth-core-python-library-for-fine-tuning) in RUNTIMES.md — the installer handles ROCm/PyTorch setup itself.

**What 128GB actually buys you here:** QLoRA fine-tuning is far cheaper than full fine-tuning (you're training small adapter weights against a frozen 4-bit base model, not updating every parameter), which is why people already routinely QLoRA a 30-34B model on a single 24GB Nvidia card. At 128GB unified memory, that headroom extends comfortably to the ~30B-class models this document already recommends for inference — [Qwen3-Coder-Next](#recommended-models-for-a-128gb-strix-halo) or Qwen3.8-27B among them — territory no consumer Nvidia card touches without offloading. The practical loop this enables: fine-tune a model on your own code/conventions/data, export straight to GGUF, and it drops into the exact same `llama-server`/UD-GGUF workflow documented above with zero new serving infrastructure.

**Not yet available for the Mac Mini side of this setup:** Unsloth's own docs are explicit that Apple Silicon (MLX) training is "coming soon," not shipped — today a Mac can only serve/chat with models via Unsloth Studio, not train them. That reinforces rather than complicates the split this document already recommends in [Combining with a Second Machine](#combining-with-a-second-machine-eg-a-mac-mini) below: train here on Strix Halo, run inference on either machine.

**Expect Blackwell-class hardware to still fine-tune faster.** One head-to-head (the same QLoRA job, same resulting model quality, run on both a Strix Halo box and an NVIDIA DGX Spark) measured the Spark finishing in roughly a third of the wall-clock time — a run that takes one night here is closer to a long weekend there. That's worth knowing if you fine-tune routinely, but for occasional QLoRA runs "takes longer" is the accurate framing, not "doesn't work."

## Combining with a Second Machine (e.g. a Mac Mini)

A 16GB Mac Mini M4 and this 128GB Strix Halo box are a genuinely useful pair, but not because you literally glue their memory together into one giant pool — a 16GB contribution is a rounding error next to 128GB, and (as [Option 3](#option-3-model-sharding-across-both-machines-llamacpp-rpc) below explains) combining them that way makes everything run at the speed of your _network link_, not your fastest machine. The two setups that are actually worth doing are running them as **two independent lanes** (more throughput) or **two asymmetric roles** (small/fast + large/capable). Both are things you can wire into the harnesses in [CLI.md](./CLI.md) today with zero extra tooling.

**For the Mac Mini's own setup** — installing MLX, sizing its GPU memory ceiling, model recommendations for 16GB, and exposing it to the network — see the dedicated [MAC-MINI-M4.md](./MAC-MINI-M4.md). The rest of this section covers how the two machines fit together; that document covers the Mac side in the same depth this one covers Strix Halo.

**Adding a third, weaker machine to the mix** (e.g. an older Nvidia laptop) — see [ORCHESTRATION.md](./ORCHESTRATION.md), which extends the three options below to a three-machine fleet and covers wiring all of them into Hermes Agent and DeepSeek Harness at once.

### How Many Agents Fit on This Box Alone First

Before reaching for a second machine, know what running more agents costs you on this one. Multi-slot engines scale aggregate throughput sub-linearly as concurrent agents increase, and per-agent speed drops faster here than on NVFP4-class hardware: one comparison measured 8 concurrent agents finishing a job in roughly double the wall-clock time of an NVIDIA DGX Spark doing the same, with each Strix Halo agent individually writing at under half the speed it got running alone.

[faf's](#faf-on-gfx1151-strix-halo) own published multi-slot numbers on this chip class make the shape concrete (Qwen4-35B-A3B, `BF16` KV, `T=0.6`, aggregate decode tok/s): **~119** solo → **~157** at 2 slots → **~242** at 8 slots → **~339** at 16 slots. That's roughly 2x total throughput by 8 concurrent agents, which sounds good until you divide it back out — each of those 8 agents is individually getting ~30 tok/s, about a quarter of the solo speed. If you're running one or two agents, none of this matters much. If you want four to eight going all day, budget for that per-agent slowdown rather than assuming throughput scales for free, and see [Option 1](#option-1-more-agents-no-extra-tooling-recommended-starting-point) below before assuming the fix is a fancier multi-slot engine rather than a second box.

### Option 1: More Agents, No Extra Tooling (Recommended Starting Point)

If what you actually want is "more machines for the agents to run on," you already have that the moment both boxes are each running their own model server:

- **Strix Halo:** `llama-server` (from [Building llama.cpp for gfx1151](#building-llamacpp-for-gfx1151) above) or Ollama, serving on `0.0.0.0:8080` or `0.0.0.0:11434`.
- **Mac Mini:** MLX (see [RUNTIMES.md — MLX Installation](./RUNTIMES.md#mlx-installation-macos-only)) or Ollama, serving locally or on `0.0.0.0` on its own port.

Point two _separate_ instances of any harness from [CLI.md](./CLI.md) at the two endpoints (e.g. `OPENAI_API_BASE=http://<strix-halo-ip>:8080/v1` in one terminal/session, `OPENAI_API_BASE=http://<mac-mini-ip>:1234/v1` — or just `localhost` if you're running the harness on the Mac itself — in another), and you have two fully independent agents working on two different tasks/repos/branches concurrently. No distributed-inference tooling, no shared cluster to keep in sync, no single point of failure — just two ordinary local-LLM setups your agents happen to be pointed at. This is the highest-value, lowest-effort answer to "get more machines for the agents to run on."

### Option 2: Asymmetric Task Routing (Small Model on the Mac, Big Model on Strix Halo)

For "use a smaller LLM on the Mac for some processing and the Strix Halo for the other" specifically: the Mac Mini's 16GB comfortably handles a fast ~7-9B model via MLX (Qwen3.5-9B-class is a commonly recommended fit — see [RUNTIMES.md — Running Models (MLX)](./RUNTIMES.md#running-models-mlx)), while Strix Halo runs whatever large model you picked from the table above. Rather than manually switching endpoints, register **both as named providers in the same harness config** and let the harness (or you, per task) pick which one handles what — this is exactly the multi-provider pattern already documented for several harnesses in [CLI.md](./CLI.md):

```yaml
# Oh My Pi example (~/.omp/agent/models.yml) — see CLI.md's Oh My Pi CLI section
providers:
  mac-fast:
    baseUrl: http://<mac-mini-ip>:8080/v1 # mlx_lm.server on the Mac
    api: openai-completions
    apiKey: dummy
    models:
      - id: qwen3.5-9b

  strix-heavy:
    baseUrl: http://localhost:8080/v1 # llama-server on Strix Halo itself
    api: openai-completions
    apiKey: dummy
    models:
      - id: qwen3.8-27b
```

The same pattern applies to [Kilo Code](./CLI.md#using-kilo-code-with-local-llms-via-lm-studio-and-ollama), [Pi Agent](./CLI.md#using-pi-agent-with-local-llms-via-lm-studio-and-ollama), [Hermes Agent](./CLI.md#using-hermes-agent-with-local-llms-via-lm-studio), [Kimi Code](./CLI.md#using-kimi-code-with-local-llms-via-lm-studio), and [DeepSeek Harness](./CLI.md#using-deepseek-harness-with-local-llms-via-lm-studio) — every one of those already supports multiple named custom providers, so "small model for quick edits/planning, big model for the hard reasoning step" is a config choice, not new infrastructure. Which task goes where is then either a manual `/model` switch, or — for harnesses with an architect/planner + editor split (Aider's `--architect`, Claude Code subagents, Hermes Agent's multi-agent orchestration) — an automatic routing decision the harness already makes for you.

### Option 3: Model Sharding Across Both Machines (llama.cpp RPC)

If you specifically want to pool memory across both machines to run _one_ model too big for 128GB alone (rare, but real for some MoE flagships), two tools can theoretically do this — but only one is actually ready today:

- **EXO** (already covered in [RUNTIMES.md — EXO Installation](./RUNTIMES.md#exo-installation)) is built exactly for this and would be the more elegant choice — _except_ its Linux backend is still CPU-only as of this writing (no ROCm/Vulkan support upstream; [tracking issue](https://github.com/exo-explore/exo/issues/434)). Combining a Mac (Metal, fast) with a Strix Halo node running EXO on CPU alone would bottleneck badly and waste the iGPU entirely. Don't use EXO for this pairing yet.
- **llama.cpp's RPC backend** is mature, ROCm-compatible, and the practical choice today. It treats a remote machine as just another device you hand a slice of layers to.

**On the Strix Halo box** (build with `-DGGML_RPC=ON` added to the [existing build command](#building-llamacpp-for-gfx1151)):

```bash
cmake -B build -G Ninja \
  -DGGML_HIP=ON -DAMDGPU_TARGETS=gfx1151 -DGGML_RPC=ON \
  -DCMAKE_BUILD_TYPE=Release -DGGML_HIP_ROCWMMA_FATTN=ON -DLLAMA_CURL=ON
cmake --build build -j --target llama-server rpc-server
```

**On the Mac Mini** (needs the _identical_ llama.cpp version/tag — mismatched builds hang at the handshake):

```bash
xcode-select --install
brew install cmake
git clone https://github.com/ggml-org/llama.cpp && cd llama.cpp
git checkout <same-tag-as-strix-halo>
cmake -B build -DGGML_RPC=ON -DGGML_METAL=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build --target rpc-server -j
```

Then start the Mac as an RPC worker (16GB machine, so advertise conservatively):

```bash
./build/bin/rpc-server -H 0.0.0.0 -p 50052 -m 12000
```

And drive it from Strix Halo as the primary node:

```bash
./build/bin/llama-server \
  -m /path/to/model-too-big-for-128GB-alone.gguf \
  --rpc <mac-mini-ip>:50052 \
  -ngl 99 --tensor-split 90,12 \
  --host 0.0.0.0 --port 8080
```

`--tensor-split 90,12` weights the layer split roughly by each machine's free memory (adjust to taste — it does not need to be exact).

**Before you do this, know the tradeoffs:**

- **`rpc-server` has no authentication.** Only run this on a trusted private network, or tunnel it over Tailscale/WireGuard.
- **Network quality dominates.** Under ~5ms latency on wired gigabit, overhead is barely noticeable; WiFi has been measured dropping throughput from ~20 tok/s to ~2 tok/s on the same setup. Use Ethernet.
- **RPC turns "can't run this at all" into "can run this, slowly"** — it does not turn slow into fast, and generation speed bottlenecks at the slowest link in the chain. Given Strix Halo alone already covers most models worth running locally (see the table above), reach for this only when you have a specific model that genuinely doesn't fit in 128GB — for everyday use, [Option 1](#option-1-more-agents-no-extra-tooling-recommended-starting-point) or [Option 2](#option-2-asymmetric-task-routing-small-model-on-the-mac-big-model-on-strix-halo) will serve you better.

## vLLM on ROCm (for Concurrent/Throughput Workloads)

llama.cpp is the right tool for a single interactive session. Once you want to serve multiple concurrent requests efficiently, vLLM is the better engine — and current ROCm support for gfx1151 in vLLM is newer/less stable than llama.cpp's, so the practical path is a prebuilt container rather than fighting the host package manager:

```bash
# Requires podman + toolbox
sudo apt install git podman toolbox   # or: sudo dnf install git toolbox

git clone https://github.com/kyuz0/amd-strix-halo-vllm-toolboxes.git
cd amd-strix-halo-vllm-toolboxes/
./refresh_toolbox.sh

toolbox enter vllm
```

Before entering the toolbox, add the GRUB parameters from [Sizing the GTT Aperture](#sizing-the-gtt-aperture-for-128gb) above if you haven't already — vLLM needs the larger GTT aperture exposed the same way llama.cpp does.

```bash
vllm serve Qwen/Qwen3.6-35B-A3B \
  --host 0.0.0.0 --port 8000 \
  --tensor-parallel-size 1 \
  --max-num-seqs 1 \
  --max-model-len 32768 \
  --gpu-memory-utilization 0.90 \
  --dtype auto \
  --trust-remote-code \
  --attention-backend TRITON_ATTN
```

Notes:

- `--gpu-memory-utilization 0.90` — a bit more conservative than the container's own default (0.95); this matches the 128GB reference systems these container images were built against, so 0.95 is also fine to try once you've confirmed stability at 0.90.
- First request after starting the server is slow (Triton kernel compilation); subsequent requests use the cache at `~/.cache/vllm/`.
- This exposes the same OpenAI-compatible `/v1/chat/completions` API as everything else in [RUNTIMES.md](./RUNTIMES.md) — point any tool from [CLI.md](./CLI.md) at `http://localhost:8000/v1`.

## Strata on gfx1151 (Strix Halo)

[Strata](https://github.com/Niko1221/Strata) (see [RUNTIMES.md — Strata Installation](./RUNTIMES.md#strata-installation) for what it is and the generic install path) is a third MoE-tiering engine alongside llama.cpp and vLLM above, purpose-built for one model: [Qwen3.8-Flash-Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next) (125B total, 24,576 experts, 10 active per token). Unlike the generic Linux path in RUNTIMES.md, gfx1151 support is **source-build-only and marked experimental** by the project — but it is not a guess: Strata's own maintainers built and measured it on a Ryzen AI Max+ 395, 128GB box running Ubuntu 26.04 — the same model-class machine as this repo's BosGameM5, right down to the memory size.

**Status and detection.** From Strata 0.1.40, `setup.sh` recognizes an 8060S/8050S/8040S by PCI id (`1002:1586`) and exactly `gfx1151` — a Strix Point (gfx1150), Krackan (gfx1152), or Phoenix/Hawk Point (gfx1103) iGPU is correctly identified and **not** treated as this chip. On Linux, setup compiles for gfx1151 itself; the by-hand steps below are the same thing done manually. The Windows prebuilt zip has carried gfx1151 code since 0.1.40 but is untested there. Setup sizes the GPU's usable memory as the BIOS carve-out plus the GTT pool (per [Sizing the GTT Aperture for 128GB](#sizing-the-gtt-aperture-for-128gb) above) and recommends Unsloth's UD-IQ4_XS from about 80GB of memory — it changes no BIOS/kernel setting itself, so the GRUB/GTT work above is still a prerequisite, not something Strata handles for you.

**Unified-memory handling differs from a discrete AMD card:** `device_free_bytes()` — the figure `--expert-cache auto` sizes against — counts `MemAvailable` minus a 6GiB system reserve (`STRATA_UMA_HEADROOM_GIB` to change it) rather than only `MemFree`, specifically for integrated GPUs on Linux. For a model with a fixed RAM budget (UD-IQ4_XS, UD-Q4_K_XL), setup passes an explicit `--expert-cache N` (RAM minus 24GB minus the budget) instead of `auto` — `auto` alone caused a global OOM on a 128GB box with a desktop open (project issue #1715).

### Building It

```bash
# 1. ROCm 7.14.1 for gfx1151, from AMD's TheRock builds (no root needed)
mkdir -p ~/rocm && cd ~/rocm
curl -LO https://repo.amd.com/rocm/tarball-multi-arch/therock-dist-linux-gfx1151-7.14.1.tar.gz
mkdir install && tar -xzf therock-dist-linux-gfx1151-7.14.1.tar.gz -C install
export SDK=$HOME/rocm/install
export ROCM_PATH=$SDK HIP_PATH=$SDK HIP_PLATFORM=amd
export PATH=$SDK/bin:$SDK/lib/llvm/bin:$PATH
export LD_LIBRARY_PATH=$SDK/lib:$SDK/lib/rocm_sysdeps/lib:$SDK/lib/llvm/lib:${LD_LIBRARY_PATH:-}

# 2. The engine itself
git clone https://github.com/Niko1221/Strata.git && cd Strata
cmake -S . -B build-halo -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DSTRATA_ENABLE_HIP=ON -DSTRATA_ENABLE_CUDA=OFF -DSTRATA_PREFILL_MMQ=ON \
  -DCMAKE_HIP_ARCHITECTURES=gfx1151 \
  -DCMAKE_HIP_COMPILER=$SDK/lib/llvm/bin/clang++ -DCMAKE_HIP_COMPILER_ROCM_ROOT=$SDK \
  "-DCMAKE_PREFIX_PATH=$SDK;$SDK/lib/rocm_sysdeps;$SDK/lib/llvm" \
  "-DCMAKE_HIP_FLAGS=--rocm-path=$SDK --rocm-device-lib-path=$SDK/lib/llvm/amdgcn/bitcode"
cmake --build build-halo --target strata -j 8   # ~25 minutes the first time

# 3. The prompt-GEMM tuning table (without it, prompts fall back to plain hipBLAS and are slower)
export STRATA_HIPBLASLT_TUNING=$PWD/tools/hip/gfx1151-hipblaslt-100401.txt
```

Needs CMake 3.24+, Ninja, git, and a C++ host toolchain (`sudo apt install build-essential cmake ninja-build git`); your user needs `render`/`video` group membership for `/dev/kfd`, the same requirement [ROCm Installation](#rocm-installation) above already covers for llama.cpp. `gfx1151` is "unvalidated" in the build's own output (expect a warning, not an error). The tuning table is version-gated — it's accepted only when its header names the exact architecture and hipBLASLt version installed, and the engine says so at startup. Then run `strata` with the same arguments as on any other card — the model packs, `--serve`, and the settings in the project's `docs/DETAILS.md`.

### What's On by Default, and What Isn't

The engine ships a table of gfx1151-specific kernel switches (gated-delta-net lanes, WMMA attention/scorer kernels, packed decode layouts, a second HIP stream for the shared expert) that the maintainers verified are **byte-identical** to the portable path across 4K/32K/64K context and four model sizes — they change speed, not output. `STRATA_GFX1151_DEFAULTS=0` disables the whole table if you need to isolate a regression.

A second tier of switches (`STRATA_PF_FUSED=1`, `STRATA_PF_GEMM=1`, `STRATA_HC_UPMIX=1`, `STRATA_PA_FAST=1`, `STRATA_HIP_WMMA=1`, `STRATA_SELECT_WMMA=1`, `STRATA_HC_Q8=1`) is opt-in because it **does** round differently (a different summation order) — the maintainers' own measured first-token KL divergence against the default path was small (mean 0.003-0.009 across 12 natural-text prompts, same top-1 token in all 12) but it's a real tradeoff, not free. Their "fast configuration" turns all of them on; see the project's [`docs/STRIX_HALO.md`](https://github.com/Niko1221/Strata/blob/main/docs/STRIX_HALO.md) for the complete switch-by-switch breakdown and the exact numbers if you want to reproduce the KL check yourself before adopting it.

### Measured (Ryzen AI Max+ 395, 128GB, gfx1151)

With the full fast configuration plus `--spec 4 --mtp --lookup-chain 3 --mtp-q4 all --prefill 16384`, int8 KV cache, every expert resident in unified memory (no SSD streaming needed at this RAM size):

| Model      | Context | Prompt tok/s | Output tok/s |
| ---------- | ------- | ------------ | ------------ |
| UD-IQ4_XS  | 8K      | ~1,290       | ~53-54       |
| UD-IQ4_XS  | 128K    | ~1,300-1,320 | ~51-53       |
| UD-Q4_K_XL | 8K      | ~1,100-1,170 | ~50-53       |
| IQ3_S      | 8K      | ~1,240-1,280 | ~59-60       |
| IQ3_XXS    | 128K    | ~1,250       | ~50-51       |

These are the project's own interleaved A/B measurements (median of 3-4 runs per cell), not independently reproduced on this repo's own BosGameM5 — treat them as a strong prior for this hardware class, not a guarantee for this exact box, the same caution [ORCHESTRATION.md's troubleshooting section](./ORCHESTRATION.md#troubleshooting-and-gotchas) already applies to the GS63-specific numbers there. For context, these output rates are roughly **in line with `qwen3-coder-next`'s 42-50 tok/s** already measured on this box (see [ORCHESTRATION.md — Choosing the Model](./ORCHESTRATION.md#choosing-the-model-reading-the-prompt-is-the-bottleneck)) and well above the dense `qwen3.8-27b`'s ~16 tok/s — worth benchmarking directly against both before replacing either in the heavy-reasoning slot.

For more information, see [RUNTIMES.md — Strata Installation](./RUNTIMES.md#strata-installation) and the project's own [`docs/STRIX_HALO.md`](https://github.com/Niko1221/Strata/blob/main/docs/STRIX_HALO.md).

## hipEngine on gfx1151 (Strix Halo)

[hipEngine](https://github.com/shisa-ai/hipEngine) (see [RUNTIMES.md — hipEngine Installation](./RUNTIMES.md#hipengine-installation) for what it is and its AGPLv3 license) is a from-scratch ROCm engine, not a llama.cpp derivative — the author's own framing is closer to a hand-rolled engine than to this document's llama.cpp/vLLM/Strata trio above. Unlike Strata, there's no maintainer-run benchmark suite backing it; the only numbers below come from the author's own public devlog thread, on hardware in the same class as this repo's own box, not independently reproduced here.

**Status on this hardware specifically:** by the author's own admission (May 2026), it shipped with "almost no Strix Halo specific tuning" — most of the engine's tuning went into discrete RDNA3 cards (W7900, RX 7900 XTX, gfx1100) first, with gfx1151 work following afterward on the same devlog thread.

**Measured (Strix Halo, 512 prompt / 128 generated tokens, author-reported, July 2026):**

| Engine           | Prefill tok/s | Decode tok/s |
| ---------------- | ------------- | ------------ |
| hipEngine        | 1,140.1       | 66.8         |
| llama.cpp HIP    | 1,061.3       | 50.9         |
| llama.cpp Vulkan | 1,067.8       | 62.4         |

hipEngine leads both llama.cpp backends at this short context. That reverses at long context: at 128K tokens, llama.cpp's **Vulkan** backend decodes faster than hipEngine (34.9 vs 30.4 tok/s) — the same ROCm-vs-Vulkan crossover [ROCm vs Vulkan: Which Backend?](#rocm-vs-vulkan-which-backend) already flags for llama.cpp itself. hipEngine's own GGUF-loading path is also markedly slower on prefill (430.8 tok/s) than its native model format, so the numbers above assume that native format, not a GGUF you already have on disk.

A later devlog post (September 2026, hardware unspecified) shows hipEngine's continuous-batching path pulling ahead of llama.cpp Vulkan under concurrency on Qwen3.8-27B (50.6 vs 35.4 tok/s at 8 concurrent requests) — the one capability neither llama.cpp nor Strata offers on this hardware today, and the main reason to track this project rather than the raw single-stream numbers above.

**Take it as:** worth watching, not worth switching to yet. It's a single maintainer's spare-time project by the author's own description, model coverage is still narrow (Qwen 3.x family, Gemma 4 26B-A4B, plus speech/OCR models), and there's no independent verification of any number above. If concurrent multi-agent serving on this box ever becomes the bottleneck llama.cpp's single-session design can't solve, this is the project to re-check first — ahead of standing up [vLLM's newer-and-less-stable gfx1151 path](#vllm-on-rocm-for-concurrentthroughput-workloads), which hipEngine's own benchmarks suggest it may eventually beat on this specific hardware.

For more information, see [RUNTIMES.md — hipEngine Installation](./RUNTIMES.md#hipengine-installation) and the project's own [devlog thread](https://community.frame.work/t/hipengine-fast-native-qwen-3-6-inference-for-rdna3-including-strix-halo/82803).

## Magnitude on gfx1151 (Strix Halo)

[Magnitude](https://magnitude.dev/) (see [RUNTIMES.md — Magnitude Installation](./RUNTIMES.md#magnitude-installation) for what it is, the generic install path, and the OpenAI-/Anthropic-compatible API it exposes) is the odd one out in this section: unlike Strata and hipEngine above, there is **no gfx1151-specific build path or vendor benchmark to report here at all.** It's a Rust wrapper around llama.cpp that auto-detects your hardware and picks a model for you, rather than something you compile yourself — which is exactly why its behavior on this chip is harder to pin down than the other two.

**This is unconfirmed, not just undocumented.** RUNTIMES.md already flags this under [What's Unconfirmed](./RUNTIMES.md#whats-unconfirmed): Magnitude's own technical docs name "Metal or CUDA" as the detected acceleration backends, with no explicit mention of ROCm/gfx1151 at all. Since it builds on llama.cpp, it's plausible Magnitude falls back to llama.cpp's Vulkan path on this hardware — the same backend [ROCm vs Vulkan: Which Backend?](#rocm-vs-vulkan-which-backend) above already covers as a legitimate choice on Strix Halo — but nothing in the published docs confirms that, and it could just as easily mean CPU-only on AMD.

**What to actually do on this box:** install it per [RUNTIMES.md — Magnitude Installation](./RUNTIMES.md#magnitude-installation), then check, before trusting any model it hands you:

```bash
magnitude models status          # does it report GPU offload, or CPU?
magnitude catalog list           # does the catalog have anything compatible with gfx1151/128GB at all?
```

The GS63 finding already documented in RUNTIMES.md ([Confirmed on Real Hardware](./RUNTIMES.md#confirmed-on-real-hardware-discovery-doesnt-adopt-arbitrary-local-ggufs)) is a reason for extra caution here, not just on that box: Magnitude's catalog came back with **zero compatible models** on hardware below its targeted floor, and it did not adopt correctly-bridged GGUFs already sitting in the Hugging Face cache. Strix Halo's 128GB should clear whatever floor the catalog targets, but that's an assumption — confirm it with the two commands above on this hardware before relying on Magnitude as this box's server, rather than the hand-built [llama.cpp](#building-llamacpp-for-gfx1151)/[vLLM](#vllm-on-rocm-for-concurrentthroughput-workloads)/[Strata](#strata-on-gfx1151-strix-halo) setups already measured on it.

If `magnitude models status` does confirm GPU offload here, the main reason to prefer it over the hand-rolled setups above is the zero-config harness wiring — [Connecting to Harnesses (Magnitude)](./RUNTIMES.md#connecting-to-harnesses-magnitude) and the native Anthropic-compatible route mean [Claude CLI](./CLI.md#claude-cli) can point at it with no [LiteLLM proxy](./PROVIDERS.md#litellm) in front, at the cost of the control and measured performance this document's own llama.cpp/vLLM/Strata paths already give you on this exact chip.

For more information, see [RUNTIMES.md — Magnitude Installation](./RUNTIMES.md#magnitude-installation) and [magnitude.dev](https://magnitude.dev/).

## Gufo on gfx1151 (Strix Halo)

[Gufo](https://github.com/gufo-org/gufo) (MIT, cloned locally at `/com.github/gufo-org/gufo`) is a from-scratch engine (mostly Rust), not a llama.cpp wrapper, purpose-built for AMD Ryzen AI unified-memory machines — Strix Halo, Gorgon Halo, Strix Point, Gorgon Point, 32-192 GiB — with kernels it describes as tuned for RDNA 3.5. It borrows ideas (not code wholesale) from llama.cpp, vLLM, antirez's `ds4` (DeepSeek V4 MoE scheduling), [hipEngine above](#hipengine-on-gfx1151-strix-halo), and audio.cpp.

**The key differentiator versus everything else in this section: curated model classes with quality reports.** Rather than "load any GGUF," Gufo ships a fixed, hand-optimized model list (at the time of writing: Qwen3.8 Flash-Next, Qwen4 35B-A3B, Qwen3.8-27B, DeepSeek V4.1 Flash, NemoChonk Nano, Inkling 2 Mini, plus companion embedding/reranking/speech/image/video/music models), each checked token-by-token against an independent reference implementation — including verifying speculative decoding produces _exactly_ the greedy autoregressive output, not just "close." Memory classes map directly onto this box's unified-memory constraint: each class has at most two model "slots," sized to what fits at 32/64/96/128/192 GiB.

Quickstart (Podman container, from the project's own README):

```bash
mkdir -p ~/.local/share/gufo
gufo() {
  podman run --rm -it --network host \
    --userns=keep-id:uid=1000,gid=1000 --group-add keep-groups \
    --device /dev/kfd --device /dev/dri --device /dev/accel/accel0 \
    --ulimit memlock=-1 \
    -v ~/.local/share/gufo:/home/gufo/.local/share/gufo \
    ghcr.io/gufo-org/toolboxes/gufo-runtime:latest gufo "$@"
}
gufo serve llm --model qwen4-35b-a3b-q4 --served-model-name qwen
```

Serves an OpenAI-compatible `/v1/chat/completions` at `localhost:8080` — works with any OpenAI client, including Claude Code through the usual translation layer.

**Trade-off versus LM Studio:** you lose "download any GGUF off Hugging Face" — Mistral-Small-4-119B-2603, Kolibri-1, and other oddball/abliterated models already in this repo's collection aren't on Gufo's list, and adding one means writing or trusting an extension (`gufo extension install <name>`) rather than just pointing at a file. In exchange you get per-model correctness verification and RDNA-3.5-specific tuning neither LM Studio nor a stock llama.cpp build does for you. Best read as a second engine for the handful of "serious daily driver" models it does support — its list overlaps with `qwen4-35b-a3b` and `qwen3.8-27b` already recommended above — not a replacement for LM Studio's broader catalog. Not yet benchmarked against this repo's own LM Studio/Vulkan numbers on this exact box.

## faf on gfx1151 (Strix Halo)

[faf](https://github.com/Cheblan/faf) (AGPL-3.0, cloned locally at `/com.github/Cheblan/faf`) is a from-scratch C++/HIP engine aimed squarely at **multiple concurrent coding agents sharing one Strix Halo box** — the same niche hipEngine and vLLM target above, but like Gufo, through a small, curated model list rather than "load any GGUF."

```bash
(set -o pipefail && curl -fsSL https://raw.githubusercontent.com/Cheblan/faf/main/install.sh | bash)
sudo systemctl start faf-server   # plus faf-webui if you installed the Web UI
curl -sS http://127.0.0.1:5300/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"max_tokens":128,"messages":[{"role":"user","content":"How do I print the current Git branch?"}]}'
```

**Models:** `ThinkingCap Qwen4-35B-A3B` (Speedy, ~44.5 GiB, fits 64GB; Near-Native/Q8 ~56.3 GiB), `Mistral 5 Nano` (Speedy HT4 ~53.5 GiB, or a community HT3 pack that fits 64GB machines), and `ThinkingCap Qwen 3.8 Flash Next` (~114.7 GiB, needs the full 128GB) — each with a 1M-token context window (512K for Flash Next) split across up to 16 concurrent slots sharing a fixed KV pool.

**How it shares the GPU across agents:** it chunks prefill (8,192 tokens/chunk for Qwen, 16,384 for Mistral 5, dropping to 512 under contention) so one agent's giant prompt doesn't block everyone else, reuses KV state across turns via paged/RAM/NVMe snapshots (the prefix-caching mechanism [flagged above](#prefill-is-the-part-youll-actually-feel)), and uses speculative decoding. Its own published multi-slot numbers are the concrete data point behind [How Many Agents Fit on This Box Alone First](#how-many-agents-fit-on-this-box-alone-first) above.

**Versus a stock llama.cpp build:** one side-by-side in the sourced comparison video found faf roughly **2x faster** than llama.cpp on the same Qwen4 coding job on this class of hardware — a concrete reminder that engine choice, not just the chip, decides a large share of real-world throughput. Self-reported by the video's author, not independently reproduced on this repo's own box.

**Flags before exposing this beyond your own machine:** AGPL-3.0 (like hipEngine above — fine for local/personal use, relevant if you modify and serve it to others over a network), and the Web UI has **no password by default** — restrict it to trusted devices before starting `faf-webui`.

## Talus on gfx1151 (Strix Halo)

[Talus](https://github.com/nsbradley88/talus-public) (MIT, cloned locally at `/com.github/nsbradley88/talus-public`) is a Rust engine forked from [Strata](#strata-on-gfx1151-strix-halo) above — the Rust host/server is new, the HIP kernels are re-tuned specifically for gfx1151. Unlike faf and Gufo it serves **exactly one model at a time**, trading multi-slot concurrency for a narrower, more deeply tuned target.

**Models:** Qwen3.8-27B, Qwen3.8-Flash-Next, GLM-5.3-Flash, MiMo-V2.6-Flash, Laguna-S-2.1, Qwen4-35B-A3B, plus DeepSeek V4.1 Flash as a disk-streamed Preview — each ships its own speculative-decoding drafter (MTP heads, DFlash/DFlash2 drafters, or n-gram/prompt-lookup drafting, model-dependent). GLM-5.3-Flash and MiMo-V2.6-Flash need the GPU memory pool raised via the same kind of kernel parameter as [Sizing the GTT Aperture](#sizing-the-gtt-aperture-for-128gb) above — `talus setup` offers to change it, shows the diff, asks first, and never reboots on its own.

```bash
curl -fsSL https://raw.githubusercontent.com/nsbradley88/talus-public/main/install.sh | bash
# then: talus setup   (pick/download a model)  →  talus start / talus status
```

**Measured (project's own numbers, Framework Desktop, ~125-148W):** on Qwen3.8-27B, Talus reports beating both a patched llama.cpp build and Gufo on code/edit/prompt-processing throughput in its own published cross-engine table. Self-reported, not independently reproduced on this repo's own box, and measured against a specific Gufo/llama.cpp build and quant that may not match what you have installed — treat the comparison as directional, not a guarantee.

**Known issue worth knowing before you hit it:** Laguna-S-2.1 can lose track of content near an edited/regenerated point in conversations over ~2,600 tokens, with no error shown (fix lands in 2.1); MiMo-V2.6-Flash can't restore saved conversation slots. Track [nsbradley88/talus-public](https://github.com/nsbradley88/talus-public) issues #24/#25 if you hit either.

## llama-halo-hybrid (Strix Halo + Discrete GPU)

[llama-halo-hybrid](https://github.com/sixvolts/llama-halo-hybrid) (cloned locally at `/com.github/sixvolts/llama-halo-hybrid`) is a llama.cpp fork, not a new engine — it keeps upstream's models/tools/CLI and adds kernels and scheduling for splitting a large MoE model across **Strix Halo's iGPU plus an added discrete Radeon card** (PCIe riser, Oculink, or a USB4/Thunderbolt dock), putting the dense trunk, KV cache, and early-layer experts on the discrete card's VRAM and the rest of the experts in the APU's GTT. Its own ROCm/HIP build is what the project actually tests; Vulkan and CUDA backends still compile but are untested by the maintainer.

**The project's own advice, worth repeating verbatim:** its README opens with "if you are just using Strix Halo by itself, this is probably not the right tool. Check out Gufo... which looks very promising" — this fork only earns its complexity once a second GPU is actually added. Measured gains (author's numbers, not reproduced here) on Qwen3.8-Flash-Next / GLM-5.3-Flash with an added RDNA3/4 card: ~1.5-1.6x prefill and ~1.8x decode over APU-only, with long context costing almost nothing extra (63→62 tok/s at 20K). **APU-only** (no card), it reports being ahead of Gufo on decode but 30-42% behind Gufo on prefill, with the gap widening with context — i.e. even on this fork's own numbers, Gufo is the better APU-only choice, matching its own README's advice.

Build-from-source only — upstream llama.cpp's releases, Docker images, and llama.app don't carry these changes. See the project's own [cookbook](https://github.com/sixvolts/llama-halo-hybrid/blob/main/halo-cookbook/README.md) for the build, kernel/placement setup, and per-card launch lines (RDNA2/3/4 discrete cards and a two-box 100G-linked variant are all covered).

**Relevance to this box specifically:** BosGameM5 has no discrete GPU installed today, so this is "know it exists" rather than "use it now" — revisit if a discrete Radeon card (R9700, RX 7800 XT, RX 9070 XT, or similar) is ever added to this machine.

## Using the NPU (XDNA2)

Strix Halo's die also carries a **50 TOPS XDNA2 NPU**, entirely separate from the Radeon 8060S iGPU everything above this section targets. Working Linux LLM inference on it is genuinely new — the first end-to-end path shipped in **Lemonade 10.0, March 2026** — so treat this section as further ahead of the stability curve than anything else in this document.

**Set expectations correctly first:** the NPU does not make your main model faster. It's a separate, much smaller compute unit optimized for sustained low-power inference, not raw throughput — the iGPU remains the right tool for the [heavy models this document already recommends](#recommended-models-for-a-128gb-strix-halo). What the NPU is actually for is covered in [What the NPU Is Actually Good For Here](#what-the-npu-is-actually-good-for-here) below, and it's a smaller, more specific win than "faster chat."

### Requirements

- **Kernel 7.0+** with the in-tree `amdxdna` driver, or `amdxdna-dkms` as a backport on an older kernel. Check yours the same way as the GTT sizing section above: `uname -r`.
- **NPU firmware ≥ 1.1.0.0.** Verify with `cat /sys/bus/pci/drivers/amdxdna/*/fw_version` once the driver is loaded.
- **IOMMU enabled** — see the updated note in [BIOS Configuration](#bios-configuration) above. If you've followed this document's own GRUB line (`iommu=pt`), you already satisfy this; `amd_iommu=off` disables the NPU outright (and can break mobile suspend on hardware that has it), so that ~6% throughput bump isn't free if you want the NPU too.

### Installing FastFlowLM via Lemonade

[Lemonade](./RUNTIMES.md#lemonade-installation) (already covered in RUNTIMES.md) is the practical entry point — its NPU backend is powered by **FastFlowLM (`flm`)**. On Ubuntu:

```bash
sudo add-apt-repository ppa:lemonade-team/stable
sudo apt update
sudo apt install libxrt-npu2 amdxdna-dkms
sudo reboot

# Install the flm package (get the current .deb from the FastFlowLM/Lemonade releases)
sudo apt install ./<flm_package.deb>
```

Validate the driver and firmware:

```bash
flm validate
```

A working setup reports the device (`/dev/accel/accel0`) and firmware version directly. Then confirm Lemonade itself sees the NPU:

```bash
lemonade backends
```

Exact `flm`/`lemonade` model-pull commands and NPU-specific model naming are moving fast enough that they're not worth freezing into this document — check `flm --help` and `lemonade list` on your installed version rather than trusting a copy-pasted model name here.

### What the NPU Is Actually Good For Here

The one concrete capability worth calling out: FastFlowLM supports a **multi-instance mode**, running an LLM, audio transcription, and embeddings **concurrently on the NPU** — meaning those smaller, secondary workloads don't have to compete with your main model for the iGPU's memory bandwidth or compute at all. Concretely, that's a genuine alternative to [sending embeddings/STT work to the GS63](./ORCHESTRATION.md#the-more-realistic-role-embeddings-and-speech-to-text) in the three-machine setup — you can keep that work local to Strix Halo's NPU instead, with zero network hop, and leave the iGPU fully dedicated to the heavy model. Which is better depends on whether you'd rather spend a network round-trip or a slice of this one box's power budget — both are legitimate.

### Rougher, More Experimental Alternatives

Community projects exist below Lemonade/FastFlowLM's level of polish, in case you want to go further:

- A **llama.cpp fork with an XDNA2 NPU backend** offloads matrix-multiply operations to the NPU via XRT kernel dispatch, falling back to CPU for everything else — a genuinely different, non-mainline fork (same category of risk this document already flags for [ROCmFPX](#models-built-or-tuned-specifically-for-this-hardware): giving up the officially-maintained llama.cpp build, smaller community, no guarantee of staying current).
- A **from-scratch Rust inference engine using hand-written AIE kernels** (via the open MLIR-AIE/IRON stack) runs transformer and conv models on the NPU directly — the most "close to the metal" option, and correspondingly the least turnkey.

Both are worth knowing exist; neither is where to start if your goal is "get something working today" — that's Lemonade/FastFlowLM above.

## Troubleshooting and Gotchas

- **`rocm-smi` shows ~1 GiB VRAM and you're worried the setup is broken.** It isn't — see [The Unified Memory Model](#the-unified-memory-model-read-this-first). Check `/sys/module/ttm/parameters/pages_limit` instead (see [Sizing the GTT Aperture](#sizing-the-gtt-aperture-for-128gb) for the verification command).
- **BIOS shows a 96GB (or similar) "UMA Frame Buffer" option and you're not sure whether to use it.** Don't — see [BIOS Configuration](#bios-configuration). It's a static, Windows-oriented cap; the `ttm.pages_limit`/`ttm.page_pool_size` kernel parameters can exceed it and are the correct mechanism on Linux.
- **The box hangs/spins instead of erroring on an out-of-memory load.** This is a known Strix Halo/KFD-driver failure mode when the GTT aperture is exceeded — there's no graceful spillover. Use `--no-mmap`, pick a smaller quant or shorter context, and consider a cgroup memory budget if you're running multiple models.
- **Don't launch `llama-server`/`vllm serve` in a detached/backgrounded shell you then close.** Both guides sourced for this document explicitly warn this creates an orphaned process that still owns the port, GPU memory, and model state — use a proper systemd unit or a terminal multiplexer (tmux/screen) instead.
- **GPU resets on experimental backends.** If the GPU resets, find and kill the actual owning process before restarting anything else — check `ps -eo pid,ppid,lstart,cmd --forest`, `ss -ltnp`, and `journalctl -k --since '-15 minutes' | grep -iE 'amdgpu|reset|fault'`.
- **A newer ROCm point release "breaks" gfx1151.** Pin the version in [ROCm Installation](#rocm-installation) above; don't blanket-upgrade ROCm packages without checking gfx1151 support for the specific new version first.
- **Quantized V-cache (`--cache-type-v q8_0`) refuses to start.** It requires `--flash-attn on` — add it.
- **Considering a video-gen model (e.g. LTX-2.5) on this box.** Memory-wise it fits comfortably: LTX-2.5 is a 22B-parameter DiT plus a Gemma-4 12B text encoder, ~35GB at 8-bit, well inside 128GB with room to spare — unlike the Mac Mini, where it doesn't fit at all (see [MAC-MINI-M4.md's Troubleshooting](./MAC-MINI-M4.md#troubleshooting-and-gotchas)). What's genuinely unverified is **ROCm/gfx1151 maturity for this specific architecture** — this document's ROCm notes are all LLM-serving experience (llama.cpp, vLLM); a video DiT runs through ComfyUI/diffusers instead and exercises different kernels (3D convolutions, long-sequence attention over video latents) that may or may not be solid on gfx1151 yet. Treat this as an open question to check (ComfyUI + ROCm compatibility for LTX-2.5 specifically), not a confirmed-working setup, before investing time in it.
- **Tempted by [tandem.cpp](./RUNTIMES.md#tandemcpp-installation)'s VRAM-expert-cache trick for a huge MoE model?** Not ready for this box: its AMD path is HIP-only, tuned and tested on a discrete gfx1100 card (RX 7900 XTX), with no mention anywhere of gfx1151 or integrated/unified memory. [Colibri](./RUNTIMES.md#colibri-installation) (category 4 above) solves the same problem and already has a confirmed Vulkan path here.
- **Tempted by `ik_llama.cpp`'s reputation for MoE CPU/GPU offload?** Don't bother looking — its own README explicitly refuses ROCm, Vulkan, Metal, and pre-Turing Nvidia issues; only CPU and CUDA (Turing+) are supported. Nothing here runs on this box. [ROCmFPX](#models-built-or-tuned-specifically-for-this-hardware) and [Colibri](./RUNTIMES.md#colibri-installation) are the actual AMD equivalents for that use case.
- **Don't want to hand-build llama.cpp or vLLM from scratch?** [kyuz0/amd-strix-halo-toolboxes](https://github.com/kyuz0/amd-strix-halo-toolboxes) (~2k GitHub stars) packages ready-made Podman/Docker container images for both, tuned for gfx1151 specifically — a turnkey alternative to [Building llama.cpp for gfx1151](#building-llamacpp-for-gfx1151) and [vLLM on ROCm](#vllm-on-rocm-for-concurrentthroughput-workloads) above if you just want something running today, at the cost of the control those hand-built paths give you.

## Sources

- [lemonade-server.ai — Running LLMs on Linux with FastFlowLM](https://lemonade-server.ai/flm_npu_linux.html) — the Linux NPU install steps, kernel/firmware requirements, and the IOMMU requirement.
- [Hugging Face — `perplexity-ai` organization](https://huggingface.co/perplexity-ai), the model cards of [`pplx-embed-v2-late-9b`](https://huggingface.co/perplexity-ai/pplx-embed-v2-late-9b), [`pplx-decider-v1.1-27b`](https://huggingface.co/perplexity-ai/pplx-decider-v1.1-27b) and [`pplx-computer-qwen-3-8-27b-dflash2-gguf-20260826`](https://huggingface.co/perplexity-ai/pplx-computer-qwen-3-8-27b-dflash2-gguf-20260826), and Perplexity's blog post [_Multimodal embeddings beyond a single vector_](https://www.perplexity.ai/hub/blog/multimodal-embeddings-beyond-a-single-vector) — the [Perplexity's Open Models](#perplexitys-open-models) section (checked 2026-10-15).
- [Phoronix — Lemonade 10.0.1 Improves Setup Process for AMD Ryzen AI NPUs on Linux](https://www.phoronix.com/news/Lemonade-10.0.1) and [DeepWiki — lemonade-sdk NPU Support](https://deepwiki.com/lemonade-sdk/lemonade/7.4-npu-support) — Lemonade 10.0's March 2026 Linux NPU milestone and FastFlowLM's multi-instance (LLM + transcription + embeddings) mode.
- Linux kernel mailing list patches for `accel/amdxdna` carveout memory support — the IOMMU-off-disables-the-NPU behavior and the `iommu=pt` workaround.
- [BrandedTamarasu-glitch/OllamaAMDNPU](https://github.com/BrandedTamarasu-glitch/OllamaAMDNPU) and [atassis/xdna-engine](https://github.com/atassis/xdna-engine) — the community llama.cpp-fork and from-scratch Rust/MLIR-AIE alternatives mentioned as rougher options.
- [RepoCad — quantization deep-dive (YouTube)](https://www.youtube.com/watch?v=vW0KY_8z4q0&list=PLIVW7clnv28ov8Dg_4JKH0oXNRM5jwGI1&index=16) — the numeric-representation/algorithm/container/kernel framework and the KV-cache math in this document are drawn from and cross-checked against this video.
- [charlie12345/ROCmFPX](https://github.com/charlie12345/ROCmFPX) — the named project behind the ROCmFP4 llama.cpp fork in [Models Built or Tuned Specifically for This Hardware](#models-built-or-tuned-specifically-for-this-hardware), confirming gfx1151 as its primary tested target.
- [kingjones30/superroc](https://github.com/kingjones30/superroc) and [kingjones30/strix-halo-quant-lab](https://github.com/kingjones30/strix-halo-quant-lab) — the Super Roc engine and its companion model/benchmark repo, both self-reported and unverified independently.
- [shisa-ai/hipEngine devlog thread](https://community.frame.work/t/hipengine-fast-native-qwen-3-6-inference-for-rdna3-including-strix-halo/82803) — the author's own benchmark numbers used in [hipEngine on gfx1151 (Strix Halo)](#hipengine-on-gfx1151-strix-halo), not independently reproduced here.
- [ewhacc/tandem.cpp](https://github.com/ewhacc/tandem.cpp) and [ikawrakow/ik_llama.cpp](https://github.com/ikawrakow/ik_llama.cpp) — the two MoE-offload forks ruled out for this hardware in [Troubleshooting and Gotchas](#troubleshooting-and-gotchas) (AMD support untested past a discrete gfx1100 card, and no ROCm support at all, respectively).
- [JustVugg/colibri](https://github.com/JustVugg/colibri) — the disk-streaming MoE inference engine, model requirements table, and GPU backend support.
- [ggml-org/llama.cpp discussion #20856 — Known-Good Strix Halo ROCm + llama.cpp Stack](https://github.com/ggml-org/llama.cpp/discussions/20856) — `GGML_HIP_NO_VMM`, `GGML_HIP_MMQ_MFMA`, and the `-dio` runtime flag.
- [amd/Qwen3.8-27B-Quark-AWQ-MXFP4](https://huggingface.co/amd/Qwen3.8-27B-Quark-AWQ-MXFP4) and other `amd/` org models on Hugging Face — AMD's own Quark-quantized MXFP4 checkpoints.
- [AMD ROCm Blogs — Introducing Instella-MoE](https://rocm.blogs.amd.com/artificial-intelligence/instella-moe/README.html) — AMD's from-scratch open MoE model, architecture, training hardware, and license.
- [kingjones777/Qwen3.8-27B-ROCmFP4-STRIX-MTP-GGUF](https://huggingface.co/kingjones777/Qwen3.8-27B-ROCmFP4-STRIX-MTP-GGUF) — community ROCmFP4 + MTP speculative decoding quant, benchmarked on Ryzen AI Max+ 395, including the ROCmFPX-fork requirement and the no-prompt-caching caveat.
- [Unsloth — Train & run models on AMD GPUs](https://unsloth.ai/docs/basics/amd) and [Unsloth Studio announcement (Substack)](https://unslothai.substack.com/p/introducing-unsloth-studio) — explicit Strix Halo/Ryzen AI Max training support, published performance numbers, and confirmation that Apple Silicon MLX training is not yet shipped.
- [soothill.io — llama.cpp: Vulkan vs ROCm on Strix Halo](https://www.soothill.io/blog/2026/08/03/llamacpp-vulkan-vs-rocm-strix-halo/) — the prefill-vs-decode backend comparison and per-model benchmark numbers.
- [Gygeek/Framework-strix-halo-llm-setup](https://github.com/Gygeek/Framework-strix-halo-llm-setup) — BIOS/kernel/ROCm/llama.cpp setup for a 128GB Strix Halo box.
- [LucRoot/Strix-Halo-Linux-Llama_cpp-ROCm](https://github.com/LucRoot/Strix-Halo-Linux-Llama_cpp-ROCm) — pinned ROCm version, build flags, multi-model systemd fleet, KV-cache sizing.
- [soothill.io — ROCm on Strix Halo: setup and recovery](https://www.soothill.io/blog/2026/08/03/rocm-on-strix-halo-without-folklore/) — unified-memory model explanation, service-ownership and GPU-reset gotchas.
- [kyuz0/amd-strix-halo-vllm-toolboxes](https://github.com/kyuz0/amd-strix-halo-vllm-toolboxes) and [blog.jreb.nl — vLLM on Ryzen AI Max+ 395](https://blog.jreb.nl/2026/04/16/setupv-llmamdryzen-aimax/) — vLLM-on-ROCm container setup.
- [Unsloth — Dynamic 3.0 GGUFs](https://unsloth.ai/docs/basics/dynamic-3.0-ggufs) and [Qwen3.8 — How to Run Locally](https://unsloth.ai/docs/models/qwen3.8) — dynamic quantization methodology and Qwen3.8-27B specifics.
- [PrismML — Bonsai 27B](https://prismml.com/news/bonsai-27b) — ternary/1-bit Qwen3.6-27B builds.
- [sharedllm.org — llama.cpp RPC backend: distributed inference across multiple machines](https://sharedllm.org/blog/llama-cpp-rpc-distributed-inference.html) and [Splitting Llama across two MacBook Pros with llama.cpp RPC](https://sharedllm.org/blog/llama-cpp-rpc-two-macs.html) — RPC backend setup, flags, and measured network-latency impact.
- [exo-explore/exo issue #434 — ROCm support planned](https://github.com/exo-explore/exo/issues/434) — current status of EXO's (lack of) Linux GPU backend.
- [AMD ROCm documentation — Strix Halo system optimization](https://rocm.docs.amd.com/en/docs-7.2.0/how-to/system-optimization/strixhalo.html) — AMD's own guidance on BIOS UMA sizing vs. `ttm.pages_limit`/`ttm.page_pool_size`, the `amd-ttm` helper, and minimum kernel version.
- [dev.webonomic.nl — Setting up unified memory for Strix Halo correctly on Ubuntu 25.04/25.10](https://dev.webonomic.nl/setting-up-unified-memory-for-strix-halo-correctly-on-ubuntu-25-04-or-25-10) — exact `ttm.pages_limit`/`ttm.page_pool_size` GRUB values and verification command.
- [BOSGAME — Mini PC VRAM: why the number looks wrong](https://www.bosgame.com/blogs/news/mini-pc-vram-why-the-number-looks-wrong) and [ServeTheHome — Bosgame M5 review](https://www.servethehome.com/bosgame-m5-amd-ryzen-ai-max-395-128gb-ai-desktop-review/) — BOSGAME M5's BIOS `UMA_SPECIFIED`/UMA Frame Buffer Size option and its 96GB ceiling on the 128GB configuration.
- [Cheblan/faf](https://github.com/Cheblan/faf) — the engine's own README and `docs/BENCHMARKS.md`, the source for [faf on gfx1151 (Strix Halo)](#faf-on-gfx1151-strix-halo) and the multi-slot concurrency numbers in [How Many Agents Fit on This Box Alone First](#how-many-agents-fit-on-this-box-alone-first); self-reported by the project, not independently reproduced here.
- [nsbradley88/talus-public](https://github.com/nsbradley88/talus-public) — the engine's own README, the source for [Talus on gfx1151 (Strix Halo)](#talus-on-gfx1151-strix-halo), including its self-reported cross-engine benchmark table; not independently reproduced here.
- [kyuz0/amd-strix-halo-toolboxes](https://github.com/kyuz0/amd-strix-halo-toolboxes) — ready-made llama.cpp/vLLM container toolboxes for gfx1151, flagged in [Troubleshooting and Gotchas](#troubleshooting-and-gotchas).
- A user-provided transcript of a YouTube hardware-comparison video (a Bosgame M5 — this document's own box — versus an NVIDIA DGX Spark, checked 2027-01-02) — the source for [Prefill Is the Part You'll Actually Feel](#prefill-is-the-part-youll-actually-feel), [How Many Agents Fit on This Box Alone First](#how-many-agents-fit-on-this-box-alone-first)'s cross-hardware comparison, the faf-vs-llama.cpp anecdote, the fine-tuning speed comparison in [Fine-Tuning with Unsloth](#fine-tuning-with-unsloth), the [pricing note](#a-note-on-pricing-checked-2027-01-02), and the faf/Talus project names themselves; none of its specific numbers were independently reproduced on this repo's own box.

This document was assembled from the above sources; none of it was independently benchmarked on the author's own hardware — treat the specific numbers (throughput, exact GTT sizing) as a well-sourced starting point to verify on your own box, not a guarantee.
