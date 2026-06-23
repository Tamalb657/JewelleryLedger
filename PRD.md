# Product Requirements Document (PRD)

**Product:** Jewellery Ledger Android App
**Version:** 1.0
**Platform:** Android (Native Kotlin, Jetpack Compose)
**Document Status:** Baseline for Version 1.0
**Source of Truth:** `MASTER_PROMPT.md` (Jewellery Ledger specification)

> This PRD restates and structures the requirements defined in the Master Prompt specification. It does not introduce features or business rules beyond that specification. Wherever business behavior is unclear, the real-world Bangladeshi jewellery shop workflow takes precedence over generic accounting conventions.

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Product Vision](#2-product-vision)
3. [Problem Statement](#3-problem-statement)
4. [Goals](#4-goals)
5. [Non-Goals](#5-non-goals)
6. [Target Users](#6-target-users)
7. [User Personas](#7-user-personas)
8. [User Stories](#8-user-stories)
9. [Functional Requirements](#9-functional-requirements)
10. [Business Rules](#10-business-rules)
11. [Non-Functional Requirements](#11-non-functional-requirements)
12. [Acceptance Criteria](#12-acceptance-criteria)
13. [Risks](#13-risks)
14. [Future Scope](#14-future-scope)
15. [Assumptions](#15-assumptions)
16. [Constraints](#16-constraints)
17. [Release Plan](#17-release-plan)

---

## 1. Executive Summary

The **Jewellery Ledger Android App** is a production-quality, offline-first mobile application purpose-built for **Bangladeshi jewellery shops**. It is a **digital replacement for the traditional handwritten jewellery ledger**, engineered to preserve the shop owner's existing notebook workflow while making calculations automatic, fast, and reliable.

The application is **not** a generic accounting tool, a banking app, or a double-entry bookkeeping system. Its center of gravity is the **Daily Cash Book** — the real, physical cash that moves in and out of the shop each day. Every module (Sales, Purchases, Expenses, Customer Loans, Shopkeeper Loans, Gold Rates, Reports, Search, Backup, and Settings) connects back to this single source of truth: actual cash on hand.

Version 1.0 supports the complete core workflow: daily cash book, sales, purchases, expenses, two separate loan systems (Customer and Shopkeeper), a dual gold-rate system (Shop Rate + BAJUS reference rate), configurable reports, global search, local backup/restore, and a fully configurable business-rules engine. It works completely offline, supports English and Bangla, and is designed to remain extensible for future cloud sync, multi-shop, inventory, barcode, and Bluetooth printing — without rewriting the project.

---

## 2. Product Vision

> **"A handwritten jewellery ledger that became smart."**

The product should feel like the owner's familiar paper notebook — only faster, more accurate, and searchable. It must **never** feel like a banking app, QuickBooks, or generic accounting software.

The vision is to:

- Replace handwritten jewellery ledgers.
- Preserve the owner's existing workflow.
- Reduce manual calculation errors.
- Improve search and reporting speed.
- Operate reliably without internet.
- Be fast enough for continuous all-day business use.
- Be usable by a non-technical shop owner.
- Be extensible for future commercial release.

---

## 3. Problem Statement

Bangladeshi jewellery shops today rely on handwritten notebooks to track daily cash, sales, gold purchases, customer gold loans, shopkeeper-to-shopkeeper loans, expenses, and gold rates. This manual approach is slow, error-prone, difficult to search, and impossible to summarize into reliable reports. Owners cannot quickly answer questions such as "How much cash should be in the shop right now?", "What interest has this overdue loan accrued?", or "How much gold did I buy last year?"

Existing accounting software does not fit because it imposes double-entry journals, banking metaphors, and generic conventions that conflict with the way jewellery shops actually operate — where **cash is always king**, the **notebook is the workflow**, and business rules such as reference margin (which never affects cash) and 30-day-month loan interest (which always affects cash) are domain-specific.

There is no fit-for-purpose digital ledger that matches this real-world workflow while remaining fast, offline, and configurable.

---

## 4. Goals

- Digitize the daily jewellery cash book while preserving the owner's existing workflow.
- Make every calculation automatic and consistent with the shop's business rules.
- Keep **Closing Cash** always equal to the real cash physically present in the shop.
- Support both **Customer Loans** and **Shopkeeper Loans** with separate bags, reports, and statistics.
- Provide a dual **Gold Rate System** (Shop Rate for calculations + BAJUS for reference).
- Make nearly every business-specific behavior configurable from Settings, with no hardcoded business values.
- Keep all data on-device and fully usable **offline**.
- Support English and Bangla, switchable at any time without data loss.
- Support Light Mode, Dark Mode, and System Default themes.
- Deliver a Material Design 3, professional, one-hand-operable, low-typing interface.
- Enable fast search and reporting across **100,000+ records**.
- Provide reliable automatic daily local backup, restore, and 30-day recycle bin recovery.
- Design an architecture that allows future modules (inventory, cloud sync, multi-shop, multi-user, barcode, QR, Bluetooth printer, analytics) without major refactoring.

---

## 5. Non-Goals

The following are **explicitly out of scope** for Version 1.0 (and must not be built even though the architecture must remain ready for them):

- **No double-entry accounting.** The app will never replace the cash book with accounting journals.
- **No banking app behavior.**
- **No generic accounting software behavior.**
- **No inventory management** in Version 1.0 — no stock, SKU, barcode, warehouse, or inventory valuation.
- **No cloud sync in Version 1.0.** The app must work completely offline. Cloud support may be added later.
- **No automatic Sale Price calculation.** The owner always decides the selling price; the app only records.
- **No mixing of BAJUS reference rates** into calculations unless the user explicitly copies them into Shop Rates.
- **No login / multi-user authentication in Version 1.0.** Single-user, no login.
- **No online dependency** for any core feature (except optionally fetching BAJUS rates and future cloud sync).
- **No treating pledged gold as inventory.** Pledged gold belongs to the customer and is stored separately.
- **No modification of historical transactions** when current rates or settings change.
- **No permanent deletion on first action.** Deletes go to a 30-day recycle bin first.

---

## 6. Target Users

### Primary Users
- **Bangladeshi Jewellery Shop Owners** — the principal user. They manage daily cash, sales, purchases, expenses, and both loan types. The app must be usable by a single non-technical owner throughout the business day.

### Secondary Users
- Staff or family members assisting the owner at the counter (single-user device, Version 1.0).

### Future Users
- **Jewellery Chains** (multiple shops).
- **Pawn Shops.**
- **Gold Traders.**
- Multi-user staff with roles (future).
- Customers receiving shared receipts (via Android Share Sheet).

---

## 7. User Personas

### Persona 1 — Jewellery Shop Owner (Primary)

- **Name:** Rahim Uddin
- **Role:** Owner of a single-shop jewellery business in a Bangladeshi town.
- **Age:** 45
- **Tech comfort:** Low–medium. Uses a smartphone for calls, WhatsApp, and bKash. Comfortable with familiar, large-touch, low-typing interfaces. Not comfortable with accounting jargon.
- **Current workflow:** Maintains a handwritten daily cash notebook, separate notebooks for customer gold loans and shopkeeper loans, and updates gold rates on a chalkboard each morning.
- **Pain points:** Closing cash rarely matches the notebook by end of day; overdue loan interest is recalculated by hand and is error-prone; searching old transactions means flipping through months of pages; producing a yearly summary takes days.
- **Goals:** A reliable digital notebook that mirrors his paper workflow, auto-calculates interest, shows true closing cash instantly, and produces receipts and reports he can share.
- **Critical needs:** One-handed operation, Bangla support, fast search, offline use, automatic backup so he never loses the ledger.

### Persona 2 — Employee / Staff Member (Future)

- **Name:** Sumaiya Akter
- **Role:** Sales assistant at the counter (future multi-user version).
- **Age:** 26
- **Tech comfort:** Medium. Comfortable with Android apps and numeric data entry.
- **Current workflow:** In Version 1.0 she shares the owner's single-user device. In future versions she expects a scoped login that lets her record sales and purchases but not change business rules or view loan closure totals.
- **Pain points:** Today she cannot tell whether the displayed closing cash is trustworthy; she wants clear, guided forms with validation so she does not enter wrong amounts.
- **Goals:** Quick, guided entry of sales, purchases, and expenses; clear error states; the ability to print or share a receipt immediately.
- **Critical needs:** Large touch targets, numeric keyboards, validation messages, fast save, immediate cash update.

### Persona 3 — Shopkeeper Loan User

- **Name:** Karim Jewellers (another jewellery shop)
- **Role:** Borrower in a shopkeeper-to-shopkeeper gold-backed loan.
- **Age:** N/A (business).
- **Tech comfort:** N/A from their side; they interact only via receipts.
- **Current workflow:** Borrows cash against gold pledged to the lending shop; repays principal plus interest at an agreed monthly rate; receives a printed/shared receipt.
- **Pain points:** Receipts must never reveal internal bag labels (which identify where the gold is physically stored in the lender's locker); interest must be calculated using the agreed 30-day-month rule consistently.
- **Goals:** A clean, professional receipt showing loan number, customer info, gold items, combined weight, purity, principal, interest rate, dates, and a signature area — with no internal bag label.
- **Critical needs:** Accurate 30-day-month interest, clear separation of principal and interest, shareable PDF/PNG receipts.

---

## 8. User Stories

> Format: **As a** … **I want** … **So that** …

### 8.1 Dashboard
- As a **shop owner**, I want the **dashboard to open instantly** as the home screen, so that I can see the current state of my business without waiting.
- As a **shop owner**, I want to see **Opening Cash and Closing Cash prominently**, so that I always know the real cash in the shop.
- As a **shop owner**, I want today's **Sales, Purchases, Expenses, Reference Margin, Loan Interest, Outstanding Loans, and Overdue Loans** on the dashboard, so that I have a daily snapshot.
- As a **shop owner**, I want a **Gold Rate card** showing Shop Rate and BAJUS rate with last-updated time, so that I can quote correct prices.
- As a **shop owner**, I want **Quick Action buttons** (New Sale, New Purchase, New Customer Loan, New Shopkeeper Loan, New Expense, Gold Rates, Reports), so that I can act in one tap.
- As a **shop owner**, I want to see **Recent Transactions**, so that I can verify the latest activity.

### 8.2 Daily Cash Book / Daily Ledger
- As a **shop owner**, I want **today's Opening Cash to equal yesterday's Closing Cash automatically**, so that cash continuity is preserved.
- As a **shop owner**, I want to **manually adjust opening cash with a reason** (e.g., bank deposit/withdrawal, correction), so that the ledger reflects reality.
- As a **shop owner**, I want every adjustment **recorded in audit history**, so that corrections are traceable.
- As a **shop owner**, I want **Closing Cash to update automatically after every transaction** (Opening + Money In − Money Out), so that it always matches real cash.
- As a **shop owner**, I want each day to be its **own ledger page** showing opening, money in, money out, and closing, so that it mirrors my notebook.
- As a **shop owner**, I want each transaction card to show **time, type, description, amount, cash impact, and optional notes**, so that I can read the day's activity.
- As a **shop owner**, I want a **daily summary** (opening, total in, total out, closing, sales/purchase/expense counts, loans given/closed, interest earned, reference margin earned), so that I can close the day confidently.

### 8.3 Cash Adjustment
- As a **shop owner**, I want to record **positive or negative cash adjustments** with amount, reason, date, and notes, so that I can correct discrepancies.
- As a **shop owner**, I want every adjustment **stored in history**, so that I can audit later.

### 8.4 Sales
- As a **shop owner**, I want to **create a Sale** with sale number (auto), date, time, purity, item type, weight (grams), final sale price, reference margin, and notes, so that each sale is recorded.
- As a **shop owner**, I want the **Reference Margin to be informational only** and never added to cash, so that cash increases by the Sale Price only.
- As a **shop owner**, I want the **Sale Number to auto-generate** and be editable before save with no duplicates allowed, so that numbering is consistent.
- As a **shop owner**, I want an **optional Making Charge** field that only appears when enabled in Settings, so that I am not forced to use it.
- As a **shop owner**, I want the **app to never auto-calculate the Sale Price**; I decide it, so that I retain control of pricing.
- As a **shop owner**, I want to **edit, delete, restore, and view history** for any sale, so that mistakes are recoverable.
- As a **shop owner**, I want to **search sales** by date, weight, purity, item type, sale number, and price, so that I can find any sale quickly.

### 8.5 Purchases
- As a **shop owner**, I want to **create a Purchase** with purchase number, date, time, purity, item type, weight, purchase price, and notes, so that gold bought from customers is recorded.
- As a **shop owner**, I want to **enter the total purchase price only** (never per gram or per bhori), so that entry is fast and matches my notebook.
- As a **shop owner**, I want every purchase to **reduce cash and update ledger/reports**, so that cash stays accurate.
- As a **shop owner**, I want to **search purchases** by date, weight, purity, item type, purchase number, and price.

### 8.6 Expenses
- As a **shop owner**, I want to **create an Expense** with expense number, date, time, category, amount, and notes, so that spending is tracked.
- As a **shop owner**, I want **editable expense categories** (create, rename, delete, disable, reorder), so that categories match my business.
- As a **shop owner**, I want every expense to **reduce Closing Cash and update ledger/reports**.
- As a **shop owner**, I want to **manage categories from Settings**, so that the entry form stays clean.

### 8.7 Customer Loans
- As a **shop owner**, I want to **create a Customer Loan** capturing loan number (auto, editable, unique), loan date, customer/shop name, relative name, address, phone, loan category, bag, purity, gold item list (name/quantity/unit), combined weight, principal, monthly interest rate, due date, status, and notes.
- As a **shop owner**, I want to **add multiple gold items per loan** with the total (combined) weight entered once.
- As a **shop owner**, I want to **see only Customer Active Bags** when creating a customer loan, so that bag selection is correct.
- As a **shop owner**, I want the app to **calculate interest using simple interest on a 30-day month, ignoring the start date**, so that interest is consistent with my notebook.
- As a **shop owner**, I want **overdue loans to remain active with interest continuing to accrue**, so that I am never forced to close a loan prematurely.
- As a **shop owner**, I want to **close a loan** by selecting a repayment date, viewing calculated duration/interest/principal/total, adjusting manually, then confirming — after which gold becomes "Returned" and cash receives principal returned + interest received as Money In.
- As a **shop owner**, I want to **generate a loan receipt** as PDF/PNG/shareable, **without the bag label**, showing shop info, loan number, customer info, phone, gold items, combined weight, purity, principal, interest rate, dates, and signature area.
- As a **shop owner**, I want to **search customer loans** by loan number, customer name, phone, date, date range, bag, purity, weight, status, and category.
- As a **shop owner**, I want a **Locker View** showing all active pledged gold (loan number, customer, bag, weight, purity, items, dates, status) for quick physical lookup.

### 8.8 Shopkeeper Loans
- As a **shop owner**, I want **Shopkeeper Loans to behave like Customer Loans but maintain separate bags, reports, and statistics**, so that the two loan types never mix.
- As a **shop owner**, I want to **see only Shopkeeper Active Bags** when creating a shopkeeper loan.
- As a **shop owner**, I want the loan list to have **separate tabs** for Customer and Shopkeeper loans.

### 8.9 Gold Rates
- As a **shop owner**, I want to maintain a **Shop Gold Rate** (Customer Buy Rate per bhori, Jewellery Selling Rate per bhori, Default Margin, Last Updated, Updated By, optional Notes) that drives calculations.
- As a **shop owner**, I want to **enter rates as per-bhori or per-gram**, with automatic conversion using **1 Bhori = 11.664 Grams**, storing both values.
- As a **shop owner**, I want a **complete, append-only rate history** (never overwritten) so that I can audit past rates.
- As a **shop owner**, I want each **Sale/Purchase/Loan to choose** the latest shop rate, a specific historical rate, or a custom manual rate, stored with the transaction, so that historical transactions never change when today's rate changes.
- As a **shop owner**, I want to **view BAJUS reference rates** (22K, 21K, 18K, Traditional Gold, last updated, source/timestamp) without them affecting calculations.
- As a **shop owner**, I want a **"Copy BAJUS → Shop Rate" button** so that I can adopt reference rates and then adjust them.
- As a **shop owner**, I want a **Gold Rate dashboard card** showing buy rate, selling rate, default margin, BAJUS rate, last updated, and a quick-update button.

### 8.10 Reports
- As a **shop owner**, I want **Daily, Monthly, and Yearly reports** for Sales, Purchases, Expenses, Customer Loans, Shopkeeper Loans, Outstanding/Closed/Overdue loans, Cash, Reference Margin, Loan Interest, and Gold Rate History.
- As a **shop owner**, I want a **Yearly Report** showing opening/closing cash, total sales/purchases/expenses, reference margin, interest earned, outstanding amount, loans created/closed/overdue, customer vs shopkeeper loans, cash adjustments, and gold bought/sold weights.
- As a **shop owner**, I want to **filter reports** by date, date range, month, year, loan type, transaction type, bag, customer, shopkeeper, purity, and item type.
- As a **shop owner**, I want to **export every report** to PDF, PNG, and CSV via the Android Share Sheet.

### 8.11 Search
- As a **shop owner**, I want a **single global search bar** that searches loan number, customer/shopkeeper name, phone, date, date range, gold item, purity, bag, sale/purchase number, expense category, weight, and status.
- As a **shop owner**, I want **search results grouped by category** showing type, date, title, amount, status, and quick actions (Open, Edit, Share).
- As a **shop owner**, I want search to **remain fast with 100,000+ records** via proper indexing.

### 8.12 Backup
- As a **shop owner**, I want an **automatic daily local backup** named `Backup_YYYY-MM-DD_HH-MM` stored in the app's backup folder.
- As a **shop owner**, I want to **configure retention** (Keep Last 7 / 30 / 90 / All).
- As a **shop owner**, I want a **backup list** showing date, time, size with Restore and Delete buttons and confirmation before restore.
- As a **shop owner**, I want an **automatic backup to be created before any restore**, so that data is never lost.
- As a **shop owner**, I want to **import/export settings** (settings, business rules, jewellery items, expense categories, bag config, status colors).

### 8.13 Settings & Business Rules
- As a **shop owner**, I want to **switch language (English/Bangla) anytime** without restarting and without changing my data.
- As a **shop owner**, I want to **choose Light/Dark/System theme**.
- As a **shop owner**, I want to **configure number format (Bangladeshi numbering), date format, and time format**.
- As a **shop owner**, I want to **edit Shop Information** (name, owner, phone, address, logo, trade license, email) shown only when populated, on receipts/reports/exports.
- As a **shop owner**, I want to **configure Business Rules**: interest rules (30-day month, ignore start date), loan period presets, default margin, making charge, gold rate defaults, default language/currency, status colors, and bag labels.
- As a **shop owner**, I want to **manage Jewellery Items** (add, rename, delete, reorder, disable).
- As a **shop owner**, I want to **manage Expense Categories** (create, rename, delete, disable, reorder).
- As a **shop owner**, I want to **manage Bags** (A–Z defaults; separate active lists for Customer and Shopkeeper; enable, disable, optional rename, reorder).
- As a **shop owner**, I want **Status Colors** to be configurable and to apply immediately, with preview before saving.
- As a **shop owner**, I want a **Making Charge toggle** (default Disabled) that, when enabled, shows the field during sale with default value and per-transaction override.
- As a **shop owner**, I want **settings changes to be audit-logged** (setting, old/new value, date, time).
- As a **shop owner**, I want **historical records to never change** because of a settings update.

### 8.14 Recycle Bin & Audit
- As a **shop owner**, I want **deleted records to move to a Recycle Bin for 30 days**, after which they are permanently deleted.
- As a **shop owner**, I want an **audit log** capturing record id, table, action (Create/Update/Delete/Restore), previous/new value, date, and time.

---

## 9. Functional Requirements

### 9.1 Dashboard
- **FR-DASH-01:** The Dashboard is the home screen and must open instantly (target < 500 ms).
- **FR-DASH-02:** Display Opening Cash, Closing Cash, Today's Sales, Today's Purchases, Today's Expenses, Today's Profit Summary (Reference Margin + Loan Interest today), Outstanding Loans, Overdue Loans, Today's Gold Rate (Shop), BAJUS Gold Rate, Quick Actions, and Recent Transactions.
- **FR-DASH-03:** Provide Quick Action buttons: New Sale, New Purchase, New Customer Loan, New Shopkeeper Loan, New Expense, Gold Rates, Reports.
- **FR-DASH-04:** Provide a Floating Action Button for Quick Add.
- **FR-DASH-05:** Support Light and Dark mode.

### 9.2 Daily Cash Book / Daily Ledger
- **FR-LEDG-01:** Each day has its own ledger page: Opening Cash, Money In, Money Out, Closing Cash, and transaction summary.
- **FR-LEDG-02:** Today's Opening Cash defaults to yesterday's Closing Cash; manual adjustment is allowed with a reason.
- **FR-LEDG-03:** Closing Cash = Opening Cash + Money In − Money Out, recalculated after every transaction.
- **FR-LEDG-04:** Money In includes jewellery sale, loan principal returned, loan interest received, positive cash adjustment, other income.
- **FR-LEDG-05:** Money Out includes gold purchase, new customer loan, new shopkeeper loan, expense, negative cash adjustment.
- **FR-LEDG-06:** Transactions appear in chronological order; each card shows time, type, description, amount, cash impact, optional notes.
- **FR-LEDG-07:** Daily summary shows opening, total in, total out, closing, sales count, purchase count, expense count, loans given, loans closed, loan interest earned, reference margin earned.

### 9.3 Cash Adjustment
- **FR-CADJ-01:** Support positive and negative adjustments with Amount, Reason, Date, Notes.
- **FR-CADJ-02:** Every adjustment is recorded in audit history.

### 9.4 Sales
- **FR-SALE-01:** Sale fields: Sale Number (auto, editable, unique), Date, Time, Purity, Item Type, Weight (g), Final Sale Price, Reference Margin, optional Notes.
- **FR-SALE-02:** Cash increases by the **Sale Price only**. Reference Margin is informational and never added to cash.
- **FR-SALE-03:** Optional Making Charge field, shown only when enabled in Settings; editable per transaction.
- **FR-SALE-04:** The app must **never auto-calculate the Sale Price**.
- **FR-SALE-05:** Support purity formats: Karat (18K/21K/22K/24K), Numeric (750/875/916/999), Deshi/Sanatan.
- **FR-SALE-06:** Item Types are configurable from Settings (add/rename/delete/reorder/disable).
- **FR-SALE-07:** Support Edit, Delete (→ Recycle Bin), Restore, and History.
- **FR-SALE-08:** Search by date, weight, purity, item type, sale number, price.
- **FR-SALE-09:** Export to PDF/PNG/CSV by date range, monthly, yearly.

### 9.5 Purchases
- **FR-PURC-01:** Purchase fields: Purchase Number, Date, Time, Purity, Item Type, Weight, Purchase Price, optional Notes.
- **FR-PURC-02:** Only total purchase price is entered; never per-gram or per-bhori.
- **FR-PURC-03:** Every purchase reduces cash and updates ledger and reports.
- **FR-PURC-04:** Support Edit/Delete/Restore/History.
- **FR-PURC-05:** Search by date, weight, purity, item type, purchase number, price.
- **FR-PURC-06:** Export to PDF/PNG/CSV.

### 9.6 Expenses
- **FR-EXPN-01:** Expense fields: Expense Number, Date, Time, Category, Amount, Notes.
- **FR-EXPN-02:** Categories are editable from Settings (create/rename/delete/disable/reorder).
- **FR-EXPN-03:** Every expense reduces Closing Cash and updates ledger and reports.
- **FR-EXPN-04:** Support Edit/Delete/Restore/History.
- **FR-EXPN-05:** Reports daily/monthly/yearly; export to PDF/PNG/CSV.

### 9.7 Customer Loans
- **FR-CLOAN-01:** Loan fields: Loan Number (auto L0001…, editable, unique), Loan Date, Customer/Shop Name, Relative Name, Address, Phone, Loan Category (Customer/Shopkeeper), Bag, Purity, Gold Item List (item name, quantity, unit), Combined Weight, Principal, Monthly Interest Rate, Due Date, Status, optional Notes.
- **FR-CLOAN-02:** Multiple gold items per loan; combined weight entered once.
- **FR-CLOAN-03:** Bag selection limited to Customer Active Bags for customer loans.
- **FR-CLOAN-04:** Interest = Simple Interest using a **30-day month, ignoring start date**.
- **FR-CLOAN-05:** Loan duration presets: 6 Months, 1 Year, 2 Years, 3 Years, Custom Months, Custom Days, Manual Date Picker.
- **FR-CLOAN-06:** Statuses: Active, Closed, Overdue; status colors configurable.
- **FR-CLOAN-07:** Overdue loans remain Active; interest keeps accruing; no forced closure.
- **FR-CLOAN-08:** Close Loan workflow: select repayment date → calculate duration/interest/principal/total → allow manual adjustment → confirm → loan becomes Closed, gold becomes Returned, cash receives principal returned + interest received as Money In, reports update.
- **FR-CLOAN-09:** Receipt as PDF/PNG/Android Share Sheet; **must not contain the bag label**; contains shop info, loan number, customer info, phone, gold items, combined weight, purity, principal, interest rate, loan date, due date, signature area.
- **FR-CLOAN-10:** Search by loan number, customer name, phone, date, date range, bag, purity, weight, status, category.
- **FR-CLOAN-11:** Reports: daily/monthly/yearly; customer loans; outstanding; closed; overdue; interest earned; principal outstanding.
- **FR-CLOAN-12:** Locker View showing all active pledged gold.
- **FR-CLOAN-13:** Pledged gold is **not inventory**; status In Locker / Returned; never mixed with purchased gold.

### 9.8 Shopkeeper Loans
- **FR-SLOAN-01:** Same functionality as Customer Loans but with a separate active bag list, separate reports, and separate statistics.
- **FR-SLOAN-02:** Bag selection limited to Shopkeeper Active Bags.
- **FR-SLOAN-03:** Loan list provides separate tabs: Customer Loans / Shopkeeper Loans.

### 9.9 Gold Rates
- **FR-GRATE-01:** Shop Gold Rate fields: Customer Buy Rate (per bhori), Jewellery Selling Rate (per bhori), Default Margin, Last Updated, Updated By, optional Notes.
- **FR-GRATE-02:** Entry as per-bhori or per-gram; convert using **1 Bhori = 11.664 Grams**; store both.
- **FR-GRATE-03:** Append-only rate history (date, time, buy rate, selling rate, margin, previous rate, new rate, notes). Never overwrite.
- **FR-GRATE-04:** Each Sale/Purchase/Loan may select latest shop rate, a specific historical rate, or a custom manual rate, stored with the transaction.
- **FR-GRATE-05:** Historical transactions must **never change** when the current rate changes.
- **FR-GRATE-06:** BAJUS reference rates: 22K, 21K, 18K, Traditional Gold, last updated, source/timestamp. Reference only; never used for calculations unless copied to Shop Rates.
- **FR-GRATE-07:** "Copy BAJUS → Shop Rate" button, followed by user adjustment.
- **FR-GRATE-08:** Gold Rate dashboard card: buy rate, selling rate, default margin, BAJUS rate, last updated, quick update button.

### 9.10 Reports
- **FR-REPT-01:** Reports: Daily, Monthly, Yearly for Sales, Purchases, Expenses, Customer Loans, Shopkeeper Loans, Outstanding, Closed, Overdue, Cash, Reference Margin, Loan Interest, Gold Rate History.
- **FR-REPT-02:** Yearly report includes: opening cash, closing cash, total sales, total purchases, total expenses, reference margin, loan interest earned, outstanding loan amount, loans created, loans closed, overdue loans, customer loans, shopkeeper loans, cash adjustments, gold bought weight, gold sold weight.
- **FR-REPT-03:** Filters: date, date range, month, year, loan type, transaction type, bag, customer, shopkeeper, purity, item type.
- **FR-REPT-04:** Every report exports to PDF, PNG, CSV via Android Share Sheet.

### 9.11 Search
- **FR-SRCH-01:** Single global search bar supporting loan number, customer/shopkeeper name, phone, date, date range, gold item, purity, bag, sale number, purchase number, expense category, weight, status.
- **FR-SRCH-02:** Results grouped by category showing transaction type, date, title, amount, status, with quick actions (Open, Edit, Share).
- **FR-SRCH-03:** Indexed for fast performance with 100,000+ records.

### 9.12 Backup
- **FR-BKUP-01:** Automatic daily local backup; filename `Backup_YYYY-MM-DD_HH-MM`; stored in app backup folder.
- **FR-BKUP-02:** Retention configurable: Keep Last 7 / 30 / 90 / All.
- **FR-BKUP-03:** Restore list shows date, time, size, with Restore and Delete buttons; confirm before restore.
- **FR-BKUP-04:** Automatic backup is created before any restore; never overwrite without confirmation.
- **FR-BKUP-05:** Import/Export settings (settings, business rules, jewellery items, expense categories, bag config, status colors).

### 9.13 Settings
- **FR-SETT-01:** General: language, theme, currency, number format, date format, time format, backup, business rules, shop information.
- **FR-SETT-02:** Language: English and Bangla, switchable without restart; user data unchanged.
- **FR-SETT-03:** Theme: Light, Dark, System Default; Material Design 3, solid colors, no gradients, no glassmorphism.
- **FR-SETT-04:** Number format: Bangladeshi numbering (1,000 / 10,000 / 1,00,000 / 10,00,000 / 1,00,00,000); weight always `XX.XX g`.
- **FR-SETT-05:** Shop Information: name, owner, phone, address, logo, trade license (optional), email (optional); only populated fields appear on receipts/reports/exports.
- **FR-SETT-06:** Jewellery Item Management: add/rename/delete/reorder/disable.
- **FR-SETT-07:** Expense Category Management: create/rename/delete/disable/reorder.
- **FR-SETT-08:** Bag Management: A–Z defaults; separate active lists for Customer and Shopkeeper; enable/disable/optional rename/reorder; only active bags appear when creating loans.
- **FR-SETT-09:** Status Colors configurable (sale, purchase, expense, customer loan, shopkeeper loan, loan closed, overdue, active, due soon); preview before saving; apply immediately.
- **FR-SETT-10:** Making Charge toggle, default Disabled; when enabled shows field during sale with default value and per-transaction override.
- **FR-SETT-11:** Settings changes are audit-logged (setting, old/new value, date, time).
- **FR-SETT-12:** Preferences: remember last open screen, last selected filters, preferred language/theme, recent searches.

### 9.14 Business Rules Engine
- **FR-BIZ-01:** Never hardcode: jewellery items, expense categories, bag labels, loan durations, status colors, currency, language, making charge, interest rules, number formatting.
- **FR-BIZ-02:** All of the above are configurable from Settings.
- **FR-BIZ-03:** Changes affect future transactions unless otherwise specified; historical records are never modified.

---

## 10. Business Rules

> These are the **absolute** business rules. They take priority over architecture and UI whenever there is a conflict.

### 10.1 Cash Book Rules
- **Cash is always king.** Closing Cash must always match the real cash physically in the shop.
- **Opening Cash** = yesterday's Closing Cash, by default; adjustable with a reason; every adjustment is audited.
- **Closing Cash** = Opening Cash + Money In − Money Out; recalculated after every transaction.
- **Money In** increases cash: jewellery sale, loan principal returned, loan interest received, positive cash adjustment, other income.
- **Money Out** decreases cash: gold purchase, new customer loan, new shopkeeper loan, expense, negative cash adjustment.
- **Do not** use double-entry accounting or accounting journals. Preserve the handwritten notebook model.

### 10.2 Reference Margin Rule (CRITICAL)
- **Reference Margin is NOT extra cash.** It is already included inside the Sale Price.
- **Never add Reference Margin to Closing Cash.**
- Example: Sale Price 1,20,000 + Reference Margin 10,000 → Cash Increase is **1,20,000**, never 1,30,000.
- Reference Margin is **only** for profit summary, business performance, and reports. It never affects cash or closing cash.

### 10.3 Loan Interest Rule (CRITICAL)
- **Loan Interest is actual earned income.** It **does** affect Closing Cash, Reports, Profit, and Yearly Summary.
- On loan closure, interest is **separate from principal** (unlike sale margin which is inside the price).
- Example: Principal Returned 1,50,000 + Interest 5,000 → Cash Increase is **1,55,000**. Both values displayed separately.
- Interest is **always** added to cash.

> **The Reference Margin and Loan Interest rules are fundamentally different and must never be mixed.** Sale Reference Margin never increases cash; Loan Interest always increases cash.

### 10.4 30-Day Month Rule (CRITICAL)
- Loan calculations must **never use actual calendar month lengths**.
- Always use a **30-day month**.
- Simple interest formula:
  - Monthly Interest = Principal × Monthly Interest Rate
  - Interest for Full Months = Monthly Interest × Number of Months
  - Interest for Remaining Days = Monthly Interest × (Remaining Days ÷ 30)
  - Total Interest = Full Month Interest + Remaining Day Interest
  - Total Repayment = Principal + Interest

### 10.5 Ignore Start Date Rule (CRITICAL)
- **Do NOT count the Start Date** when computing duration.
- Worked example (from spec): Start 28/04/2025 → Repayment 03/12/2025 → Duration **7 Months 5 Days** (start date ignored).
- This rule is applied consistently throughout the application.

### 10.6 Overdue Loan Rule
- An overdue loan **remains Active**.
- Interest **continues to accumulate**.
- Do **not** stop calculations. Do **not** force closure.

### 10.7 Pledged Gold Rule
- Loan gold is **not inventory**. It belongs to the customer.
- Status is **In Locker** or **Returned**.
- Pledged gold must **never** be mixed with purchased gold.

### 10.8 Bag Management Rules
- Bag labels default to **A–Z**.
- Separate active lists for **Customer Bags** and **Shopkeeper Bags**.
- When creating a Customer Loan, show only Customer Active Bags.
- When creating a Shopkeeper Loan, show only Shopkeeper Active Bags.
- Bag labels are **internal only** — they must **never be printed on a receipt**.

### 10.9 Historical Gold Rate Rules
- Gold Rate history must **never alter existing transactions**.
- Each transaction stores the rate selected at creation (latest / specific historical / custom manual).
- Historical data must remain historically accurate. Never recalculate old transactions when today's rate changes.

### 10.10 Sale Price Rule
- The app must **never calculate Sale Price automatically**. The owner decides.
- The app only records weight, purity, price, reference margin.

### 10.11 Purchase Rule
- Owner buys gold directly from customers; purchase price is entered manually (total only, never per-gram/per-bhori).

### 10.11 Making Charge Rule
- Optional, default **Disabled**.
- When disabled, hidden everywhere. When enabled, shown during sale; default value configurable; editable per transaction.

### 10.12 Settings / Historical Data Rule
- Changes in Settings affect **future** transactions only.
- Historical records are **never** modified by setting changes.

### 10.13 Recycle Bin / Soft Delete Rule
- Never permanently delete immediately. Move to Recycle Bin.
- Retention **30 days**, then permanent deletion.

### 10.14 Audit Rule
- Every important change creates an audit log (record id, table, action Create/Update/Delete/Restore, previous value, new value, date, time).

### 10.15 Conflict Priority
- When a conflict exists: **Business Rules > Architecture > UI**.

---

## 11. Non-Functional Requirements

### 11.1 Performance
- Cold start < **2 seconds**.
- Open Dashboard < **500 ms**.
- Search instant for common queries.
- Smooth scrolling at **60 FPS** where possible.
- Database optimized for **100,000+ records**.
- Use Lazy Lists; never block the Main Thread; optimize Room queries and images.
- Lists (sales, purchases, expenses) must support **pagination, fast search, sorting, filtering** for 10,000+ records.

### 11.2 Security
- Single user, no login (Version 1.0).
- **Future-ready**: database encryption, encrypted backups.
- Minimal Android permissions. No unnecessary network access.
- No unnecessary permissions.

### 11.3 Offline Support
- Everything works offline. No internet required except optionally BAJUS rates and future cloud sync.
- Offline-first is **mandatory**.

### 11.4 Scalability
- Architecture must support future modules without major refactoring: Inventory, Cloud Sync, Multiple Shops, Multiple Users, Analytics, Notifications, Barcode, QR Codes, Bluetooth Printer, Bank Accounts.
- Never rename database tables/fields without migration.

### 11.5 Accessibility
- Readable fonts, proper color contrast, large touch targets, screen-reader friendly.

### 11.6 Maintainability
- Clean, modular, maintainable, scalable code. No quick fixes or tightly coupled code.
- Every feature independently extendable.
- Follow Kotlin Coding Conventions; meaningful names; no magic numbers; no duplicate code; reusable components; document business rules in code comments.
- Comprehensive testing (see §12 and Section 9 of the spec).

### 11.7 Localization
- English and Bangla supported.
- Switch language anytime without restart and without altering user data.

### 11.8 Reliability & Error Handling
- Every screen supports Loading, Empty, Error, Retry, and Graceful Recovery states.
- Never crash because of missing data.
- Never overwrite existing data without confirmation.

### 11.9 UI / UX Quality
- Material Design 3 + Material You; solid colors; rounded cards; large buttons; professional typography; comfortable spacing; Material Icons; responsive layouts.
- No gradients, no glassmorphism.
- Support small phones, large phones, foldables, tablets, landscape and portrait.
- One-handed operation; minimal typing; large numbers; consistent spacing/typography/iconography across modules.

---

## 12. Acceptance Criteria

> "Never approve a feature simply because it compiles. Approve it only after it behaves exactly according to the jewellery shop business rules."

### 12.1 Global Acceptance (applies to every module)
- **AC-G-01:** Daily Cash matches calculations.
- **AC-G-02:** Loan Interest matches business rules (30-day month, ignore start date).
- **AC-G-03:** Sale Reference Margin never changes cash.
- **AC-G-04:** Loan Interest always changes cash.
- **AC-G-05:** Reports match transaction history.
- **AC-G-06:** Historical records remain unchanged after settings updates.
- **AC-G-07:** Search works correctly.
- **AC-G-08:** Automatic backup works.
- **AC-G-09:** Restore works.
- **AC-G-10:** Export (PDF/PNG/CSV) works.
- **AC-G-11:** UI remains responsive.
- **AC-G-12:** Material Design 3 is followed.
- **AC-G-13:** Offline mode works fully.
- **AC-G-14:** English and Bangla work correctly.
- **AC-G-15:** Dark Mode and Light Mode work correctly.

### 12.2 Dashboard
- **AC-DASH-01:** Dashboard opens as home screen within 500 ms.
- **AC-DASH-02:** All required metrics render with correct values from the ledger.
- **AC-DASH-03:** Each Quick Action navigates to the correct entry screen.
- **AC-DASH-04:** Gold Rate card shows Shop Rate and BAJUS with last-updated timestamp.

### 12.3 Daily Cash Book
- **AC-LEDG-01:** Opening Cash equals yesterday's Closing Cash by default.
- **AC-LEDG-02:** Manual adjustment requires a reason and is recorded in audit.
- **AC-LEDG-03:** Closing Cash = Opening + In − Out after every transaction.
- **AC-LEDG-04:** Daily summary counts and totals are accurate.

### 12.4 Sales
- **AC-SALE-01:** Sale Number auto-generates, is editable, and rejects duplicates.
- **AC-SALE-02:** Cash increases by Sale Price only; Reference Margin does not increase cash.
- **AC-SALE-03:** Making Charge field appears only when enabled.
- **AC-SALE-04:** Sale Price is never auto-calculated.
- **AC-SALE-05:** All purity formats accepted and stored.
- **AC-SALE-06:** Edit/Delete/Restore/History work; deletes go to Recycle Bin (30 days).

### 12.5 Purchases
- **AC-PURC-01:** Purchase reduces cash by the total purchase price.
- **AC-PURC-02:** No per-gram/per-bhori price entry.
- **AC-PURC-03:** Edit/Delete/Restore/History work.

### 12.6 Expenses
- **AC-EXPN-01:** Expense reduces Closing Cash.
- **AC-EXPN-02:** Categories can be created/renamed/deleted/disabled/reordered.
- **AC-EXPN-03:** Disabled categories do not appear in the entry form but historical expenses remain intact.

### 12.7 Customer Loans
- **AC-CLOAN-01:** Loan Number auto-generates (L0001…), editable, no duplicates.
- **AC-CLOAN-02:** Only Customer Active Bags selectable.
- **AC-CLOAN-03:** Interest computed via 30-day-month, ignore-start-date rule.
- **AC-CLOAN-04:** Verified example: Start 28/04/2025 → Repayment 03/12/2025 = 7 months 5 days.
- **AC-CLOAN-05:** Overdue loans remain Active with interest accruing.
- **AC-CLOAN-06:** Close Loan adds principal returned + interest received as Money In; gold becomes Returned.
- **AC-CLOAN-07:** Receipt PDF/PNG does **not** contain the bag label and includes all required fields.
- **AC-CLOAN-08:** Locker View shows all active pledged gold.

### 12.8 Shopkeeper Loans
- **AC-SLOAN-01:** Only Shopkeeper Active Bags selectable.
- **AC-SLOAN-02:** Separate reports and statistics from Customer Loans.
- **AC-SLOAN-03:** Loan list has separate Customer/Shopkeeper tabs.

### 12.9 Gold Rates
- **AC-GRATE-01:** Bhori↔Gram conversion uses 1 Bhori = 11.664 Grams; both values stored.
- **AC-GRATE-02:** Rate history is append-only and never overwritten.
- **AC-GRATE-03:** Transaction rate selection (latest/historical/custom) stored and frozen on the transaction.
- **AC-GRATE-04:** Changing today's rate does not change historical transactions.
- **AC-GRATE-05:** BAJUS rates do not affect calculations until explicitly copied to Shop Rates.

### 12.10 Reports
- **AC-REPT-01:** All daily/monthly/yearly reports match ledger totals.
- **AC-REPT-02:** Yearly report contains all specified fields.
- **AC-REPT-03:** All filters apply correctly.
- **AC-REPT-04:** PDF/PNG/CSV exports are valid and shareable.

### 12.11 Search
- **AC-SRCH-01:** Search returns correct results across all specified fields.
- **AC-SRCH-02:** Results grouped by category with quick actions.
- **AC-SRCH-03:** Performance remains fast at 100,000+ records.

### 12.12 Backup
- **AC-BKUP-01:** Automatic daily backup is created with correct filename and location.
- **AC-BKUP-02:** Retention policy deletes old backups as configured.
- **AC-BKUP-03:** Restore creates a pre-restore backup and confirms before overwriting.
- **AC-BKUP-04:** Corrupted backup is handled gracefully.

### 12.13 Settings
- **AC-SETT-01:** Language switch applies without restart and without data change.
- **AC-SETT-02:** Theme switch applies immediately.
- **AC-SETT-03:** Status color changes apply immediately with preview.
- **AC-SETT-04:** All management screens (items, categories, bags, colors) perform CRUD/reorder/disable correctly.
- **AC-SETT-05:** Settings changes are audit-logged.
- **AC-SETT-06:** Settings changes do not modify historical records.

---

## 13. Risks

| # | Risk | Impact | Likelihood | Mitigation |
|---|------|--------|-----------|------------|
| R1 | **Cash drift** — Closing Cash diverges from real cash due to a logic error mixing margin into cash. | Critical | Medium | Enforce the Reference Margin / Loan Interest rules in isolated, unit-tested use cases; add regression tests for every transaction type. |
| R2 | **Interest miscalculation** — Using calendar months instead of 30-day months, or counting the start date. | Critical | Medium | Encapsulate the 30-day-month/ignore-start-date rule in a single tested calculator; verify against the spec example (7 months 5 days). |
| R3 | **Historical data mutation** — Settings or rate changes retroactively alter past transactions. | Critical | Medium | Store the selected rate and all relevant settings snapshot per transaction; never recompute historical records. |
| R4 | **Data loss** — Single-user, local-only data with no cloud copy. | High | Medium | Automatic daily backups, pre-restore backups, configurable retention, recycle bin; future encrypted backups. |
| R5 | **Performance degradation** at 100,000+ records (search, lists, reports). | High | Medium | Indexed columns, pagination, Lazy Lists, optimized Room queries; load/perf tests with large datasets. |
| R6 | **Bag label leakage** on receipts (privacy/business sensitivity). | High | Low | Explicit receipt-rendering tests asserting absence of bag label. |
| R7 | **Localization gaps** — Incomplete Bangla translations or hardcoded English. | Medium | Medium | Centralize all strings; localization QA pass for both languages. |
| R8 | **User adoption** — Low-tech owners resist change from paper. | High | Medium | Mirror the notebook workflow; one-handed, low-typing UI; Bangla support; instant dashboard. |
| R9 | **Architecture rigidity** — Future modules (inventory, multi-shop) require rewrite. | High | Low | Use MVVM + repository + use cases + DI (Hilt); extension points per the spec's project structure. |
| R10 | **Backup corruption / restore failure**. | High | Low | Validate backups, handle corruption gracefully, always auto-backup before restore. |
| R11 | **Concurrency / main-thread blocking** causing janky UI. | Medium | Medium | Coroutines/Flow off the main thread; profiling for 60 FPS. |

---

## 14. Future Scope

Architecture must support these without rewriting the project. They are **not** in Version 1.0:

- **Multiple Users** with roles (e.g., employee scoped entry).
- **Cloud Sync** across devices.
- **Barcode** and **QR Code** scanning/printing.
- **Bluetooth Thermal Printer** support.
- **Inventory Management** (stock, SKU, warehouse, valuation).
- **Analytics** dashboards.
- **Bank Accounts** integration.
- **Multiple Shops** support.
- **Notifications** (e.g., due date reminders, overdue alerts).
- **Database Encryption** and **Encrypted Backups**.
- **GST/VAT** (if required in future markets).
- **Optional online BAJUS rate fetch** and other cloud reference data.

---

## 15. Assumptions

- The device is used by a single shop owner in Version 1.0 (no login, no multi-user).
- All money is denominated in **BDT** by default; weights are stored in **grams**.
- The owner enters final prices manually; the app performs **no** automatic pricing.
- Gold weight is always stored in grams and displayed with 2 decimals (e.g., `15.25 g`).
- The conversion **1 Bhori = 11.664 Grams** is the single source of truth for bhori↔gram.
- BAJUS rates, when shown, are reference-only unless explicitly copied into Shop Rates.
- Daily backup storage uses the application's local backup folder.
- The 30-day-month and ignore-start-date rules apply universally to loan interest.
- The shop operates in Bangladesh; Bangladeshi number formatting is the default.
- Network access is not required for any core feature.

---

## 16. Constraints

- **Platform:** Android only, Native Kotlin, Jetpack Compose, Material Design 3.
- **Architecture:** MVVM, Repository Pattern, Use Cases (domain layer), Room, Navigation Compose, Hilt, Coroutines, Flow/StateFlow, ViewModel, WorkManager, DataStore (Preferences), Coil (images).
- **Offline-first:** Core functionality must not depend on the network.
- **No double-entry accounting; no banking behavior; no generic accounting software behavior.**
- **No inventory in Version 1.0.**
- **No cloud sync or multi-user in Version 1.0.**
- **Visual constraints:** Solid colors only; no gradients; no glassmorphism; Material Design 3.
- **Historical immutability:** Historical records and historical rates must never be modified by current changes.
- **Soft delete only:** Deletes go to a 30-day Recycle Bin before permanent deletion.
- **Database discipline:** Never rename tables/fields without migration; never change business rules silently; never remove features unless requested.
- **Quality constraints:** No placeholder logic, no fake calculations, no hardcoded business values; every calculation must follow the business rules exactly.

---

## 17. Release Plan

> Development follows the phased order defined in Section 10 of the Master Prompt specification.

### 17.1 Version 1.0 — Core Production Release

Scope: a complete, offline-first, single-user digital jewellery ledger.

- **Phase 1 — Project Setup:** Kotlin, Material Design 3, MVVM, Room, Navigation Compose, Hilt, WorkManager, DataStore.
- **Phase 2 — Core Infrastructure:** Theme, Navigation, Database, Repository, Dependency Injection, Base Components.
- **Phase 3 — Business Logic:** Daily Cash, Ledger, Sales, Purchases, Expenses.
- **Phase 4 — Loan System:** Customer Loans, Shopkeeper Loans, Loan Calculator (30-day month, ignore start date), Loan Closure, Loan Receipts.
- **Phase 5 — Gold Rates:** Shop Rate, BAJUS Rate, History, Rate Selection.
- **Phase 6 — Reports:** Daily, Monthly, Yearly, Export (PDF/PNG/CSV).
- **Phase 7 — Search:** Global Search, Filters, Fast indexed queries.
- **Phase 8 — Settings:** Business Rules, Bag Management, Jewellery Items, Expense Categories, Status Colors, Shop Information.
- **Phase 9 — Backup:** Automatic daily backup, Restore, Retention.
- **Phase 10 — Testing, Optimization, Bug Fixes, Release Candidate.**

**Definition of Done (Version 1.0):** all modules compile, all business rules implemented and validated, navigation works, reports match ledger data, backup/restore reliable, search performs at scale, Material Design 3 followed, and the app behaves like a digital Bangladeshi jewellery ledger rather than a generic finance application.

### 17.2 Version 1.5 — Hardening & Convenience

- Performance tuning and additional large-dataset (100,000+) load tests.
- Additional report filters and export templates.
- UX refinements based on owner feedback (one-handed use, faster entry).
- Enhanced validation and error/empty/loading states across all screens.
- Stability and battery optimizations for all-day use.
- Optional BAJUS rate fetch (still optional/reference-only).
- Encrypted local backups (security hardening).

> Note: Version 1.5 specifics beyond hardening are illustrative improvements consistent with the spec's quality and performance goals; no new business rules are introduced.

### 17.3 Version 2.0 — Multi-Shop & Multi-User Foundation

- Multi-user with roles (e.g., employee scoped entry).
- Multiple Shops support.
- Database encryption enabled by default.
- Cloud Sync foundation.
- Inventory Management introduction (stock, SKU, valuation).
- Barcode / QR code support.
- Bluetooth Thermal Printer support.
- Analytics dashboards and notifications (due date / overdue reminders).
- Bank Accounts integration.
- Extension of the backup/restore system for multi-shop datasets.

> Note: These Version 2.0 items are drawn from the spec's explicit "Future Modules" and "Future Ready" sections. The architecture in Version 1.0 must already provide extension points so these can be added without major refactoring.

---

*End of PRD. All requirements, business rules, and acceptance criteria are derived from the Master Prompt specification (`MASTER_PROMPT.md`). Where any conflict exists, Business Rules take priority over Architecture, which takes priority over UI.*
