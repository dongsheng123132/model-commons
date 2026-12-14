# Model Commons / 模型公社

**Maintainer / Author：He Fangsheng (贺方升 / 贺去病; also known as Dosen) · [hequbing.com](https://www.hequbing.com)**

本项目的官网卡片：[模型公社 · Model Commons](https://www.hequbing.com/#p-model-commons)

An evidence-first public registry for free, trial, local, and low-cost AI model supply.

**Who it is for.** People building AI tooling who need to know, before wiring a provider in, whether a "free tier" is still free, still available in their region, and still documented by the vendor. Also for anyone maintaining compatibility recipes for local tools such as Pi, Claude Code, Codex and OpenCode.

**What problem it solves.** "Free model" lists go stale in weeks. A directory that only lists names teaches you nothing about expiry, region locks, or whether the offer was ever real. Here every entry must carry a first-party URL and a recheck date; the unattended monitor marks entries `stale` when the deadline passes, and a credible contradiction moves an entry to `disputed` instead of quietly deleting it.

This is not a token pool. Users obtain and keep their own provider credentials.

## What belongs here

- Officially documented offers, pricing, protocols, regions, and limits
- Community reports with source links and expiry dates
- Compatibility recipes for local tools such as Pi, Claude Code, Codex, and OpenCode

## What never belongs here

- API keys, cookies, accounts, shared credentials, referral secrets, or bypasses
- Claims of permanent free access without first-party evidence

## Schema

`scripts/validate-registry.mjs` is the only authority for accepted values: CI rejects any `classification` or `status` it does not list, so this section, the issue forms, and [the submission skill](skills/model-commons-submit/SKILL.md) must mirror it.

### Trust states

`status` says how much the evidence is trusted. A `stale` entry is what the unattended monitor reports once its deadline passes; `disputed` is the quarantine state that keeps the evidence instead of deleting it.

- `candidate` → submitted with an official URL; not reviewed by two maintainers yet
- `community_reported` → a community report exists; not promoted yet
- `verified` → first-party evidence reviewed and approved by two maintainers
- `stale` → the recheck deadline (`recheck_by`) has passed; treat the entry as unverified until it is re-evidenced
- `disputed` → quarantined after a credible contradiction or a vendor correction; the entry and its evidence stay in the registry instead of being deleted
- `suspended` → withheld pending review, for example a provider pause or an unresolved failure report
- `retired` → no longer offered; kept for history and excluded from the overdue report

### Offer classes

`classification` says what kind of supply the entry describes:

- `permanent_free_tier`, `promo_free`, `trial_credit`, `subscription_bonus` (a paid plan perk), `low_cost` (paid but cheap, not free), `local_open_source`, `community_reported` (a report without a first-party offer page)

## Contribute

Use the repository issue forms for a candidate, verification report, or risk report. AI agents should follow [the submission skill](skills/model-commons-submit/SKILL.md). Every claim must be traceable to a first-party URL.

## Unattended public-source monitor

GitHub Actions monitors the whitelist in [`registry/sources.json`](registry/sources.json) every six hours. It currently holds six sources:

1. `openrouter-free-models` — OpenRouter's public model directory, including its `:free` models
2. `bai-promotions-en` — B.AI's promotions and pricing notices
3. `bai-api-docs-en` — B.AI's API and protocol documentation
4. `gemini-pricing-en` — Google Gemini API pricing and free tier
5. `groq-free-plan-limits` — Groq's free-plan rate limits
6. `opencode-zen-free-models` — OpenCode Zen's free-model documentation

Every run publishes a small observation snapshot and keeps one open Issue per repeated source failure or missing monitored assertion. It also keeps the single `registry-stale` issue in sync with the entries whose recheck deadline has passed: an existing Issue gets its body rewritten on each run (latest overdue list plus timestamp), and it is closed once nothing is overdue. The monitor never marks an offer as verified, renews a deadline, applies for a credential, or handles user traffic; those decisions require public evidence and review.

<!-- xlink:related -->

## 相关项目

- [AI 优化大师](https://github.com/dongsheng123132/ai-optimize-master): 审计同时安装的多个 AI 工具的技能目录：同名重复、断链引用、过期配置。只读扫描、改动可回滚。
- [科研平权 · Personal Science](https://github.com/dongsheng123132/personal-science): 21 个在家就能做的实验：每页写清要什么、怎么做、坑在哪、怎么算做成，失败的也收。CC0，随便抄。
- [U-Link Core](https://github.com/dongsheng123132/u-link-core): 开源自托管的远程执行层：目标机主动出站连自己的 relay，CLI/JSON/MCP 与桌面端可跑命令、传文件、看屏幕并留审计。设备密钥配对、审批后上线。

全部项目见[官网项目索引](https://www.hequbing.com/#p-model-commons)。
