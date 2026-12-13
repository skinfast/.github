<div align="center">

<a href="https://fastskin.ir">
  <img src="https://raw.githubusercontent.com/skinfast/.github/main/assets/fastskin-hero.svg" alt="FastSkin — Instant CS2 & TF2 Skin Marketplace" width="100%" />
</a>

<br />
<br />

[![Website](https://img.shields.io/badge/🌐%20Visit%20Site-fastskin.ir-2563EB?style=for-the-badge)](https://fastskin.ir)
[![Telegram](https://img.shields.io/badge/Telegram-@fastskiin-0EA5E9?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/fastskiin)
[![CS2](https://img.shields.io/badge/Counter--Strike%202-Marketplace-F59E0B?style=for-the-badge&logo=counterstrike&logoColor=white)](https://fastskin.ir/fa/cs2-market)
[![TF2](https://img.shields.io/badge/Team%20Fortress%202-Keys%20%26%20Items-EA580C?style=for-the-badge)](https://fastskin.ir/fa/tf2)

</div>

---

### 🚀 About **FastSkin** · درباره **فست‌اسکین**

**FastSkin ([fastskin.ir](https://fastskin.ir))** is a next-generation Iranian marketplace for **Counter-Strike 2 (CS2)** and **Team Fortress 2 (TF2)** in-game items — built for **sub-minute Steam trade delivery**, transparent live market pricing, multi-gateway checkout (**Zarinpal · SnappPay BNPL · DigiPay**), KYC-verified IBAN settlements, P2P instant item swaps, and real-time support.

پلتفرم **فست‌اسکین** ([fastskin.ir](https://fastskin.ir)) یک مارکت‌پلیس تخصصی و پرسرعت برای خرید، فروش و معاوضه اسکین‌های **CS2** و کلیدهای **TF2** است؛ با تحویل خودکار ربات‌های استیم، قیمت‌گذاری لحظه‌ای چندمنبعی، درگاه‌های پرداخت نقدی و اقساطی، احراز هویت و تسویه سریع بانکی.

---

### 🧩 Platform Architecture

<p align="center">
  <img src="https://raw.githubusercontent.com/skinfast/.github/main/assets/platform-architecture.svg" alt="FastSkin Platform Architecture" width="100%" />
</p>

| Surface | Repository | Core Stack | Role |
| :--- | :--- | :--- | :--- |
| **Storefront** | [`skinfast/frontend`](https://github.com/skinfast/frontend) | `Next.js 16` · `React 19` · `Tailwind v4` · `next-intl` | Bilingual (`fa`/`en`) user marketplace, trade & wallet UI |
| **Core API & Worker** | [`skinfast/backend`](https://github.com/skinfast/backend) | `.NET 10` · `PostgreSQL 16` · `Redis` · `SignalR` · `SteamKit2` | REST API, payment router, ledger & Steam trade-offer bots |
| **Operations Panel** | [`skinfast/admin`](https://github.com/skinfast/admin) | `React` · `Refine` · `TypeScript` · `Vite` | Pricing rules, gateway controls, KYC, trades & live support inbox |

---

<div align="center">

### ⚡ Engineering Highlights

`Cookie-Bound JWT + Steam OpenID` · `Distributed Redis Locks` · `Real-Time SignalR Trade Tracking` · `Hangfire Background Pipelines` · `WCAG AA Dark/Light UI`

<br />

🌐 **[https://fastskin.ir](https://fastskin.ir)** · 📣 **[Telegram @fastskiin](https://t.me/fastskiin)**

</div>
