---
title: "Standard Compute"
price: "$19/mo"
type: "Paid"
priceRange: "Mid"
quotaModel: "Credits"
bestForTags: ["solo", "heavy", "agent", "api"]
modelAccess: "Frontier"
flags: ["open-source"]
updated: "2026-12-26"
website: "https://standardcompute.com/coding-subscription"
models: "GPT-6.3 Astra/6.1 Sol, Claude Opus/Sonnet 5.6/5.5, Gemini 4, DeepSeek V4.1, Qwen, Kimi, GLM via smart routing"
quota: "$19/$39/$89/$249/$499 per mo with equal compute budget; Growth $999, Scale $2,499; no 5h/weekly windows"
bestFor: "Heavy users wanting flat-rate access to all frontier models"
---

# Standard Compute

**Website:** [standardcompute.com](https://standardcompute.com/coding-subscription)

Flat-rate subscription with access to frontier and open models via smart routing. One fixed monthly compute budget per plan, spent at each model's token rate; no session windows.

### Models (smart-routed or pinned)

| Category | Models |
|----------|--------|
| **Frontier** | GPT-6 family (GPT-6.3 Astra/6.1 Sol), Claude Opus/Sonnet 5.6/5.5, Gemini 4 |
| **Open** | GLM, Kimi, MiniMax, DeepSeek V4.1, Qwen |

### Plans

| Tier | Price | Compute Budget | Notes |
|------|-------|----------------|-------|
| **Starter** | $19/mo | $19/mo | One agent at a time, 1 API key |
| **Economy** | $39/mo | $39/mo | Parallel agents, shared execution pool |
| **Standard** | $89/mo | $89/mo | Priority scheduling, higher-capacity pool |
| **Pro** | $249/mo | $249/mo | Highest priority scheduling |
| **Pro Plus** | $499/mo | $499/mo | Business tier with pooled/team options |
| **Growth** | $999/mo | $999/mo | Business tier |
| **Scale** | $2,499/mo | $2,499/mo | Highest business tier |
| **Enterprise** | $0 platform + per-key plans | Equal to chosen key plan | Company workspace, unlimited keys, SSO, audit log, region rules |

### Key Features
- **Fixed monthly compute budget** — no 5-hour windows, no weekly caps; requests stop at 100% (HTTP 402) until renewal
- **0% fee** — budget is spent at model token rates
- **Smart routing** — picks an efficient or frontier model per request, or pin your own
- **Frontier + open models** in one plan
- **OpenAI-compatible endpoint** — OpenCode, Cline, Kilo, Pi, Aider, OpenClaw, Hermes; Claude Code via Anthropic Messages API
- **Free starter credit** — test before paying
- **EU / US data regions** available; Enterprise platform $0 with signed DPA and SSO
