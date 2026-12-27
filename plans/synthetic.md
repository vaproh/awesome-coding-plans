---
title: "Synthetic"
price: "$9-300/mo"
type: "Paid"
priceRange: "Premium"
quotaModel: "Mixed"
bestForTags: ["solo", "api", "heavy"]
modelAccess: "Multi-model"
flags: ["open-source", "offline"]
updated: "2026-12-26"
website: "https://synthetic.new/pricing"
models: "Kimi K3.1 Pro, GLM 5.3/5.3-Flash, GLM 4.7 Flash, Qwen3.8 27B, GPT-OSS-120B, DeepSeek V4.1 Flash, Inkling 2 Mini, Amazon Ergo"
quota: "Go $9 / Standard $30 / Big $90 / Bigger $300 per mo; weekly regenerating credit quota, 1 reset/mo; Fast + Infinite modes on Big+"
bestFor: "Privacy-focused users wanting flat-fee open-weight access"
---

# Synthetic

**Website:** [synthetic.new/pricing](https://synthetic.new/pricing)

Flat-fee subscription for open-weight models on private infrastructure in North America and Europe. No training on your data.

### Models

| Model | Notes |
|-------|-------|
| `Kimi K3.1 Pro` | Flagship reasoning |
| `GLM 5.3` (Beta) | Zhipu flagship |
| `GLM 5.3 Flash` | Fast multimodal |
| `GLM 4.7 Flash` | Lightweight |
| `Qwen 3.8 27B` | Open model |
| `DeepSeek V4.1 Flash 1214` | Fast coding |
| `GPT-OSS-120B` | OpenAI open weights |
| `Inkling 2 Mini` (Beta) | Thinking Machines |
| `Amazon Ergo` (Beta) | Amazon open model |

### Plans

| Tier | Price | Quota | Notes |
|------|-------|-------|-------|
| **Go** | $9/mo | Weekly regenerating credit quota | Extra usage at API pricing, 1 free reset/mo |
| **Standard** | $30/mo | Larger weekly quota | Extra usage, 1 reset/mo |
| **Big** | $90/mo | Big weekly quota | Higher priority, **Fast mode** (2× faster, 2× quota) + **Infinite mode** |
| **Bigger** | $300/mo | Largest weekly quota | Higher priority, Fast + Infinite modes |

### How Usage Works

- **Weekly credit quota** regenerates over the week; credits apply at discounted model rates. No separate 5-hour or monthly cap.
- **1 free usage reset** per month included; extra usage billed at API pricing.
- **Fast mode** (Big/Bigger only) runs up to 2× faster and consumes 2× quota per request.
- **Infinite mode** (Big/Bigger only) doesn't count against rate limits but runs slower; currently DeepSeek V4.1 Flash only.
- Token allowances vary by model; e.g. on Standard, 7.32B GPT-OSS-120B tokens/month or 157M Kimi K3.1 Pro tokens/month.

### Key Features
- **Anthropic-compatible endpoint** — drops into Claude Code
- **OpenAI-compatible endpoint** — works with any agent
- **Private infrastructure** — GPUs in North America and EU, no prompt retention or training
- **Codebase indexing** included (via Nomic embeddings)
- **Web Search API** included
