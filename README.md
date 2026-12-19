# Awesome-Embedded-Accounting-API

## Top Embedded Accounting API Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Accounting Data Connectivity, Universal APIs & Self-Hosted Ledger Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Embedded Accounting API**. These tools help fintechs, vertical SaaS products, and platforms embed accounting functionality—covering everything from universal APIs that normalize data across QuickBooks, Xero, and FreshBooks to self-hosted ledger engines that provide double-entry bookkeeping primitives without per-connection fees.

**Examples** include Codat, Rutter, Layer, Puzzle, Tight, Sage Embedded Accounting, and lib-ledger-core (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted double-entry accounting, open-source ledger primitives, and community-driven financial infrastructure—ideal for developers seeking data sovereignty, avoiding per-company or per-invoice API fees, and maintaining full control over their accounting data model. The open-source landscape is genuinely functional: **lib-ledger-core** provides immutable double-entry accounting with event sourcing and CQRS , **Open Accounting** offers a self-hosted multi-tenant platform with Estonian tax compliance , and **Frappe Books** delivers a complete open-source accounting application .

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Codat](https://www.codat.io/)**  
  **The most comprehensive universal accounting API.** **Production-grade TypeScript SDK** with namespaces for **platform** (companies, connections, push operations), **accounting** (invoices, bills, customers, suppliers, accounts, payments, financial statements), **bankFeeds**, **lending**, **expenses**, and **billPay** . **Query Builder** enables filtering: `status=Open&&amountDue>0&&customerRef.companyName~Acme` . **Webhook handler** with `verifyOrThrow` for secure event processing . **Push operations** allow creating invoices and polling for completion . Best for platforms wanting a single API across multiple accounting systems with strong TypeScript support.

- **[Rutter](https://www.rutter.com/)**  
  **Universal API for reading and writing accounting data.** **Rutter Link** provides white-labeled OAuth flow—manages platform-specific tokens and authentication patterns . **Write Accounting** enables two-way sync: GET `/vendors`, `/accounts`, `/bills`; POST `/vendors` (create new vendor); POST `/bills` (create bill); POST `/bill_payments` (log payment, partial payments allowed) . **Same data model regardless of accounting system**—integrate once, work across QuickBooks, Xero, and others . Best for B2B payment automation and AP workflows needing write access.

- **[Layer](https://layerfi.com/)**  
  **Accounting API with an MCP server for AI agents.** **MCP server exposes accounting data and bookkeeping workflows as Model Context Protocol tools**—AI clients can inspect financial data and take supported bookkeeping actions . **Workflow-oriented catalog** (not generic REST executor); tool search against names and descriptions . **Monetary amounts are integer cents** (123456 = $1,234.56) . **Modes**: platform (agent calls `set_active_business`) and business (fixed at provisioning) . **Destructive actions separately named** (`void_*`, `delete_*`, `reverse_*`, `archive_*`, `merge_*`, `uncategorize_*`) . **Receipts workflow**: prepare → PUT file bytes to S3 → complete . Best for platforms incorporating accounting data into AI agents or connecting MCP clients like Claude Desktop.

- **[Puzzle](https://puzzle.io/)**  
  **Accounting platform with self-serve MCP and partner API.** **MCP connection is self-serve**—any customer can connect AI tools like Claude and ChatGPT to their books at `https://app.puzzle.io/mcp` . **Partner API** is for platform and accounting partners building deeper integrations; access evaluated case by case (Platform Partners, Large-Scale Firms) . **Companies not on paid plans get a reduced set of tools** after cutoff . Best for developers wanting AI-accessible accounting data with a clear partner path.

- **[Tight](https://www.tight.com/)**  
  **Accounting API with "Invisible" Double-Entry Accounting.** **When you create a user via Tight API with business type, Tight automatically generates a chart of accounts** . **As users take actions** (send invoices, classify expenses, make tax payments), **Tight creates proper double-entry transactions** into the General Ledger for accrual, cash, and modified cash basis . **GL transactions retrievable programmatically** with `sourceTable`, `name`, `tranDate`, `entryDate`, and `transactions` (accountNo, accountName, drAmount, crAmount) . **Manual journal entries via API**: POST `/accounting/journalEntry` with `tranDate`, `name`, and `transactions` array . Best for products wanting to offer accounting features without building a ledger engine.

- **[Sage Embedded Accounting](https://developer.sage.com/)**  
  **Sage's embedded accounting API for platform integrations.** **Playground environment** for exploring APIs and trying common accounting workflows . **Sandbox environment**, **client credentials**, and **configuration details** required . **OAuth 2.0 authentication** with access tokens and expiry checking . Best for platforms wanting Sage's accounting engine embedded in their product.

- **[Railz](https://railz.ai/)**  
  **Accounting Data as a Service™ with report-based synchronization.** **API authentication**: token in all requests . **Sync status endpoint**: GET `/data/syncStatus` returns `lastSuccessfulSync`, `currentStatus`, `latestReportId` per data type . **Retrieving data**: GET `/balanceSheets` with `businessName`, `serviceName`, `reportFrequency`, `startDate`, `endDate` . **Push endpoints**: POST to create records in business's accounting service provider . Best for platforms wanting normalized accounting data with sync visibility.

- **[QuickBooks Online API](https://developer.intuit.com/)**  
  **Intuit's official API for QuickBooks Online.** **OAuth2 connect/disconnect flow** . **Customers**: list & create; **Invoices**: list & create; **Chart of Accounts**: list; **Profit & Loss report**; **Local DB sync** (cache QB data locally) . **Intuit + Anthropic Partnership** (Feb 2026): QuickBooks will be surfaced inside Anthropic products via MCP, rolling out spring 2026 . Best for US-focused platforms wanting direct QuickBooks integration.

- **[Xero API](https://developer.xero.com/)**  
  **Xero's official API with an official MCP server.** **XeroAPI/xero-mcp-server** is a first-party server: retrieve contacts, manage connections, update invoices, monitor quotes, PDF invoice parsing to Xero bill creation fields, conversational accounting queries ("Will I have enough cash to pay vendors next week?") . **OAuth 2.0 authentication** . **Community alternative xero-blade-mcp** offers 53 tools with token-efficient responses, write gates, and credential scrubbing . Best for platforms targeting Xero's global customer base.

## Open-Source GitHub Projects

- **[lib-ledger-core](https://pypi.org/project/lib-ledger-core/)**  
  **The most complete open-source double-entry accounting library with event sourcing.** **Extensible, asynchronous Python library** providing standard domain models, ports, and storage adapters for **immutable double-entry accounting and event-sourced state tracking** . **Hexagonal Architecture** (Ports and Adapters) decouples business rules from storage drivers—swap databases, log engines, or external financial backends without altering domain logic . **CQRS + Event Sourcing**: domain aggregates (account balances, tenant summaries) are projected by reading and replaying historical event streams; adding new aggregate views requires no database migrations . **Complete Auditability**: event store retains every historical event sequentially—permanent, tamper-evident audit trail required for compliance and financial reconciliation . **Optimistic Concurrency Control (OCC)**: concurrent attempts to modify the same stream are safely rejected if sequence version changes . **Backend adapters**: **SqlAlchemyLedger** and **SqlAlchemyEventStore** (async SQL engines), **TigerBeetleLedger** (high-throughput ledger integration for low-latency balance tracking) . **Dynamic Adapter Registry**: third-party modules register custom drivers via Python entry-point groups (`ledger_core.ledger` and `ledger_core.event_store`) . **Best for developers building financial products** needing a rigorous, auditable ledger foundation without per-connection API fees.

- **[Open Accounting](https://github.com/HMB-research/open-accounting)**  
  **The most complete open-source self-hosted multi-tenant accounting platform.** **Go backend, SvelteKit frontend, PostgreSQL** . **True Double-Entry Bookkeeping**: immutable journal entries with full audit trail . **Multi-Company Support**: one installation serves multiple businesses with complete data isolation . **Role-Based Access**: Owner, Admin, Accountant, Viewer with granular permissions . **Accountant Review Queue**: dashboard for overdue invoices, unmatched bank transactions, recent journal activity, with cross-tenant portfolio rollup . **Estonian Tax Compliance**: KMD (VAT) declarations with e-MTA XML export; EU VAT OSS Report; e-invoice XML import . **Core features**: Chart of Accounts (5-type hierarchy), Journal Entries (Draft → Posted → Void workflow with reversal entries), Multi-Currency, Trial Balance, VAT Tracking, Invoicing (sales/purchase with line items, VAT, CSV import), Quotes (draft/sent/accepted, conversion to orders), Payments (recording with invoice allocation), Recurring Invoices, Depreciation (straight-line and declining balance), Auto-Matching (intelligent transaction-to-payment matching), Employee Management, Estonian Tax Calculations (income tax, social tax, unemployment insurance), Funded Pension (II Pillar) . **Migration Preflight**: non-mutating CSV/XML bundle validation for Merit, SmartAccounts, and Directo CSVs with cross-file reference checks . **⚠️ Development status**: **not yet production-ready**—APIs may change, features incomplete . **Best for Estonian/EU SMBs and accountants** wanting a self-hosted platform with source access and tenant isolation.

- **[Frappe Books](https://frappe.io/books)**  
  **The most mature open-source accounting application with a modern UI.** **Free and open-source**—no subscription . **Runs on Frappe Framework**: install on your own server, team uses it in web browser on computer or phone . **Sales and purchases**: quotes → invoices → payments; bills, supplier payments, returns . **Price lists, discounts, coupons, loyalty points** built in; invoices print with logo and terms . **Inventory and Point of Sale**: stock across locations with batches, expiry dates, serial numbers; POS with barcode scanning and shift cash counting . **Accounting and reports**: **double-entry books** with ready-made chart of accounts per country; **Journal Entries** for everything else; **Profit and Loss, Balance Sheet, General Ledger, Trial Balance**; India **GSTR-1 and GSTR-2** ready for GST returns . **Data stays with you**: self-hosted, team access with per-person visibility . **Best for small businesses and freelancers** wanting a complete, free accounting application they control—not an embedded API, but a full platform.

- **[Bigcapital](https://github.com/bigcapitalhq/bigcapital)**  
  **Open-source accounting and inventory software with a documented API.** **Manual journals API**: paginated list with `id`, `date`, `journalNumber`, `amount`, `isPublished`, `entries` (accountId, credit, debit, note, contactId, branchId, projectId), `journalType`, `reference`, `currencyCode`, `exchangeRate`, `description`, `publishedAt`, `attachments` . **Best for developers wanting an open-source accounting backend** with REST API access—not a universal API, but a self-hosted accounting platform.

### Additional Strong Open-Source Options

- **QuickBooks Django Integration** (PyPI: `quickbooks-django`) — **Django project integrating with QuickBooks Online API via OAuth2** . **Features**: OAuth2 connect/disconnect, Customers list/create, Invoices list/create, Chart of Accounts list, Profit & Loss report, Local DB sync, DRF REST API endpoints, Django Admin . **Best as a reference implementation** for QuickBooks API integration patterns in Python/Django.
- **quickbooks-mcp** (community) — **Query, create, edit QuickBooks Online data**; pull P&L, Balance Sheet, Trial Balance by month/department/class; **all write operations default to draft/preview mode** before committing . **Best for teams wanting MCP-based QuickBooks access** with write safety.
- **freshbooks-mcp** (community) — **Invoicing and time tracking automation** with OAuth 2.0 . **Best for teams wanting MCP-based FreshBooks access**.

**Frameworks for building custom systems**: The open-source path to embedded accounting is **ledger primitives + platform**. Use **lib-ledger-core** for a rigorous, event-sourced double-entry engine you embed in your product, or **Open Accounting** / **Frappe Books** for complete self-hosted accounting applications. For universal API connectivity across QuickBooks, Xero, and FreshBooks, **Codat**, **Rutter**, or **Railz** remain the practical options—no open-source project replicates the multi-provider normalization and write-back capabilities of commercial universal APIs.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Embedded accounting APIs handle financial data and credentials; enforce encryption at rest and in transit, least-privilege OAuth scopes, and audit logging for all accounting operations. **Write operations to customer accounting systems require explicit user consent and draft/preview safety modes**—quickbooks-mcp defaults writes to draft .
- **Universal API and self-hosted ledger are different strategies.** **Codat, Rutter, and Railz normalize data across multiple accounting providers**—one integration, many systems—but charge per-company or per-connection fees. **Layer, Puzzle, and Tight provide accounting infrastructure** (ledger, MCP, invisible double-entry) that you embed in your product. **lib-ledger-core is the only open-source library providing immutable double-entry accounting with event sourcing**—but it's a primitive, not a complete API . **Open Accounting is not yet production-ready**—APIs may change . **Frappe Books is a full application**, not an embedded API . **Validate whether you need universal connectivity (Codat, Rutter), embedded ledger infrastructure (Tight, lib-ledger-core), or a self-hosted application (Frappe Books, Open Accounting)** before committing.

---

**Made for fintech developers, platform engineers, and organizations building embedded accounting infrastructure.**  
Let's make embedded accounting APIs more open, auditable, and developer-friendly.
