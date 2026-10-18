# Strix Halo + ROCm: 128GB Unified Memory LLM Setup

<!-- TOC -->
* [Strix Halo + ROCm: 128GB Unified Memory LLM Setup](#strix-halo--rocm-128gb-unified-memory-llm-setup)
  * [The Unified Memory Model (Read This First)](#the-unified-memory-model-read-this-first)
  * [BIOS Configuration](#bios-configuration)
  * [Kernel / GRUB Configuration](#kernel--grub-configuration)
    * [Sizing the GTT Aperture for 128GB](#sizing-the-gtt-aperture-for-128gb)
  * [ROCm Installation](#rocm-installation)
    * [Verifying the GPU Is Visible](#verifying-the-gpu-is-visible)
  * [Building llama.cpp for gfx1151](#building-llamacpp-for-gfx1151)
  * [Running a Model](#running-a-model)
  * [ROCm vs Vulkan: Which Backend?](#rocm-vs-vulkan-which-backend)
  * [Quantization Strategy: Why "4-bit" Isn't One Thing](#quantization-strategy-why-4-bit-isnt-one-thing)
    * [Four Concepts That Get Mixed Up](#four-concepts-that-get-mixed-up)
    * [KV Cache Math on Hybrid-Attention Models](#kv-cache-math-on-hybrid-attention-models)
    * [What Actually Works on Strix Halo (and What Doesn't)](#what-actually-works-on-strix-halo-and-what-doesnt)
    * [Dynamic GGUF: the Right Default Here](#dynamic-gguf-the-right-default-here)
  * [Recommended Models for a 128GB Strix Halo](#recommended-models-for-a-128gb-strix-halo)
  * [Models Built or Tuned Specifically for This Hardware](#models-built-or-tuned-specifically-for-this-hardware)
  * [Perplexity's Open Models](#perplexitys-open-models)
  * [Fine-Tuning with Unsloth](#fine-tuning-with-unsloth)
  * [Combining with a Second Machine (e.g. a Mac Mini)](#combining-with-a-second-machine-eg-a-mac-mini)
    * [Option 1: More Agents, No Extra Tooling (Recommended Starting Point)](#option-1-more-agents-no-extra-tooling-recommended-starting-point)
    * [Option 2: Asymmetric Task Routing (Small Model on the Mac, Big Model on Strix Halo)](#option-2-asymmetric-task-routing-small-model-on-the-mac-big-model-on-strix-halo)
    * [Option 3: Model Sharding Across Both Machines (llama.cpp RPC)](#option-3-model-sharding-across-both-machines-llamacpp-rpc)
  * [vLLM on ROCm (for Concurrent/Throughput Workloads)](#vllm-on-rocm-for-concurrentthroughput-workloads)
  * [Strata on gfx1151 (Strix Halo)](#strata-on-gfx1151-strix-halo)
    * [Building It](#building-it)
    * [What's On by Default, and What Isn't](#whats-on-by-default-and-what-isnt)
    * [Measured (Ryzen AI Max+ 395, 128GB, gfx1151)](#measured-ryzen-ai-max-395-128gb-gfx1151)
  * [Using the NPU (XDNA2)](#using-the-npu-xdna2)
    * [Requirements](#requirements)
    * [Installing FastFlowLM via Lemonade](#installing-fastflowlm-via-lemonade)
    * [What the NPU Is Actually Good For Here](#what-the-npu-is-actually-good-for-here)
    * [Rougher, More Experimental Alternatives](#rougher-more-experimental-alternatives)
  * [Troubleshooting and Gotchas](#troubleshooting-and-gotchas)
  * [Sources](#sources)
<!-- TOC -->

This is a hardware-specific companion to [RUNTIMES.md](./RUNTIMES.md) — that document covers local LLM runtimes in general (LM Studio, Ollama, MLX, EXO, Lemonade, Unsloth Studio, llama.cpp, vLLM); this one is about getting the most out of an **AMD Ryzen AI Max+ 300-series ("Strix Halo") APU with 128GB of unified LPDDR5X memory** (this repo's own BosGameM5 box), on Linux, via ROCm — plus how to put a second machine (e.g. a 16GB Mac Mini M4) to work alongside it.

## The Unified Memory Model (Read This First)

Strix Halo has no discrete VRAM. The Radeon 8060S iGPU (gfx1151, RDNA 3.5, 40 compute units) shares the same LPDDR5X pool as the CPU. Linux will often report something absurd like **1 GiB of "VRAM"** — that is *not* your ceiling. That 1 GiB is a small BIOS-carved framebuffer; the GPU actually reaches the rest of system memory through a much larger **GTT/TTM aperture**, sized by kernel boot parameters, not the BIOS framebuffer setting. Don't panic at `rocm-smi` showing 1 GiB — check the GTT limit instead.

This matters because it's the whole reason "how much VRAM do I have" is a *kernel config* question on this hardware, not a hardware spec question — and it's the first thing every setup guide gets wrong if you skip it.

## BIOS Configuration

1. **UMA/Graphics memory allocation:** set to **512MB, or `Auto`** — not the vendor's larger fixed options.

   Many Strix Halo boards, including BOSGAME's M5, expose this as **Advanced → GFX Configuration → iGPU Configuration → UMA_SPECIFIED**, which then unlocks a **UMA Frame Buffer Size** slider — on a 128GB board this typically tops out at **96GB**. That 96GB ceiling is a *fixed, static* carve-out aimed at Windows (where AMD Adrenalin's own "Variable Graphics Memory" slider works the same way, also capped around 96GB on this class of hardware) — it permanently reserves that much RAM for the GPU whether you're using it or not, and 96GB is the hard maximum the BIOS will ever hand out, full stop.

   **On Linux this setting works against you.** Leave `UMA_SPECIFIED` off entirely (back to `Auto`, or the smallest explicit option if `Auto` isn't offered) and let the kernel's TTM/GTT mechanism do the real allocation instead, in [Kernel / GRUB Configuration](#kernel--grub-configuration) below — it can exceed the BIOS's 96GB ceiling (up to ~124GB is realistic, see the sizing table below), costs nothing when idle since it's demand-mapped rather than permanently reserved, and — per AMD's own ROCm docs — carries no performance penalty versus a BIOS-reserved framebuffer, because it's all the same physical LPDDR5X either way.
2. **IOMMU:** leave enabled unless you have a specific reason not to. Fully disabling it (`amd_iommu=off`) is reported to give a small (~6%) throughput bump on some setups, but it also disables IOMMU-based isolation **and the NPU** — the `amdxdna` driver refuses to initialize without IOMMU (it needs carveout memory that only exists when IOMMU is on), so `amd_iommu=off` and [using the NPU](#using-the-npu-xdna2) below are mutually exclusive. A middle ground some ROCm/vLLM setups use instead is **IOMMU passthrough** (`iommu=pt`, set at the kernel/GRUB level below) — keeps IOMMU nominally on (so the NPU still works) while avoiding most of the translation overhead. This is also what the GRUB line in [Kernel / GRUB Configuration](#kernel--grub-configuration) below already uses, so if you've followed this document's own setup, the NPU's IOMMU requirement is already satisfied. Pick disable-entirely only if this box is a dedicated inference appliance you don't otherwise care about isolating — and don't plan to use the NPU.
3. **TDP / power mode:** optional — some guides bump this to 85W for sustained inference throughput on APUs that ship with a lower default.

## Kernel / GRUB Configuration

**Yes, this is the "dynamic" part of the answer:** once the BIOS UMA setting is out of the way, how much memory the GPU can use becomes a Linux kernel parameter, changeable any time by editing GRUB and rebooting — no trip back into BIOS setup required, and no permanent commitment the way the BIOS slider is. It's not a *live/hot* change without a reboot (see the `amd-ttm` tool below for the closest thing to that), but it's a normal `reboot`, not a firmware reconfiguration.

You need a reasonably recent kernel — **6.18+ is recommended** for the current two-parameter approach below (older guides used `amdgpu.gttsize` alone; that parameter is now considered deprecated in favor of the `ttm.*` pair). Check yours:
```bash
uname -r
```

Edit `/etc/default/grub`:
```bash
sudo nano /etc/default/grub
```

Add (or extend) `GRUB_CMDLINE_LINUX_DEFAULT` — **both `ttm.pages_limit` and `ttm.page_pool_size` must be set to the same value**:
```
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
|------------------------------------------------|----------------|---------------|------------------------------------------|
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

Pin **ROCm 7.2.2** for llama.cpp — it's the version multiple independent Strix Halo build guides confirm has working gfx1151 device libraries. Newer official ROCm point releases have been reported to *drop* gfx1151 support in some intermediate builds, so don't blindly `apt upgrade` ROCm packages later without checking. Follow AMD's [ROCm install docs](https://rocm.docs.amd.com/projects/install-on-linux/en/latest/) for your distro to get it installed to `/opt/rocm-7.2.2`.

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
|--------------------------------------------------------------------------------|--------------|--------------------------------------|
| Prompt processing / prefill (long input: RAG, codebase context, summarization) | **ROCm/HIP** | ~20-48% faster                       |
| Token generation / decode (long output: chat, creative writing)                | **Vulkan**   | ~13-28% faster                       |

In other words: if your workload is "feed it a lot of context, get a short answer," ROCm wins. If it's "short prompt, long generated response," Vulkan wins. Coding agents tend to do a lot of both (large context ingestion *and* long generated diffs/explanations), so there's no universal answer — benchmark your actual workload if it matters to you, or just pick ROCm as the default this document builds around (since the rest of this guide, and [vLLM below](#vllm-on-rocm-for-concurrentthroughput-workloads), is ROCm-based) and reach for a Vulkan build if decode speed on long generations is your bottleneck.

**Building the Vulkan alternative** (much simpler — no ROCm dependency at all):
```bash
sudo apt install libvulkan-dev glslc

cmake -B build-vulkan -G Ninja -DGGML_VULKAN=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build-vulkan -j --target llama-server
```
Run it the same way as the HIP build (same `llama-server` flags); no `ROCM_HOME`/`HSA_OVERRIDE_GFX_VERSION` needed. Keep the two builds in separate directories (`build` vs `build-vulkan`) if you want both available.

## Quantization Strategy: Why "4-bit" Isn't One Thing

This section distills the technical substance of [a YouTube deep-dive on quantization](https://www.youtube.com/watch?v=vW0KY_8z4q0) (channel: RepoCad), cross-checked against independent sources — its core claims about Qwen3.8-27B's architecture and the Bonsai 27B ternary model both check out against current documentation, so the framework below is trustworthy, not just a transcript summary.

### Four Concepts That Get Mixed Up

A "4-bit quant" download can mean four different things, and mixing them up is why two files both labeled "4-bit" can have wildly different quality and speed:

1. **Numeric representation** — the actual data type: FP8, INT4, NVFP4, ternary, etc.
2. **Quantization algorithm** — the math used to decide how to round weights with minimal error: AWQ, GPTQ, importance-matrix (imatrix) calibration.
3. **Container format** — how it's packaged on disk: GGUF, EXL3, safetensors.
4. **Inference kernel** — the actual code executing the matmuls on *your* hardware: a ROCm/HIP kernel, a CUDA kernel, Metal.

**GGUF is a container, not a quantization method.** Two GGUF files can use completely different algorithms and bit depths per tensor. This is also why quantization *quality* is a representation+algorithm question, while quantization *speed* is a representation+hardware+kernel question — a format tuned for one architecture (Nvidia Blackwell's native FP4 tensor cores, Apple Silicon's affine 4-bit via MLX) tells you nothing about how it'll run on ROCm/gfx1151.

### KV Cache Math on Hybrid-Attention Models

Modern mid-size models (Qwen3.8-27B and similar) are **hybrid**: most layers use cheap linear attention (Gated DeltaNet — O(1) per token, no growing KV cache), while a minority of layers use full attention (which does need a KV cache that grows with context). For Qwen3.8-27B specifically: 64 total layers, only 16 use full gated attention, the remaining 48 use Gated DeltaNet.

For the full-attention layers, per-token KV cache size is:
```
layers × kv_heads × head_dim × 2 (K and V) × bytes_per_element
```
For Qwen3.8-27B's 16 full-attention layers (4 KV heads, head dim 256), that's `16 × 4 × 256 × 2 = 32,768` values/token — 64 KiB/token at 16-bit precision. That scales to:

| Context                  | KV cache @ FP16 | KV cache @ 8-bit | KV cache @ 4-bit |
|--------------------------|-----------------|------------------|------------------|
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
- **Calibrated INT4 (AWQ/GPTQ/AutoRound), served via vLLM** — this *does* work on ROCm, and is the right choice once you're serving concurrent requests rather than a single interactive session (see [vLLM on ROCm](#vllm-on-rocm-for-concurrentthroughput-workloads) below).
- **Bonsai 27B (ternary, ~1.71 bits/weight)** — a genuinely different category: it's a from-scratch low-bit *retraining* of Qwen3.6-27B by PrismML (not a post-training quant of Qwen3.8), using custom ternary kernels, at ~5.9GB. It recovers math ability well but shows a real drop in tool-calling and complex instruction-following — worth trying as a curiosity for a phone/tiny-footprint use case, not as your daily driver on a 128GB box that doesn't need to compress that hard.

### Dynamic GGUF: the Right Default Here

For llama.cpp on ROCm, **GGUF with per-layer ("dynamic") quantization is the correct default** — specifically Unsloth's Dynamic 3.0 recipes. Instead of applying one bit depth uniformly, it uses importance-matrix calibration (Unsloth's current sets run thousands of calibration chunks across agentic coding, chat, and multilingual text) to keep sensitive layers (attention projections, embeddings) at higher precision while compressing the bulk feed-forward matrices harder. The result is measurably better quality at the same file size than a naive uniform quant — Unsloth's own testing claims >10% better top-1% accuracy at matched size versus older uniform recipes.

Look for the `UD-` prefix on Hugging Face (e.g. `UD-Q4_K_XL`, `UD-Q4_K_M`, `UD-Q3_K_XL`) under the `unsloth/` org — these are exactly the [Recommended Models](./RUNTIMES.md#recommended-models-for-lm-studio) already called out elsewhere in this repo for LM Studio, and they work identically well through `llama-server` on ROCm.

## Recommended Models for a 128GB Strix Halo

This complements — and updates — the hardware-specific recommendations already in [RUNTIMES.md — Recommended Models from Claude](./RUNTIMES.md#recommended-models-from-claude), which targets this exact class of hardware (Ryzen AI Max 300-series / Radeon 8060S, 128GB). With the memory budget from [Sizing the GTT Aperture](#sizing-the-gtt-aperture-for-128gb) above (112-124GB usable), reasonable picks:

| Model                                                                          | Size on disk (approx.) | Notes                                                                                                                                                                                                      |
|--------------------------------------------------------------------------------|------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `unsloth/Qwen3.8-27B-GGUF` (`UD-Q6_K_XL` or `UD-Q8_K_XL`)                      | ~22-29 GB              | Hybrid attention, 262K native context — see the KV-cache math above. Huge headroom for context at this size on a 128GB box; a good default for interactive agent use.                                      |
| `unsloth/Qwen3-Coder-Next-GGUF` (`UD-Q8_K_XL`)                                 | ~85 GB                 | MoE (80B total, 3B active) — fast decode despite the large total size; comfortable fit at any GTT profile, still leaves real room for a long context.                                                      |
| `Qwen/Qwen3.6-35B-A3B` (MoE, 3B active)                                        | ~24 GB in BF16         | Good middle ground; also the model the vLLM/ROCm toolbox guide below defaults to.                                                                                                                          |
| GLM-4.5-Air (~106B, MoE)                                                       | Varies by quant        | Repeatedly recommended elsewhere in this repo as a strong "daily driver" for 96-128GB-class hardware; even more comfortable at 128GB.                                                                      |
| GPT-OSS-120B (`UD-` GGUF, MXFP4)                                               | ~65 GB                 | High-end pick; at 128GB there's real headroom left for context — check the actual file size against your chosen GTT profile before committing.                                                             |
| Qwen3-235B-A22B (MoE, 22B active) at a low-bit UD quant (~88 GB, `UD-Q2_K_XL`) | ~88 GB                 | Only realistically fits once you're past 96GB — the extra 32GB on this box specifically opens the door to this one. Tight on context at any GTT profile; use the "Dedicated" profile if you go this route. |

Always check the actual on-disk size and context-length trade-off for the *specific* quant file you pick against the KV-cache table above — "it downloaded" isn't the same as "it fits with the context length you actually need."

## Models Built or Tuned Specifically for This Hardware

Beyond generic Dynamic GGUF quants, four genuinely distinct categories of "AMD/Strix-Halo-specific" models and quants exist — ordered from safest/most official to most experimental:

**1. AMD's own Quark MXFP4 checkpoints** (the `amd/` organization on Hugging Face — Qwen3.8-27B, DeepSeek-R1, MiniMax-M2.1, and others), quantized with AMD's own [Quark](https://quark.docs.amd.com/) toolkit specifically for AMD hardware. On Strix Halo specifically: these run through llama.cpp's **Vulkan** backend (not the ROCm/HIP build this document centers on), and **not** through vLLM-ROCm — gfx1151 (RDNA 3.5) has no working MXFP4 kernel there yet, so vLLM falls back to CPU or refuses to compile. In one direct benchmark on this hardware, MXFP4 didn't clearly beat a standard Q4_K_M GGUF (54.5 vs 59.8 tok/s) — worth knowing exists, not an obvious upgrade over what's already in [Recommended Models](#recommended-models-for-a-128gb-strix-halo) above (which already includes an MXFP4 pick, GPT-OSS-120B).

**2. AMD's Instella-MoE** — a model AMD trained from scratch (not just quantized) on their own Instinct MI300X/MI325X hardware using ROCm, Primus, and Miles; 16B total / 2.8B active MoE, with weights, data mixtures, training configs, and inference code all published. The closest thing to a genuinely "AMD-native" model. Two caveats: it ships under a **Research RAIL license** (academic/non-commercial use only — fine to experiment with personally, not something to build a service around), and AMD hasn't published a GGUF or consumer-inference path for it — running it on this box today means converting/quantizing it yourself.

**3. Community "ROCmFP4" GGUF quants + speculative decoding, tuned specifically for gfx1151** — the most eye-catching numbers of the three. Repos like `kingjones777/Qwen3.8-27B-ROCmFP4-STRIX-MTP-GGUF` pair a ROCmFP4-quantized model with a small multi-token-prediction (MTP) draft model for speculative decoding, benchmarked at **30.30 tok/s decode versus ~10.70-13.46 tok/s for a standard Q4_K_M build** — tested on a Ryzen AI Max+ 395, this repo's own hardware. That's a real, substantial speedup, but it comes with two costs worth weighing honestly rather than just chasing the headline number:
- It requires a **non-mainline "ROCmFPX" fork** of llama.cpp — `ggml types 100-106` used by these files don't exist in upstream llama.cpp, which rejects them outright. That means giving up the officially-maintained build in [Building llama.cpp for gfx1151](#building-llamacpp-for-gfx1151) above, with the usual fork risks: it may lag upstream features, may not stay maintained, and has a much smaller community to troubleshoot with.
- **No prompt caching** — the fork forces full prompt reprocessing on every turn ("forcing full prompt re-processing due to lack of cache data" is the reported llama.cpp log line) because of how it handles this architecture's hybrid attention. For a single long generation that barely matters. For the **multi-turn, growing-context agentic workflows this whole document — and the CLI harnesses in [CLI.md](./CLI.md) — are built around**, reprocessing the entire conversation from scratch every turn is a real regression, not a footnote. Whether the decode-speed win is worth that trade-off depends entirely on your actual usage pattern: a single big one-shot generation, sure; a long agent session with growing context, probably not.

**4. A different axis entirely: [Colibri](./RUNTIMES.md#colibri-installation)**, not a Strix-Halo-tuned quant but a runtime that changes what "fits" even means here. Rather than choosing a smaller quant of a model that fits in 128GB, Colibri streams a Mixture-of-Experts model's inactive parameters from disk on demand, so models with total sizes far beyond 128GB (GLM-5.2/5.3 at 744B, Kimi K3 at 2.8T) run with as little as 16-25GB of RAM. On this box, 128GB of unified memory clears every model Colibri currently supports with room to spare — the actual constraint becomes NVMe disk space (GLM-5.2 alone is ~372GB on disk) and disk throughput, not RAM. AMD GPU acceleration is via Vulkan, same as category 3 above but without the fork/cache trade-offs — it's a separate engine, not a llama.cpp variant.

Treat categories 1, 2, and 4 as low-risk to try alongside your existing setup. Category 3 is a genuinely different (forked, cache-less) stack from everything else in this document — worth trying if raw decode speed on short, one-shot generations matters more to you than agentic multi-turn efficiency, but go in knowing the trade-off rather than discovering it mid-session.

## Perplexity's Open Models

Perplexity publishes open weights under [`perplexity-ai`](https://huggingface.co/perplexity-ai) on Hugging Face. Checked against the repositories and model cards on 2026-10-15; news reports about the October releases got several details wrong, so go by the cards.

**Recommended: the late-interaction embedding models.** This fills the gap in this setup: a strong retrieval model for RAG (see [ORCHESTRATION.md — Embeddings](./ORCHESTRATION.md#the-more-realistic-role-embeddings-and-speech-to-text)).

| Model | Size | What it's for |
|---|---|---|
| `perplexity-ai/pplx-embed-v2-late-9b` | 7.4B active, safetensors | Best quality. Multimodal: text, images and visual documents (PDF pages, slides). ViDoRe v3 nDCG@10: 65.2% (images), 64.7% (Markdown). MIT license. |
| `perplexity-ai/pplx-embed-v2-late-0.6b` | 340M active | Same family, much smaller: 62.3% / 61.2% on the same benchmark. Good enough for most text search, and cheap enough to run next to any main model. MIT. |
| `perplexity-ai/pplx-embed-v2-context-9b-preview` | 9B, preview | Context-aware variant, marked preview. MIT. |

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

Everything above this point is about *running* models. This box's ROCm setup and 128GB memory budget also make it a legitimately good machine for *training* — and [Unsloth](./RUNTIMES.md#fine-tuning-training--the-one-thing-this-tool-does-that-the-others-cant) is the tool for it, since none of the inference runtimes above (llama.cpp, Ollama, LM Studio, vLLM) can train at all.

**This is officially supported, not an experimental stretch:** Unsloth's own AMD documentation names "Strix Halo powered Ryzen AI Max systems" explicitly, with a published collaboration-with-AMD claim of up to 2x faster training and 70% less VRAM usage versus a naive baseline (benchmarked 1.39x faster / 1.33x less memory on a Llama-3.1-8B LoRA run, no accuracy loss). QLoRA, LoRA, and RL workflows are all covered. Install it the same way as [Unsloth Studio](./RUNTIMES.md#unsloth-studio-web-ui--server) or [Unsloth Core](./RUNTIMES.md#unsloth-core-python-library-for-fine-tuning) in RUNTIMES.md — the installer handles ROCm/PyTorch setup itself.

**What 128GB actually buys you here:** QLoRA fine-tuning is far cheaper than full fine-tuning (you're training small adapter weights against a frozen 4-bit base model, not updating every parameter), which is why people already routinely QLoRA a 30-34B model on a single 24GB Nvidia card. At 128GB unified memory, that headroom extends comfortably to the ~30B-class models this document already recommends for inference — [Qwen3-Coder-Next](#recommended-models-for-a-128gb-strix-halo) or Qwen3.8-27B among them — territory no consumer Nvidia card touches without offloading. The practical loop this enables: fine-tune a model on your own code/conventions/data, export straight to GGUF, and it drops into the exact same `llama-server`/UD-GGUF workflow documented above with zero new serving infrastructure.

**Not yet available for the Mac Mini side of this setup:** Unsloth's own docs are explicit that Apple Silicon (MLX) training is "coming soon," not shipped — today a Mac can only serve/chat with models via Unsloth Studio, not train them. That reinforces rather than complicates the split this document already recommends in [Combining with a Second Machine](#combining-with-a-second-machine-eg-a-mac-mini) below: train here on Strix Halo, run inference on either machine.

## Combining with a Second Machine (e.g. a Mac Mini)

A 16GB Mac Mini M4 and this 128GB Strix Halo box are a genuinely useful pair, but not because you literally glue their memory together into one giant pool — a 16GB contribution is a rounding error next to 128GB, and (as [Option 3](#option-3-model-sharding-across-both-machines-llamacpp-rpc) below explains) combining them that way makes everything run at the speed of your *network link*, not your fastest machine. The two setups that are actually worth doing are running them as **two independent lanes** (more throughput) or **two asymmetric roles** (small/fast + large/capable). Both are things you can wire into the harnesses in [CLI.md](./CLI.md) today with zero extra tooling.

**For the Mac Mini's own setup** — installing MLX, sizing its GPU memory ceiling, model recommendations for 16GB, and exposing it to the network — see the dedicated [MAC-MINI-M4.md](./MAC-MINI-M4.md). The rest of this section covers how the two machines fit together; that document covers the Mac side in the same depth this one covers Strix Halo.

**Adding a third, weaker machine to the mix** (e.g. an older Nvidia laptop) — see [ORCHESTRATION.md](./ORCHESTRATION.md), which extends the three options below to a three-machine fleet and covers wiring all of them into Hermes Agent and DeepSeek Harness at once.

### Option 1: More Agents, No Extra Tooling (Recommended Starting Point)

If what you actually want is "more machines for the agents to run on," you already have that the moment both boxes are each running their own model server:

- **Strix Halo:** `llama-server` (from [Building llama.cpp for gfx1151](#building-llamacpp-for-gfx1151) above) or Ollama, serving on `0.0.0.0:8080` or `0.0.0.0:11434`.
- **Mac Mini:** MLX (see [RUNTIMES.md — MLX Installation](./RUNTIMES.md#mlx-installation-macos-only)) or Ollama, serving locally or on `0.0.0.0` on its own port.

Point two *separate* instances of any harness from [CLI.md](./CLI.md) at the two endpoints (e.g. `OPENAI_API_BASE=http://<strix-halo-ip>:8080/v1` in one terminal/session, `OPENAI_API_BASE=http://<mac-mini-ip>:1234/v1` — or just `localhost` if you're running the harness on the Mac itself — in another), and you have two fully independent agents working on two different tasks/repos/branches concurrently. No distributed-inference tooling, no shared cluster to keep in sync, no single point of failure — just two ordinary local-LLM setups your agents happen to be pointed at. This is the highest-value, lowest-effort answer to "get more machines for the agents to run on."

### Option 2: Asymmetric Task Routing (Small Model on the Mac, Big Model on Strix Halo)

For "use a smaller LLM on the Mac for some processing and the Strix Halo for the other" specifically: the Mac Mini's 16GB comfortably handles a fast ~7-9B model via MLX (Qwen3.5-9B-class is a commonly recommended fit — see [RUNTIMES.md — Running Models (MLX)](./RUNTIMES.md#running-models-mlx)), while Strix Halo runs whatever large model you picked from the table above. Rather than manually switching endpoints, register **both as named providers in the same harness config** and let the harness (or you, per task) pick which one handles what — this is exactly the multi-provider pattern already documented for several harnesses in [CLI.md](./CLI.md):

```yaml
# Oh My Pi example (~/.omp/agent/models.yml) — see CLI.md's Oh My Pi CLI section
providers:
  mac-fast:
    baseUrl: http://<mac-mini-ip>:8080/v1   # mlx_lm.server on the Mac
    api: openai-completions
    apiKey: dummy
    models:
      - id: qwen3.5-9b

  strix-heavy:
    baseUrl: http://localhost:8080/v1        # llama-server on Strix Halo itself
    api: openai-completions
    apiKey: dummy
    models:
      - id: qwen3.8-27b
```
The same pattern applies to [Kilo Code](./CLI.md#using-kilo-code-with-local-llms-via-lm-studio-and-ollama), [Pi Agent](./CLI.md#using-pi-agent-with-local-llms-via-lm-studio-and-ollama), [Hermes Agent](./CLI.md#using-hermes-agent-with-local-llms-via-lm-studio), [Kimi Code](./CLI.md#using-kimi-code-with-local-llms-via-lm-studio), and [DeepSeek Harness](./CLI.md#using-deepseek-harness-with-local-llms-via-lm-studio) — every one of those already supports multiple named custom providers, so "small model for quick edits/planning, big model for the hard reasoning step" is a config choice, not new infrastructure. Which task goes where is then either a manual `/model` switch, or — for harnesses with an architect/planner + editor split (Aider's `--architect`, Claude Code subagents, Hermes Agent's multi-agent orchestration) — an automatic routing decision the harness already makes for you.

### Option 3: Model Sharding Across Both Machines (llama.cpp RPC)

If you specifically want to pool memory across both machines to run *one* model too big for 128GB alone (rare, but real for some MoE flagships), two tools can theoretically do this — but only one is actually ready today:

- **EXO** (already covered in [RUNTIMES.md — EXO Installation](./RUNTIMES.md#exo-installation)) is built exactly for this and would be the more elegant choice — *except* its Linux backend is still CPU-only as of this writing (no ROCm/Vulkan support upstream; [tracking issue](https://github.com/exo-explore/exo/issues/434)). Combining a Mac (Metal, fast) with a Strix Halo node running EXO on CPU alone would bottleneck badly and waste the iGPU entirely. Don't use EXO for this pairing yet.
- **llama.cpp's RPC backend** is mature, ROCm-compatible, and the practical choice today. It treats a remote machine as just another device you hand a slice of layers to.

**On the Strix Halo box** (build with `-DGGML_RPC=ON` added to the [existing build command](#building-llamacpp-for-gfx1151)):
```bash
cmake -B build -G Ninja \
  -DGGML_HIP=ON -DAMDGPU_TARGETS=gfx1151 -DGGML_RPC=ON \
  -DCMAKE_BUILD_TYPE=Release -DGGML_HIP_ROCWMMA_FATTN=ON -DLLAMA_CURL=ON
cmake --build build -j --target llama-server rpc-server
```

**On the Mac Mini** (needs the *identical* llama.cpp version/tag — mismatched builds hang at the handshake):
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

| Model | Context | Prompt tok/s | Output tok/s |
|---|---|---|---|
| UD-IQ4_XS | 8K | ~1,290 | ~53-54 |
| UD-IQ4_XS | 128K | ~1,300-1,320 | ~51-53 |
| UD-Q4_K_XL | 8K | ~1,100-1,170 | ~50-53 |
| IQ3_S | 8K | ~1,240-1,280 | ~59-60 |
| IQ3_XXS | 128K | ~1,250 | ~50-51 |

These are the project's own interleaved A/B measurements (median of 3-4 runs per cell), not independently reproduced on this repo's own BosGameM5 — treat them as a strong prior for this hardware class, not a guarantee for this exact box, the same caution [ORCHESTRATION.md's troubleshooting section](./ORCHESTRATION.md#troubleshooting-and-gotchas) already applies to the GS63-specific numbers there. For context, these output rates are roughly **in line with `qwen3-coder-next`'s 42-50 tok/s** already measured on this box (see [ORCHESTRATION.md — Choosing the Model](./ORCHESTRATION.md#choosing-the-model-reading-the-prompt-is-the-bottleneck)) and well above the dense `qwen3.8-27b`'s ~16 tok/s — worth benchmarking directly against both before replacing either in the heavy-reasoning slot.

For more information, see [RUNTIMES.md — Strata Installation](./RUNTIMES.md#strata-installation) and the project's own [`docs/STRIX_HALO.md`](https://github.com/Niko1221/Strata/blob/main/docs/STRIX_HALO.md).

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

- A **llama.cpp fork with an XDNA2 NPU backend** offloads matrix-multiply operations to the NPU via XRT kernel dispatch, falling back to CPU for everything else — a genuinely different, non-mainline fork (same category of risk this document already flags for the [community ROCmFP4 ggml fork](#models-built-or-tuned-specifically-for-this-hardware): giving up the officially-maintained llama.cpp build, smaller community, no guarantee of staying current).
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

## Sources

- [lemonade-server.ai — Running LLMs on Linux with FastFlowLM](https://lemonade-server.ai/flm_npu_linux.html) — the Linux NPU install steps, kernel/firmware requirements, and the IOMMU requirement.
- [Hugging Face — `perplexity-ai` organization](https://huggingface.co/perplexity-ai), the model cards of [`pplx-embed-v2-late-9b`](https://huggingface.co/perplexity-ai/pplx-embed-v2-late-9b), [`pplx-decider-v1.1-27b`](https://huggingface.co/perplexity-ai/pplx-decider-v1.1-27b) and [`pplx-computer-qwen-3-8-27b-dflash2-gguf-20260826`](https://huggingface.co/perplexity-ai/pplx-computer-qwen-3-8-27b-dflash2-gguf-20260826), and Perplexity's blog post [*Multimodal embeddings beyond a single vector*](https://www.perplexity.ai/hub/blog/multimodal-embeddings-beyond-a-single-vector) — the [Perplexity's Open Models](#perplexitys-open-models) section (checked 2026-10-15).
- [Phoronix — Lemonade 10.0.1 Improves Setup Process for AMD Ryzen AI NPUs on Linux](https://www.phoronix.com/news/Lemonade-10.0.1) and [DeepWiki — lemonade-sdk NPU Support](https://deepwiki.com/lemonade-sdk/lemonade/7.4-npu-support) — Lemonade 10.0's March 2026 Linux NPU milestone and FastFlowLM's multi-instance (LLM + transcription + embeddings) mode.
- Linux kernel mailing list patches for `accel/amdxdna` carveout memory support — the IOMMU-off-disables-the-NPU behavior and the `iommu=pt` workaround.
- [BrandedTamarasu-glitch/OllamaAMDNPU](https://github.com/BrandedTamarasu-glitch/OllamaAMDNPU) and [atassis/xdna-engine](https://github.com/atassis/xdna-engine) — the community llama.cpp-fork and from-scratch Rust/MLIR-AIE alternatives mentioned as rougher options.
- [RepoCad — quantization deep-dive (YouTube)](https://www.youtube.com/watch?v=vW0KY_8z4q0&list=PLIVW7clnv28ov8Dg_4JKH0oXNRM5jwGI1&index=16) — the numeric-representation/algorithm/container/kernel framework and the KV-cache math in this document are drawn from and cross-checked against this video.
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

This document was assembled from the above sources; none of it was independently benchmarked on the author's own hardware — treat the specific numbers (throughput, exact GTT sizing) as a well-sourced starting point to verify on your own box, not a guarantee.
