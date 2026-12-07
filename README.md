# TravelLedger

**Simple travel agency accounting. Built for everyday business.**

![Status](https://img.shields.io/badge/Status-Interactive%20Prototype-0f766e)
![Platform](https://img.shields.io/badge/Target-Android-3DDC84)
![Currency](https://img.shields.io/badge/Currency-PKR-2563eb)
![UI](https://img.shields.io/badge/UI-HTML%20%7C%20CSS%20%7C%20JavaScript-f59e0b)

TravelLedger is a mobile-first accounting and business management project designed for small travel and ticket agencies in Pakistan. It simplifies ticket invoicing, customer and supplier Khata (ledgers), payments, expenses, outstanding balances and profit tracking without requiring the owner to navigate complex accounting software.

> **Project status:** This repository contains the interactive web UI/UX prototype (design revision V2), intended for client review and workflow approval. It is not the production Android application or a validated accounting system. Use fictional data only.

## Live preview

Once GitHub Pages is enabled, open the published website from **Settings → Pages** in this repository.

<!-- Replace this comment with the actual live demo URL after deployment. -->

## Screenshots

The interface uses a deep-green and white palette, distinct card borders, layered shadows, readable typography, clear financial indicators and responsive navigation.

<!-- To display screenshots, create a screenshots/ folder in the repository and upload the images using the filenames below. Remove the HTML comment markers around the image lines when the files are present. -->

### Desktop dashboard

<!-- ![TravelLedger desktop dashboard](screenshots/desktop-dashboard.png) -->

### Mobile dashboard

<!-- ![TravelLedger mobile dashboard](screenshots/mobile-dashboard.png) -->

### Invoice creation and party Khata

<!-- ![Multi-ticket invoice creation](screenshots/invoice-creation.png) -->
<!-- ![Customer and supplier Khata](screenshots/party-khata.png) -->

## Project objectives

- Replace expensive or unnecessarily complex accounting workflows with a focused, easy-to-use solution.
- Allow the owner to manage day-to-day transactions from an Android phone, without a permanent internet connection.
- Automatically maintain customer and supplier obligations, available funds, ticket margins and operating profit.
- Support professional invoice and statement sharing through WhatsApp.
- Protect business data through a reliable backup and recovery mechanism while minimizing recurring costs.
- Provide a maintainable foundation for future application updates.

## Features

The following workflows are represented in the current interactive prototype. The production implementation will use a separate, tested accounting engine and local database.

| Module | Functionality |
| --- | --- |
| Dashboard | Available funds, today's sales, net profit, expenses, dues and quick actions |
| Invoices | Multiple tickets per invoice, customer and supplier selection, passenger details, PNR, route, purchase and sale amounts, calculated margin |
| Parties & Khata | Unified customer/supplier profiles, WhatsApp numbers, outstanding balances, transaction histories and opening balances |
| Money in / out | Customer receipts, supplier payments, partial settlements and advances |
| Financial accounts | Cash, bank and mobile wallet accounts, opening balances and account transfers |
| Expenses | Categorized daily operating expenses and their impact on profit |
| Refunds | Ticket-level cancellation and refund adjustments |
| Owner & deposits | Owner capital, withdrawals, refundable deposits (Amanat) and opening balances |
| Reports | Financial summaries, date filters, account statements and profit/loss information |
| Backup & restore | Manual export/import of demonstration records; future cloud recovery settings |
| Settings | Business name, owner, email, business WhatsApp number and application preferences |

### Documents and communication

The prototype provides document previews for invoices, party statements, payment receipts/vouchers, account statements and financial summaries. Use the browser's **Save as PDF** option when available. Customer due reminders can be prepared and copied or opened in WhatsApp using a saved phone number; the sender must review and confirm sending.

In the production Android application, PDF generation and Android's document-sharing interface are planned to work without a printer. Customer-facing invoices must exclude private supplier costs and profit information.

## Example business workflow

1. Create an invoice for a customer and enter one or more tickets, their suppliers, purchase prices and selling prices.
2. Review the calculated invoice total and gross ticket profit, then save the invoice.
3. Record customer receipts and supplier payments through the appropriate cash, bank or wallet account.
4. Record operating expenses separately from supplier settlements.
5. View updated Khata balances, available funds, gross profit and net profit.
6. Preview an invoice or statement, save it as a PDF and share it with the appropriate party.

### Illustrative calculation

| Transaction | Amount (PKR) |
| --- | ---: |
| Ticket purchase cost | 90,000 |
| Ticket selling price | 95,000 |
| Gross ticket profit | 5,000 |
| Customer payment received | 50,000 |
| Supplier payment made | 60,000 |
| Remaining customer receivable | 45,000 |
| Remaining supplier payable | 30,000 |
| Operating expenses | 1,200 |
| **Net profit** | **3,800** |

Profit is not the same as cash flow. Receiving an existing customer payment or settling a supplier balance does not create additional profit or expense. Transfers, owner capital and refundable deposits must also be treated separately from operating income.

## Technology stack

### Current web prototype

| Technology | Purpose |
| --- | --- |
| HTML5 | Application shell and accessible structure |
| CSS3 | Responsive layouts, component styling, borders, shadows and print styles |
| Vanilla JavaScript | Navigation, forms, demonstration calculations, document previews and JSON backup controls |
| Browser localStorage | Local persistence of demonstration records |
| GitHub Pages | Static hosting for client review |

The prototype requires no npm packages, framework, backend server or build step. Browser storage is not equivalent to the planned production SQLite database.

### Approved production architecture (planned)

| Technology / decision | Purpose |
| --- | --- |
| Flutter | Native Android application UI |
| Dart | Application and business logic |
| SQLite | Offline relational database |
| Drift | Type-safe database access, transactions and schema migrations |
| Riverpod | State management and dependency injection |
| Feature-based layered modular monolith | Separation of presentation, application, domain, data and infrastructure responsibilities |
| Central double-entry accounting engine | Consistent, auditable financial postings |
| Provider-independent backup service | Secure backup and restoration; cloud provider not yet selected |
| Signed Android APK | Application installation and compatible future updates |

```mermaid
flowchart TD
    UI[Flutter UI] --> APP[Riverpod controllers and use cases]
    APP --> DOMAIN[Domain and accounting rules]
    DOMAIN --> REPO[Repository interfaces]
    REPO --> DATA[Drift data implementation]
    DATA --> DB[(SQLite local database)]
    APP --> DOC[PDF and Android sharing]
    APP --> BACKUP[Backup manager]
    BACKUP --> DB
    BACKUP --> PROVIDER[Replaceable backup provider]
```

The production design will use exact integer monetary units (paisa), atomic database transactions, foreign keys, audited reversals and versioned database migrations. These production safeguards are not implemented by the browser prototype.

## Version 1 scope

| Requirement | Decision |
| --- | --- |
| Platform | Android only |
| Business owners | One owner; no profit sharing |
| Active devices | One phone at a time |
| Currency | PKR only |
| Language | English |
| Connectivity | Offline-first; online backup and recovery when available |
| Payment methods | Cash, banks and mobile wallets (manual accounting, not live bank integration) |
| Party roles | A party may be both customer and supplier |
| Invoices | Multiple tickets per invoice |
| Refunds and cancellations | Included |
| Existing accounting records | Verified opening balances only |
| Owner transactions and deposits | Included |
| Printing | Not required; PDF sharing instead |

Live airline booking, flight search, payroll, inventory, multi-branch ERP, multi-device synchronization and automated WhatsApp delivery are outside the initial scope.

## Project structure

```text
TravelLedger/
├── index.html       # Application shell
├── style.css        # Responsive UI and document styling
├── script.js        # Prototype behavior and sample data
├── README.md        # Project documentation
└── screenshots/     # Optional preview images (add when available)
```

## Run locally

Download or clone the repository and open `index.html` in a modern browser. For consistent browser storage and sharing behavior, using a local HTTP server is recommended.

From the project directory, if Python is installed:

```bash
python -m http.server 8000
```

Open <http://localhost:8000> in your browser. No dependency installation or build command is required.

The demo initially loads fictional transactions. Use **Settings → Reset sample data** to start again. Resetting replaces the browser's current demonstration records; export a backup first if you want to retain them.

## Deploy to GitHub Pages

1. Upload `index.html`, `style.css`, `script.js` and `README.md` to the repository root.
2. Open the repository's **Settings → Pages**.
3. Under Build and deployment, choose **Deploy from a branch**.
4. Select the `main` branch (or the branch containing the files) and `/ (root)`, then save.
5. Open the published URL displayed by GitHub and share it with the client.

For UI changes, update the relevant file and commit the changes. If an old stylesheet is cached, refresh the published site after deployment completes.

## Backup, privacy and limitations

- Demo data is stored in browser localStorage. Clearing browser data or switching browsers/devices can remove access to it.
- Manual JSON export/import is available in the prototype. These demo exports are **not encrypted** and must not contain real customer or financial information.
- The profile email is not authenticated in the demo and does not enable cloud backup or account recovery.
- Production automatic backup, verified account sign-in, encryption, recovery keys, PIN/biometric locking and secure restoration are planned. Google Drive is a candidate, not a confirmed provider.
- A new phone can recover only data that has successfully reached a usable backup. Unsaved or unbacked-up offline transactions may be lost.
- The browser's print-to-PDF and WhatsApp behavior depends on the browser and device. The web preview does not automatically send messages or connect to airlines, banks or payment providers.
- The prototype is for design validation, not live accounting, tax reporting or production deployment.

Do not commit real passenger information, ticket numbers, customer contacts, financial exports, credentials or signing keys to GitHub. Keep production source and sensitive data access appropriately restricted.

## Development roadmap

| Phase | Status |
| --- | --- |
| Business discovery and requirements baseline | Defined |
| Technology stack and architecture | Approved |
| System and database design | Proposed baseline |
| Interactive web UI/UX prototype | Available — V2 |
| Client feedback and design approval | Pending |
| Flutter project and SQLite/Drift implementation | Planned |
| Accounting workflows, reports and PDF sharing | Planned |
| Secure backup provider selection and implementation | Pending |
| Financial reconciliation, recovery and APK update testing | Planned |
| Production Android release and maintenance | Planned |

Production release requires verified accounting rules, reconciled opening balances, successful recovery tests, secure signing and migration tests. No production APK is included in this repository at the prototype stage.

## Maintaining this README

When a feature, design or technical decision changes, update the relevant sections of this document in the same commit or pull request. Keep screenshots aligned with the current UI, distinguish prototype behavior from implemented Android functionality, and mark outstanding decisions as pending until approved.

### Design revision history

| Revision | Changes |
| --- | --- |
| V1 | Initial responsive HTML/CSS/JavaScript prototype and business workflows |
| V2 | Enhanced borders, layered shadows, contrast, input states and mobile component separation; retained existing workflows |

## Ownership and licensing

TravelLedger is a client-oriented commercial software project. No open-source license has been specified. Confirm ownership, distribution and reuse terms with the project stakeholders before adding a license or redistributing the source.

---

**TravelLedger — Simple on the outside. Reliable by design.**
