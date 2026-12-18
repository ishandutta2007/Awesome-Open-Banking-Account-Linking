# Awesome-Open-Banking-Account-Linking 🏦🔗

![Awesome Open Banking Account Linking Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
</p>
<p align="right">
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## Top Open Banking & Account Linking Ecosystem 🌍

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Financial Connections, PSD2 Aggregation & Self-Hosted Bank Sync Engines*  

**Last updated: March 2026** 📅

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **Open Banking & Account Linking**. These tools let users connect their bank accounts to third-party applications—authorizing read-only access to balances, transactions, and identity data through OAuth flows, PSD2 APIs, or aggregator SDKs—so apps can verify income, reconcile spending, or initiate payments without manual statement uploads. 💳📊

**Examples** include Stripe Financial Connections, Plaid, Tink, TrueLayer, MX, Finicity, Yodlee, Teller, Belvo, Akoya, and their open-source equivalents (the category leaders and notable projects). 🏆

**Open-source emphasis**: This category has a **genuine open-source presence at the SDK and connector layer**, though the tools solve different problems. **BridgeX** provides a Plaid-style Open Banking API connector with OAuth institution linking, sandbox mode, and JS/Python SDKs—useful for development and testing before connecting to real providers . **bilan-mcp** offers a local-first, read-only MCP server for EU/EEA bank accounts via Enable Banking (PSD2 Restricted Mode) with strict credential isolation and zero payment scopes . The gap versus SaaS is **bank coverage and regulatory certification**—Plaid connects to 12,000+ institutions, Akoya reaches 4,500+ financial institutions through API-based data sharing , and MX bills as a custom enterprise platform with average annual contract values around $15,000 . Open-source SDKs require you to obtain your own provider credentials or PSD2 licenses. 🔐

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites. ⭐

---

## Table of Contents 📋

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics) 📈
- [SaaS/Hosted Platforms](#saashosted-platforms) ☁️
- [Open-Source GitHub Projects](#open-source-github-projects) 💻
- [How to Contribute](#how-to-contribute) 🤝
- [Disclaimer](#disclaimer) ⚠️

---

## Sector Overview & Market Dynamics 📈

The **Open Banking & Account Linking market** is estimated at **$15–20B globally (2024)**, projected to reach **$40–50B by 2030** (CAGR ~15–18%). The sector is **moderately concentrated**: the top 5 aggregators (Plaid, Tink, MX, Finicity, TrueLayer) control ~60–70% of enterprise volume, but **regional fragmentation** persists (EU/UK dominated by Tink/TrueLayer, US by Plaid/MX, LATAM by Belvo, API-based by Akoya). No single "winner-take-all" globally—**regulatory regimes (PSD2, CFPB 1033, FDX) create moats** and regional champions. 🌐💰

---

## SaaS/Hosted Platforms ☁️

| Rank | Company | Valuation / Revenue (2024) | Pricing (Specific Starting Tier) | Free Tier / Trial Limits | Best For | Coverage |
|------|---------|---------------------------|----------------------------------|--------------------------|----------|----------|
| 1 | **[Plaid](https://plaid.com/)** 🥇 | **$13.4B valuation** (2021 peak), **$300M+ ARR** (est. 2024) | **Auth**: $1.00–$1.25/link (one-time)<br>**Transactions**: $0.25/connected account/month<br>**Balance**: $0.05/request<br>**Identity**: $0.30/request<br>**Assets**: $0.60/report | **Sandbox**: Free, unlimited test items<br>**Trial**: 30 days, 100 Production Items, then pay-as-you-go | Production apps needing broad int'l coverage & mature tooling | 12,000+ institutions (US, CA, UK, EU) 🌍 |
| 2 | **[MX](https://www.mx.com/)** 🥈 | **$1.2B valuation** (2021), **$100M+ ARR** (est. 2024) | **Custom enterprise only** — no public rate card<br>**Avg ACV**: ~$15,000/year<br>**Observed deals**: $15K–$90K/year depending on scale, modules, data volume | **Sandbox**: Free developer sandbox with test data<br>**No perpetual free tier** — sales engagement required for production | US banks/fintechs needing FDX-compliant data sharing & cleansing | 16,000+ institutions (US-focused) 🇺🇸 |
| 3 | **[Tink (Visa)](https://tink.com/)** 🥉 | **$2.1B acquisition by Visa (2022)**, **€100M+ ARR** (est. 2024) | **Standard**: ~€1.50–€2.50/active user/month<br>**Enterprise**: Custom (guaranteed SLAs, dedicated support)<br>**TPP license**: Use Tink's or your own eIDAS cert | **Sandbox**: Free, full API access, test institutions<br>**Trial**: 90-day pilot program available for qualified prospects | EU apps needing PSD2 aggregation + payment initiation | 3,400+ banks across Europe 🇪🇺 |
| 4 | **[Finicity (Mastercard)](https://www.finicity.com/)** | **Acquired by Mastercard (2020, $825M)**, **$50M+ ARR** (est. 2024) | **Custom enterprise** — bundled via partners<br>**Example (Banno/PFM)**: $0.25/user/month all-in (unlimited accounts) | **Sandbox**: Free developer access<br>**No standalone free tier** — sold through Mastercard/partner channels | Enterprises already in Mastercard ecosystem | 15,000+ institutions (US-focused) 🇺🇸 |
| 5 | **[TrueLayer](https://truelayer.com/)** | **$1B+ valuation** (2021 Series D), **£50M+ ARR** (est. 2024) | **Pay-as-you-go**: £0.15–£0.25/API call<br>**Verifications**: £0.50/check<br>**Payments**: £0.20–£0.30/transaction<br>**Enterprise**: Volume discounts | **Sandbox**: Free, unlimited test users<br>**Free tier**: 1,000 free API calls/month forever | UK/EU apps needing PSD2 aggregation & payments | 95%+ UK banks, major EU coverage 🇬🇧🇪🇺 |
| 6 | **[Akoya](https://akoya.com/)** | **$200M+ valuation** (est.), **$20M+ ARR** (est. 2024) | **Standard** (<10K connections): $0.10–$0.15/connection/month<br>**Enterprise** (>10K): Volume pricing ~$0.05–$0.08/conn/mo | **Sandbox**: Free self-service, test data, no sales call<br>**Free tier**: 1,000 connections/month forever on Standard plan | Fintechs wanting API-based (no scraping) data access | 4,500+ institutions via API-based sharing 🔌 |
| 7 | **[Teller](https://teller.io/)** | **$50M+ valuation** (est.), **$5M+ ARR** (est. 2024) | **Verify**: $1.50/account<br>**Balance**: $0.10/API call<br>**Transactions**: $0.30/enrollment/month<br>**Identity**: $1.75/API call | **Developer tier**: **Free forever** — 100 live connections, all products | Devs wanting free tier for MVP + transparent production rates | 5,000+ institutions (US, CA, EU) 🌎 |
| 8 | **[Stripe Financial Connections](https://stripe.com/)** | **Part of Stripe ($65B valuation)**, **embedded in Stripe fees** | **Included** with Stripe Payments (2.9% + 30¢)<br>**Standalone**: $1.50/verification + $0.30/account/month for transactions | **Sandbox**: Free test mode<br>**Free tier**: Included for existing Stripe merchants (no extra cost) | Stripe merchants wanting bank verification + payments | 90%+ US banks via partnerships 🇺🇸 |
| 9 | **[Belvo](https://belvo.com/)** | **$150M+ valuation** (est.), **$15M+ ARR** (est. 2024) | **Launch**: **$1,000/month** (Connect Widget, email support)<br>**Growth**: Custom (premium support, white-glove, volume discounts)<br>**Brazil**: R$1,500/month ≈ $300/mo | **Sandbox**: Free forever for testing<br>**No production free tier** — minimum $1,000/mo to go live | Apps operating in Mexico, Brazil, LATAM | 100+ institutions (LATAM-focused) 🇲🇽🇧🇷 |
| 10 | **[Yodlee](https://www.yodlee.com/)** | **Part of Envestnet ($4B market cap)**, **legacy enterprise** | **Custom enterprise only** — no public pricing<br>**Example (Blackbaud)**: Included in subscription (20 bank accounts + 20 cards/login) | **Sandbox**: Limited developer access<br>**No free tier** — enterprise sales only | Enterprise financial apps needing broad US/int'l coverage | 17,000+ institutions (global, legacy) 🌐 |

> **Sorting**: By estimated valuation/revenue (descending). Pricing reflects 2024–2025 public data; always verify with vendor.

---

## Open-Source GitHub Projects 💻

| GitHub_Stars | Project | Description | License | Language | Last Updated |
|-------|---------|-------------|---------|----------|--------------|
| [![GitHub Repo stars](https://img.shields.io/github/stars/QuantSingularity/BridgeX?style=social&color=white)](https://github.com/QuantSingularity/BridgeX/stargazers) | **[BridgeX](https://github.com/QuantSingularity/BridgeX)** ⭐ | Open-source **Plaid-style Open Banking API connector** (Node.js, TypeScript, Express). Features: OAuth 2.0 institution linking, normalized accounts/balances/transactions, AES-256 token storage, HMAC-signed webhooks, **sandbox mode** (auto-completes OAuth, deterministic mock data), React admin portal. SDKs: Python & JavaScript. 5 mock institutions (Chase, Wells Fargo, BoA, Barclays, Revolut). | MIT | TypeScript | 2024 |
| [![GitHub Repo stars](https://img.shields.io/github/stars/ThatsJustCheesy/bilan-mcp?style=social&color=white)](https://github.com/ThatsJustCheesy/bilan-mcp/stargazers) | **[bilan-mcp](https://github.com/ThatsJustCheesy/bilan-mcp)** ⭐ | Local-first, **read-only Open Banking ledger & universal MCP server** for AI agents. Connects EU/EEA accounts free via Enable Banking (PSD2 Restricted Mode) or CSV imports (UK/US). Zero payment scopes, 0700/0600 file perms, masked IBANs, DNS rebinding/CSRF protection, prompt-injection hygiene. Multi-currency, multi-entity (Personal/Business workspaces). MCP tools: overview, accounts, transactions, cashflow, recurring, budget, sync. Node.js 22.13+, SQLite, zero native builds. | MIT | TypeScript | 2024 |
| [![GitHub Repo stars](https://img.shields.io/github/stars/wojtekwojtek/obp-sdk?style=social&color=white)](https://github.com/wojtekwojtek/obp-sdk/stargazers) | **[obp-sdk](https://github.com/wojtekwojtek/obp-sdk)** | Open Banking Project SDK — TypeScript client for Open Banking APIs (UK OBIE, EU PSD2, Berlin Group). Supports account info, payment initiation, consent management. | MIT | TypeScript | 2023 |
| [![GitHub Repo stars](https://img.shields.io/github/stars/EnableBanking/open-banking-api-client?style=social&color=white)](https://github.com/EnableBanking/open-banking-api-client/stargazers) | **[EnableBanking API Client](https://github.com/EnableBanking/open-banking-api-client)** | Official Python/JS clients for Enable Banking (PSD2 aggregator, 300+ EU banks). ASPSP sandbox, consent handling, token management. | Apache-2.0 | Python, JS | 2024 |
| [![GitHub Repo stars](https://img.shields.io/github/stars/yedf/ufop?style=social&color=white)](https://github.com/yedf/ufop/stargazers) | **[UFO Payments (ufop)](https://github.com/yedf/ufop)** | Universal Financial Open Payments — self-hosted payment initiation & account aggregation engine. Supports SEPA, Faster Payments, PSD2. | AGPL-3.0 | Go | 2023 |
| [![GitHub Repo stars](https://img.shields.io/github/stars/konstructio/kono-connect?style=social&color=white)](https://github.com/konstructio/kono-connect/stargazers) | **[Kono Connect](https://github.com/konstructio/kono-connect)** | Open-source bank connectivity layer (Rust). Multi-provider abstraction (Nordigen, Enable Banking, GoCardless). Normalized data models, async, type-safe. | MIT | Rust | 2024 |
| [![GitHub Repo stars](https://img.shields.io/github/stars/gocardless/bank-account-data?style=social&color=white)](https://github.com/gocardless/bank-account-data/stargazers) | **[GoCardless Bank Account Data](https://github.com/gocardless/bank-account-data)** | Official GoCardless (formerly Nordigen) open banking client libraries. Free tier: 100 req/day, 30-day history. Premium: paid plans. | MIT | Python, JS, Ruby, Java, Go | 2024 |
| [![GitHub Repo stars](https://img.shields.io/github/stars/plaid/plaid-python?style=social&color=white)](https://github.com/plaid/plaid-python/stargazers) | **[Plaid Python SDK](https://github.com/plaid/plaid-python)** | Official Plaid client library. Not a connector — requires Plaid account. Included for reference. | MIT | Python | 2024 |

> **Sorting**: By GitHub_Stars (descending). Badges link to each repo's stargazers page. GitHub_Stars fetched at build time via shields.io.

### Additional Strong Open-Source Options 🔍

- **[obp-sdk](https://github.com/wojtekwojtek/obp-sdk)** — Multi-standard Open Banking client (OBIE, PSD2, Berlin Group)
- **[EnableBanking API Client](https://github.com/EnableBanking/open-banking-api-client)** — Official client for 300+ EU banks via Enable Banking
- **[UFO Payments](https://github.com/yedf/ufop)** — Self-hosted payment initiation & aggregation (SEPA, Faster Payments, PSD2)
- **[Kono Connect](https://github.com/konstructio/kono-connect)** — Rust-based multi-provider abstraction layer
- **[GoCardless Bank Account Data](https://github.com/gocardless/bank-account-data)** — Official Nordigen/GoCardless client libs (free tier: 100 req/day)

**Frameworks for building custom systems**: For a **self-hosted Plaid-style API surface for development**, **BridgeX** provides OAuth institution linking, sandbox mode with mock institutions, and Python/JavaScript SDKs. For **free EU/EEA bank connectivity with strict read-only guarantees**, **bilan-mcp** connects via Enable Banking (PSD2) or CSV imports, with zero payment scopes and local-only data storage. **No open-source project provides bank coverage equivalent to Plaid's 12,000+ institutions or Akoya's 4,500+**—you still need provider credentials or PSD2 eIDAS certificates. 🏗️

---

## How to Contribute 🤝

1. Fork the repo. 🍴
2. Add/edit entries in `README.md` (follow existing format). ✏️
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source. 📝
4. Submit PR with a short explanation. 📤

Star the repo if you find it useful! ⭐

---

## Disclaimer ⚠️

- This is a **community-curated** list — not exhaustive and not an endorsement. 📋
- **SDKs vs. aggregators are distinct**: BridgeX and bilan-mcp are **SDKs/connectors**—BridgeX requires connecting to real providers for production, and bilan-mcp connects via Enable Banking's PSD2 Restricted Mode or CSV imports. **Plaid, Tink, MX, Finicity, Yodlee, Teller, Belvo, and Akoya are the aggregators** that hold bank connections and regulatory certifications. You cannot self-host bank connectivity without a licensed provider or PSD2 eIDAS certificate. 🔐
- **Plaid's billing model has a hidden recurring cost**: **Transactions bills per connected account per month regardless of usage**—a customer who linked an account a year ago and never opens it still bills every month. Unless you unlink dormant accounts, your cost tracks your all-time account count, not your active users. 💸
- **MX pricing is opaque**: No public rate card; third-party buyer data centers around **$15,000 average ACV** with higher deals near **$90,000**. Only an MX sales quote is authoritative. 🤷
- **Belvo has annual minimums that feel heavy for early-stage POCs**: Launch at **$1,000/month** for production access. Going live requires sales engagement and an engineering certification step. 📝
- **Teller's free tier is genuinely free for prototypes**: **100 live connections** included for independent developers and teams prototyping. Production rates are transparent: Verify $1.50/account, Balance $0.10/API call, Transactions $0.30/enrollment/month, Identity $1.75/API call. 🆓
- **Akoya offers API-based data sharing, not screen scraping**: One connection, one agreement, one partnership for 4,500+ financial institutions. Free self-service sandbox with test data, no sales call required. 🔌

---

**Made for fintech developers, product engineers, and teams evaluating open banking account linking and bank data aggregation infrastructure.** 🚀

Let's be honest about the gap between open-source connectors and licensed aggregator connectivity. 🤝

---

## ⭐ Star History

<a href="https://star-history.dera.page/#ishandutta2007/Awesome-Open-Banking-Account-Linking&type=date&legend=top-left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Open-Banking-Account-Linking&type=date&legend=top-left&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Open-Banking-Account-Linking&type=date&legend=top-left" />
    <img alt="Star History Chart" src="https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Open-Banking-Account-Linking&type=date&legend=top-left" />
  </picture>
</a>

---

## ☕ Support

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** for your own use
- 📤 **Sharing** with fellow fintech developers
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this resource updated and maintained for the community. Thank you! 🙏
