<div align="center">

![Awesome Embedded Accounting API](assets/banner.svg)

<p>
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <img src="https://img.shields.io/badge/Category-Embedded%20Accounting%20API-0ea5e9?style=flat-square" alt="Embedded Accounting API" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

</div>

# 📘 Awesome Embedded Accounting API

> **Curated List of Embedded Accounting APIs, Universal Accounting Connectors, SaaS Platforms & Open-Source Ledger Engines**  
> *Focused on Financial Data Connectivity, Double-Entry Bookkeeping, MCP Servers & Self-Hosted Accounting Infrastructure*  
> **Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Embedded Accounting API** development. These tools help fintechs, vertical SaaS products, and AI-native platforms embed accounting functionality—covering everything from **universal accounting APIs** that normalize data across QuickBooks, Xero, and Sage to **self-hosted double-entry ledger engines** that provide immutable bookkeeping primitives without per-connection fees.

---

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

- **Estimated Market Size:** Within the broader global embedded finance market—valued at **$100B–$148B in 2025** and projected to reach **$189B–$197B in 2026** (~31%–33% CAGR)—B2B embedded financial management, accounting APIs, and ledger infrastructure represent one of the fastest-growing multi-billion-dollar segments as vertical SaaS platforms monetize native bookkeeping and ERP workflows.
- **Market Structure:** The sector is **moderately to highly fragmented** rather than winner-take-all. Because global accounting is distributed across dozens of regional and vertical systems (the top 5 legacy platforms hold ~45%–53% combined share), no single provider dominates—leaving room for universal API aggregators (Codat, Rutter), AI/MCP-first platforms (Layer, Puzzle), and specialized embedded ledger engines (Tight, lib-ledger-core).

---

