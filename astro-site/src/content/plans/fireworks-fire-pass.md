---
title: "Fireworks Fire Pass"
price: "Closed to new subs"
models: "kimi-fast-latest (Kimi K3 Fast, 1.04M ctx); enabled Fire Pass routers vary"
quota: "Not open to new subscriptions; existing/promo passes active"
website: "https://docs.fireworks.ai/developer-pass"
bestFor: "Developers wanting zero per-token costs on open-weight models"
type: "Paid"
priceRange: "Premium"
quotaModel: "Mixed"
bestForTags: ["solo", "api"]
modelAccess: "Multi-model"
flags: ["multimodal"]
updated: "2026-12-27"
---

# Fireworks Fire Pass

**Website:** [docs.fireworks.ai/developer-pass](https://docs.fireworks.ai/developer-pass)

> ⚠️ **Not currently open to new subscriptions** — Fire Pass is experimental. Existing users and promo recipients can continue while passes stay active.

Flat-rate access to selected open-weight routers for personal, non-production agentic coding, with no per-token charges while covered by an active pass.

### Models (when active)

| Model | Notes |
|-------|-------|
| `accounts/fireworks/routers/kimi-fast-latest` | Currently resolves to **Kimi K3 Fast**, 1,040,000-token context, up to 131,072 output tokens; zero per-token cost while covered |
| Other enabled routes | Fire Pass covers only routers enabled for your pass; check the Fire Pass page for the current set |

### Historical Pricing

| Version | Price | Model | Status |
|---------|-------|-------|--------|
| V1 | $7/wk (~$28/mo) | Kimi K2.5 Turbo | Historical, closed |
| V2 | $49/mo (invite-only) | Kimi K2.6 Turbo | Historical, closed |

### Key Features (when available)
- **Zero per-token costs** on enabled open-weight routers while pass is active
- **Dedicated Fire Pass API key** (`fpk_...`) — separate from standard Fireworks key (`fw_...`)
- **OpenAI- and Anthropic-compatible clients** — works with Claude Code, OpenCode, Cline, Kilo Code, OpenClaw, LangChain Deep Agents
- **1M-token context** on `kimi-fast-latest`, image support enabled
- **Limitations:** personal non-production coding only; no `auto`/Nexus Auto; Codex/ChatGPT desktop (Responses API) and Nexus CLI not supported with Fire Pass keys
