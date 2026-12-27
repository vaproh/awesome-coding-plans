---
title: "OpenRouter"
price: "Free / PAYG"
type: "Freemium"
priceRange: "Free"
quotaModel: "Requests"
bestForTags: ["solo", "api", "light"]
modelAccess: "Aggregator"
flags: ["byok", "multimodal"]
updated: "2026-12-26"
website: "https://openrouter.ai"
models: "700+ models (25+ free); free 50 reqs/day (20/min), 1,000/day after $10 credits"
quota: "Free 50 reqs/day (20/min); PAYG at list price + 5.5%/8% platform fee"
bestFor: "Devs wanting one API endpoint for hundreds of models"
---

# OpenRouter

**Website:** [openrouter.ai](https://openrouter.ai) | **Pricing:** [openrouter.ai/pricing](https://openrouter.ai/pricing)

Multi-model API gateway with select models free (limited). Access 700+ models across 100+ providers through one endpoint.

### Free Models (50 reqs/day, 20/min; 1,000/day after $10 credits)

| Model | Provider |
|-------|----------|
| `Nemotron 3.5 Super VL` / `Nemotron 3 Ultra` | NVIDIA |
| `Decider V1.3` | Rotating selection |
| `openrouter/free` | Auto-routes to a suitable free model |
| And more rotating selection (25+ free) | |

### Plans

| Tier | Price | Notes |
|------|-------|-------|
| **Free** | $0 | 50 requests/day (20/min) on `:free` models; 1,000/day after $10 credits (limit raises from $9 after fees); failed attempts count |
| **PAYG Standard** | Per-token + 5.5% platform fee | All 700+ models at list price |
| **PAYG Business** | Per-token + 8% platform fee | Higher limits, SSO |

### Key Features
- **One API, 700+ models** — OpenAI-compatible endpoint
- **Free tier** — 50 req/day on `:free` models, 1,000/day with $10 credits
- **No inference markup** — pay provider list price + platform fee on credit purchases
- **Auto-routing** — fallback between providers
