# GenMagic Dify Video, Image & Batch API Workflows (DSL + OpenAPI v1.1.0)

Ready-to-import **Dify** `.yml` workflow/chatflow DSL templates + an OpenAPI 3.1 schema (`v1.1.0`) covering single-asset video generation and the **spend-capped 100-item Batch Video & Image API** for the official [GenMagic Dify Marketplace Plugin](https://marketplace.dify.ai/plugin/genmagic/genmagic).

## Included Files

- `openapi/genmagic-videos-openapi.yaml` - **OpenAPI 3.1 v1.1.0** Custom Tool spec for Dify with `createVideo`, `getVideo`, `createBatch` (`POST /api/v1/batches` with `$0` `estimate_only` dry-run quotes, hard `max_total_cents` spend cap, and optional completion `webhook_url`), and `getBatch` (`GET /api/v1/batches/{id}`).
- `workflows/01-multi-scene-video-director.yml` - Workflow DSL: brief -> LLM prompt director -> `genmagic/generate_video` (Veo 3.1 Lite / Seedance 2.5 / HappyWan / Grok Imagine).
- `workflows/02-ecommerce-product-video-ad.yml` - HTTP Workflow DSL: product name + photo URL -> `POST /api/v1/videos` image-to-video job.
- `workflows/03-video-studio-agent-chatflow.yml` - Agent Chatflow DSL equipped with `generate_video`, `check_video`, and `generate_image`.

## Setup

1. Install **GenMagic** from the Dify Plugin Marketplace (`genmagic/genmagic`), or import `openapi/genmagic-videos-openapi.yaml` directly as a Dify Custom Tool for full Batch API (`createBatch` + `getBatch`) support.
2. Get your pay-as-you-go API key ($0.50 free verified starter credit, top-ups from $5, optional Auto Top-Up with monthly cap) at [genmagic.co/get-api-key](https://genmagic.co/get-api-key?utm_source=github&utm_medium=repo&utm_campaign=dify-video-workflows).
3. In Dify Studio, click **Import DSL file** and choose any file in `workflows/`, or paste `openapi/genmagic-videos-openapi.yaml` under **Tools > Custom**.

## Commercial Models Supported on One API Key

- **Video**: `meta/muse-video-2` (fast commercial UGC/product clips with native audio), `kwaivgi/kling-v4.5-preview`, `google/veo-3.1-lite`, `google/veo-3.1-fast`, `bytedance/seedance-2.5-flash`, `alibaba/happywan` (up to 45s), `black-forest-labs/flux-3-1-video`, `x-ai/grok-imagine-video-1.5-lite`.
- **Images**: `google/gemini-nano-banana-3` (e-commerce & studio product photography), `openai/gpt-image-2.6`, `black-forest-labs/flux-3-1`, `recraft/recraft-v4.1-vector` (editable SVG).
- **Batch API**: 1-12 items per request pay-as-you-go, up to 100 items per request on Pro ($18/mo), Studio ($49/mo), and Team ($149/mo) plans. Failed renders always cost $0.

Full API & Batch docs: [genmagic.co/batch-video-api](https://genmagic.co/batch-video-api?utm_source=github&utm_medium=repo&utm_campaign=dify-video-workflows)

## Live 43-Model Commercial Cost Estimator & Agency Plans

- **[Interactive 43-Model Agency & API Cost Estimator](https://founden-bot.github.io/ai-video-agency-kit/)**: live per-second pricing across Meta Muse Video 2, Seedance 2.6 Flash & Edit, Kling 4.5, Veo 3.1, Wan 3.0, and HappyWan with copyable Batch API payloads.
- **[1-Click Google Colab Batch Pipeline](https://colab.research.google.com/github/founden-bot/ai-video-agency-kit/blob/main/notebooks/commercial_video_batch_pipeline.ipynb)** & **[StackBlitz Remotion Starter](https://stackblitz.com/github/founden-bot/ai-video-agency-kit/tree/main/remotion-commercial-ad-starter)**
- **Pay-per-result packs ($5 to $1,000, valid 12 months, Holiday +20% bonus through Jan 1) & Studio ($49/mo, $490/yr) / Agency ($149/mo, $1,490/yr) plans**: [genmagic.co/pricing](https://genmagic.co/pricing?utm_source=github-workflows&utm_medium=readme&utm_campaign=commercial-dec30)
