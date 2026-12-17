# AI Subscriptions & API Real Cost Notes (2026-12)

> Verified against official announcements on **2026-12-11** (OpenAI GPT-6.3 Astra) and **2026-12-14** (DeepSeek-V4.1-Flash-1214), combined with real personal billing logs.
> Full Chinese walkthroughs:
> - [DeepSeek-V4.1-Flash-1214 分时成本与替代对比](https://gkmix.com/deepseek-v4-1-flash-1214-cost-comparison/)
> - [GPT-6.3 Astra 值得开 Plus 吗](https://gkmix.com/gpt-6-3-astra-plus-guide/)
> - [AI 订阅省钱方案总览](https://gkmix.com/ai-subscription-savings/)

---

## 1. Model & Plan Cost Matrix (2026-12)

| Option | Official Pricing | Key Capabilities | Best Fit |
| :--- | :--- | :--- | :--- |
| **DeepSeek Web / App** | ¥0 (Free) | Direct access in Mainland China, long text & static image input | Daily Chinese Q&A, drafting, light research |
| **DeepSeek-V4.1-Flash API** (`deepseek-flash`) | Off-peak: **¥1.00** in / **¥0.02** cache / **¥4.00** out per 1M tokens<br>Peak: **¥2.00** in / **¥0.04** cache / **¥8.00** out per 1M tokens | 1M context, 384K max output, MIT open weights, Anthropic-compatible endpoint, Agent Computer Use (via CUA framework) | Off-peak batch jobs, scripts, evening/weekend coding |
| **ChatGPT Plus** (incl. GPT-6.3 Astra) | **$20 / month** (~¥145–160) | 3x Astra quota vs. 6.2, native video & audio upload, Codex Persistent Mode (`∞`) | Native screen-recording/audio debugging, turnkey personal account |
| **OpenAI API** (`gpt-6.3-astra`) | **$8** in / **$0.40** cached in / **$40** out per 1M tokens (<=272K context) | 1.05M context, 128K max output, beta 24h Persistent Mode | Automated pipelines requiring flagship multimodal reasoning (expensive for manual chat) |
| **Fixed-fee Coding Plan** (e.g. Google AI Pro / Claude Pro) | **$19.99–$20 / month** | Predictable monthly cap for heavy daytime coding (note: Claude has strict regional risk controls) | Full-day daytime repository refactoring |

---

## 2. DeepSeek Time-of-Use Schedule (CST / UTC+8)

| Window | Schedule (Beijing Time) | Input (Miss) | Input (Cache Hit) | Output | USD Approx. (per 1M) |
| :--- | :--- |---:|---:|---:|---|
| **Peak** | Mon–Fri `09:00–12:00`, `14:00–18:00` (excl. China statutory holidays) | ¥2.00 | ¥0.04 | ¥8.00 | `$0.30 / $0.006 / $1.20` |
| **Off-Peak (50% off)** | Weekday early morning / lunch / night + all Sat & Sun + China statutory holidays | **¥1.00** | **¥0.02** | **¥4.00** | **`$0.15 / $0.003 / $0.60`** |

### Real Personal Billing Comparison (Cumulative Spend: ¥2,353.89)

| Period | Workload Pattern | Volume | Actual Spend | Takeaway |
| :--- | :--- | :--- |---:|---|
| **2026-09** | 24/7 unscheduled automation running through daytime peak hours | Heavy continuous calls | **¥546.00** | Peak hours + low cache hit rate easily exceed `$20/mo` |
| **2026-11/12 (30 days)** | Batch jobs moved to nights/weekends + stable system prompt prefix for cache hits | **16,302 requests / 2,644,342,338 tokens** (~2.64B) | **¥129.88** | Off-peak + cache hit (¥0.02/1M) cuts cost below a `$20` subscription |

---

## 3. Official Benchmark Notes (2026-12)

- **DeepSeek-V4.1-Flash-1214** (from 2026-12-14 official announcement & Hugging Face model card):
  - Architecture: 552B sparse MoE (8B prefill active, 16B decode active, 196B Engram conditional memory)
  - Terminal-Bench 4.1: `61.1` (up from `39.2` on `1017`)
  - OSWorld V2.1 (82-task leak-free subset): `83.3`
  - Terminal-Bench-Science 0.1: `46.5` | THU-ResearchMath: `65.7`
- **GPT-6.3 Astra** (from 2026-12-11 OpenAI release page):
  - Terminal-Bench 4.1: `67.3%` (avg. `$4.40`/task vs. Claude Opus 5.5 `$14.30`)
  - Vals Index v2.3: `71.7%`
  - 24h Persistent Mode: Open math `67.3% → 78.5%`, KernelGen 1P `60.8% → 76.5%`

> **Verification boundary**: Neither 1214 bare-metal Computer Use nor GPT-6.3 Astra 24-hour Persistent Mode has been personally stress-tested yet; figures above are cited strictly from official documentation.

---

## 4. Anthropic-Compatible Endpoint Snippet (DeepSeek)

For developers using Claude Code or Anthropic SDK tooling who want to route routine tasks to `deepseek-flash`:

```bash
export ANTHROPIC_BASE_URL="https://api.deepseek.com/anthropic"
export ANTHROPIC_AUTH_TOKEN="YOUR_DEEPSEEK_API_KEY"
export ANTHROPIC_MODEL="deepseek-flash"
export ANTHROPIC_SMALL_FAST_MODEL="deepseek-flash"
```

> Tip: Keep the leading System Prompt static (avoid injecting current timestamps or random IDs at the very top) to maximize cache hits (`¥0.02/1M` off-peak).
