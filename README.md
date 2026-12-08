# TravelLedger

**A simple, offline-first accounting experience for a small travel agency.**

![Version](https://img.shields.io/badge/prototype-V3-0f766e) ![Status](https://img.shields.io/badge/status-client%20review-amber) ![Platform](https://img.shields.io/badge/target-Android-3DDC84) ![Currency](https://img.shields.io/badge/currency-PKR-0f766e)

[Business need](#1-business-need) · [Screenshots](#2-current-design) · [Features](#3-application-guide) · [How it works](#4-a-complete-business-day) · [Architecture](#9-planned-android-architecture) · [Run the demo](#10-run-and-publish-the-prototype)

> **Project status:** V3 is an interactive HTML, CSS and JavaScript design prototype for client review. The production Android application has not yet been built. Use sample data only; this preview is not suitable for live accounting.

## 1. Business need

TravelLedger is designed for a small ticket agency in Pakistan that currently relies on a legacy desktop accounting system with recurring software charges. The business needs a more affordable, mobile-friendly way to record ticket sales, keep customer and supplier accounts, manage payments and expenses, and understand its actual profit.

The owner should be able to perform everyday work without internet access, complicated accounting menus, or manual balance calculations. The eventual Android app must support data protection and recovery on a replacement phone, as well as future updates without losing records.

### The agreed scope

| Requirement | Decision |
|---|---|
| Target platform | Android, one active phone at a time |
| Ownership | One owner; no partner profit sharing |
| Language and currency | English; Pakistani rupees (PKR) |
| Business operations | Multiple tickets per invoice; parties can buy and supply tickets |
| Money management | Cash, bank accounts and mobile wallets; manually recorded |
| Adjustments | Ticket refunds, cancellations, deposits and owner transactions |
| Migration | Opening balances only, not full historical import |
| Documents | Mobile-friendly PDF invoices, statements, receipts and reports; share via WhatsApp or other supported apps |
| Internet | Not required for everyday production accounting; required for online sharing and cloud recovery |
| Backup | Provider deliberately undecided; secure backup and recovery required for production |
| Excluded | Airline reservation APIs, live bank connections, printers, multi-branch ERP, payroll and live multi-device synchronization |

### What TravelLedger does — and does not do

A supplier provides a ticket to the agency. The agency sells it to a customer, who may be different from the passenger. TravelLedger records this financial transaction; it does not book a flight, issue an airline ticket, transfer money or confirm a bank payment.

```mermaid
flowchart LR
    S[Supplier] -->|Ticket cost| A[Travel agency]
    A -->|Selling price| C[Customer]
    A --> I[Invoice]
    I --> K[Customer and supplier Khata]
    I --> P[Ticket profit]
    P --> N[Final profit after expenses]
```

## 2. Current design

V3 uses deep green accents, a light workspace, contrasting financial indicators, clear card borders, recognizable icons, and responsive layouts. Desktop users have a sidebar. Mobile users have five main tabs: **Home, Invoices, Khata, Reports and More**. The main daily actions are directly available from Home.

### Desktop dashboard

![TravelLedger V3 desktop dashboard](screenshots/desktop-home.png)

### Mobile experience

<p align="center">
  <img src="screenshots/mobile-home.png" alt="Mobile Home screen" width="255">
  <img src="screenshots/mobile-new-invoice.png" alt="New invoice form" width="255">
  <img src="screenshots/mobile-invoice-details.png" alt="Private invoice and supplier payment details" width="255">
</p>

<p align="center">
  <img src="screenshots/mobile-khata.png" alt="Individual Khata and account history" width="255">
  <img src="screenshots/mobile-transactions.png" alt="Date-grouped transaction history" width="255">
  <img src="screenshots/mobile-transaction-details.png" alt="Individual payment record" width="255">
</p>

### Invoices and reports on desktop

| Invoice management | Financial reporting |
|---|---|
| [![Desktop invoices](screenshots/desktop-invoices.png)](screenshots/desktop-invoices.png) | [![Desktop reports](screenshots/desktop-reports.png)](screenshots/desktop-reports.png) |

[View the mobile reports screen](screenshots/mobile-reports.png).

These screenshots were captured from the actual V3 HTML/CSS/JavaScript files using the built-in fictional records at 1440px desktop and 390px mobile widths. Some are full-page captures. Dates and amounts reflect the sample data at capture time. No original client financial records are included.

## 3. Application guide

### 3.1 Home

The business dashboard answers four questions: how much money is recorded in the business, who owes the business money, whom the business owes, and how much the business earned during the selected period.

- **Total available funds:** current recorded cash, bank and mobile wallet balances; includes any Amanat held. It is not necessarily money owned by the agency.
- **Ticket Sales:** selling value of tickets in the selected period, adjusted for customer refunds.
- **Final Profit:** ticket profit minus operating expenses for the selected period.
- **To Receive / To Pay:** current outstanding party balances, independent of the selected profit period.
- **Amanat Held:** refundable funds held for other people, not profit.
- **Quick actions:** New invoice, Receive money, Pay money and Add expense.
- **Recent activity / Your accounts:** review latest records, open the complete history, or inspect account balances.
- **Data protection:** shows manual export status and the fact that a cloud provider has not been selected.

Home supports Today, This Week and This Month. There is no duplicate top-level New Invoice button on Home.

### 3.2 Invoices

An invoice is a bill recording what was sold and the amount charged. It is not proof that the customer paid. One invoice can contain multiple passengers and tickets.

**Create an invoice:**

1. Open Invoices or use New invoice on Home.
2. Select the customer (Sold to) and transaction date.
3. For each ticket, enter passenger name, supplier (Purchased from), purchase price and selling price. Optional details include ticket number, PNR and route.
4. If money was already paid to the supplier, enter the immediate supplier payment and the account used. If unpaid, enter zero.
5. Use Add another ticket if the same customer is buying more tickets. Different tickets may have different suppliers.
6. Enter any immediate customer payment and select the account receiving it.
7. Review the calculated purchase total, selling total and Ticket Profit; save the invoice.

The demo records the invoice and corresponding immediate payment records, updating the relevant party and funds balances. Later payments can be recorded through invoice details or Money In / Out.

**View details:** The private invoice view shows the customer, amount received, amount remaining, supplier for each ticket, linked supplier payments and supplier payment status. It also provides actions for linked customer or supplier payments, customer invoice PDF and refund recording.

Invoice numbers use an `SI-` prefix (e.g. `SI-2`). They are different from party codes and airline ticket numbers. The old system used an SI invoice series; exact production migration and numbering continuity must be confirmed.

**Important:** Only explicitly linked payments count towards invoice-specific payment totals. General Khata payments change the party balance, but are not automatically allocated to an invoice. Check both where appropriate.

### 3.3 Khata

Khata is the financial history between the agency and a person or business. A party can be a customer, supplier or both; the same person does not need two profiles.

| Action | What it does |
|---|---|
| Add party | Create a profile with name, code, role, contact and notes |
| Edit party | Update profile information |
| Search | Find a party by name, numerical code or WhatsApp number |
| View Khata | Show outstanding amounts, net balance, Amanat and account activity |
| Receive / Pay | Record incoming or outgoing money for the selected party |
| Opening balance | Enter verified pre-existing party obligations without creating new ticket profit |
| Share Khata PDF | Preview a narrow, detailed statement of recorded party activity, then download or share it |
| WhatsApp reminder | Prepare a text reminder for the saved contact |

Numerical codes reflect the client's earlier desktop workflow (ordinary party codes commonly use four digits). V3 suggests available codes starting at 1001. Existing codes can be entered when creating a party. Names may be similar; codes provide a more reliable identifier.

To Receive and To Pay remain individually visible. **Net Balance** is their difference, not an automatic cancellation of debts. Amanat is tracked separately. History can be filtered by date; the V3 Khata PDF currently exports all recorded party activity rather than only the filtered history.

### 3.4 Cash & Bank

The owner records where the agency's money is held: physical cash, bank accounts or mobile wallets. These are manually maintained balances, not live banking balances.

- **Add account:** create an account with a name, type and opening amount.
- **Statement:** see the recorded movements for an account and export a document.
- **Transfer:** move money between two business accounts without changing profit or total recorded business funds.
- **Other (outside business):** when selected as the source, the demo treats the movement as owner funding; when selected as the destination, it treats the movement as personal withdrawal. A note explains the source or recipient.

Do not use Other for ordinary supplier settlements, office expenses, or money lent with an expectation of repayment. These require the proper financial classification. A separate loan/receivable workflow is not included in V3.

### 3.5 Money In / Out

Use this page when money has actually been received or paid. Enter the party, amount, account, date, purpose, optional invoice/ticket allocation and notes.

| Money received | Money paid |
|---|---|
| Customer payment | Supplier payment |
| Supplier refund | Customer refund |
| Deposit received | Deposit returned |

A customer payment reduces the outstanding amount owed to the agency and increases recorded funds. A supplier payment reduces the amount owed to that supplier and reduces recorded funds. Neither recognizes the same ticket profit again.

Select a record to preview its receipt. Payment records can be downloaded or shared. They confirm that the owner recorded a movement, not that TravelLedger executed or independently verified a payment.

### 3.6 Expenses

Use Add expense to record operating costs such as office rent, electricity, internet or transport. Select the category, date, payment account, amount and notes. An expense reduces recorded funds and Final Profit.

Ticket purchase costs are already recorded by the invoice. Do not also enter supplier payments as operating expenses; this would count costs twice.

### 3.7 Refunds & cancellations

Select the original invoice (identified by SI number, party and date), then the passenger/ticket. Enter the customer refund amount, supplier refund amount, date and whether this is a partial refund or a full cancellation.

Refund approval adjusts party balances and ticket profit. It is not itself a cash movement. Record the actual money received from the supplier or returned to the customer in Money In / Out when it happens. Keep the original invoice for reference.

The actual client's cancellation rules, penalties and treatment of exceptional refund amounts still need confirmation before production.

### 3.8 Owner & deposits

This area separates the owner's money and other people's refundable money from the agency's earned profit.

| Operation | Effect |
|---|---|
| Add Owner's Money | Increases funds; no new profit |
| Personal Withdrawal | Reduces funds; not an operating expense |
| Receive deposit (Amanat) | Increases funds and the refundable amount held; not income |
| Return Amanat | Reduces funds and the refundable amount held; not an expense |
| Opening balances | Introduce pre-existing obligations without recording new sales |

Deposit-to-invoice allocation is a future improvement, not a complete V3 workflow. Do not assume Amanat is freely available to spend.

### 3.9 Transactions

Accessible from More on mobile and the desktop sidebar. The date-grouped history is inspired by familiar mobile banking apps but uses accounting-specific transaction names.

Search, filter by transaction type and choose a period. Select an entry to see its details, including recorded amount, party, account, reference and notes where applicable. Incoming and outgoing cash are visually distinct from sales, refunds and internal transfers. An invoice opens its private invoice details.

The individual transaction screen offers document preview and download/share options through the PDF workflow. It describes a recorded transaction, not a successful bank transfer.

### 3.10 Reports

Reports shows the selected period's financial performance, with a detailed breakdown of ticket sales, customer refund adjustments, ticket costs, supplier refund recoveries, Ticket Profit, operating expenses and Final Profit.

The last-seven-days chart is a fixed recent overview, independent of the selected reporting period; its profit bars show magnitude, not the sign of losses. Current party balances are also shown separately from the selected period.

**Export detailed PDF** produces a narrow report containing a summary and day-by-day activity: sales, costs, refunds, external money in/out, profit, expenses and transaction details. Internal transfers are excluded from external cash totals. Financial reports are private owner documents.

### 3.11 Backup & restore

The prototype stores its sample records in browser storage. Use Export to download an unencrypted JSON backup or Restore to replace the current demo records with a compatible backup. The displayed last-export time refers to manual export, not cloud synchronization.

Automatic cloud backup, Google account authentication, portable encryption keys and automatic new-phone recovery are not implemented. A profile email is not an authenticated backup account. No provider has been approved yet.

### 3.12 Settings

Edit the business name, owner name, backup email, business WhatsApp and address. These details are used for documents or future backup setup. Party contact numbers are stored separately. Settings also offers Reset sample data and Export demo data. Reset removes the demo changes, so export first if they are needed.

The displayed PIN/biometric and Android settings describe planned production features; they are not active security controls in this browser demo.

### 3.13 More

More provides a simple mobile menu for secondary tools: Cash & Bank, Money In / Out, Transactions, Expenses, Refunds, Owner & deposits, Backup & restore and Settings. It avoids overcrowding the primary navigation.

## 4. A complete business day

Consider a fictional agency that opens with Rs. 100,000 in cash and no outstanding obligations. It buys a ticket from Saeed for Rs. 90,000, sells it to Bilal for Rs. 95,000, receives a partial payment and pays a portion of the supplier's bill.

| Step | Where to record | Cash after step | Bilal owes us | We owe Saeed | Final profit |
|---|---|---:|---:|---:|---:|
| Opening cash | Cash & Bank | 100,000 | 0 | 0 | 0 |
| Create ticket invoice on credit | Invoices | 100,000 | 95,000 | 90,000 | 5,000 |
| Receive Rs. 50,000 | Money In / Out | 150,000 | 45,000 | 90,000 | 5,000 |
| Pay supplier Rs. 60,000 | Money In / Out | 90,000 | 45,000 | 30,000 | 5,000 |
| Pay Rs. 1,200 office expense | Expenses | 88,800 | 45,000 | 30,000 | 3,800 |

All amounts are PKR. The client can record the two immediate payments directly while creating the invoice instead of entering them later; do not record the same payment twice.

At the end of the day the business has earned Rs. 3,800, despite cash decreasing by Rs. 11,200. Profit and cash are different because some money is still owed on each side.

### Refund example

If a previously recorded Rs. 95,000 ticket with Rs. 90,000 cost is cancelled, the supplier approves Rs. 85,000 and the customer is owed Rs. 88,000:

```text
Original Ticket Profit   = 95,000 - 90,000 = 5,000
Refund profit adjustment = 85,000 - 88,000 = -3,000
Remaining Ticket Profit  = 5,000 - 3,000   = 2,000
```

If both original payments had been completed, the supplier now owes Rs. 85,000 and the agency owes the customer Rs. 88,000. Otherwise, the refund first adjusts the existing party obligations. Settlement is recorded separately.

## 5. Accounting terms in plain English

| Term | Meaning |
|---|---|
| Party | A person or business that deals with the agency |
| Customer | Buys the ticket; responsible for the bill |
| Supplier | Provides the ticket; receives the purchase payment |
| Passenger | Person actually traveling, possibly different from the customer |
| Party code | Numerical identifier used to find a party |
| Invoice | Bill for a sale, with a unique reference |
| Receipt | Record of money received |
| PNR | Booking reference; not the invoice number |
| Khata | Party's financial account and transaction history |
| Ticket Sales | Selling value of tickets; reports adjust for customer refunds |
| Ticket Costs | Supplier purchase amounts; supplier refund recoveries reduce effective cost |
| Ticket Profit (gross profit) | Selling value minus ticket cost, adjusted for refunds |
| Final Profit (net profit) | Ticket Profit minus operating expenses |
| Total Invoices | Number of invoices, not number of tickets or a rupee amount |
| Invoice total | Amount charged on a particular invoice |
| To Receive | Money other parties owe the agency |
| To Pay | Money the agency owes other parties |
| Net Balance | Difference between To Receive and To Pay |
| Amanat Held | Refundable money held on another person's behalf |
| Opening balance | Verified amount already present before switching systems |
| Owner's money | Personal money added to the business, not profit |
| Personal withdrawal | Owner taking money out, not an operating expense |
| Transfer | Movement between recorded business accounts, not new income or expense |

The older software's **Gross** invoice field should not be confused with gross profit. V3 explicitly uses purchase price and selling price so the difference is clear.

## 6. Date filtering and historical records

Each financial event has a business date. The application reads matching events for reports rather than creating a new database for every day or month.

| Screen | V3 period behavior |
|---|---|
| Home | Today, This Week, This Month for period metrics; balances remain current |
| Invoices | Filter invoice records; summary cards are all-time |
| Individual Khata | Filter account activity; current balances remain all-time; PDF currently exports all activity |
| Money In / Out | Filter payment records; summary cards remain all-time |
| Expenses | Filter expense records; summary cards show today and all-time |
| Refunds | Filter refund records |
| Transactions | Filter the date-grouped history |
| Reports | Filter financial performance and detailed report PDF; current balances and last-seven-days chart remain separate |

The full period selector supports Today, Yesterday, This Week, This Month, This Year, All Time and Custom Range. A custom range uses start and end dates. The prototype uses the browser's local calendar date. The production system will explicitly use the Pakistan business date and preserve separate timestamps.

A period report is not the same as an outstanding balance. Money owed last month remains owed today until settled or correctly adjusted.

## 7. PDF documents and communication

V3 generates actual PDF files with a narrow page width (approximately 320 points), rather than relying only on browser printing. Long documents can span multiple narrow pages. The preview and PDF generation use no airline or bank services.

| Document | Typical audience |
|---|---|
| Customer invoice | Customer; supplier cost and private profit excluded |
| Khata statement | Relevant party; review contents before sharing |
| Payment receipt or record | Relevant customer or supplier |
| Account statement | Owner |
| Detailed financial report | Owner only |
| Transaction record | Owner or appropriate party, depending on contents |

Choose **Download PDF** to save a file. **Share PDF** opens the device's supported file-sharing interface when available. WhatsApp, Gmail or other apps may appear; the owner chooses the recipient and confirms sending. If the browser cannot share files, the prototype downloads the PDF so it can be attached manually. WhatsApp text reminders are separate from file sharing.

The demo document generator is best suited to English/Latin-script text. Non-Latin text, exact production typography and long-document pagination require further validation. Never share a private profit report as a customer invoice.

## 8. V3 prototype implementation

The current repository is deliberately small and dependency-free:

| File | Responsibility |
|---|---|
| `index.html` | Page shell, navigation, dialogs and application entry |
| `style.css` | Responsive layouts, visual styling, mobile navigation, icons and document previews |
| `script.js` | Sample data, browser state, business-event calculations, forms, search, date filters, PDF generation, sharing and JSON backup |
| `README.md` | Project documentation |
| `screenshots/` | Screenshots from the V3 prototype |

The prototype computes party and account balances from recorded business events. It uses browser localStorage when available and a simple event-based model; it does not implement the approved production double-entry journal or SQLite database. Clearing browser storage or changing browser profiles can remove or separate saved demo records. Manual JSON export is the only implemented recovery mechanism.

## 9. Planned Android architecture

The following technology stack was approved for the actual application, not for the current web prototype.

| Component | Technology / decision |
|---|---|
| UI framework | Flutter |
| Programming language | Dart |
| Local relational database | SQLite |
| Database access and migrations | Drift |
| State management and dependency injection | Riverpod |
| Structure | Feature-based layered modular monolith |
| Financial engine | Centralized double-entry accounting |
| Backup | Replaceable provider interface; provider not selected |
| Distribution | Signed Android APK, compatible upgrades and database migrations |

```mermaid
flowchart TD
    UI[Flutter screens and forms] --> APP[Riverpod controllers and use cases]
    APP --> DOMAIN[Accounting rules and validation]
    DOMAIN --> REPO[Repository interfaces]
    REPO --> DRIFT[Drift data access]
    DRIFT --> DB[(SQLite local database)]
    APP --> DOC[Offline PDF and Android sharing]
    APP --> BACKUP[Backup manager]
    DB --> BACKUP
    BACKUP --> PROVIDER[Replaceable backup provider - pending]
```

### Proposed financial data model

The approved design baseline includes business profile/settings, parties, ledger accounts, financial accounts, business events, invoices and invoice items, payments and settlement allocations, expense categories and expenses, refunds and refund items, transfers, owner transactions, journal entries and lines, audit logs and backup history.

An invoice can contain many ticket items; every item can reference its own supplier. Parties can be customers and suppliers. Posted financial events will generate balanced journal entries inside an atomic database transaction. Monetary values will be stored as integer paisa, not floating-point amounts. Account balances will be derived from the journal. Foreign keys, unique identifiers and versioned migrations will protect relationships and updates.

### Data protection and release requirements

- Private local storage, local PIN/biometric access and evaluation of database encryption.
- Validated, encrypted backups with portable recovery credentials and verified account authentication; provider decision remains open.
- Restore compatibility checks and database migrations before accepting restored records.
- Audited financial corrections/reversals rather than deleting posted transactions.
- Release signing key retained securely; compatible application ID, signing identity and increasing version code for APK updates.
- Unit, database and end-to-end tests for invoices, payments, opening balances, refunds, precision, crash recovery and backup restoration.

The latest unsynchronized offline records cannot be recovered from the cloud if the original phone is lost before backup. A one-active-phone policy is the planned operating model; strict enforcement while offline is not guaranteed.

## 10. Run and publish the prototype

### Run locally

Keep `index.html`, `style.css` and `script.js` in the same directory. Open `index.html` in a browser, or serve the folder locally (recommended for consistent browser storage and sharing behavior):

```bash
python -m http.server 8000
```

Open `http://localhost:8000/`. No npm installation, build command or database server is required. Browser permissions and file-sharing availability may differ between local files and HTTPS hosting.

### Publish on GitHub Pages

1. Upload the three application files, this `README.md` and the entire `screenshots` directory to the repository root.
2. Open repository Settings → Pages.
3. Choose Deploy from a branch, select your default branch (commonly `main`) and `/ (root)`.
4. Save and use the URL shown by GitHub Pages when deployment completes.

Repository layout:

```text
TravelLedger/
├── index.html
├── style.css
├── script.js
├── README.md
└── screenshots/
    ├── desktop-home.png
    ├── desktop-invoices.png
    ├── desktop-reports.png
    ├── mobile-home.png
    ├── mobile-new-invoice.png
    ├── mobile-invoice-details.png
    ├── mobile-khata.png
    ├── mobile-transactions.png
    ├── mobile-transaction-details.png
    └── mobile-reports.png
```

Share the deployed Pages URL with the client. The actual repository URL and live demo URL were not provided, so no placeholder link is presented as a working deployment.

## 11. Client review and acceptance

Before approving the design, the owner should try these scenarios using fictional records:

- Create a new party with its existing numerical code and find it using search.
- Create a multi-passenger invoice with different suppliers and partial payments on both sides.
- Check the linked payment status for a ticket and the separate supplier Khata.
- Record later receipts and payments; ensure the profit is not counted twice.
- Add an operating expense and compare Ticket Profit with Final Profit.
- Transfer money between cash and a bank, then record an owner's contribution or withdrawal using Other.
- Record a ticket refund, then the actual settlement separately.
- Compare today, week, month and a custom report period.
- Open an individual transaction, download a narrow PDF, and try sharing on a supported mobile device.
- Export a sample backup, restore it, and verify that the records match.

These are review scenarios, not a declaration that every production acceptance test has passed. The screenshots were generated by rendering and navigating the V3 files in Chromium with simulated browser storage. Live GitHub Pages, actual messaging delivery and production accounting have not been validated by this documentation exercise.

## 12. Roadmap and open questions

| Stage | Status |
|---|---|
| Business discovery and scope | Baseline agreed |
| Technology and architecture selection | Approved |
| System and database design | Proposed baseline |
| Responsive web prototype | V3 ready for client review |
| Final UI/UX approval | Pending client feedback |
| Flutter implementation | Pending |
| Accounting validation and secure backup | Pending |
| Production testing and APK delivery | Pending |

### Items to confirm before development

- Does the client buy tickets or reserve seat allocations before finding a customer, or only purchase on demand? Advance ticket inventory would require a separate purchase/inventory workflow.
- Does the client keep advance credit with suppliers? Confirm supplier prepayments, settlement and any commission arrangements.
- Confirm actual refund penalties, cancellation rules, opening balances and party code continuity with the client.
- Finalize the backup provider, authentication, encryption and recovery strategy, and Android distribution/update process.

### Remaining prototype and production improvements

Complete double-entry posting and transaction correction, automatic or explicit settlement allocation rules, deposit-to-invoice allocation, full refund lifecycle validation, verified opening-balance reconciliation, secure recovery, database migration testing and production APK packaging remain to be implemented or validated. Do not treat the demo as a finished accounting system.

## 13. Privacy and project ownership

Use fictional names, ticket references and amounts for public demonstrations. Never commit client records, actual passenger details, private bank information, backup files, access tokens or APK signing keys to a public repository. The demo's local data and JSON backups are not encrypted.

This is a commissioned project. No open-source license or permission for redistribution has been specified; confirm ownership, licensing and maintenance terms before publishing production source code. A public GitHub Pages demo does not itself grant a license to reuse the software.

---

**TravelLedger — simple everyday workflows, a clear view of business money, and a reliable accounting foundation planned for Android.**
