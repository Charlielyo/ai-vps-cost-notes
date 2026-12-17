# AI Subscriptions, API Pricing & VPS Cost Notes (2026)

> **中文说明**：持续维护的 2026 年 AI 大模型订阅 / 分时 API 真实账单对照表，以及海外 / 香港 / 国内 VPS 基准核价与线路分类记录。不收商家投稿、只记录官方公开核价与真实个人使用账单，按月更新。
>
> **English Summary**: Independent, regularly updated cost notes comparing major AI APIs/subscriptions (DeepSeek-V4.1-Flash, GPT-6.3 Astra, Google AI Pro) and mainland-China-friendly VPS routing & baseline pricing. Maintained by an independent developer at [GKMix](https://gkmix.com/).

**Last Verified**: `2026-12-17`

---

## Contents

| File | Scope | Last Verified | Full Detailed Guide |
| :--- | :--- | :--- | :--- |
| [data/ai-api-and-subscription-2026.md](data/ai-api-and-subscription-2026.md) | DeepSeek-V4.1-Flash-1214 off-peak pricing, real 2.64B token bill (¥129.88 vs ¥546), GPT-6.3 Astra API/Plus comparison, Anthropic-compatible endpoint setup | `2026-12-15` | [DeepSeek-V4.1-Flash 成本对比](https://gkmix.com/deepseek-v4-1-flash-1214-cost-comparison/) · [GPT-6.3 Astra 指南](https://gkmix.com/gpt-6-3-astra-plus-guide/) |
| [data/vps-pricing-and-routing-2026.md](data/vps-pricing-and-routing-2026.md) | 9 mainstream VPS providers (Hong Kong, US West CN2 GIA, US Budget, China Cloud) baseline pricing & routing notes | `2026-12-09` | [VPS 每日实时价格表](https://gkmix.com/vps-deals/) · [VPS 选购指南](https://gkmix.com/vps-buying-guide/) |

## Interactive Free Tools (No Login Required)

- **AI Subscription & DeepSeek Off-Peak Cost Calculator**: [gkmix.com/ai-cost-calculator/](https://gkmix.com/ai-cost-calculator/) — interactive monthly/annual estimator comparing DeepSeek-V4.1-Flash off-peak/cache pricing, OpenAI GPT-6.3 Astra API, ChatGPT Plus (`$20/mo`), and fixed-fee coding plans, including a one-click preset reproducing the real 2.64B-token bill.
- **AI Region & Exit Environment Self-Check**: [gkmix.com/ai-region-check/](https://gkmix.com/ai-region-check/) — zero-logging edge-header check showing current exit country, Cloudflare POP, timezone consistency, and regional eligibility across ChatGPT, Claude, Google Antigravity, and DeepSeek.

---

## Quick Snapshot (2026-12)

### 1. AI API & Subscription Cost Highlights
- **DeepSeek-V4.1-Flash-1214 (`deepseek-flash`)**:
  - **Off-peak (50% off)** — Weekday non-peak hours + all weekends & China public holidays (CST/UTC+8): **¥1.00 / 1M input**, **¥0.02 / 1M cache hit**, **¥4.00 / 1M output** (~`$0.15 / $0.003 / $0.60`).
  - **Peak** — Mon–Fri 09:00–12:00 & 14:00–18:00 CST (excl. public holidays): **¥2.00 / 1M input**, **¥0.04 / 1M cache hit**, **¥8.00 / 1M output**.
  - **Real personal bill log**: Cumulative spend ¥2,353.89. Running unscheduled 24/7 automation in September cost **¥546/month**; moving batch jobs to off-peak hours with stable prompt prefix caching dropped the last 30 days (**16,302 requests / 2,644,342,338 tokens**) to **¥129.88**.
- **OpenAI GPT-6.3 Astra (`gpt-6.3-astra`)**:
  - **API standard tier** (<=272K context): **`$8` / 1M input**, **`$0.40` / 1M cached input**, **`$40` / 1M output**.
  - **ChatGPT Plus (`$20/mo`)**: 3x Astra quota compared to 6.2, native video & audio uploads, Codex Persistent Mode (`∞`). Free and Go (`$8/mo`) exclude the flagship tier.

### 2. VPS Routing Tiers (Mainland China Visitors vs. Overseas Visitors)
- **Mainland-China-friendly, no ICP filing**:
  - Budget Hong Kong: Yecaoyun (2C2G ¥158/yr, 2C1G ¥118/yr)
  - Hong Kong CN2: HNCloud (1C1G CN2 ¥540/yr)
  - Premium CN2 GIA (US West): BandwagonHost (US West GIA `$299.99/yr`)
  - Premium CN2 GIA / optimized routes (HK & US West): DMIT (check official site for live stock & pricing)
- **Overseas visitors / dev scripts / hourly testing**:
  - RackNerd (US budget 1G `$21.99/yr`, 2G `$35.99/yr` — regular international route, non-refundable)
  - Vultr (`$5/mo` hourly billing, 31 global locations)
- **China Mainland Cloud (requires ICP filing for web)**:
  - Aliyun 99 Plan (`2C2G 3M ¥99/yr`), Tencent Cloud (`4C4G ¥109/yr` first order, 3-yr bundles), JD Cloud (`2C2G 3M ¥68/yr` first order)

---

## Methodology & Rules

1. **No fabricated benchmarks or guesses**: Every price and benchmark score is verified against official docs or real billing dashboards with explicit verification dates. Features not yet personally stress-tested (e.g., 1214 Computer Use on bare metal, 24h Persistent Mode) are explicitly marked as official-doc-only.
2. **No affiliate redirect links in this repository**: Links point to official documentation or clean informational pages on [gkmix.com](https://gkmix.com/) so data remains transparent and easy to audit.

## License

Data tables and notes are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribution back to this repo or [gkmix.com](https://gkmix.com/) is appreciated.
