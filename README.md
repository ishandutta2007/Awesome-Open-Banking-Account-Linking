# Awesome-Open-Banking-Account-Linking

# Top Open Banking & Account Linking Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Financial Connections, PSD2 Aggregation & Self-Hosted Bank Sync Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Open Banking & Account Linking**. These tools let users connect their bank accounts to third-party applications—authorizing read-only access to balances, transactions, and identity data through OAuth flows, PSD2 APIs, or aggregator SDKs—so apps can verify income, reconcile spending, or initiate payments without manual statement uploads.

**Examples** include Stripe Financial Connections, Plaid, Tink, TrueLayer, MX, Finicity, Yodlee, Teller, Belvo, Akoya, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the SDK and connector layer**, though the tools solve different problems. **BridgeX** provides a Plaid-style Open Banking API connector with OAuth institution linking, sandbox mode, and JS/Python SDKs—useful for development and testing before connecting to real providers . **bilan-mcp** offers a local-first, read-only MCP server for EU/EEA bank accounts via Enable Banking (PSD2 Restricted Mode) with strict credential isolation and zero payment scopes . The gap versus SaaS is **bank coverage and regulatory certification**—Plaid connects to 12,000+ institutions, Akoya reaches 4,500+ financial institutions through API-based data sharing , and MX bills as a custom enterprise platform with average annual contract values around $15,000 . Open-source SDKs require you to obtain your own provider credentials or PSD2 licenses.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Stripe Financial Connections](https://stripe.com/)**  
  Bank account linking integrated into Stripe's payment platform—lets customers securely connect bank accounts for balance checks, transaction history, and identity verification. **Link** integration lets customers reuse saved bank details for faster authentication at no additional pricing change . **Best for**: Stripe merchants wanting bank verification alongside payment processing.

- **[Plaid](https://plaid.com/)**  
  The industry-standard bank data aggregation platform with **OAuth-based authentication**, sandbox free tier, and coverage of **12,000+ institutions** across US, CA, UK, and EU. **Pricing**: **Auth** at $1.00–$1.25 per link (one-time), **Transactions** at $0.25 per connected account per month (recurring), **Balance** at $0.05 per request . **Critical billing insight**: **Transactions bills per connected account per month regardless of usage**—dormant accounts still cost money unless unlinked . **Plans**: Trial (free, 10 Production Items), Pay-as-you-go (no minimum), Growth (annual commitment with discounts), Custom (lowest rates) . **Best for**: production applications needing broad international coverage and mature developer tooling.

- **[Tink (Visa)](https://tink.com/)**  
  European open-banking platform offering **account aggregation, payment initiation, data enrichment, and personal finance management** across European banks . **Pricing**: **Standard** at per-user-per-month base price; **Enterprise** at custom pricing with guaranteed response/resolution times . TPP license can be Tink's or your own . **Best for**: European applications needing PSD2-compliant aggregation and payment initiation.

- **[MX](https://www.mx.com/)**  
  US open-finance aggregator with **16,000+ institutions**, FDX-conformant Data Access API, and OAuth-based tokenized sharing. **Pricing**: **custom enterprise platform**—no public rate card. Third-party buyer guides report **average annual contract values around $15,000**, with observed deals extending toward **$90,000** depending on scale . **Total cost rises** with connected members, data volume, enrichment depth, and which modules are licensed . **Best for**: US banks and fintechs needing FDX-compliant data sharing and cleansing.

- **[Finicity (Mastercard)](https://www.finicity.com/)**  
  Mastercard-backed aggregation provider. **Pricing example**: Banno bundles external account connection via Finicity with PFM functionality at **$0.25 per user, all-in**—users can connect as many accounts as they want for a flat rate . **Best for**: enterprises already in the Mastercard ecosystem.

- **[Yodlee](https://www.yodlee.com/)**  
  Enterprise bank data aggregation platform. **Pricing example**: For Blackbaud Financial Edge NXT customers, bank and credit card feeds are **included in the subscription at no extra cost**, supporting up to **20 bank accounts and 20 subsidiary cards per login** . **Best for**: enterprise financial applications needing broad US and international coverage.

- **[Teller](https://teller.io/)**  
  Developer-friendly bank aggregation with **certificate-based mTLS authentication**. **Developer tier**: **free for independent developers and teams prototyping**, including **100 live connections** . **Production pricing**: **Verify** $1.50 per account, **Balance** $0.10 per API call, **Transactions** $0.30 per enrollment per month, **Identity** $1.75 per API call . **Best for**: developers wanting a free tier for MVP development with transparent production rates.

- **[TrueLayer](https://truelayer.com/)**  
  European open-banking platform with PSD2 aggregation and payment initiation. Supported as a provider adapter in open-source SDKs. **Best for**: UK/EU applications needing PSD2 aggregation and payments.

- **[Belvo](https://belvo.com/)**  
  Latin American open-finance platform. **Pricing**: **free Sandbox** for testing; **Launch plan at $1,000/month** for production access with Connect Widget and standard email support; **Growth plan custom** with premium support, white-glove integration, and volume discounts . Brazil Launch list price equivalent **R$1,500/month** . **Best for**: applications operating in Mexico, Brazil, and Latin America.

- **[Akoya](https://akoya.com/)**  
  **API-based data sharing** (no screen scraping) providing access to consumer financial data from **4,500+ financial institutions** through one connection, one agreement, and one partnership . **Pricing**: **Standard** for under 10,000 connections; **Enterprise** for over 10,000 connections. **Free self-service sandbox** with test data, no sales call required . **Best for**: fintechs wanting API-based (not scraping) data access with a free sandbox.

## Open-Source GitHub Projects

- **[BridgeX](https://github.com/QuantSingularity/BridgeX)**  
  Open-source **Plaid-style Open Banking API connector** built with Node.js, TypeScript, and Express . **Features**: **OAuth 2.0 institution linking**, normalized accounts/balances/transactions, **AES-256 token storage**, HMAC-signed webhooks, **sandbox mode**, and a React admin portal . **Sandbox mode**: auto-completes OAuth flows without real bank connections, generates deterministic mock data seeded by institutionId + appId, and keeps account IDs consistent across requests . **Five mock institutions**: Chase, Wells Fargo, Bank of America, Barclays, Revolut . **SDKs**: Python and JavaScript . **Best for**: developers wanting a self-hosted Plaid-style API surface for testing and development before connecting to real providers.

- **[bilan-mcp](https://www.npmjs.com/package/bilan-mcp)**  
  Open-source, **local-first, read-only Open Banking ledger and universal MCP server** for AI agents . **Bank connectivity**: Connects EU/EEA bank accounts for **free via Enable Banking (PSD2, Restricted Mode)** or imports CSV statements for UK/US banks and brokers . **Strictly read-only and local**: zero payment scopes, 0700/0600 local file permissions, masked IBANs (****1234), DNS rebinding and CSRF protection, prompt-injection hygiene . **Multi-currency, multi-entity**: Personal and Business workspaces with country, currency, tax ID, and agent context notes . **MCP tools**: overview, list_accounts, transactions, cashflow, recurring, budget_status, sync_status, start_bank_connect, complete_bank_connect, sync_now, import_csv . **Runs on Node.js 22.13+** with built-in SQLite—zero native builds . **Best for**: privacy-focused developers wanting free EU/EEA bank connectivity with strict read-only guarantees and AI agent integration.

### Additional Strong Open-Source Options

- **None identified beyond BridgeX and bilan-mcp for open banking account linking.** The search results do not surface other open-source projects with comparable OAuth institution linking, normalized account data, or PSD2 connectivity capabilities.

**Frameworks for building custom systems**: For a **self-hosted Plaid-style API surface for development**, **BridgeX** provides OAuth institution linking, sandbox mode with mock institutions, and Python/JavaScript SDKs . For **free EU/EEA bank connectivity with strict read-only guarantees**, **bilan-mcp** connects via Enable Banking (PSD2) or CSV imports, with zero payment scopes and local-only data storage . **No open-source project provides bank coverage equivalent to Plaid's 12,000+ institutions or Akoya's 4,500+**—you still need provider credentials or PSD2 licenses.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **SDKs vs. aggregators are distinct**: BridgeX and bilan-mcp are **SDKs/connectors**—BridgeX requires connecting to real providers for production , and bilan-mcp connects via Enable Banking's PSD2 Restricted Mode or CSV imports . **Plaid, Tink, MX, Finicity, Yodlee, Teller, Belvo, and Akoya are the aggregators** that hold bank connections and regulatory certifications. You cannot self-host bank connectivity without a licensed provider or PSD2 eIDAS certificate.
- **Plaid's billing model has a hidden recurring cost**: **Transactions bills per connected account per month regardless of usage**—a customer who linked an account a year ago and never opens it still bills every month . Unless you unlink dormant accounts, your cost tracks your all-time account count, not your active users.
- **MX pricing is opaque**: No public rate card; third-party buyer data centers around **$15,000 average ACV** with higher deals near **$90,000** . Only an MX sales quote is authoritative.
- **Belvo has annual minimums that feel heavy for early-stage POCs**: Launch at **$1,000/month** for production access . Going live requires sales engagement and an engineering certification step.
- **Teller's free tier is genuinely free for prototypes**: **100 live connections** included for independent developers and teams prototyping . Production rates are transparent: Verify $1.50/account, Balance $0.10/API call, Transactions $0.30/enrollment/month, Identity $1.75/API call.
- **Akoya offers API-based data sharing, not screen scraping**: One connection, one agreement, one partnership for 4,500+ financial institutions . Free self-service sandbox with test data, no sales call required.

---

**Made for fintech developers, product engineers, and teams evaluating open banking account linking and bank data aggregation infrastructure.**  
Let's be honest about the gap between open-source connectors and licensed aggregator connectivity.
