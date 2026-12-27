# TODO

Last updated: December 27, 2026

## Completed (December 27, 2026 follow-up audit)

- Re-checked official pricing/docs pages for all plans; corrected Command Code (MOAT membership, plan credits/limits, free models), Augment Code (Standard $20 + Business $100), Fireworks Fire Pass (enabled routes only, no Codex/Nexus support), GLM off-peak credit rate (50%, not 0.67×), GitHub Copilot model list (Gemini 4, Claude Opus 4.8/Sonnet 4.6 annual, removed Raptor mini), Kilo Pass bonus credits, Replit annual prices ($18/$90), Amazon Q Pro quota (10,000 inference requests/mo), OpenAI Pro tiers/Ultrafast, Perch Ultra models, Ollama models, NanoGPT subscription models/2× models, and MiniMax annual billing.

## Completed (December 26, 2026 verification pass)

- Re-verified all 33 plans against official pricing pages; every `plans/*.md` now carries `updated: "2026-12-26"`.
- Major updates: Cursor renamed Grok Build with The X Subscription ($8/$30/$100/$200), Claude Opus/Sonnet 5.6 + Ultra $200, Codex GPT-6.3 Astra + shared ChatGPT/Codex allowance, Copilot GPT-6.3 Astra + Opus/Sonnet 5.6 + model retirements, Chutes monthly plans discontinued (PAYG only), Cline joins Replit (ClinePass ends Jan 15, 2027), Gemini Code Assist sales ended Oct 9, 2026, MiniMax Token Plan replaced by M Plan, Step Plan restructure ($13.99/$29/$59 + Step 5), Qwen Token Plan credit/price changes, Synthetic four tiers, Augment Code flat Standard $20 / Business $100 plans, Antigravity Gemini 4 models, Kimi Code Plus/Pro/Max/Ultra with no weekly limit, GLM-5.4, Mistral Vibe Max $74.99, Qoder Lite/Pro+ tiers, Perch Ultra, Standard Compute budgets equal price, Windsurf/Devin Desktop Teams $80 flat.
- README.md, plans.md, comparison picks, guide, and `/changelog` updated; `npm run check` 0 errors, `npm run build` generates 33 plan pages, `dist/plans.json` updated 2026-12-26.

## Completed (November 13, 2026 verification pass)

- Re-verified all 33 plans. Claude Fable 5.2, Copilot model adds, Perch Fable 5.2 + Gemini 4 Hydrogen/Carbon, OpenCode Go Teams + higher DeepSeek caps, Standard Compute budget=price restructure, Factory Droid Free tier, Qoder bonuses/promos, Antigravity Gemini 4 Carbon/Hydrogen, Synthetic GLM-5.3, Ollama PAYG free tier.
- README.md, plans.md, changelog, sitemap lastmods updated.
- Unverified and left as-is: OpenAI Go $8 / Plus $20 (client-rendered pricing), Antigravity $19.99, ChatGPT student extension.

## Completed (November 7, 2026 verification pass)

- Re-verified all 33 plans; Chutes subs wound down (pure PAYG), Claude Max/Ultra rename, Perch Ultra $30, Command Code credits + free models, Copilot dollar credits, Kimi K3.1 Pro, Cline/Qwen/OpenCode model refreshes, Antigravity soften, ChatGPT student expired.
- NanoGPT re-verified via rendered-page fetch; Qoder re-checked Nov 13 (bonus credits, QoderWake list price).
- README.md, plans.md, student pages, `/changelog` updated.

## Completed (October 23, 2026 verification pass)

- Merged vendor PR #1 for Standard Compute (explicit $19/mo price, Credits quota, pacing retired, Pro Plus $549/mo).
- Re-verified all plans against official pricing pages; Cursor/Synthetic/MiniMax majors applied; Qoder Pro left unverified (JS page).
- README.md, plans.md, comparison Best Picks, student pages, and `/changelog` updated.

## Completed (October 12, 2026 verification pass)

