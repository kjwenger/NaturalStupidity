# Local LLM Runtimes

<!-- TOC -->

- [Local LLM Runtimes](#local-llm-runtimes)
  - [LM Studio Installation](#lm-studio-installation)
    - [macOS](#macos)
    - [macOS with Homebrew](#macos-with-homebrew)
    - [Linux](#linux)
    - [Linux with AppImage](#linux-with-appimage)
    - [Windows](#windows)
    - [Recommended Models for LM Studio](#recommended-models-for-lm-studio)
    - [Per-Model Claude Code Settings Files for LM Studio](#per-model-claude-code-settings-files-for-lm-studio)
    - [LM Studio's Persistent Per-Model Config File (Load-Time Overrides)](#lm-studios-persistent-per-model-config-file-load-time-overrides)
    - [Diagnosing and Patching a Broken Chat Template (Mistral-Small-4-119B-2603 Case Study)](#diagnosing-and-patching-a-broken-chat-template-mistral-small-4-119b-2603-case-study)
    - [LM Studio's ROCm Backend (Linux, gfx1151)](#lm-studios-rocm-backend-linux-gfx1151)
    - [Recommended Models from Gemini (as of 20206-02-10)](#recommended-models-from-gemini-as-of-20206-02-10)
    - [Recommended Models from Claude](#recommended-models-from-claude)
  - [Ollama Installation](#ollama-installation)
    - [macOS (Ollama)](#macos-ollama)
    - [macOS with Homebrew (Ollama)](#macos-with-homebrew-ollama)
    - [Linux (Ollama)](#linux-ollama)
    - [Windows (Ollama)](#windows-ollama)
    - [Docker (Ollama)](#docker-ollama)
    - [Pulling and Running Models (Ollama)](#pulling-and-running-models-ollama)
  - [MLX Installation (macOS Only)](#mlx-installation-macos-only)
    - [pip (MLX)](#pip-mlx)
    - [Homebrew (MLX)](#homebrew-mlx)
    - [Running Models (MLX)](#running-models-mlx)
    - [OpenAI-Compatible Server (MLX)](#openai-compatible-server-mlx)
  - [EXO Installation](#exo-installation)
    - [macOS (EXO)](#macos-exo)
    - [macOS App (EXO)](#macos-app-exo)
    - [Linux (EXO)](#linux-exo)
    - [Running Models (EXO)](#running-models-exo)
  - [Lemonade Installation](#lemonade-installation)
    - [Windows (Lemonade)](#windows-lemonade)
    - [Linux (Lemonade)](#linux-lemonade)
    - [macOS (Lemonade)](#macos-lemonade)
    - [Pulling and Running Models (Lemonade)](#pulling-and-running-models-lemonade)
    - [OpenAI-Compatible API (Lemonade)](#openai-compatible-api-lemonade)
  - [Unsloth Studio Installation](#unsloth-studio-installation)
    - [Unsloth Desktop (Native App)](#unsloth-desktop-native-app)
    - [Unsloth Studio (Web UI / Server)](#unsloth-studio-web-ui--server)
    - [Unsloth Core (Python Library, for Fine-Tuning)](#unsloth-core-python-library-for-fine-tuning)
    - [Running Models / OpenAI-Compatible API (Unsloth)](#running-models--openai-compatible-api-unsloth)
    - [Sharing Already-Downloaded LM Studio Models with Unsloth Studio](#sharing-already-downloaded-lm-studio-models-with-unsloth-studio)
    - [Fine-Tuning (Training) — the One Thing This Tool Does That the Others Can't](#fine-tuning-training--the-one-thing-this-tool-does-that-the-others-cant)
  - [llama.cpp Installation](#llamacpp-installation)
    - [macOS (llama.cpp)](#macos-llamacpp)
    - [Linux (llama.cpp)](#linux-llamacpp)
    - [Windows (llama.cpp)](#windows-llamacpp)
    - [Running a Model with llama-server](#running-a-model-with-llama-server)
  - [vLLM Installation](#vllm-installation)
    - [pip (vLLM)](#pip-vllm)
    - [Docker (vLLM)](#docker-vllm)
    - [Running Models / OpenAI-Compatible API (vLLM)](#running-models--openai-compatible-api-vllm)
  - [LiteRT Installation](#litert-installation)
    - [Installing LiteRT](#installing-litert)
    - [Importing and Running a Model](#importing-and-running-a-model)
    - [OpenAI-Compatible API (LiteRT)](#openai-compatible-api-litert)
  - [hipEngine Installation](#hipengine-installation)
  - [tandem.cpp Installation](#tandemcpp-installation)
  - [Colibri Installation](#colibri-installation)
    - [Downloading or Converting a Model](#downloading-or-converting-a-model)
    - [Running Models / OpenAI-Compatible API (Colibri)](#running-models--openai-compatible-api-colibri)
  - [FreeToken Installation](#freetoken-installation)
    - [Running Models / OpenAI-Compatible API (FreeToken)](#running-models--openai-compatible-api-freetoken)
  - [Strata Installation](#strata-installation)
    - [What Strata Needs](#what-strata-needs)
    - [Installing Strata](#installing-strata)
    - [Picking a Model Size (Strata)](#picking-a-model-size-strata)
    - [Running Models / OpenAI- and Anthropic-Compatible API (Strata)](#running-models--openai--and-anthropic-compatible-api-strata)
  - [Comparing Colibri, FreeToken, and Strata](#comparing-colibri-freetoken-and-strata)
  - [Magnitude Installation](#magnitude-installation)
  _ [Service Management (Magnitude)](#service-management-magnitude)
  _ [Models and Catalog (Magnitude)](#models-and-catalog-magnitude)
  _ [OpenAI- and Anthropic-Compatible API (Magnitude)](#openai--and-anthropic-compatible-api-magnitude)
  _ [Connecting to Harnesses (Magnitude)](#connecting-to-harnesses-magnitude)
  _ [Confirmed on Real Hardware: Discovery Doesn't Adopt Arbitrary Local GGUFs](#confirmed-on-real-hardware-discovery-doesnt-adopt-arbitrary-local-ggufs)
  _ [What's Unconfirmed](#whats-unconfirmed)
  <!-- TOC -->

## LM Studio Installation

LM Studio allows you to run Large Language Models locally on your machine. It provides an OpenAI-compatible API server that can be used with various AI CLI tools.

### macOS

Download the latest version from [lmstudio.ai/download](https://lmstudio.ai/download):

1. Download the `.dmg` file for macOS
2. Open the downloaded file
3. Drag LM Studio to your Applications folder
4. Launch LM Studio from Applications

### macOS with Homebrew

Install using Homebrew:

```bash
brew install --cask lm-studio
```

### Linux

Download the latest version from [lmstudio.ai/download](https://lmstudio.ai/download):

1. Download the `.deb` or `.rpm` package for your distribution
2. Install the package using your package manager

For Debian/Ubuntu:

```bash
sudo dpkg -i LM-Studio-*.deb
```

For Fedora/RHEL:

```bash
sudo rpm -i LM-Studio-*.rpm
```

### Linux with AppImage

Download and run the AppImage:

1. Download the `.AppImage` file from [lmstudio.ai/download](https://lmstudio.ai/download)
2. Make it executable:

   ```bash
   chmod +x LM-Studio-*.AppImage
   ```

3. Run the AppImage:

   ```bash
   ./LM-Studio-*.AppImage
   ```

### Windows

Download the latest version from [lmstudio.ai/download](https://lmstudio.ai/download):

1. Download the `.exe` installer for Windows
2. Run the installer
3. Follow the installation wizard
4. Launch LM Studio from the Start Menu

For more information, visit [LM Studio documentation](https://lmstudio.ai/docs/app/basics).

### Recommended Models for LM Studio

The following models are recommended for use with LM Studio and the AI CLI tools in this repository. Models marked with **Vision** include multimodal (image) capabilities via a mmproj projection file.

| Model                                                                                                                     | Parameters       | Quantization | Vision | Hugging Face                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------- | ---------------- | ------------ | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| [CodeLlama 70B Instruct](https://huggingface.co/TheBloke/CodeLlama-70B-Instruct-GGUF)                                     | 70B              | Q5_K_M       | No     | [TheBloke/CodeLlama-70B-Instruct-GGUF](https://huggingface.co/TheBloke/CodeLlama-70B-Instruct-GGUF)                                               |
| [DeepSeek R1 0528 Qwen3 8B](https://huggingface.co/lmstudio-community/DeepSeek-R1-0528-Qwen3-8B-GGUF)                     | 8B               | Q4_K_M       | No     | [lmstudio-community/DeepSeek-R1-0528-Qwen3-8B-GGUF](https://huggingface.co/lmstudio-community/DeepSeek-R1-0528-Qwen3-8B-GGUF)                     |
| [Devstral Small 2507](https://huggingface.co/lmstudio-community/Devstral-Small-2507-GGUF)                                 | 24B              | Q4_K_M       | Yes    | [lmstudio-community/Devstral-Small-2507-GGUF](https://huggingface.co/lmstudio-community/Devstral-Small-2507-GGUF)                                 |
| [Devstral Small 2507 (unsloth)](https://huggingface.co/unsloth/Devstral-Small-2507-GGUF)                                  | 24B              | UD-Q8_K_XL   | Yes    | [unsloth/Devstral-Small-2507-GGUF](https://huggingface.co/unsloth/Devstral-Small-2507-GGUF)                                                       |
| [Gemma 3 12B IT](https://huggingface.co/lmstudio-community/gemma-3-12b-it-GGUF)                                           | 12B              | Q4_K_M       | Yes    | [lmstudio-community/gemma-3-12b-it-GGUF](https://huggingface.co/lmstudio-community/gemma-3-12b-it-GGUF)                                           |
| [Gemma 3 27B IT QAT](https://huggingface.co/lmstudio-community/gemma-3-27B-it-qat-GGUF)                                   | 27B              | QAT-Q4_0     | Yes    | [lmstudio-community/gemma-3-27B-it-qat-GGUF](https://huggingface.co/lmstudio-community/gemma-3-27B-it-qat-GGUF)                                   |
| [GPT-OSS 20B](https://huggingface.co/unsloth/gpt-oss-20b-GGUF)                                                            | 20B              | F16          | No     | [unsloth/gpt-oss-20b-GGUF](https://huggingface.co/unsloth/gpt-oss-20b-GGUF)                                                                       |
| [GPT-OSS 120B](https://huggingface.co/lmstudio-community/gpt-oss-120b-GGUF)                                               | 120B             | MXFP4        | No     | [lmstudio-community/gpt-oss-120b-GGUF](https://huggingface.co/lmstudio-community/gpt-oss-120b-GGUF)                                               |
| [Llama 3.3 70B Instruct](https://huggingface.co/lmstudio-community/Llama-3.3-70B-Instruct-GGUF)                           | 70B              | Q3_K_L       | No     | [lmstudio-community/Llama-3.3-70B-Instruct-GGUF](https://huggingface.co/lmstudio-community/Llama-3.3-70B-Instruct-GGUF)                           |
| [Llama 4 Scout 17B 16E Instruct](https://huggingface.co/lmstudio-community/Llama-4-Scout-17B-16E-Instruct-GGUF)           | 17B (16 experts) | Q3_K_L       | Yes    | [lmstudio-community/Llama-4-Scout-17B-16E-Instruct-GGUF](https://huggingface.co/lmstudio-community/Llama-4-Scout-17B-16E-Instruct-GGUF)           |
| [Mistral Large Instruct 2411](https://huggingface.co/lmstudio-community/Mistral-Large-Instruct-2411-GGUF)                 | 123B             | Q4_K_M       | No     | [lmstudio-community/Mistral-Large-Instruct-2411-GGUF](https://huggingface.co/lmstudio-community/Mistral-Large-Instruct-2411-GGUF)                 |
| [Mistral Small 3.2 24B Instruct 2506](https://huggingface.co/lmstudio-community/Mistral-Small-3.2-24B-Instruct-2506-GGUF) | 24B              | Q4_K_M       | Yes    | [lmstudio-community/Mistral-Small-3.2-24B-Instruct-2506-GGUF](https://huggingface.co/lmstudio-community/Mistral-Small-3.2-24B-Instruct-2506-GGUF) |
| [Qwen 2.5 Coder 14B Instruct](https://huggingface.co/lmstudio-community/Qwen2.5-Coder-14B-Instruct-GGUF)                  | 14B              | Q4_K_M       | No     | [lmstudio-community/Qwen2.5-Coder-14B-Instruct-GGUF](https://huggingface.co/lmstudio-community/Qwen2.5-Coder-14B-Instruct-GGUF)                   |
| [Qwen 2.5 Coder 32B](https://huggingface.co/lmstudio-community/Qwen2.5-Coder-32B-GGUF)                                    | 32B              | Q4_K_M       | No     | [lmstudio-community/Qwen2.5-Coder-32B-GGUF](https://huggingface.co/lmstudio-community/Qwen2.5-Coder-32B-GGUF)                                     |
| [Qwen3 Coder 30B A3B Instruct](https://huggingface.co/unsloth/Qwen3-Coder-30B-A3B-Instruct-GGUF)                          | 30B (3B active)  | UD-Q8_K_XL   | No     | [unsloth/Qwen3-Coder-30B-A3B-Instruct-GGUF](https://huggingface.co/unsloth/Qwen3-Coder-30B-A3B-Instruct-GGUF)                                     |
| [QwQ 32B](https://huggingface.co/lmstudio-community/QwQ-32B-GGUF)                                                         | 32B              | Q4_K_M       | No     | [lmstudio-community/QwQ-32B-GGUF](https://huggingface.co/lmstudio-community/QwQ-32B-GGUF)                                                         |

**Notes:**

- Models with **Vision** capability include an `mmproj` projection file for processing images alongside text.
- **Q4_K_M** and **Q3_K_L** quantizations offer a good balance of quality and memory usage for consumer hardware.
- **F16** and **UD-Q8_K_XL** quantizations provide higher fidelity but require significantly more VRAM/RAM.
- **MXFP4** and **QAT** are specialized quantization formats optimized for specific hardware or quality targets.
- Multipart GGUF files (GPT-OSS 120B, Llama 4 Scout, Mistral Large) are automatically loaded together by LM Studio.
- The **Qwen3 Coder 30B A3B** is a mixture-of-experts model with only 3B parameters active per inference, making it efficient despite its 30B total size.
- For which of these to load for which purpose (agentic coding, heavy reasoning, general chat, vision, embeddings) and the speed/memory you can expect at a 96GB GPU budget on a Strix Halo / Radeon 8060S box, see [STRIX-HALO.md — Which Model for Which Purpose, at a 96GB GPU Budget](./STRIX-HALO.md#which-model-for-which-purpose-at-a-96gb-gpu-budget).

### Per-Model Claude Code Settings Files for LM Studio

Beyond the single shared `~/.claude/lmstudio-settings.json` / `"default-model"` approach in [CLI.md — Using Claude with Local LLMs via LM Studio](./CLI.md#using-claude-with-local-llms-via-lm-studio), this repo's actual day-to-day convention is **one settings file per model**: `~/.claude/settings.<model-id>.json`, e.g. `settings.qwen3-coder-next.json`, `settings.qwen3.6-35b-a3b-mtp.json`, `settings.agnes-3.1-flash.json`, `settings.mistral-small-4-119b-2603.json`. Each sets, at minimum:

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://localhost:1234",
    "ANTHROPIC_AUTH_TOKEN": "lmstudio",
    "ANTHROPIC_MODEL": "<model-id>",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "<model-id>",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "<model-id>",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "<model-id>",
    "CLAUDE_CODE_SUBAGENT_MODEL": "<model-id>",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1"
  },
  "model": "<model-id>",
  "skipDangerousModePermissionPrompt": true,
  "theme": "dark",
  "agentPushNotifEnabled": false
}
```

Launch with `claude --settings ~/.claude/settings.<model-id>.json`. The advantage over `"default-model"`: pinning one terminal session to one specific model regardless of what else is loaded or unloaded in LM Studio meanwhile — useful once several models are in rotation (see [ORCHESTRATION.md](./ORCHESTRATION.md)).

### LM Studio's Persistent Per-Model Config File (Load-Time Overrides)

Each downloaded model has a persistent JSON config at:

```text
~/.lmstudio/.internal/user-concrete-model-default-config/<publisher>/<repo>/<file>.gguf.json
```

It has two top-level field groups, and **which one you edit matters**:

- **`operation.fields`** (`llm.prediction.*`) — chat/LM-Studio-UI-only settings. These affect LM Studio's own chat window but are **not** passed to the actual `llama-server` process LM Studio launches — including for API/harness requests (Claude Code, curl, etc).
- **`load.fields`** (`llm.load.*`) — model-**load**-time settings. These get baked directly into the `llama-server` command line LM Studio launches, and apply to every request through that server regardless of client.

Keys confirmed by reverse-engineering LM Studio's own webpack bundle (`resources/app/.webpack/main/index.js`, grep for `llmLoadPromptTemplateSchema` and the dotted key names) and cross-checked against `ps aux` / the `/props` endpoint after a reload:

| Key                                        | Effect                                                                                                                                                                  |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `llm.load.promptTemplate`                  | Custom Jinja chat template, shape `{"type":"jinja","jinjaPromptTemplate":{"template":"..."}}` — becomes the `--chat-template-file` argument                             |
| `llm.load.llama.acceleration.offloadRatio` | `1` = full GPU offload (`--n-gpu-layers 999999`); a fraction gives a partial `--n-gpu-layers N`                                                                         |
| `llm.load.contextLength`                   | Explicit `--ctx-size`; **remove the key entirely** (don't set it to a "default"-looking number) to let LM Studio auto-compute its own default from the model's metadata |

**A running server does not pick up a config-file edit live.** After editing this file, reload the model so the new flags actually take effect:

```bash
~/.lmstudio/bin/lms unload <model-id>
~/.lmstudio/bin/lms load <model-id> -y
```

(`lms` isn't on `$PATH` by default.) Confirm a reload actually applied with `ps aux | grep llama-server` (check the launched flags) or the `/props` HTTP endpoint (check `chat_format` and the live template text).

### Diagnosing and Patching a Broken Chat Template (Mistral-Small-4-119B-2603 Case Study)

`lmstudio-community/Mistral-Small-4-119B-2603-GGUF` (MoE, confirmed via GGUF metadata — `expert_count`/`expert_used_count` present) is a worthwhile local model — including as a French-language-learning pick, see [STRIX-HALO.md](./STRIX-HALO.md#which-model-for-which-purpose-at-a-96gb-gpu-budget) — but its native chat template needed two real fixes to work through Claude Code (or any OpenAI/Anthropic-translating harness), documented here because both bugs were silent rather than loud.

**Bug 1 — system-role crash.** The model's stock template only special-cases a system message at `messages[0]`; any system message elsewhere in the array hits an explicit `raise_exception('Only user, assistant and tool roles are supported, got system.')`. Claude Code's own Anthropic→template translation doesn't guarantee position 0, so every request failed with a 500. **Fix:** patch the template to merge _all_ system-role messages, wherever they appear, into one leading `[SYSTEM_PROMPT]...[/SYSTEM_PROMPT]` block instead of special-casing only index 0. Apply the patch to `llm.load.promptTemplate` (see the config-file section above) — not `llm.prediction.promptTemplate`, which looks like the right place in LM Studio's own UI but silently doesn't reach the API-facing server at all.

**Bug 2 — classic Jinja for-loop scoping (the dangerous one, because it didn't crash).** The first version of the Bug-1 patch built its filtered message list like this:

```jinja
{%- set loop_messages = [] -%}
{%- for message in messages -%}
  {%- if message['role'] != 'system' -%}
    {%- set loop_messages = loop_messages + [message] -%}
  {%- endif -%}
{%- endfor -%}
```

This is valid Jinja, runs without error, and is wrong: a plain `{%- set %}` inside a `{%- for %}` loop does **not** persist across iterations in Jinja2 — each iteration gets its own scope, so `loop_messages` silently reverts to `[]` the moment the loop ends. Every single user/assistant message was being dropped from every rendered prompt. The model still generated fluent, confident, completely unrelated answers from the boilerplate prefix alone — there was no error, no warning, nothing to flag it as broken short of noticing the answers didn't match the questions.

**Fix:** use a `namespace()` object, which _does_ survive loop iterations:

```jinja
{%- set msgns = namespace(loop_messages=[]) -%}
{%- for message in messages -%}
  {%- if message['role'] != 'system' -%}
    {%- set msgns.loop_messages = msgns.loop_messages + [message] -%}
  {%- endif -%}
{%- endfor -%}
{%- set loop_messages = msgns.loop_messages -%}
```

**How this was actually diagnosed** — worth reusing on any future "model gives confidently wrong/unrelated answers" report, rather than jumping to a cache/network theory:

1. Use the `/tokenize` endpoint to get a ground-truth token count for the real question, independent of the chat template.
2. Send the real request to `/v1/chat/completions` with `"cache_prompt": false` in the body — a **per-request** override, not a server setting (prompt caching otherwise stays on by default). Compare `usage.prompt_tokens` against the `/tokenize` count.
3. The decisive test: vary the message content across several unrelated requests (different language, different length, different special characters) and compare `prompt_tokens` each time. **If it stays exactly constant regardless of content, the template isn't rendering your content at all** — look at the template, not the model, the cache, or the network.

**A third, unresolved limitation**, found while chasing this: llama.cpp only builds a native tool-call-parsing grammar (a `chat_format` other than `"Content-only"` in the `/props` endpoint) for its own **built-in named templates** (`--chat-template NAME`, e.g. `mistral-v7`). A custom `--chat-template-file` — which any hand-patched template like the one above requires — never gets one, in this llama.cpp build. The practical effect: tool-call attempts (e.g. a `Read` call) come back as literal text (`Read[ARGS]{...}`) instead of a structured call Claude Code can execute. Swapping in the built-in `mistral-v7` template was tested as a possible fix and made things worse — it's tuned for a different tokenizer/special-token set, produced `prompt_tokens: 5` for a real question, hallucinated unrelated product-documentation text, and **still** reported `chat_format: "Content-only"`. There is currently no known fix short of LM Studio/llama.cpp adding a grammar parser for custom templates; treat this model as usable for plain conversation, not as a reliable tool-using agent backend.

### LM Studio's ROCm Backend (Linux, gfx1151)

Separately from [building llama.cpp yourself for ROCm/gfx1151](./STRIX-HALO.md#building-llamacpp-for-gfx1151), LM Studio ships its own bundled backend manager with a ROCm option:

```bash
~/.lmstudio/bin/lms runtime ls                                          # installed backends
~/.lmstudio/bin/lms runtime get -l                                      # available, not-yet-installed backends
~/.lmstudio/bin/lms runtime get llama.cpp-linux-x86_64-amd-rocm-avx2    # install it
~/.lmstudio/bin/lms runtime select                                     # pick the default backend
```

On BosGameM5 (gfx1151), `llama.cpp-linux-x86_64-amd-rocm-avx2` shows up as a **compatible** backend (not hidden behind `--allow-incompatible`) but isn't installed by default — only AVX2-CPU, NVIDIA-CUDA (unused on this box), and Vulkan are. See [STRIX-HALO.md — ROCm vs Vulkan: Which Backend?](./STRIX-HALO.md#rocm-vs-vulkan-which-backend) for the performance trade-offs, which apply the same way whether llama.cpp is hand-built or LM Studio manages the backend for you.

### Recommended Models from Gemini (as of 20206-02-10)

Q: Best local LLM for coders with 96GB GPU memory

With 96GB of GPU memory (such as an NVIDIA RTX 6000 Ada/Blackwell or a 96GB Mac Studio M3 Ultra), you are in a high-end,
"GPU-rich" position that allows you to run large, state-of-the-art coding models with high context lengths,
or highly capable models with lower quantization.

Here are the best local LLMs for coding with 96GB VRAM as of late 2025/early 2026:

Top Contenders for 96GB VRAM

- **Qwen3-Coder-Next (80B - 235B):**
  Qwen3 models are frequently cited as the best, with the 235B (using 2-3 bit quantization) or the 80B (at high precision) being elite for coding.
- **GLM-4-Air/4.7-Flash (100B+):**
  Considered among the best in the ~100B range for general coding, offering high precision and smart reasoning.
- **DeepSeek-Coder-V2/R1 (MoE):**
  Highly regarded for code generation. A mixture-of-experts (MoE) approach allows these to fit while maintaining high performance.
- **GPT-OSS-120B:**
  Often recommended for high-end setups due to its capability, running well with 3-bit or 4-bit quantization.

Recommended Configurations for 96GB

1. **Maximum Intelligence (Mid-Size Model):** **Qwen3-Next-80B (FP8 or Q8)**. Running this at 80B parameters allows you to keep the model in VRAM for very high-speed, accurate coding.
2. **Maximum Model Size (High-End):** **Qwen3-235B (Q2KXL or 3-bpw EXL3)**. With 96GB, you can use specialized low-bit quants to fit this massive model, which is superior for complex reasoning.
3. **Balanced Performance:** **GLM 4.5 Air (106B)**, often recommended as a daily driver for high-end workstations.

Best Tools to Run Them

- **vLLM:** Recommended for maximum speed, especially in a Docker environment.
- **EXL2/EXL3:** Excellent for high-speed inference on Nvidia cards, especially for loading large models.
- **[Ollama](https://ollama.com/):** Simple interface for quickly testing these high-parameter models.
- **[LM Studio](https://lmstudio.ai/):** Great for visual management, with 96GB allowing for high-context, high-quantization setups.

**Summary Recommendation:** Use **Qwen3-Next-80B** with a high-quality (Q6-Q8) quantization for the fastest and most accurate daily coding, or **Qwen3-235B (IQ3/2-bit)** if you require maximum reasoning for complex, multi-file projects.

### Recommended Models from Claude

The following models were originally recommended by Claude (Opus 4.6) to maximize a **Ryzen AI MAX 395+ / Radeon 8060S** — the box is actually **128 GB**, not the 96 GB this section (and its sources) originally assumed; the table below is unaffected (everything in it fits comfortably with room to spare), but the framing numbers and "tight fit" callouts are now conservative rather than accurate. See [STRIX-HALO.md — Recommended Models for a 128GB Strix Halo](./STRIX-HALO.md#recommended-models-for-a-128gb-strix-halo) for picks that take advantage of the extra ~32 GB (including a 235B-class MoE model that only fits once you're past 96GB).

**For the ROCm/Linux setup itself** (BIOS, GRUB/GTT sizing, ROCm install, building llama.cpp for gfx1151, and the KV-cache math behind the "leaving headroom" guidance below), see [STRIX-HALO.md](./STRIX-HALO.md).

**New Models**

| Model                                                                                                          | Parameters            | Quantization | Size   | Hugging Face                                                                                                                            | Why This Model                                                                                                                                                                                                                                                 |
| -------------------------------------------------------------------------------------------------------------- | --------------------- | ------------ | ------ | --------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Qwen3-Coder-Next](https://huggingface.co/unsloth/Qwen3-Coder-Next-GGUF)                                       | 80B (3B active MoE)   | UD-Q8_K_XL   | ~85 GB | [unsloth/Qwen3-Coder-Next-GGUF](https://huggingface.co/unsloth/Qwen3-Coder-Next-GGUF)                                                   | Purpose-built for coding agents and IDE integration (Claude Code, Qwen Code, Cline). 256K context, excels at long-horizon reasoning, tool use, and failure recovery. Only 3B active params means fast inference despite 80B total.                             |
| [DeepSeek R1 Distill Llama 70B](https://huggingface.co/lmstudio-community/DeepSeek-R1-Distill-Llama-70B-GGUF)  | 70B                   | Q8_0         | ~75 GB | [lmstudio-community/DeepSeek-R1-Distill-Llama-70B-GGUF](https://huggingface.co/lmstudio-community/DeepSeek-R1-Distill-Llama-70B-GGUF)   | Strongest open reasoning model in the 70B class. Distilled from DeepSeek-R1, competitive with OpenAI o1 on math, code, and reasoning benchmarks. At Q8_0, near-lossless quality.                                                                               |
| [Devstral 2 123B Instruct 2512](https://huggingface.co/bartowski/mistralai_Devstral-2-123B-Instruct-2512-GGUF) | 123B                  | Q4_K_M       | ~75 GB | [bartowski/mistralai_Devstral-2-123B-Instruct-2512-GGUF](https://huggingface.co/bartowski/mistralai_Devstral-2-123B-Instruct-2512-GGUF) | Latest Mistral coding model (Dec 2025), successor to Mistral Large 2411. 123B dense params purpose-tuned for code generation. Newer and more capable than the Mistral Large Instruct 2411 already installed.                                                   |
| [Qwen 2.5 72B Instruct](https://huggingface.co/lmstudio-community/Qwen2.5-72B-Instruct-GGUF)                   | 72B                   | Q8_0         | ~77 GB | [lmstudio-community/Qwen2.5-72B-Instruct-GGUF](https://huggingface.co/lmstudio-community/Qwen2.5-72B-Instruct-GGUF)                     | Top general-purpose 70B-class model for research and reasoning tasks. Excels at math word problems and structured code-then-explain workflows. Complements the coding-focused Qwen 2.5 Coder models already installed.                                         |
| [Qwen3 235B A22B Instruct 2507](https://huggingface.co/unsloth/Qwen3-235B-A22B-Instruct-2507-GGUF)             | 235B (22B active MoE) | UD-Q2_K_XL   | ~88 GB | [unsloth/Qwen3-235B-A22B-Instruct-2507-GGUF](https://huggingface.co/unsloth/Qwen3-235B-A22B-Instruct-2507-GGUF)                         | Qwen3 flagship with 235B total params and 22B active per token. State-of-the-art instruction following, reasoning, and tool use. Tight fit at ~88 GB -- usable with shorter context lengths. Unsloth Dynamic 2.0 quantization preserves quality even at 2-bit. |

**Quantization Upgrades to Installed Models**

These models are already installed at lower quantization levels. With 128 GB (originally documented as 96 GB — see the correction above) VRAM, they can be upgraded to significantly higher quality:

| Model                                                                                                     | Current Quant | Recommended Quant | New Size | Hugging Face                                                                                                                      | Why Upgrade                                                                                                                                                                                                 |
| --------------------------------------------------------------------------------------------------------- | ------------- | ----------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Llama 3.3 70B Instruct](https://huggingface.co/lmstudio-community/Llama-3.3-70B-Instruct-GGUF)           | Q3_K_L        | **Q8_0**          | ~75 GB   | [lmstudio-community/Llama-3.3-70B-Instruct-GGUF](https://huggingface.co/lmstudio-community/Llama-3.3-70B-Instruct-GGUF)           | Biggest quality jump: 3-bit to 8-bit on a 70B dense model. Comparable to Llama 405B performance at a fraction of the size. Clean formatting and strong instruction following.                               |
| [Mistral Large Instruct 2411](https://huggingface.co/lmstudio-community/Mistral-Large-Instruct-2411-GGUF) | Q4_K_M        | **Q5_K_M**        | ~87 GB   | [lmstudio-community/Mistral-Large-Instruct-2411-GGUF](https://huggingface.co/lmstudio-community/Mistral-Large-Instruct-2411-GGUF) | 123B dense model benefits noticeably from the 4-bit to 5-bit bump, especially in nuanced reasoning and instruction adherence. At 128GB there's room to go to Q6_K/Q8_0 instead if you want to push further. |
| [Qwen 2.5 Coder 32B](https://huggingface.co/lmstudio-community/Qwen2.5-Coder-32B-GGUF)                    | Q4_K_M        | **Q8_0**          | ~34 GB   | [lmstudio-community/Qwen2.5-Coder-32B-GGUF](https://huggingface.co/lmstudio-community/Qwen2.5-Coder-32B-GGUF)                     | At 34 GB, easily fits. Q8_0 is near-lossless for a 32B model, maximizing code generation accuracy with no practical trade-off.                                                                              |
| [QwQ 32B](https://huggingface.co/lmstudio-community/QwQ-32B-GGUF)                                         | Q4_K_M        | **Q8_0**          | ~34 GB   | [lmstudio-community/QwQ-32B-GGUF](https://huggingface.co/lmstudio-community/QwQ-32B-GGUF)                                         | QwQ is a reasoning-specialized model. Q8_0 preserves its chain-of-thought fidelity at a size that leaves ample room for long context windows.                                                               |

**Hardware Context:**

- **Target hardware:** AMD Ryzen AI MAX 395+ with Radeon 8060S ("Strix Halo"), **128 GB** unified GPU memory (BosGameM5 — corrected from an earlier 96 GB assumption in this section), ~215 GB/s memory bandwidth (256-bit LPDDR5X-8000). See [STRIX-HALO.md](./STRIX-HALO.md) for the full ROCm setup.
- **Expected throughput:** ~10-15 tok/s on 70B Q8 dense models; faster on MoE models since only active parameters are read per token.
- **Memory budget:** the table above only spends up to ~88 GB, leaving a large amount of headroom unused on a 128GB box — see [STRIX-HALO.md's GTT sizing profiles](./STRIX-HALO.md#sizing-the-gtt-aperture-for-128gb) (112-124GB usable) and its [128GB model picks](./STRIX-HALO.md#recommended-models-for-a-128gb-strix-halo) for options that actually use the extra memory.

**Sources:**

- [AMD: Run up to 128B parameter LLMs on Ryzen AI MAX+ with LM Studio](https://www.amd.com/en/blogs/2025/amd-ryzen-ai-max-upgraded-run-up-to-128-billion-parameter-llms-lm-studio.html) -- hardware capabilities and LM Studio integration for Strix Halo
- [Strix Halo (Ryzen AI MAX+ 395) LLM Benchmark Results](https://forum.level1techs.com/t/strix-halo-ryzen-ai-max-395-llm-benchmark-results/233796) -- community benchmarks for token throughput on this hardware
- [AMD Strix Halo GPU LLM Performance Tests (Framework)](https://community.frame.work/t/amd-strix-halo-ryzen-ai-max-395-gpu-llm-performance-tests/72521) -- additional performance data
- [10 Best Open-Source LLMs (2025)](https://huggingface.co/blog/daya-shankar/open-source-llms) -- model landscape overview for Llama 4, Qwen 3, DeepSeek R1
- [Best Local LLMs for Coding](https://www.mslinn.com/llm/7900-coding-llms.html) -- comparative analysis of 70B-class coding models (DeepSeek, Qwen, Llama)
- [Unsloth Dynamic 2.0 Quantization](https://unsloth.ai/docs/models/qwen3-how-to-run-and-fine-tune/qwen3-2507) -- how UD quants achieve superior accuracy at low bit rates
- [Qwen3-Coder-Next: How to Run Locally](https://unsloth.ai/docs/models/qwen3-coder-next) -- model capabilities, memory requirements, and recommended inference settings

## Ollama Installation

Ollama is a lightweight, open-source (MIT) framework for running LLMs locally. It functions like "Docker for LLMs" — pull a model and interact with it in seconds. Ollama is CLI-first and provides a built-in OpenAI-compatible API on port `11434`, making it ideal for scripting, automation, and integration with AI CLI tools.

### macOS (Ollama)

Download the latest version from [ollama.com/download](https://ollama.com/download):

1. Download the `.dmg` file for macOS
2. Open the downloaded file and install
3. Ollama runs as a background service automatically

### macOS with Homebrew (Ollama)

Install using Homebrew:

```bash
brew install ollama
```

### Linux (Ollama)

Install using the official install script (recommended):

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

This auto-detects your system architecture, installs the binary, and configures Ollama as a systemd service. Running it again will update Ollama.

Manage the service:

```bash
sudo systemctl start ollama
sudo systemctl status ollama
sudo systemctl enable ollama    # start on boot
```

### Windows (Ollama)

Download `OllamaSetup.exe` from [ollama.com/download/windows](https://ollama.com/download/windows):

1. Run the installer (no Administrator privileges required)
2. Ollama is added to the system PATH
3. The server starts in the background automatically and auto-starts on boot

### Docker (Ollama)

Ollama has an official Docker image at `ollama/ollama` on [Docker Hub](https://hub.docker.com/r/ollama/ollama).

**CPU only:**

```bash
docker run -d -v ollama:/root/.ollama -p 11434:11434 --name ollama ollama/ollama
```

**NVIDIA GPU:**

```bash
docker run -d --gpus all -v ollama:/root/.ollama -p 11434:11434 --name ollama ollama/ollama
```

**AMD GPU (ROCm):**

```bash
docker run -d --device /dev/kfd --device /dev/dri \
  -v ollama:/root/.ollama -p 11434:11434 \
  --name ollama ollama/ollama:rocm
```

Run a model inside the container:

```bash
docker exec -it ollama ollama run llama3.2
```

### Pulling and Running Models (Ollama)

```bash
# Pull a model
ollama pull llama3.2
ollama pull qwen3
ollama pull deepseek-r1
ollama pull codellama

# Run a model (pulls automatically if not already downloaded)
ollama run llama3.2

# Run with a specific prompt (non-interactive)
ollama run llama3.2 "Explain quantum computing in one sentence"

# List locally installed models
ollama list

# Show currently running models
ollama ps

# Remove a model
ollama rm llama3.2
```

Browse the full model library at [ollama.com/library](https://ollama.com/library).

**OpenAI-Compatible API:**

Ollama provides an OpenAI-compatible API at `http://localhost:11434/v1`:

```bash
curl -X POST http://localhost:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama3.2",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

To use with AI CLI tools, configure them to point to Ollama's endpoint:

```bash
export OPENAI_API_BASE=http://localhost:11434/v1
export OPENAI_API_KEY=ollama   # required by some tools but ignored by Ollama
```

**Ollama Launch (Quick Tool Integration):**

Ollama provides a `launch` command for setting up integrations with AI CLI tools:

```bash
ollama launch    # Interactive setup for Claude Code, OpenCode, Codex, etc.
```

**Key Differences from LM Studio:**

- CLI-first vs. GUI-first design
- Runs as a background service (systemd on Linux, auto-start on macOS/Windows)
- Uses its own model registry and format instead of GGUF files from Hugging Face
- Official Docker image available
- MIT open-source license (LM Studio is proprietary, free for personal use)
- Better suited for automation, scripting, and server deployments

For more information, visit [Ollama documentation](https://docs.ollama.com/) and [GitHub repository](https://github.com/ollama/ollama).

## MLX Installation (macOS Only)

MLX is an open-source array framework for machine learning on Apple Silicon, created by Apple Machine Learning Research. **mlx-lm** is the companion package for running, serving, and fine-tuning LLMs. MLX is designed specifically for the unified memory architecture of Apple Silicon chips (M1, M2, M3, M4, M5) and provides an OpenAI-compatible API server on port `8080`.

For hardware-specific tuning on a memory-constrained Mac (GPU memory ceiling, model picks, exposing the server on your network) see [MAC-MINI-M4.md](./MAC-MINI-M4.md) — written for a 16GB Mac Mini M4, but the `iogpu.wired_limit_mb` guidance there applies to any Apple Silicon Mac.

**Requirements:**

- macOS with Apple Silicon (M1 or later)
- macOS >= 14.0 (Sonoma)
- Python >= 3.10 (native ARM, not Rosetta x86)

### pip (MLX)

```bash
# Install mlx-lm (includes mlx as a dependency)
pip install mlx-lm
```

Or using conda:

```bash
conda install -c conda-forge mlx-lm
```

### Homebrew (MLX)

```bash
brew install mlx-lm
```

### Running Models (MLX)

```bash
# Generate text (auto-downloads model from Hugging Face on first use)
mlx_lm.generate --model mlx-community/Mistral-7B-Instruct-v0.3-4bit \
    --prompt "Write a Python function to sort a list"

# Interactive chat
mlx_lm.chat --model mlx-community/Qwen3-8B-4bit

# Convert and quantize a model from Hugging Face
mlx_lm.convert --hf-path meta-llama/Llama-3.2-3B-Instruct -q --q-bits 4
```

Models are auto-downloaded from Hugging Face and cached locally. Pre-quantized models are available from the [mlx-community](https://huggingface.co/mlx-community) organization on Hugging Face.

### OpenAI-Compatible Server (MLX)

mlx-lm provides a built-in OpenAI-compatible API server:

```bash
# Start the server (default: localhost:8080)
mlx_lm.server --model mlx-community/Qwen3-8B-4bit

# Custom host, port, and max tokens
mlx_lm.server --model mlx-community/Qwen3-8B-4bit \
    --host 0.0.0.0 --port 8080 --max-tokens 128000
```

Test with curl:

```bash
curl http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "mlx-community/Qwen3-8B-4bit",
    "messages": [{"role": "user", "content": "Hello!"}],
    "max_tokens": 512
  }'
```

To use with AI CLI tools, configure them to point to the MLX server:

```bash
export OPENAI_API_BASE=http://localhost:8080/v1
export OPENAI_API_KEY=mlx   # required by some tools but ignored by mlx-lm
```

**Notes:**

- The default `max_tokens` is 512, which is too low for coding tasks. Set `--max-tokens 128000` when starting the server.
- The server is designed for local development use, not production deployment.
- MLX leverages Apple Silicon's unified memory, allowing models to use the full system RAM without CPU-GPU transfer overhead.

For more information, visit the [MLX GitHub repository](https://github.com/ml-explore/mlx), [mlx-lm GitHub repository](https://github.com/ml-explore/mlx-lm), and [MLX documentation](https://ml-explore.github.io/mlx/).

## EXO Installation

EXO is a distributed AI inference framework from [EXO Labs](https://exolabs.net/) that connects multiple devices into a single AI cluster, enabling you to run models that would not fit on a single device. It uses peer-to-peer discovery — devices on the same network find each other automatically with zero configuration. EXO provides an OpenAI-compatible API on port `52415`.

**Prerequisites (all platforms):**

- Python >= 3.12.0
- [uv](https://astral.sh/uv) (Python package/project manager)
- Node.js v18+ and npm (for building the dashboard)
- Rust nightly toolchain

### macOS (EXO)

```bash
# Install prerequisites via Homebrew
brew install uv macmon node

# Install Rust nightly
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
rustup toolchain install nightly

# Clone and build
git clone https://github.com/exo-explore/exo
cd exo/dashboard && npm install && npm run build && cd ..

# Run
uv run exo
```

### macOS App (EXO)

A pre-built DMG is available for macOS Tahoe 26.2 or later:

Download from: https://assets.exolabs.net/EXO-latest.dmg

### Linux (EXO)

```bash
# Install prerequisites (Ubuntu/Debian)
sudo apt update
sudo apt install nodejs npm
curl -LsSf https://astral.sh/uv/install.sh | sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
rustup toolchain install nightly

# Clone and build
git clone https://github.com/exo-explore/exo
cd exo/dashboard && npm install && npm run build && cd ..

# Run
uv run exo
```

**Note:** EXO currently runs on CPU only on Linux. GPU support (CUDA, Vulkan) is under active development.

**Windows:** Not officially supported. See [tracking issue #606](https://github.com/exo-explore/exo/issues/606).

### Running Models (EXO)

Once started with `uv run exo`, the dashboard is available at `http://localhost:52415` and the OpenAI-compatible API is served on the same port.

```bash
# List available models
curl http://localhost:52415/v1/models

# Run inference
curl -X POST http://localhost:52415/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama-3.2-1b",
    "messages": [{"role": "user", "content": "Hello!"}],
    "stream": true
  }'
```

You can use shorthand model IDs (e.g., `llama-3.2-1b`) or full Hugging Face identifiers (e.g., `mlx-community/Llama-3.2-1B-Instruct-4bit`).

To use with AI CLI tools, configure them to point to the EXO endpoint:

```bash
export OPENAI_API_BASE=http://localhost:52415/v1
export OPENAI_API_KEY=exo   # required by some tools but ignored by EXO
```

**Key Features:**

- **Automatic device discovery** — devices on the same network find each other with zero configuration
- **Topology-aware auto-parallelism** — automatically determines the best way to split a model across devices
- **RDMA over Thunderbolt 5** — 99% latency reduction between connected devices (macOS Tahoe 26.2+)
- **Built-in web dashboard** for monitoring and management
- Supports models too large for a single device (e.g., DeepSeek v3.1 671B, Qwen3-235B)

For more information, visit the [EXO GitHub repository](https://github.com/exo-explore/exo) and [EXO Labs website](https://exolabs.net/).

## Lemonade Installation

[Lemonade](https://github.com/lemonade-sdk/lemonade) is an open-source (Apache 2.0) local AI server built by AMD, aimed at giving "the same capabilities as cloud APIs, except 100% free and private." It is particularly optimized for AMD hardware — Ryzen AI NPUs (XDNA2, e.g. gfx1100/gfx1151), Radeon GPUs (RDNA3/RDNA4), and Strix Halo iGPUs — but also runs on NVIDIA CUDA GPUs (Turing through Blackwell), Apple Silicon, and plain x86_64/ARM64 CPUs via Vulkan. Beyond chat, it supports speech recognition, text-to-speech, and image generation through the same server.

### Windows (Lemonade)

Download and run the MSI installer from the [latest release](https://github.com/lemonade-sdk/lemonade/releases/latest/download/lemonade.msi).

### Linux (Lemonade)

Install via your distribution's package manager:

```bash
# Debian/Ubuntu (24.04+)
sudo apt install lemonade-server

# Fedora (43+)
sudo dnf install lemonade-server

# Arch Linux
sudo pacman -S lemonade-server

# Snap (any distro)
sudo snap install lemonade-server
```

### macOS (Lemonade)

Download the `.pkg` installer from the [releases page](https://github.com/lemonade-sdk/lemonade/releases/latest) (optimized for Apple Silicon).

### Pulling and Running Models (Lemonade)

```bash
# Browse available models
lemonade list

# Download a model
lemonade pull Gemma-4-E2B-it-GGUF

# Run a model (starts the server and loads the model)
lemonade run Gemma-4-E2B-it-GGUF

# Quick integration setup for an AI CLI tool (Claude Code, Codex, etc.)
lemonade launch claude

# Show available inference backends (CPU / GPU / NPU) for this machine
lemonade backends
```

Models are pulled from Hugging Face or ModelScope in GGUF, FLM, or ONNX format; expect roughly 10 GB of disk per model and 8 GB+ RAM as a baseline.

### OpenAI-Compatible API (Lemonade)

Lemonade serves an OpenAI-compatible API at `http://localhost:13305/api/v1`:

```bash
curl http://localhost:13305/api/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Gemma-4-E2B-it-GGUF",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

To use with AI CLI tools, configure them to point to Lemonade's endpoint:

```bash
export OPENAI_API_BASE=http://localhost:13305/api/v1
export OPENAI_API_KEY=lemonade   # required by some tools but ignored by Lemonade
```

For more information, visit the [Lemonade GitHub repository](https://github.com/lemonade-sdk/lemonade).

## Unsloth Studio Installation

[Unsloth](https://github.com/unslothai/unsloth) is best known as a fast, memory-efficient LLM **fine-tuning** framework, but the same project also ships a local inference stack under the "Unsloth Studio" / "Unsloth Desktop" names — not to be confused with LM Studio above, a separate, unrelated product with a similar name. Unsloth Core (the fine-tuning library) is Apache 2.0; Unsloth Studio's UI components are AGPL-3.0.

### Unsloth Desktop (Native App)

Pre-built installers are available from [GitHub Releases](https://github.com/unslothai/unsloth/releases):

- **Windows:** `Unsloth-Desktop-Windows.exe`
- **macOS:** `Unsloth-Desktop-MacOS.dmg`
- **Linux (deb):** `Unsloth-Desktop-Ubuntu.deb`
- **Linux (AppImage):** `Unsloth-Desktop-Linux.AppImage`

### Unsloth Studio (Web UI / Server)

**macOS, Linux, WSL:**

```bash
curl -fsSL https://unsloth.ai/install.sh | sh
unsloth studio
```

**Windows (PowerShell):**

```powershell
irm https://unsloth.ai/install.ps1 | iex
unsloth studio
```

Serve over HTTPS instead of plain HTTP:

```bash
unsloth studio --secure
```

**Docker:**

```bash
docker run -d --gpus all --ipc=host \
  -p 8000:8000 -p 8888:8888 \
  -e UNSLOTH_STUDIO_PASSWORD="mypassword" \
  unsloth/unsloth
```

This exposes the Studio web UI at `http://localhost:8000` (user: `unsloth`) and a JupyterLab instance at `http://localhost:8888`.

### Unsloth Core (Python Library, for Fine-Tuning)

**Linux/WSL:**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv venv unsloth_env --python 3.13
source unsloth_env/bin/activate
uv pip install unsloth --torch-backend=auto
```

**Windows (PowerShell):**

```powershell
winget install -e --id Python.Python.3.13
uv venv unsloth_env --python 3.13
.\unsloth_env\Scripts\activate
uv pip install unsloth --torch-backend=auto
```

Requires Python 3.12+ (3.13 recommended). Supports NVIDIA CUDA, AMD ROCm, Intel GPUs, and a CPU/Vulkan fallback; this is the piece used for actually fine-tuning models, as opposed to just serving them.

### Running Models / OpenAI-Compatible API (Unsloth)

`unsloth run` loads a model and starts the local server (default port `8000`, or `8888` when launched via Unsloth Studio's own chat UI); pass `-p` for a custom port and `-H 0.0.0.0` to expose it on your local network:

```bash
unsloth run --model unsloth/gemma-4-26B-A4B-it-GGUF:UD-Q4_K_XL -H 0.0.0.0 -p 8888
```

`unsloth start` is the quick-integration launcher for AI CLI tools, analogous to Ollama's `launch` and Lemonade's `launch` above:

```bash
unsloth start claude --model unsloth/Qwen3.8-27B-GGUF:UD-Q4_K_XL
unsloth start codex
unsloth start hermes
```

Both `/v1/chat/completions` (OpenAI Chat Completions) and `/v1/messages` (Anthropic Messages) endpoints are served, so it can be used directly with either family of AI CLI tools. Every request needs an API key generated from the Studio UI (avatar → **Settings → API** → **Create**, keys are prefixed `sk-unsloth-` and shown once):

```bash
curl http://localhost:8888/v1/chat/completions \
  -H "Authorization: Bearer sk-unsloth-xxxxxxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{"model": "gemma-4-26B-A4B-it-GGUF", "messages": [{"role": "user", "content": "Hello!"}]}'
```

To use with AI CLI tools that speak OpenAI's API:

```bash
export OPENAI_API_BASE=http://localhost:8888/v1
export OPENAI_API_KEY=sk-unsloth-xxxxxxxxxxxx
```

For more information, visit the [Unsloth GitHub repository](https://github.com/unslothai/unsloth) and [Unsloth documentation](https://unsloth.ai/docs).

### Sharing Already-Downloaded LM Studio Models with Unsloth Studio

Unsloth Studio has no built-in "point me at another app's model folder" feature yet — [issue #8568](https://github.com/unslothai/unsloth/issues/8568) is an open feature request (filed August 2026, no PR as of this writing) asking for exactly that, generalized to text/image/audio/video model folders shared across LM Studio, Ollama, ComfyUI, and Forge. Until it lands, a directory symlink works today, because GGUF is just a file format — both apps already use the same on-disk layout:

- **Unsloth Studio** auto-detects local models placed under `~/.unsloth/studio/models` (it also scans your Hugging Face hub cache, but that's a separate, unrelated path — not where LM Studio keeps anything).
- **LM Studio** stores models at `~/.lmstudio/models/<publisher>/<repo>/<file>.gguf` (see [LM Studio Installation](#lm-studio-installation) above).

Since both use `<publisher>/<repo>/<file>.gguf`, symlinking each publisher folder across bridges them — and new models LM Studio downloads under an already-linked publisher show up in Unsloth Studio automatically, with no extra step:

**macOS/Linux:**

```bash
mkdir -p ~/.unsloth/studio/models
for pub_dir in ~/.lmstudio/models/*/; do
  ln -s "$pub_dir" ~/.unsloth/studio/models/"$(basename "$pub_dir")"
done
```

**Windows (PowerShell):** plain symlinks are often blocked without Developer Mode or admin rights; directory junctions aren't:

```powershell
foreach ($pub in Get-ChildItem "$env:USERPROFILE\.lmstudio\models" -Directory) {
    cmd /c mklink /J "$env:USERPROFILE\.unsloth\studio\models\$($pub.Name)" $pub.FullName
}
```

A new publisher LM Studio hasn't downloaded from before needs the loop re-run once. Unsloth Studio's own docs note that GGUF models are **inference-only** — they won't show up as fine-tunable in the Fine-tuned tab, only in the chat/inference model picker, which is the same way LM Studio itself treats them.

Both loops above are also available as ready-to-run, idempotent scripts — [`scripts/bridge-lmstudio-to-unsloth.sh`](./scripts/bridge-lmstudio-to-unsloth.sh) (macOS/Linux) and [`scripts/bridge-lmstudio-to-unsloth.ps1`](./scripts/bridge-lmstudio-to-unsloth.ps1) (Windows, junction-based) — see [`scripts/README.md`](./scripts/README.md). (If you'd rather bridge LM Studio models into `hf`'s and [Magnitude's](#magnitude-installation) cache instead, that needs an actual format conversion, not a plain symlink — see [PREREQUISITES.md — Bridging Already-Downloaded LM Studio Models](./PREREQUISITES.md#bridging-already-downloaded-lm-studio-models-hf).)

### Fine-Tuning (Training) — the One Thing This Tool Does That the Others Can't

Every other runtime in this document (LM Studio, Ollama, MLX, EXO, Lemonade, llama.cpp, vLLM) is **inference-only** — they run models, they don't train them. Unsloth is the exception, and it's the reason to actually install it rather than treat it as a third redundant way to serve GGUFs you already run through LM Studio or llama.cpp.

**AMD ROCm (including Strix Halo) is explicitly, officially supported for training**, not just inference: Unsloth's own AMD documentation lists "Strix Halo powered Ryzen AI Max systems" by name alongside Radeon RX 7000/9000 series and Instinct MI300/MI350 datacenter GPUs, across Windows, WSL, and Linux. The collaboration with AMD claims **up to 2x faster training and 70% less VRAM usage** versus a naive baseline, with a published benchmark of 1.39x faster / 1.33x less memory on a Llama-3.1-8B LoRA run — no accuracy loss reported. QLoRA, LoRA, and reinforcement-learning workflows are all supported; the installer (same `curl -fsSL https://unsloth.ai/install.sh | sh` from [Unsloth Studio (Web UI / Server)](#unsloth-studio-web-ui--server) above) handles ROCm and PyTorch setup automatically.

On a 128GB Strix Halo box specifically, that memory budget makes QLoRA fine-tuning of ~30B-class models realistic — see [STRIX-HALO.md — Fine-Tuning with Unsloth](./STRIX-HALO.md#fine-tuning-with-unsloth) for what that looks like against the models this repo already recommends for that hardware, and how a fine-tuned model exports straight back into the existing GGUF workflow.

**Apple Silicon (MLX) training is not yet available** — as of this writing, Unsloth's own docs state plainly: _"MacOS and CPU work for Chat GGUF inference. MLX training coming soon."_ Today, a Mac can only serve/chat with models through Unsloth Studio, not train them; that's an announced-but-unshipped feature, not something to plan around yet. (An unofficial third-party project, `mlx-tune` — formerly `unsloth-mlx` — offers Unsloth-style training on MLX today, but it isn't the official Unsloth project and carries the usual caveats of a community tool filling a gap ahead of upstream support.)

## llama.cpp Installation

[llama.cpp](https://github.com/ggml-org/llama.cpp) is the C/C++ LLM inference engine that most of the GGUF-based tooling in this document is actually built on — LM Studio's local server, Ollama's engine, and the `llama.cpp` backend several harnesses in [CLI.md](./CLI.md) call out by name (Hermes Agent's Mac guide, Pi Agent's built-in `/login llama.cpp` support, Oh My Pi's and Hermes Agent's lists of supported local servers) are all running it, or something derived from it, under the hood. Running it directly gives you the least abstraction and the widest hardware support (CPU, CUDA, Metal, Vulkan, ROCm, SYCL) of anything in this document.

**Why build it yourself instead of just using LM Studio or Ollama?** Both of those already bundle a llama.cpp build, and for most people that's the right call — less setup, a GUI or simple CLI, automatic updates. Reach for building it directly when you need something they don't expose: hardware-specific build flags tuned for a particular GPU target (see the ROCm/gfx1151 case below), the very latest upstream model support before it lands in a packaged release, the `rpc-server` distributed-inference backend (see [STRIX-HALO.md — Option 3](./STRIX-HALO.md#option-3-model-sharding-across-both-machines-llamacpp-rpc)), or just wanting to know exactly what's running your models.

### macOS (llama.cpp)

```bash
brew install llama.cpp
```

This installs `llama-cli` (interactive REPL / one-shot generation) and `llama-server` (the OpenAI-compatible HTTP server) as separate binaries.

### Linux (llama.cpp)

Pre-built binaries aren't packaged as widely as on macOS; build from source (CMake, with your accelerator's flags):

```bash
git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp

# CPU-only
cmake -B build
cmake --build build --config Release -j

# NVIDIA CUDA
cmake -B build -DGGML_CUDA=ON
cmake --build build --config Release -j

# AMD ROCm
cmake -B build -DGGML_HIP=ON
cmake --build build --config Release -j
```

Binaries land under `build/bin/` (`llama-cli`, `llama-server`, and others).

**AMD ROCm note:** the bare `-DGGML_HIP=ON` above builds for cmake's auto-detected GPU target, which is not reliable on every AMD GPU — on this repo's own Strix Halo (gfx1151) box it needs an explicit `-DAMDGPU_TARGETS=gfx1151` plus several other stability/performance flags, a pinned ROCm version, and a `HSA_OVERRIDE_GFX_VERSION` override to be recognized correctly at all. It's also not automatically the fastest choice — llama.cpp's Vulkan backend beats ROCm on this hardware for some workloads. See [STRIX-HALO.md — Building llama.cpp for gfx1151](./STRIX-HALO.md#building-llamacpp-for-gfx1151) and [ROCm vs Vulkan: Which Backend?](./STRIX-HALO.md#rocm-vs-vulkan-which-backend) for the full picture if you're on that hardware specifically.

### Windows (llama.cpp)

Download a pre-built release `.zip` from the [releases page](https://github.com/ggml-org/llama.cpp/releases) (CPU, CUDA, and Vulkan builds are all provided), extract it, and run `llama-server.exe` / `llama-cli.exe` directly — no installer needed.

### Running a Model with llama-server

`llama-server` can pull a model straight from Hugging Face by repo/quant, or load a local `.gguf` file:

```bash
# Pull and serve directly from Hugging Face (downloads once, caches locally)
llama-server -hf ggml-org/gpt-oss-20b-GGUF --ctx-size 0 --jinja -ngl 99 -fa

# Serve a local GGUF file, bound to all interfaces
llama-server -m ~/models/Qwen3.5-9B-Q4_K_M.gguf \
  --host 0.0.0.0 --port 8080 -ngl 99 -c 131072 -fa on
```

`-ngl 99` offloads all layers to GPU (drop it, or lower it, for CPU-only or partial offload); `--jinja` enables the model's own chat template (needed for reliable tool-calling); `-fa` / `-fa on` enables flash attention.

The server exposes an OpenAI-compatible API at `http://localhost:8080/v1`, plus a built-in web chat UI at `http://localhost:8080/`:

```bash
curl http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-oss-20b",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

To use with AI CLI tools, configure them to point to llama-server's endpoint:

```bash
export OPENAI_API_BASE=http://localhost:8080/v1
export OPENAI_API_KEY=llama-cpp   # required by some tools but ignored by llama.cpp
```

For more information, visit the [llama.cpp GitHub repository](https://github.com/ggml-org/llama.cpp).

## vLLM Installation

[vLLM](https://github.com/vllm-project/vllm) is a high-throughput, production-grade inference and serving engine for NVIDIA (and increasingly AMD/TPU) GPUs, built around PagedAttention for efficient KV-cache memory use under concurrent load. It shows up by name across this document's own recommendations (the [Gemini-suggested 96GB-VRAM setup](#recommended-models-from-gemini-as-of-20206-02-10) above calls it out for "maximum speed, especially in a Docker environment") and in [CLI.md](./CLI.md) (Hermes Agent's troubleshooting notes tool-calling requires `--enable-auto-tool-choice --tool-call-parser hermes`; Oh My Pi lists it among its supported local backends) — it's the natural next step up from Ollama/LM Studio once you're serving concurrent requests rather than a single interactive session.

### pip (vLLM)

```bash
pip install vllm
```

Requires an NVIDIA GPU with CUDA (or AMD ROCm / Intel / TPU builds — see the [installation guide](https://docs.vllm.ai/en/stable/getting_started/installation/) for non-NVIDIA hardware); CPU-only is possible but slow.

### Docker (vLLM)

The official image bundles every GPU dependency, so it's the path of least friction:

```bash
docker pull vllm/vllm-openai:latest

docker run -d --gpus all --ipc=host \
  -v ~/.cache/huggingface:/root/.cache/huggingface \
  -p 8000:8000 \
  vllm/vllm-openai:latest \
  --model meta-llama/Llama-3.1-8B-Instruct \
  --host 0.0.0.0 --port 8000
```

`--ipc=host` (or `--shm-size` as an alternative) is required — vLLM uses PyTorch shared memory for tensor-parallel inference. Swap the `--model` argument for any Hugging Face repo id; it downloads (and caches) on first run.

### Running Models / OpenAI-Compatible API (vLLM)

However it's started, vLLM serves an OpenAI-compatible API on port `8000` by default:

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "meta-llama/Llama-3.1-8B-Instruct",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

To use with AI CLI tools, configure them to point to vLLM's endpoint:

```bash
export OPENAI_API_BASE=http://localhost:8000/v1
export OPENAI_API_KEY=vllm   # required by some tools but ignored by vLLM
```

For tool-calling / agentic use (Hermes Agent and similar harnesses), enable auto tool-choice with a parser matching your model family:

```bash
--enable-auto-tool-choice --tool-call-parser hermes
```

For more information, visit the [vLLM GitHub repository](https://github.com/vllm-project/vllm) and [documentation](https://docs.vllm.ai/).

## LiteRT Installation

[LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM) (Apache 2.0) is Google's own on-device LLM inference framework, built on **LiteRT** (the rebranded, now cross-framework successor to TensorFlow Lite) rather than on llama.cpp. It targets the same "run a model locally" niche as the rest of this document but is Google-first throughout: its own model format (`.litertlm`), its own CLI, and first-class support for Google's Gemma family (plus Llama, Phi-4, and Qwen) rather than the GGUF ecosystem everything else here uses.

**Platforms:** Android, iOS, Linux, macOS, Windows (including Windows ARM64), Web, and IoT (e.g. Raspberry Pi), with CPU, GPU, and NPU backends. Google's own material describes GPU acceleration in terms of Metal, NVIDIA TensorRT-RTX, and WebGPU; **AMD/ROCm is not documented either way.** If you're on this repo's own Strix Halo box, treat LiteRT-LM the way [FreeToken](#freetoken-installation) and [tandem.cpp](#tandemcpp-installation) above are treated — worth watching, not yet confirmed to run there.

### Installing LiteRT

Quick try, no separate Python environment needed (via [uv](https://astral.sh/uv)):

```bash
uv tool install litert-lm
```

Requires Python >= 3.11. Building from source instead needs Bazel (via [Bazelisk](https://github.com/bazelbuild/bazelisk), pinned by the repo's own `.bazelversion`) — see the project's own [Build and Run Guide](https://github.com/google-ai-edge/LiteRT-LM/blob/main/docs/getting-started/build-and-run.md).

### Importing and Running a Model

Models come from Hugging Face in LiteRT-LM's own `.litertlm` format, not GGUF — mostly published under the `litert-community` and `google` orgs:

```bash
# One-shot: pulls the model on first use and generates a single response
litert-lm run \
  --from-huggingface-repo=google/gemma-3n-E2B-it-litert-lm \
  gemma-3n-E2B-it-int4 \
  --prompt="What is the capital of France?"

# GPU backend plus speculative decoding
litert-lm run \
  --from-huggingface-repo=litert-community/gemma-4-E4B-it-litert-lm \
  gemma-4-E4B-it.litertlm \
  --backend=gpu \
  --speculative-decoding=on \
  --prompt="What is the capital of France?"
```

To serve a model instead of running it once, import it into the local registry first, giving it a short name:

```bash
litert-lm import \
  --from-huggingface-repo=litert-community/gemma-4-12B-it-litert-lm \
  gemma-4-12B-it.litertlm \
  gemma4-12b
```

### OpenAI-Compatible API (LiteRT)

```bash
litert-lm serve --host 127.0.0.1 --port 8080   # defaults: 0.0.0.0:9379
```

The server exposes `GET /v1/models`, `POST /v1/chat/completions` (streaming supported), and `POST /v1/embeddings`, and dynamically serves any model already imported into the local registry:

```bash
curl http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gemma4-12b",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

To use with AI CLI tools:

```bash
export OPENAI_API_BASE=http://127.0.0.1:8080/v1
export OPENAI_API_KEY=litert   # not documented as required; Google's own examples send no Authorization header
```

**No Anthropic-compatible endpoint is documented** — unlike [Colibri](#colibri-installation), [Strata](#strata-installation), and [Magnitude](#magnitude-installation) above, pointing [Claude CLI](./CLI.md#claude-cli) at LiteRT-LM would need a [LiteLLM translation proxy](./PROVIDERS.md#litellm) in front of it.

For more information, visit the [LiteRT-LM GitHub repository](https://github.com/google-ai-edge/LiteRT-LM) and the [LiteRT-LM documentation](https://developers.google.com/edge/litert-lm/overview).

## hipEngine Installation

[hipEngine](https://github.com/shisa-ai/hipEngine) (AGPLv3) is a from-scratch inference engine built directly on HIP/ROCm — no PyTorch dependency, no llama.cpp lineage — aimed specifically at AMD RDNA3/RDNA3.5 GPUs, including Strix Halo's integrated Radeon 8060S (gfx1151). The author frames it closer to a hand-rolled engine like antirez's DS4 than to llama.cpp: continuous batching, prefix caching, and per-request concurrency are built in, aiming at the same "serve several requests at once" niche vLLM fills above, but tuned for AMD iGPUs/APUs specifically rather than discrete NVIDIA cards.

**Status: an active hobby project, not a packaged release.** The author describes it explicitly as a "spare time/in the background hobby project," untested on Windows, with model support still narrow (Qwen3.6-35B-A3B first, since joined by Qwen3.x dense models, Qwen3.8-27B/Flash-Next, Gemma 4 26B-A4B, plus non-chat models like Moonshine ASR and Surya OCR). There's no stable install section — build from source and track the repo directly:

```bash
git clone https://github.com/shisa-ai/hipEngine
cd hipEngine
# build instructions are in flux — check the repo's own README/build scripts
# for the current CMake invocation rather than trusting a frozen command here
```

**Strix Halo (gfx1151):** supported, but with the least tuning of any backend hipEngine targets — see [STRIX-HALO.md — hipEngine on gfx1151](./STRIX-HALO.md#hipengine-on-gfx1151-strix-halo) for real measurements on hardware in the same class as this repo's own box.

**AGPLv3 license note:** unlike every other engine in this document (all MIT or Apache 2.0), AGPLv3 means that if you modify hipEngine and serve it to others over a network, you must offer them the modified source — worth knowing before building a service on top of it, not a concern for local personal use.

For more information, see the [hipEngine devlog thread](https://community.frame.work/t/hipengine-fast-native-qwen-3-6-inference-for-rdna3-including-strix-halo/82803) (the author's own running log of the project, with the benchmark numbers cited above) and the [hipEngine GitHub repository](https://github.com/shisa-ai/hipEngine).

## tandem.cpp Installation

[tandem.cpp](https://github.com/ewhacc/tandem.cpp) (MIT) is a llama.cpp fork solving a narrower version of the problem Colibri, FreeToken, and Strata solve below: a Mixture-of-Experts model too big for your VRAM, kept usable by caching the most-used experts in VRAM, computing a share of the cache misses on the CPU, and reading the rest from RAM or SSD. Where it differs from the three engines below is scope: it's a patch to llama.cpp itself (not a separate engine), single-user, and — as of this writing — tuned mainly for one GPU vendor.

```bash
git clone https://github.com/ewhacc/tandem.cpp
cd tandem.cpp

# NVIDIA CUDA — the tuned, tested target
cmake -B build -DGGML_CUDA=ON
cmake --build build --config Release -j

# AMD ROCm — builds, less tuned
cmake -B build -DGGML_HIP=ON -DGPU_TARGETS=gfx1100
cmake --build build --config Release -j
```

**Not yet a fit for Strix Halo.** The project's own README names CUDA as the tuned, tested path; AMD support is HIP-only, tested on a discrete RX 7900 XTX (gfx1100), and explicitly called out as having had less tuning. Nothing in the project mentions gfx1151 or integrated/unified-memory GPUs at all. It's actively developed (13,000+ commits, near-daily point releases as of December 2026), so it's worth re-checking if its AMD path matures — but today, Colibri below (Vulkan, already proven on Strix Halo) is the better choice for the same underlying problem.

A Python launcher, `tandem-run.py`, ships for NVIDIA/Linux only; on AMD, drive `llama-server` directly as built above.

For more information, visit the [tandem.cpp GitHub repository](https://github.com/ewhacc/tandem.cpp).

## Colibri Installation

[Colibri](https://github.com/JustVugg/colibri) is a pure-C, zero-dependency inference engine built specifically to run frontier-scale Mixture-of-Experts models — GLM-5.2/5.3 (744B), Kimi K3 (2.8T), DeepSeek V4 Flash (284B), and others, down to small ones like OLMoE (7B) — on hardware nowhere near large enough to hold them entirely in RAM. Its trick is **"AI memory multitiering"**: only the dense parts of a model stay resident in RAM (at int4, ~9.9GB for GLM-5.2), while the model's thousands of routed experts stream from disk on demand, treating VRAM, RAM, and NVMe as one hierarchy rather than requiring everything to fit in one tier. A GPU is optional, not required — insufficient fast memory only slows things down, it never changes the model's precision.

This is a different tool for a different job than everything else in this document: LM Studio/Ollama/llama.cpp/vLLM all assume the _whole_ model fits in RAM/VRAM (possibly quantized down until it does); Colibri is built around models that are far too large for that on any consumer machine, by design.

**Prebuilt release (no compiler needed):**

```bash
mkdir colibri && tar xzf colibri-v1.8.0-linux-x86_64.tar.gz -C colibri && cd colibri
python3 coli info
```

**From source (Linux/macOS, requires gcc/clang with OpenMP):**

```bash
git clone https://github.com/JustVugg/colibri && cd colibri/c
./setup.sh
pip install -e .    # puts the `coli` launcher on PATH
```

**Windows:** use the prebuilt `coli.cmd chat --model D:\path\to\model` (or double-click `coli.cmd`).

### Downloading or Converting a Model

```bash
# Convert your own safetensors checkpoint to Colibri's format
./coli convert --model /nvme/glm52_i4
```

Pre-converted models are also published on Hugging Face — e.g. `mastouri/GLM-5.2-colibri-int4-g64-with-int8-mtp`. **Disk space is the real prerequisite here, not RAM:** GLM-5.2/5.3 alone needs ~372GB on disk (fast NVMe strongly recommended, since experts stream from it during inference), even though it needs only 16GB of RAM to run.

| Model                    | Disk    | RAM       | GPU                              |
| ------------------------ | ------- | --------- | -------------------------------- |
| OLMoE (7B)               | ~7 GB   | 8 GB      | Not required                     |
| Qwen3.6-35B-A3B          | ~20 GB  | 24 GB     | Optional (CUDA)                  |
| DeepSeek V4 Flash (284B) | ~167 GB | 16 GB min | Optional (NVIDIA GTX 10-series+) |
| GLM-5.3-Flash (321B)     | ~195 GB | 25 GB     | Not required                     |
| GLM-5.2/5.3 (744B)       | ~372 GB | 16 GB min | Not required                     |

### Running Models / OpenAI-Compatible API (Colibri)

Colibri has both a terminal CLI and a browser-based web UI:

```bash
COLI_MODEL=/nvme/glm52_i4 ./coli chat      # CLI: interactive terminal chat
COLI_MODEL=/nvme/glm52_i4 ./coli doctor    # CLI: readiness/diagnostics check
./coli web --model /nvme/glm52_i4          # Web UI: browser dashboard (token/sec, hardware status, live expert-routing "cortex" visualization) + OpenAI-compatible API on the same port
./coli serve --model /nvme/glm52_i4        # Headless: same API as `web`, no dashboard
```

Both serve on **port 8000** by default (`127.0.0.1`), with `/v1/chat/completions`, `/v1/completions`, and `/v1/models` — no API key required unless you set `COLI_API_KEY` yourself:

```bash
curl http://127.0.0.1:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"glm-5.2-colibri","messages":[{"role":"user","content":"hi"}]}'
```

To use with AI CLI tools:

```bash
export OPENAI_API_BASE=http://localhost:8000/v1
export OPENAI_API_KEY=colibri   # required by some tools but ignored unless COLI_API_KEY is set
```

**Notably, Colibri also implements the Anthropic Messages API at `/v1/messages`** on the same port — unlike every other local runtime in this document, [Claude CLI](./CLI.md#claude-cli) can point at it directly (`ANTHROPIC_BASE_URL=http://localhost:8000`) with no LiteLLM translation proxy needed.

**GPU backends** (all optional — build with the flag for your hardware):

```bash
make -C c deepseek-v4 CUDA=1     # NVIDIA (GTX 10-series+)
make -C c deepseek-v4 METAL=1    # Apple Silicon
```

AMD GPUs are supported via **Vulkan** (RADV driver) rather than ROCm/HIP — no separate flag needed, same as the [Vulkan alternative](./STRIX-HALO.md#rocm-vs-vulkan-which-backend) already documented for llama.cpp on this repo's Strix Halo box.

**On this repo's own hardware:** Strix Halo's 128GB unified memory comfortably clears the RAM bar for every model in the table above (GLM-5.2/5.3 needs only 16GB of that 128GB) — the real gate is disk space, since none of these models remotely fit in a typical SSD without planning for it. The 16GB Mac Mini M4 can run OLMoE and not much else on this engine; anything past that needs more RAM than it has, regardless of how little of the model is active per token.

For more information, visit the [Colibri GitHub repository](https://github.com/JustVugg/colibri).

## FreeToken Installation

[FreeToken](https://github.com/FlashML-org/FreeToken) (12.5k+ stars) is another edge-native Mixture-of-Experts serving engine in the same category as [Colibri](#colibri-installation) above — it treats "GPUs, CPUs, host memory, and interconnects as a unified, elastic inference platform" to run 290B+-parameter frontier MoE models (DeepSeek-V4-Flash, Qwen3.6-35B-A3B, GLM-5.2, across MXFP4/NVFP4/FP8/BF16 quantization) on consumer hardware, with an Anthropic/OpenAI-compatible API aimed squarely at coding/tool-calling agents.

> **⚠️ Not usable on this repo's own hardware today.** FreeToken officially supports **NVIDIA RTX 30/40/50-series GPUs only** — no AMD/ROCm and no Apple Silicon/Metal backend has shipped. Both are on the [2026 roadmap](https://github.com/FlashML-org/FreeToken/issues/79) ("AMD: support for AMD GPUs via ROCm", "macOS: a native Metal engine on Apple Silicon Macs") but unshipped as of this writing, and a [feature request for Apple Silicon support](https://github.com/FlashML-org/FreeToken/issues/9) remains open. A community fork exists for AMD ROCm, but it targets RDNA4 desktop cards (RX 9070 XT/9060 XT, gfx1200/gfx1201) — a different GPU generation from Strix Halo's RDNA 3.5 (gfx1151) — so it doesn't confirm support for [this repo's own box](./STRIX-HALO.md) either. Documented here for completeness and to watch for when AMD/Apple Silicon support lands, not as something to install on BosGameM5 or the Mac Mini right now.

**Install with uv (recommended):**

```bash
uv pip install "freetoken[accel]"
```

**Install from source:**

```bash
git clone https://github.com/FlashML-org/FreeToken.git && cd FreeToken
uv venv && source .venv/bin/activate
uv pip install -e ".[accel]"
```

### Running Models / OpenAI-Compatible API (FreeToken)

```bash
ft serve --model ~/models/Qwen3.6-35B-A3B   # --model also accepts a Hugging Face repo id directly
```

Serves on `127.0.0.1:1919` by default, with the OpenAI-compatible `/v1/chat/completions`:

```bash
curl http://127.0.0.1:1919/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "Qwen3.6-35B-A3B",
    "messages": [{"role": "user", "content": "What is a Mixture-of-Experts model?"}],
    "max_tokens": 256,
    "stream": true
  }'
```

It also exposes an Anthropic-compatible endpoint alongside the OpenAI one, per the project's own description — check `docs/cli.md` in the repo for exact routes if you're on supported (NVIDIA) hardware and want to wire it into [Claude CLI](./CLI.md#claude-cli).

Apache 2.0 licensed. For more information, visit the [FreeToken GitHub repository](https://github.com/FlashML-org/FreeToken).

## Strata Installation

[Strata](https://github.com/Niko1221/Strata) (MIT license, 27k+ stars) is a third edge-native MoE engine in the same category as [Colibri](#colibri-installation) and [FreeToken](#freetoken-installation) above, but with an opposite design choice: instead of supporting many MoE architectures, it supports **exactly one model**, [Qwen3.8-Flash-Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next) (125B total parameters, 24,576 routed experts, 10 active per token), and tunes the whole engine around it. The payoff for that narrowness is depth: per-architecture kernels, a built-in speculative-decoding helper model ("guess, then check" — a small model drafts, the full model verifies all the drafted tokens at once, 1.6-1.8x faster for the same output), and hardware-specific default tuning tables rather than one generic fallback path.

Like Colibri's "AI memory multitiering," Strata splits the model's experts across tiers — the busiest few thousand on the GPU, all 24,576 in RAM, a lookup table on the SSD — but a GPU is **required** here, unlike Colibri where it's optional.

### What Strata Needs

|                                |                                                                                                                                                                     |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **GPU (officially supported)** | NVIDIA RTX 20/30/40/50 series, or AMD Radeon RX 7900 XT/XTX, RX 7800 XT/7700 XT, RX 9060 XT, RX 9070/9070 XT, Radeon AI PRO R9700, RX 6800/6900 — 12GB VRAM or more |
| **RAM**                        | 32GB minimum; 64GB runs every model size                                                                                                                            |
| **Disk**                       | ~80GB free, SSD strongly recommended (first start is much faster)                                                                                                   |
| **OS**                         | Windows 10/11 or Linux (native, ready-made engine); Apple Silicon and Strix Halo via source build, see below                                                        |

Older/unofficial hardware runs through opt-in, community-maintained paths in the project's own [`docs/OLDER_GPUS.md`](https://github.com/Niko1221/Strata/blob/main/docs/OLDER_GPUS.md) — notably **Pascal cards including the GTX 10 series** (compute capability 6.1, the same CUDA-12/CUDA-13 split this repo's [ORCHESTRATION.md GS63 section](./ORCHESTRATION.md#pin-cuda-12x--cuda-13-dropped-pascal) already covers for llama.cpp), RDNA1/RDNA2 AMD cards (gfx1010-gfx1030), and Instinct MI50/MI60. None of those paths has a report from a card as small as 6GB — the project's own floor guidance ("12GB VRAM or more... a 2GB GT 1030 cannot hold any of the model") puts a 6GB card well below anything measured; theoretically reachable, not shown to be usable.

### Installing Strata

**Windows:** download/unzip the [repo archive](https://github.com/Niko1221/Strata/archive/refs/heads/main.zip) (or `git clone`), then double-click `START-HERE.bat`.

**Linux:**

```bash
git clone https://github.com/Niko1221/Strata && cd Strata
./setup.sh
```

**macOS (Apple Silicon M1-M5, macOS 15+):**

```bash
xcode-select --install   # Command Line Tools only, not full Xcode
cd Strata && ./setup.sh  # builds the Metal engine from source, ~1-15 minutes
```

Either script detects your GPU/RAM/disk, recommends a model size, downloads it (~70-84GB), and starts the server at `http://127.0.0.1:8080`. **The PC can be slow or unresponsive for 1-3 minutes on first start** while 35-55GB loads into RAM and part of it is locked for the GPU — this is expected, not a hang; don't close the window. Re-running the same script on a later boot starts immediately with nothing re-downloaded; `UPDATE.bat` / `./update.sh` updates without starting.

An AI coding assistant can also drive the whole setup: point it at the repo's `docs/AI_SETUP.md` and let it detect hardware and install — the project ships an [MCP server](https://github.com/Niko1221/Strata/blob/main/docs/MCP_SERVER.md) for exactly this, so a harness can install, start, and stop Strata as a tool call rather than a shell script.

**Strix Halo (gfx1151):** needs a source build via ROCm/HIP, not the generic Linux path above — see [STRIX-HALO.md — Strata on gfx1151](./STRIX-HALO.md#strata-on-gfx1151-strix-halo), where the project's own maintainers measured it on hardware identical in class to this repo's BosGameM5 (a 128GB Ryzen AI Max+ 395 box).

### Picking a Model Size (Strata)

The installer recommends a size by your RAM; every size is the same Qwen3.8-Flash-Next model at a different compression level:

| Your RAM | Recommended                             | Notes                                                                                                                                                 |
| -------- | --------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| 32GB     | Coder                                   | half the experts removed; 91% of the full model's SWE-bench Verified score per the project's own measurement; weaker outside code, including CJK text |
| 48GB     | IQ2_XS (or Q2_0, fastest)               | the larger sizes don't fit                                                                                                                            |
| 64GB     | IQ2_XS (recommended), IQ3_XXS, or IQ3_S | every size fits; IQ3_S is the best quality and the slowest                                                                                            |
| 96GB+    | IQ3_S, or Unsloth's UD-IQ4_XS (~4-bit)  | room for the largest sizes alongside everything else open                                                                                             |

### Running Models / OpenAI- and Anthropic-Compatible API (Strata)

```bash
curl http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "qwen3.8-flash-next", "messages": [{"role": "user", "content": "Hello!"}]}'
```

**Both an OpenAI and a native Anthropic route are served on the same port** — the same no-translation-proxy advantage Colibri has above:

```bash
export OPENAI_API_BASE=http://127.0.0.1:8080/v1
export OPENAI_API_KEY=strata   # ignored unless --api-key was set at startup
```

```bash
export ANTHROPIC_BASE_URL=http://127.0.0.1:8080   # Claude CLI — no LiteLLM translation needed
```

Codex CLI and other OpenAI Responses API clients use `/v1/responses` on the same port.

Other usage notes:

- **Thinking effort** (`off`/`low`/`medium`/`high`) is set in the chat UI's menu or a client's "reasoning effort" field — `off` is fastest, `high` is best for hard problems.
- **Remote/LAN access:** `START-HERE.bat --setup --host 0.0.0.0 --api-key <secret>` (or the Linux/Mac equivalent) — always set a key when doing this, the same caution this repo already gives for LM Studio's lack of built-in auth in [ORCHESTRATION.md — How It's Wired](./ORCHESTRATION.md#how-its-wired).
- **Concurrency:** one request at a time by default; setting `"parallel": 2` in the model's config answers more at once, at a per-answer speed cost — the same trade LM Studio's `numParallelSessions` makes in [ORCHESTRATION.md's prompt-reading section](./ORCHESTRATION.md#choosing-the-model-reading-the-prompt-is-the-bottleneck).
- **Long prompts:** the first message of a session reads in full (~1 minute per 30,000 tokens); follow-ups in the same session are fast.

For more information, visit the [Strata GitHub repository](https://github.com/Niko1221/Strata).

## Comparing Colibri, FreeToken, and Strata

All three exist to run Mixture-of-Experts models too large to fit entirely in RAM/VRAM — the opposite assumption from every other runtime in this document — by keeping only the busiest experts resident and streaming the rest from a slower tier. Where they differ:

|                         | Colibri                                                                                              | FreeToken                                                            | Strata                                                                                                                                                               |
| ----------------------- | ---------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Model scope             | Any MoE architecture — OLMoE (7B) up to GLM-5.2/5.3 (744B), Kimi K3 (2.8T), DeepSeek V4 Flash (284B) | DeepSeek-V4-Flash, Qwen3.6-35B-A3B, GLM-5.2 (290B+)                  | **One model**: Qwen3.8-Flash-Next (125B)                                                                                                                             |
| GPU requirement         | Optional — CPU-only works, just slower                                                               | Required, NVIDIA only                                                | Required                                                                                                                                                             |
| GPU vendors             | NVIDIA, AMD (Vulkan/RADV), Apple Metal                                                               | NVIDIA RTX 30/40/50 only (officially)                                | NVIDIA, AMD (ROCm/HIP), Apple Metal                                                                                                                                  |
| Strix Halo (gfx1151)    | Confirmed path — Vulkan, same backend already used for llama.cpp on this hardware                    | Not supported; community ROCm fork targets discrete RDNA4 cards only | **Confirmed by the project's own maintainers** on an identical-class 128GB Ryzen AI Max+ 395 box — see [STRIX-HALO.md](./STRIX-HALO.md#strata-on-gfx1151-strix-halo) |
| Mac Mini-class (16GB)   | OLMoE (7B) only                                                                                      | Not supported (NVIDIA-only)                                          | Below every tested floor — the smallest reported Mac config is 32GB, streamed                                                                                        |
| GS63-class (6GB Pascal) | Could run OLMoE; GPU optional                                                                        | Not supported (needs Turing/Ampere+)                                 | On the experimental CUDA-12/sm_61 path, but below the project's own recommended 12GB floor and unreported at this size                                               |
| API surface             | OpenAI + native Anthropic `/v1/messages`                                                             | OpenAI + Anthropic-compatible (per project docs)                     | OpenAI + native Anthropic `/v1/messages` + OpenAI Responses API                                                                                                      |
| Maturity                | Established, community HF quants exist                                                               | 12.5k+ stars, Apache 2.0, active roadmap                             | ~27k stars, MIT, fast-moving (multiple releases/week), maintainer-reported benchmarks only                                                                           |

**For this fleet specifically:** Colibri is the most broadly useful of the three right now — it's the only one confirmed to need no new GPU backend on Strix Halo (the same Vulkan path llama.cpp already uses there) and the only one with a real story, even if a weak one, on every machine in the fleet. Strata is the one worth installing deliberately rather than opportunistically: its maintainers measured it on hardware in the same class as this repo's own Strix Halo box, and if Qwen3.8-Flash-Next proves out, it's a purpose-built faster successor to the dense `qwen3.8-27b` already in the heavy-reasoning slot, not a new model family to learn. FreeToken has nothing to offer this fleet until AMD/Apple Silicon support ships. See [ORCHESTRATION.md — Edge MoE Engines Across the Fleet](./ORCHESTRATION.md#edge-moe-engines-colibri--freetoken--strata-across-the-fleet) for the per-machine detail.

[tandem.cpp](#tandemcpp-installation) above solves a related problem (cache hot experts in VRAM, spill the rest) but isn't a fourth option here yet — it's a llama.cpp patch, not a standalone engine, and its AMD path hasn't been tuned past a discrete gfx1100 card.

## Magnitude Installation

[Magnitude](https://magnitude.dev/) (Apache 2.0, [github.com/magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)) is a local inference server built in Rust on top of llama.cpp. Its pitch is automating the busywork this whole document otherwise walks through by hand: it profiles your chip, memory, and bandwidth, ranks the model catalog by fit for your hardware, then downloads, tunes, and serves whichever model you pick — loading it into memory on the first request and unloading it again when idle or when the machine needs the RAM back.

```bash
npm i -g @magnitudedev/cli
# or: bun add -g @magnitudedev/cli / pnpm add -g @magnitudedev/cli / yarn global add @magnitudedev/cli
magnitude setup
```

`magnitude setup` registers a background service that starts at login (see below) and walks you through picking your first model.

### Service Management (Magnitude)

```bash
magnitude service install
magnitude service start
magnitude service status
magnitude service stop
magnitude service uninstall
```

This is the same problem this repo's own [`orchestration/systemd/` and `orchestration/launchd/`](./ORCHESTRATION.md#starting-and-supervising-the-fleet) files solve by hand for `llama-server`/`mlx_lm.server` — Magnitude manages its own service registration instead of you writing a unit file.

### Models and Catalog (Magnitude)

```bash
magnitude catalog list
magnitude catalog pull <model-id>
magnitude catalog remove <model-id>
magnitude models status
magnitude models load <model-id>
magnitude models stop
```

It also discovers GGUF files already sitting in your Hugging Face Hub cache (checks `HF_HUB_CACHE`, `HUGGINGFACE_HUB_CACHE`, `HF_HOME`, `XDG_CACHE_HOME` in that order, falling back to `~/.cache/huggingface/hub`) — models you've already downloaded for another tool don't need re-fetching. See [PREREQUISITES.md — Hugging Face Hub CLI](./PREREQUISITES.md#hugging-face-hub-cli-hf) for managing that shared cache directly (`hf cache ls/rm/prune`) across every tool in this document, not just Magnitude.

### OpenAI- and Anthropic-Compatible API (Magnitude)

The service listens on loopback:

```text
OpenAI-compatible:    http://127.0.0.1:10100/inference/v1
Anthropic-compatible: http://127.0.0.1:10100/inference/anthropic
```

The Anthropic-compatible route is genuinely useful — it means [Claude CLI](./CLI.md#claude-cli) can point at Magnitude directly on the same machine with no [LiteLLM translation proxy](./PROVIDERS.md#litellm) needed, unlike most other OpenAI-only runtimes in this document.

### Connecting to Harnesses (Magnitude)

```bash
magnitude connections add <harness> [--set-model <model-id>] [--install-skill]
magnitude connections sync [harness]
magnitude connections list
magnitude connections remove <harness>
```

Documented harnesses: Pi, OpenCode, Hermes, OpenClaw, Codex, [Claude CLI](./CLI.md#claude-cli), Oh My Pi, and Cline — covering [several entries already in CLI.md](./CLI.md). Note per Magnitude's own docs: "Codex and Claude Code connections depend on the Magnitude background service" being up.

### Confirmed on Real Hardware: Discovery Doesn't Adopt Arbitrary Local GGUFs

Tested directly on this repo's own GS63 (GTX 1060 6GB), Magnitude 0.0.14, after bridging 7 already-downloaded LM Studio models into the exact Hugging Face cache path the running service was configured with (confirmed via `systemctl --user status magnitude.service` showing `--hf-cache /home/<user>/.cache/huggingface/hub`) and independently verifying the bridge itself was well-formed (`huggingface_hub`'s own `scan_cache_dir()` found all 7 repos, zero warnings — see [PREREQUISITES.md — Bridging Already-Downloaded LM Studio Models](./PREREQUISITES.md#bridging-already-downloaded-lm-studio-models-hf)):

```text
magnitude catalog status
  Discovery: Complete - 0 models found
  Assessment: Complete - 59 of 59 models assessed

magnitude catalog list
  No catalog models are compatible with this computer.
```

Two real findings, not just an unverified doc claim:

- **"Discovers GGUF packages already in your Hugging Face Hub cache" does not mean "any valid GGUF you already have."** It found zero of 7 correctly-bridged, structurally-valid community models (`lmstudio-community`, `tensorblock`, `allenai`, official `Qwen` repos). The most likely explanation, based on `magnitude docs cli`'s own description ("`catalog` owns model discovery... reviewed model choices"), is that discovery specifically means _"one of Magnitude's own curated catalog entries that happens to already be cached,"_ not general-purpose adoption of whatever GGUFs you point it at. `RUST_LOG=debug` on the systemd service produced no relevant log output to confirm this further — Magnitude ships as a closed-source binary, so this is inference from behavior, not a verified root cause.
- **None of Magnitude's 59 catalog models were compatible with this hardware at all** (a GTX 1060 6GB card plus a 15GB-RAM Intel iGPU host) — independent of anything bridged. If your hardware is below whatever floor Magnitude's catalog targets, `catalog list` and `catalog recommendations` will come back empty regardless of what's in your Hugging Face cache.

**Practical upshot:** the bridging script in [PREREQUISITES.md](./PREREQUISITES.md#bridging-already-downloaded-lm-studio-models-hf) still delivers its `hf`-side benefit reliably (visible in `hf cache ls`, skips re-download on a future `hf download` for the same repo) — that part doesn't depend on Magnitude at all. Don't expect it to also make Magnitude usable with your existing LM Studio downloads, and don't assume Magnitude's catalog has anything for hardware in this class until `magnitude catalog list` says otherwise on your actual machine.

### What's Unconfirmed

> **⚠️ Verify these against your own hardware before relying on this document's other per-machine setups over it.** (The GS63 finding above is now confirmed, not just flagged — these three are still genuinely open.)
>
> - **Network binding isn't documented either way.** The service listens on `127.0.0.1`; nothing in the published docs confirms whether it can bind to `0.0.0.0` for LAN access from another machine. If it can't, Magnitude is a same-box tool — useful as a drop-in for a single machine's server, but [this repo's three-machine setup](./ORCHESTRATION.md) would still need its LiteLLM router in front, same architecture as today, just with Magnitude swapped in for the hand-run `llama-server`/`mlx_lm.server` processes.
> - **AMD/ROCm depth for Strix Halo-class hardware is unclear.** Magnitude's own site claims AMD GPU support; the technical docs available at time of writing only explicitly name "Metal or CUDA" as detected acceleration. Whether that extends properly to gfx1151/ROCm (or falls back to Vulkan, or CPU) isn't spelled out — check `magnitude models status` on your actual [Strix Halo box](./STRIX-HALO.md#magnitude-on-gfx1151-strix-halo) before assuming GPU offload is happening. Given the GS63 finding above, also don't assume the catalog has anything compatible for that hardware either until `magnitude catalog list` confirms it.
> - **No MLX on Apple Silicon.** Magnitude is llama.cpp everywhere, including Mac. This document's own [MLX section](#mlx-installation-macos-only) and [MAC-MINI-M4.md](./MAC-MINI-M4.md#alternative-runtimes-ollama-and-lm-studio) both note MLX edges out llama.cpp's Metal backend on Apple Silicon — so Magnitude on a memory-constrained 16GB Mac Mini specifically could be a step down from the MLX setup already recommended there, not an upgrade.

For more information, visit [magnitude.dev](https://magnitude.dev/) and the [Magnitude documentation](https://docs.magnitude.dev/).
