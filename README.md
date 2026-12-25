<p align="center">
  <img src="assets/banner.svg" alt="Neon Banana (Live Nano Banana 3 Beta) ComfyUI Custom Nodes by BeatAPI" width="100%" />
</p>

# Neon Banana (Live Nano Banana 3 Beta) ComfyUI Custom Nodes — Live 1K–8K Cloud Inference (by BeatAPI)

[![CI](https://github.com/BeatAPI/neon-banana-comfyui/actions/workflows/ci.yml/badge.svg)](https://github.com/BeatAPI/neon-banana-comfyui/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/BeatAPI/neon-banana-comfyui?style=flat-square&color=1258ff)](https://github.com/BeatAPI/neon-banana-comfyui/releases)
[![Powered by BeatAPI](https://img.shields.io/badge/Powered%20by-BeatAPI-1258ff?style=flat-square)](https://beatapi.io/nano-banana-3-api)
[![ComfyUI Custom Nodes](https://img.shields.io/badge/ComfyUI-Custom%20Nodes-10b981?style=flat-square)](https://github.com/BeatAPI/neon-banana-comfyui)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

> **Live on BeatAPI:** **LIVE NOW ON BEATAPI (`nano-banana-3-beta`):** **Neon Banana** (Google Antigravity IDE codename) is live on BeatAPI as **`nano-banana-3-beta`** at **[beatapi.io/nano-banana-3-api](https://beatapi.io/nano-banana-3-api)** — **1K/2K `$0.025/img`** (50% off 2K), **4K `$0.035/img`** (69% off), **8K `$0.05/img`** (**85% off Google’s `$0.3402` list**). Supports `background: "transparent"`, `upscale: true`, `layers: true`, 1–3 PDF `documents`, and MP4/YouTube `videos`.

Run **live BeatAPI `nano-banana-3-beta`** inside ComfyUI with **zero local GPU VRAM** and **zero third-party HTTP dependencies** (Python stdlib `urllib.request`). Supports **1K–8K generation ($0.025–$0.05/img, up to 85% off Google)**, **`background: "transparent"` RGBA PNGs**, **`upscale: true`**, **`layers: true`**, **PDF `documents`**, and **MP4/YouTube `videos`** inputs.

- **Live Nano Banana 3 API Page & Playground:** [beatapi.io/nano-banana-3-api](https://beatapi.io/nano-banana-3-api)
- **110+ Source-Linked Prompt Gallery (EN/ZH/JA):** [beatapi.io/nano-banana-3-prompts](https://beatapi.io/nano-banana-3-prompts?utm_source=github&utm_medium=referral&utm_campaign=neon-banana-comfyui) · [BeatAPI/awesome-nano-banana-3-prompts](https://github.com/BeatAPI/awesome-nano-banana-3-prompts)
- **Launch Guide & SDK Breakdown:** [What Is Nano Banana 3.0? Release Timeline, SDK 3.8.0 & Real Use Cases](https://beatapi.io/blog/what-is-nano-banana-3)
- **All BeatAPI Models:** [beatapi.io/models](https://beatapi.io/models)
- **Get a BeatAPI API Key:** [beatapi.io/dashboard/apikeys](https://beatapi.io/dashboard/apikeys)

## Architecture

```mermaid
flowchart LR
  A["ComfyUI Canvas (Local IMAGE Tensors)"] --> B["BeatAPI Neon Banana Custom Nodes"]
  B -->|"Optional local media"| C["POST /v1/files"]
  C -->|"Public HTTPS URL"| B
  B -->|"Idempotency-Key + model=nano-banana-3-beta"| D["POST /v1/images/tasks"]
  D -->|"task_id"| E["Poll GET /v1/tasks/{id} or Webhook"]
  E -->|"succeeded"| F["PNG / JPEG Image URL + Usage Receipt"]
  E -->|"failed / moderated"| G["100% Automatic Refund"]
```

## Included Node & Parameters (`BeatAPINeonBananaImageNode`)

Category: **`BeatAPI/Neon Banana`**

| Input / Output | Direction | Type | Description |
| --- | --- | --- | --- |
| `prompt` | Required | `STRING` | Generation or edit prompt (automatically omitted in `upscale` mode; optional in `layers` mode). |
| `model` | Required | `ENUM` | Defaults to live `nano-banana-3-beta`; also supports `nano-banana-2.1`, `nano-banana-pro`, `nano-banana-2`. |
| `resolution` | Required | `ENUM` | `1K` ($0.025), `2K` ($0.025), `4K` ($0.035), `8K` ($0.05 — 85% off Google). |
| `aspect_ratio` | Required | `ENUM` | All 14 official presets (`1:1` through `8:1`) + `auto`. |
| `output_format` | Required | `ENUM` | `png` or `jpeg` (forced `png` for `transparent` background and `layers` mode). |
| `mode` | Optional | `ENUM` | `generate_or_edit`, `upscale` (`upscale: true`), or `layers` (`layers: true`). |
| `background` | Optional | `ENUM` | `auto`, `opaque`, or `transparent` (alpha PNG returned as RGBA tensor). |
| `document_pdf_url` / `video_url` | Optional | `STRING` | Public HTTPS PDF or MP4/YouTube URL read before drawing. |
| `reference_image_1` / `reference_image_2` | Optional | `IMAGE` | ComfyUI `IMAGE` tensors uploaded automatically to `POST /v1/files`. |
| `image` / `image_url` / `task_id` | Output | `IMAGE` / `STRING` | Decoded RGBA ComfyUI `IMAGE` tensor ready for `SaveImage`, plus CDN URL & task ID. |

## Installation

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/BeatAPI/neon-banana-comfyui.git
cd neon-banana-comfyui
pip install -r requirements.txt
```

Export `BEATAPI_API_KEY` from [beatapi.io/dashboard/apikeys](https://beatapi.io/dashboard/apikeys) before launching ComfyUI.

## Ready-to-Import ComfyUI Workflows

- [`workflows/text-to-image.json`](workflows/text-to-image.json) — Text-to-image node wired directly into ComfyUI `SaveImage`.
- [`workflows/image-edit.json`](workflows/image-edit.json) — `LoadImage` → live `nano-banana-3-beta` reference editing → `SaveImage`.

## Neon Banana Is Live on BeatAPI as `nano-banana-3-beta`

**Neon Banana** (the pre-release codename spotted in Google Antigravity IDE alongside `Gempix 3 Pro` / `GEMPIX 3`) is **live in production on BeatAPI** as **`nano-banana-3-beta`** — **1K/2K `$0.025/img`** (50% off 2K), **4K `$0.035/img`** (69% off), **8K `$0.05/img`** (**85% off Google’s `$0.3402` list**). Visit **[beatapi.io/nano-banana-3-api](https://beatapi.io/nano-banana-3-api)** and explore **[110+ source-linked prompts](https://beatapi.io/nano-banana-3-prompts)**.

## Production Prompt & Workflow Cookbook (`nano-banana-3-beta`)

### Recipe 1: Transparent Glass & Neon Studio Cutouts (`background: "transparent"`)
> *"Macro commercial cutout of a translucent cobalt-and-amber glass speaker with crisp #22D3EE rim glow and refraction caustics, clean transparent background."*
- Params: `model: "nano-banana-3-beta"`, `resolution: "2K"`, `output_format: "png"`, `background: "transparent"` (**$0.025/img**).

### Recipe 2: Background & Foreground PNG Layer Split (`layers: true`)
- Pass `images: [source_url]`, `layers: true`, `resolution: "2K"`, `output_format: "png"`, optional `prompt: "Separate the product, label, and studio background."`.

### Recipe 3: PDF-to-Infographic, Video-to-Poster & 8K Upscaling
- Pass 1–3 PDFs via `documents`, 1 MP4/YouTube URL via `videos`, or enlarge an approved frame to 8K with `upscale: true`, `resolution: "8K"` (**$0.05/img**, no `prompt`, no `aspect_ratio`).

## Why Use BeatAPI for Neon Banana?

| Capability | BeatAPI (`nano-banana-3-beta`) | Typical Third-Party Wrappers |
| --- | --- | --- |
| **Verified Pay-As-You-Go Rates** | 1K (nano-banana-3-beta): **$0.025**/img · 2K (nano-banana-3-beta): **$0.025**/img · 4K (nano-banana-3-beta): **$0.035**/img | Often marked up or bundled into expiring credits |
| **Pricing Benchmark** | BeatAPI $0.025 (1K/2K) · $0.035 (4K) · $0.05 (8K) vs Google official $0.0336 / $0.0504 / $0.113 / $0.3402 (up to 85% off) | Opaque credit multipliers |
| **Failed / Moderated Jobs** | **100% automatic refund** to balance | Frequently non-refundable |
| **Idempotency & Retries** | Native `Idempotency-Key` header prevents duplicate charges | Rare or manual |
| **Unified Multi-Model Gateway** | One Bearer key unlocks image, video, audio, and LLM routes on `api.beatapi.io` | Separate keys & schemas per vendor |
| **Zero-Code Day-0 Upgrade** | Override `BEATAPI_MODEL` when next-gen model ID ships | Hardcoded routes require rewrites |

## Verified Live BeatAPI Pricing (`nano-banana-3-beta`)

| Tier | BeatAPI Rate | Savings vs Google Official List |
| --- | --- | --- |
| `1K (nano-banana-3-beta)` | **$0.025** / image | 26% off Google list ($0.0336/img) |
| `2K (nano-banana-3-beta)` | **$0.025** / image | 50% off Google list ($0.0504/img) |
| `4K (nano-banana-3-beta)` | **$0.035** / image | 69% off Google list ($0.1130/img) |
| `8K (nano-banana-3-beta)` | **$0.05** / image | 85% off Google list ($0.3402/img · defaults to jpeg) |

## Live Gateway Contract & Practical Notes

- **Gateway Base URL:** `https://api.beatapi.io`
- **Create Task Endpoint:** `POST /v1/images/tasks`
- **Task Status Endpoint:** `GET /v1/tasks/{task_id}`
- **Media Upload Endpoint:** `POST /v1/files` (raw binary body + exact `Content-Type` + explicit `Content-Length`)
- **Default Live Model:** `nano-banana-3-beta` (selectable live models: `nano-banana-3-beta`, `nano-banana-2.1`, `nano-banana-pro`, `nano-banana-2`)
- Live BeatAPI gateway model ID: **`nano-banana-3-beta`** (`POST /v1/images/tasks`, strict OpenAPI schema `additionalProperties: false`).
- **Transparent PNG:** set `background: "transparent"` + `output_format: "png"` (cannot combine `transparent` with `jpeg`).
- **Upscale (`upscale: true`):** enlarges 1 image in `images` without redrawing — send **no `prompt`**, omit `aspect_ratio`, and set `resolution` to `2K`, `4K`, or `8K`.
- **Layer Split (`layers: true`):** splits 1 image in `images` into background + transparent PNG foreground layers (`prompt` optional, `resolution` `1K`/`2K`, `output_format: "png"`).
- **PDF & Video Grounding:** pass 1–3 PDFs (`documents`) or 1 MP4/YouTube URL (`videos`) before generating.

## Troubleshooting & HTTP Status Codes

| HTTP Status | Meaning | How to Fix |
| --- | --- | --- |
| `401 Unauthorized` | Missing or invalid `BEATAPI_API_KEY` | Generate or rotate your Bearer key at [beatapi.io/dashboard/apikeys](https://beatapi.io/dashboard/apikeys). |
| `402 Payment Required` | Insufficient USD balance for selected tier | Top up your BeatAPI balance; failed jobs are refunded automatically. |
| `413 / 415` | Upload file exceeds size limit or unsupported MIME | Keep images/audio ≤ 50 MB and videos ≤ 100 MB; send raw bytes with exact `Content-Type` & `Content-Length`. |
| `422 Unprocessable Entity` | Parameter outside live model contract | Verify resolution, aspect ratio, duration, and reference counts against the live model spec. |
| `429 Too Many Requests` | Short-term burst rate limit hit | Respect `Retry-After` and reuse the same `Idempotency-Key` when retrying safely. |
| `status: "failed"` | Upstream render or safety check failed | Inspect `task.error.message`; BeatAPI automatically refunds failed tasks. |

## Frequently Asked Questions (FAQ)

### 1. Is Neon Banana officially launched and available on BeatAPI?
Yes! **Neon Banana** (Google Antigravity IDE’s codename for **Nano Banana 3**) is **live now on BeatAPI** as **`nano-banana-3-beta`** (`POST /v1/images/tasks`) at **1K/2K `$0.025`**, **4K `$0.035`**, and **8K `$0.05`** (up to 85% off Google official list). See [beatapi.io/nano-banana-3-api](https://beatapi.io/nano-banana-3-api) and [110+ source-linked prompts](https://beatapi.io/nano-banana-3-prompts).

### 2. How much does it cost to run Neon Banana via BeatAPI?
Verified live BeatAPI `nano-banana-3-beta` rates: 1K $0.025 (26% off) · 2K $0.025 (50% off) · 4K $0.035 (69% off) · 8K $0.05 (85% off Google’s $0.3402 list). There is no monthly seat subscription—you only pay for succeeded output images.

### 3. How do I switch between `nano-banana-3-beta`, `nano-banana-2.1`, and `nano-banana-pro`?
Pass the `model` parameter or set `BEATAPI_MODEL` (default `nano-banana-3-beta` from $0.025/img; `nano-banana-2.1` from $0.016/img; `nano-banana-pro` from $0.039/img). All variants share BeatAPI's exact same `POST /v1/images/tasks` and `GET /v1/tasks/{task_id}` contract.

### 4. Does live `nano-banana-3-beta` support transparent PNGs, upscaling, layer splitting, PDFs, and videos?
Yes. Live BeatAPI `nano-banana-3-beta` supports **`background: "transparent"`** alpha PNGs, **`upscale: true`** (2K/4K/8K without redrawing), **`layers: true`** (background + transparent PNG foreground layers at 1K/2K), **1–3 PDF `documents`**, **1 MP4/YouTube `videos`** input, **up to 14 reference images**, and **8K output for $0.05/img** (85% off Google list).

### 5. Do I get charged if a generation fails or hits content moderation?
No. BeatAPI automatically refunds 100% of the task charge when a job ends in `failed` or `canceled` status, and every `POST` request includes an `Idempotency-Key` to prevent duplicate billing on network retries.

### 6. Do I need a local GPU with high VRAM to run these ComfyUI nodes?
No. All inference runs remotely on BeatAPI’s infrastructure. Your ComfyUI machine only converts input `IMAGE` tensors to PNG and uploads them to `POST /v1/files` using Python’s built-in `urllib.request` (zero extra HTTP dependencies).

## Running Tests

```bash
python3 -m unittest discover -s tests -v
```

## Related BeatAPI Projects

- **Nano Banana 3 vs GPT Image 2.6 (4 Locales):** [beatapi.io/blog/nano-banana-3-vs-gpt-image-2-6](https://beatapi.io/blog/nano-banana-3-vs-gpt-image-2-6)
- **Live BeatAPI Model Page & Playground:** [beatapi.io/nano-banana-3-api](https://beatapi.io/nano-banana-3-api)
- **110+ Nano Banana 3 Prompt Gallery (EN/ZH/JA):** [beatapi.io/nano-banana-3-prompts](https://beatapi.io/nano-banana-3-prompts)
- **Nano Banana 3.0 Launch & Neon Banana Timeline:** [beatapi.io/blog/what-is-nano-banana-3](https://beatapi.io/blog/what-is-nano-banana-3)
- **Nano Banana 2.1 API ($0.016/img):** [beatapi.io/nano-banana-2-1-api](https://beatapi.io/nano-banana-2-1-api)
- **Nano Banana Pro API ($0.039/img):** [beatapi.io/nano-banana-pro-api](https://beatapi.io/nano-banana-pro-api)
- **BeatAPI/awesome-nano-banana-3-prompts:** [github.com/BeatAPI/awesome-nano-banana-3-prompts](https://github.com/BeatAPI/awesome-nano-banana-3-prompts)
- **All BeatAPI Models:** [beatapi.io/models](https://beatapi.io/models)
- **MCP Server (Claude / Cursor / Glama):** [BeatAPI/neon-banana-mcp](https://github.com/BeatAPI/neon-banana-mcp)
- **n8n Community Node:** [BeatAPI/n8n-nodes-neon-banana](https://github.com/BeatAPI/n8n-nodes-neon-banana)
- **Python / Node.js / cURL Starter Kit:** [BeatAPI/neon-banana-api](https://github.com/BeatAPI/neon-banana-api)
- **BeatAPI CLI & Agent Skill:** [BeatAPI/beatapi-cli](https://github.com/BeatAPI/beatapi-cli) · [BeatAPI/beatapi-skill](https://github.com/BeatAPI/beatapi-skill)

## License

MIT — see [LICENSE](LICENSE).
