# VPS Pricing & Routing Reference Notes (2026-12)

> Baseline prices verified against official checkout pages on **2026-12-09** (before the Dec 20 Christmas promo window).
> For daily automated stock & price checks, see [GKMix VPS Deals](https://gkmix.com/vps-deals/) and the [VPS Buying Guide](https://gkmix.com/vps-buying-guide/).

---

## 1. Baseline Pricing & Routing Comparison (9 Providers)

| Provider | Region / Routing Tier | Verified Baseline Price (2026-12-09) | ICP Filing Required? | Best Fit |
| :--- | :--- | :--- | :---: | :--- |
| **RackNerd** | US West (LA DC02/DC03, San Jose, etc.) — Regular international route | 1G RAM `$21.99/yr` · 2G `$35.99/yr` · 4G `$59.99/yr` (same-price renewal, non-refundable) | No | Overseas visitors, Linux learning, background scripts (high latency to China at night) |
| **BandwagonHost (BWH)** | US West Regular KVM / US West CN2 GIA | Regular 40G KVM `$99.99/yr` · US West CN2 GIA `$299.99/yr` (30-day refund policy) | No | Production sites needing stable CN2 GIA routing or dependable control panel |
| **DMIT** | Hong Kong / US West (Pro CN2 GIA, EB CMIN2/9929, T1 International) | *See official site* (pricing & stock change frequently) | No | Long-term production hosting prioritizing low-maintenance optimized China routes |
| **Vultr** | 31 global locations (US, JP, SG, EU) — Regular route | 1C1G `$5/mo` (hourly billing) | No | Short-term testing, multi-region probes, spin-up & destroy workflows |
| **Yecaoyun (野草云)** | Hong Kong BGP | 2C1G `¥118/yr` · 2C2G `¥158/yr` | No | Budget personal sites targeting Mainland China visitors |
| **HNCloud (华纳云)** | Hong Kong CN2 | 1C1G CN2 `¥64.8/mo` · `¥540/yr` (same-price renewal) | No | Light text sites or CDN origins needing direct HK CN2 |
| **Aliyun (阿里云)** | Mainland China (99 Plan) | 2C2G 3M `¥99/yr` (renewal eligible per official rules) | Yes | Long-term China Mainland sites with ICP filing |
| **Tencent Cloud (腾讯云)** | Mainland China | First-order 4C4G `¥109/yr` · 3-yr bundles `¥353.28` / `¥528` (promo ends Dec 31) | Yes | Multi-year price-locked Mainland China hosting |
| **JD Cloud (京东云)** | Mainland China (Beijing) | 2C2G 3M `¥68/1st yr` · `¥398/3 yrs` | Yes | Alternative Mainland China node for users who already used Aliyun/Tencent first-order promos |

---

## 2. Four Routing Rules That Save Money

1. **Match route to visitor location first**: If your visitors are in North America or Europe, paying extra for CN2 GIA brings zero benefit; a regular US/EU node (`$20–$100/yr`) plus Cloudflare works well.
2. **China Mainland visitors without ICP filing**: Choose Hong Kong BGP/CN2 or US West CN2 GIA / CMIN2 / 9929 depending on budget and bandwidth needs.
3. **Check renewal & refund policies before buying**: Promo first-year rates on domestic clouds can jump sharply on renewal unless explicitly marked same-price renewal; ultra-low-cost US providers like RackNerd are strictly non-refundable.
4. **Christmas / New Year window (Dec 20 – Jan 1)**: Historically only US budget annual promos (RackNerd) and occasional limited-stock restocks (BandwagonHost / DMIT) move during late December; HK budget lines and China cloud year-end bundles can be locked in anytime before Dec 31.

---

## 3. Related Technical Deep-Dives

- [免备案 VPS 选购指南（2026）](https://gkmix.com/no-beian-vps-guide/)
- [2026 圣诞与元旦 VPS 优惠时间表](https://gkmix.com/christmas-vps-deals-2026/)
- [WordPress Nginx FastCGI + Redis + Cloudflare 缓存配置笔记](https://gkmix.com/wordpress-cache-configuration/)