## ☁️ SaaS / Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[QuickBooks Online API](https://developer.intuit.com/)** | Intuit's official API for QuickBooks Online (OAuth2, Customers, Invoices, CoA, P&L, Local DB sync, Anthropic MCP). Best for US-focused platforms. | **$300/mo** (Silver: 1M CorePlus read credits; Data-In unmetered) | **Free forever (Builder Tier):** 500,000 CorePlus read ops/mo + unlimited free sandbox calls | **~$72B–$75B** market cap (~$21.45B FY26 revenue) |
| **[Sage Embedded Accounting](https://developer.sage.com/)** | Sage's embedded accounting API for platform integrations (Playground, Sandbox, OAuth 2.0). Best for platforms wanting Sage's engine. | **$2,500/yr** (Sage Intacct Partner / Developer License; ~$0.015/call overage) | **Free developer sandbox / trial** for integration testing (no free-forever production tier) | **~$13.3B–$13.6B** market cap (£2.78B annual revenue) |
| **[Xero API](https://developer.xero.com/)** | Xero's official API with first-party MCP server (`xero-mcp-server`) and OAuth 2.0. Best for platforms targeting Xero's global base. | **Flat monthly app partner tiers** + **$2.40 AUD/GB** (~$1.50 USD) egress overage | **Free Starter tier:** up to 5 connections, 1,000 API calls/day per org (ingress unlimited) | **~$12.3B–$13.5B USD** market cap (~$1.9B–$2.6B annual revenue) |
| **[Codat](https://www.codat.io/)** | Universal accounting API with TypeScript SDK, Query Builder, webhooks, and push operations. Best for multi-system API + strong TS support. | **~$24,000/yr** median enterprise contract (sales-led) | **No public free tier;** sandbox access granted via sales demo/evaluation | **~$800M–$825M** valuation (~$14M–$15M annual revenue) |
| **[Puzzle](https://puzzle.io/)** | Accounting platform with self-serve MCP (`app.puzzle.io/mcp`) and Partner API. Best for AI-accessible accounting data. | **$30/mo** ($300/yr) Starter plan; **$99–$171+/mo** Expert Reviewed add-on | **14-day free trial** (previously offered free tier up to $20k/mo transaction volume) | **$50M–$66.5M** total funding (~$1M+ ARR) |
| **[Railz](https://railz.ai/)** | Accounting Data as a Service™ (acquired by FIS) with report-based sync (`/balanceSheets`, `/data/syncStatus`) and push endpoints. | **Quote-based** production tiers (Pay-as-you-go / Enterprise) | **Free Sandbox Environment** with unlimited test accounts & limited test connections | **~$48M** Series A valuation ($15M raised; acquired by FIS) |
| **[Rutter](https://www.rutter.com/)** | Universal API for reading/writing accounting data with white-labeled OAuth (Rutter Link) and unified data model. Best for B2B AP workflows. | **~$18,000+/yr** starting annual contract (Full Access Plan) | **30-day free trial / sandbox** (Full Starter Plan for core accounting integrations) | **$28.5M** total funding (~$4M–$5M est. ARR) |
| **[Tight](https://www.tight.com/)** | Accounting API with "Invisible" Double-Entry Accounting, auto-generated CoA, and GL journal entry endpoints. | **Custom B2B API licensing** / revenue-share (no public self-serve rate card) | **Partner sandbox / evaluation access** via sales (no public free-forever API tier) | **Venture-backed** (TTV Capital; supports 1M+ SMBs) |
| **[Layer](https://layerfi.com/)** | Accounting API with MCP server for AI agents, integer-cent amounts, and workflow-oriented catalog. Best for AI agent integrations. | **Custom B2B quote-based** API pricing scaled to active SMBs | **Developer sandbox / demo access** via request at layerfi.com (no public free-forever tier) | **~$8.9M–$9M** total funding (Seed stage) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending).*

- **[Actual Budget (`actualbudget/actual`)](https://github.com/actualbudget/actual)** [![GitHub_Stars](https://img.shields.io/github/stars/actualbudget/actual?style=social&color=white)](https://github.com/actualbudget/actual/stargazers)  
  Local-first personal and small-business finance & envelope budgeting system with a TypeScript/Node.js API and bank-sync capabilities.

- **[Firefly III (`firefly-iii/firefly-iii`)](https://github.com/firefly-iii/firefly-iii)** [![GitHub_Stars](https://img.shields.io/github/stars/firefly-iii/firefly-iii?style=social&color=white)](https://github.com/firefly-iii/firefly-iii/stargazers)  
  Self-hosted double-entry financial manager with a comprehensive REST API, webhooks, recurring transactions, and multi-currency support.

- **[Akaunting (`akaunting/akaunting`)](https://github.com/akaunting/akaunting)** [![GitHub_Stars](https://img.shields.io/github/stars/akaunting/akaunting?style=social&color=white)](https://github.com/akaunting/akaunting/stargazers)  
  Free, open-source online accounting software for small businesses built with Laravel/Vue, featuring invoicing, expense tracking, and a RESTful API.

- **[Beancount (`beancount/beancount`)](https://github.com/beancount/beancount)** [![GitHub_Stars](https://img.shields.io/github/stars/beancount/beancount?style=social&color=white)](https://github.com/beancount/beancount/stargazers)  
  Double-entry bookkeeping from text files with a Python-extensible ledger engine, SQL-like query language, and programmatic reporting.

- **[Frappe Books (`frappe/books`)](https://github.com/frappe/books)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/books?style=social&color=white)](https://github.com/frappe/books/stargazers)  
  Free, open-source desktop & self-hosted accounting application with double-entry books, invoicing, inventory, POS, and P&L / Balance Sheet / GST reports.

- **[hledger (`simonmichael/hledger`)](https://github.com/simonmichael/hledger)** [![GitHub_Stars](https://img.shields.io/github/stars/simonmichael/hledger?style=social&color=white)](https://github.com/simonmichael/hledger/stargazers)  
  Robust, cross-platform plain-text double-entry accounting system with CLI, web UI, and JSON/REST API (`hledger-web`).

- **[Bigcapital (`bigcapitalhq/bigcapital`)](https://github.com/bigcapitalhq/bigcapital)** [![GitHub_Stars](https://img.shields.io/github/stars/bigcapitalhq/bigcapital?style=social&color=white)](https://github.com/bigcapitalhq/bigcapital/stargazers)  
  Open-source accounting and inventory software with a documented REST API for manual journals, accounts, and financial reporting.

- **[LedgerSMB (`ledgersmb/LedgerSMB`)](https://github.com/ledgersmb/LedgerSMB)** [![GitHub_Stars](https://img.shields.io/github/stars/ledgersmb/LedgerSMB?style=social&color=white)](https://github.com/ledgersmb/LedgerSMB/stargazers)  
  Enterprise-grade open-source double-entry accounting and ERP system backed by PostgreSQL with multi-currency and audit-trail support.

### 📦 Additional Ecosystem Libraries & MCP Servers

- **[lib-ledger-core](https://pypi.org/project/lib-ledger-core/)** (PyPI) — Asynchronous Python library providing immutable double-entry accounting with Hexagonal Architecture, CQRS + Event Sourcing, and `SqlAlchemyLedger` / `TigerBeetleLedger` adapters.
- **QuickBooks Django Integration** (`quickbooks-django`) — Django project integrating with QuickBooks Online API via OAuth2, DRF REST endpoints, and local DB sync.
- **quickbooks-mcp** (community) — MCP server to query, create, and edit QuickBooks Online data with draft/preview safety mode.
- **freshbooks-mcp** (community) — MCP server for FreshBooks invoicing and time tracking automation with OAuth 2.0.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing table/list format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

Star the repo if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Embedded accounting APIs handle financial data and credentials; enforce encryption at rest and in transit, least-privilege OAuth scopes, and audit logging for all accounting operations.
- **Universal API and self-hosted ledger are different strategies.** **Codat, Rutter, and Railz** normalize data across multiple accounting providers, while **Layer, Puzzle, and Tight** provide accounting infrastructure you embed in your product. **lib-ledger-core** provides immutable double-entry primitives, while **Akaunting, Frappe Books, and Bigcapital** are full self-hosted applications.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Embedded-Accounting-API&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Embedded-Accounting-API&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Embedded Accounting API**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your team or fintech community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

**Made for fintech developers, platform engineers, and organizations building embedded accounting infrastructure.**