- Re-verified all 33 plans against official pricing pages; every `plans/*.md` now carries `updated: "2026-10-12"`.
- Major updates: Trae ($8/$20/$60/$200 restructure), Chutes Base discontinued, Standard Compute tier rename, Claude 5.5 models + Max API credits, Codex Pro $100/$200/$500 + GPT-6, OpenCode Go Plus $40, Qwen monthly credits, Windsurf/Devin rebrand note, Perch model registry, Command Code exact credits, Kilo Pass section, Kimi Vivace tier, Copilot student reopening.
- README.md, plans.md, and `/changelog` updated; `npm run check` 0 errors, `npm run build` generates 33 plan pages, `dist/plans.json` updated 2026-10-12.

## Completed

### Data completion (was Priority 1 + 2)

- [x] `plans.json` fully populated: `price`, `models`, `quota`, `bestFor`, `website`, and `updated` for all 33 plans.
- [x] Every `plans/*.md` frontmatter carries the same fields; per-plan verified dates surface on detail pages.
- [x] Added Gemini Code Assist, Amazon Q Developer, and Replit Agent plans (researched September 4, 2026).

### Site structure (was Priority 3 + 4)

- [x] Browse pages: `/by-price`, `/by-model-access`, `/by-tag`, `/tools`, generated from the catalog via a shared `PlanTable` component.
- [x] Comparison tables now generate from catalog data per price band; curated "Best Picks" remain hand-edited.
- [x] `/guide` decision page and `/changelog` added and linked from the navbar/footer.

### SEO (was Priority 5)

- [x] 1200x630 `og.png` (generated with sharp), referenced by all pages with `og:image:width/height`.
- [x] `theme-color`, `twitter:card summary_large_image` on every page.
- [x] `BreadcrumbList` JSON-LD on plan detail pages, `ItemList` JSON-LD on the catalog, `FAQPage` on FAQ.
- [x] `/api/plans.json` Netlify rewrite to `/plans.json`.
- [x] Sitemap covers all 11 site pages plus all 33 plan routes.

### Accessibility (was Priority 6)

- [x] Skip-to-content link on every page (Astro pages + static plan template).
- [x] `:focus-visible` styles globally.
- [x] `aria-pressed` on all filter and tag buttons, synced on every state change.
- [x] Arrow-key navigation within quick-filter and tag-chip groups.
- [ ] Screen-reader pass over the filter UI (needs a human/AT session; keyboard and ARIA structure verified by inspection only).

### Performance (was Priority 7)

- [x] Fonts self-hosted via `public/fonts` + `public/fonts.css` (Space Grotesk variable, DM Mono 400/500); Google Fonts requests and preconnects removed; `scripts/sync-fonts.mjs` runs in predev/prebuild.
- [x] `og.png` is the only remaining binary asset; no images in plan bodies, so lazy-loading is N/A.
- [ ] Inlining critical CSS: dismissed. Astro already ships one small hashed stylesheet per page; manual inlining adds build complexity for no measurable gain at this size.

### Data freshness (was Priority 8)

- [x] Per-plan `updated` field in frontmatter and `plans.json`, shown as a "verified" badge on each detail page.
- [x] `check-links.yml` now runs lychee weekly (Sundays) over README, plans.md, CONTRIBUTING, and all `plans/*.md`, so plan websites get checked for 404s automatically.
- [ ] Weekly price-diff automation (would need scraping per vendor; overkill until vendors force it).

### Developer experience (was Priority 9)

- [x] Dead code removed: `pageNav`/`navLinks`/`navHtml`, inert `flex: 1`, no `.top-search` remnants.
- [x] CSS variables renamed to semantic names: `--freemium`, `--discontinued` (monochrome grays).
- [x] `npm run check` script (`astro check` with `@astrojs/check` + `typescript` devDeps); 0 errors, 0 warnings.

### Content quality (was Priority 10)

- [x] Existing 30 plans re-verified September 3, 2026; 3 new plans verified September 4, 2026.
- [x] Claude Max confirmed current ($100/$200, 5x/20x) and already documented inside `claude-plans.md`; no separate file needed.
- [x] `/guide` "how to choose" page.
- [x] `/changelog` page.

## Remaining ideas (not committed)

- Screen-reader testing session (accessibility above).
- Automated per-vendor price scraping when catalogs drift.
- Additional plans if new notable coding subscriptions appear; file an issue via the `new_plan.yml` template.
