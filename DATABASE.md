# Database Design — Jewellery Ledger Android App

**Platform:** Android · **ORM:** Room · **Engine:** SQLite
**Version:** 1.0 (Schema v1)
**Source of Truth:** `MASTER_PROMPT.md`

> This document defines a production-ready Room database for the Jewellery Ledger app. No business rules are invented — every table, field, constraint, and rule is derived from the Master Prompt specification. Where business behavior is ambiguous, the real-world jewellery workflow takes precedence over generic accounting conventions.

---

## Table of Contents

1. [Database Overview](#1-database-overview)
2. [ER Diagram (Mermaid)](#2-er-diagram-mermaid)
3. [Table Relationships](#3-table-relationships)
4. [Complete Table Definitions](#4-complete-table-definitions)
5. [Room Entity Classes](#5-room-entity-classes)
6. [DAO Interfaces](#6-dao-interfaces)
7. [Repository Structure](#7-repository-structure)
8. [Database Versioning Strategy](#8-database-versioning-strategy)
9. [Migration Strategy](#9-migration-strategy)
10. [Index Optimization](#10-index-optimization)
11. [Search Optimization](#11-search-optimization)
12. [Backup Strategy](#12-backup-strategy)
13. [Future Cloud Sync Considerations](#13-future-cloud-sync-considerations)

---

## 1. Database Overview

The database is the **single source of truth** for an offline-first jewellery ledger. Its center of gravity is the **Daily Cash Book**: every transaction (sale, purchase, expense, customer loan, shopkeeper loan, loan closure, cash adjustment) ultimately affects **Opening Cash**, **Money In**, **Money Out**, and **Closing Cash**.

### Design Principles (from spec)
- **Offline-first.** Everything works locally. No internet is required for any core feature. *(Spec: Local Storage)*
- **Every table must include:** Primary Key, Created Date, Updated Date, Soft Delete Flag, and unique constraints where appropriate. *(Spec: Database)*
- **Soft delete only.** Never permanently delete immediately; move to Recycle Bin with **30-day** retention, then permanent deletion. *(Spec: Soft Delete)*
- **Historical immutability.** Historical records must **never** change because of new settings or new gold rates. Each transaction stores its own snapshot of the rate and relevant settings. *(Spec: Business Rule — Gold Rate history)*
- **Auditability.** Every important change creates an Audit Log (Create / Update / Delete / Restore) with previous and new values. *(Spec: Audit Log)*
- **Performance.** Indexed columns; fast search at **100,000+ records**. *(Spec: Search, Performance)*
- **Cash is king.** No double-entry accounting. No journals. A single cash ledger model. *(Spec: Business Rules)*

### Conventions
- **Money:** stored as BDT integer minor units (long, **poisha**) — e.g., `120000` = 1,20,000 BDT. This avoids floating point error and matches the Bangladeshi number-format requirement.
- **Weight:** stored as grams (`Double`), 2 decimals display only (e.g., `15.25 g`). Conversion constant `1 Bhori = 11.664 Grams` is enforced in the domain layer, never in the DB.
- **Timestamps:** stored as epoch millis (`Long`) plus an ISO-style `TEXT` cache column where human-readable reporting is required. `created_at` / `updated_at` on every table.
- **Soft delete:** `is_deleted` (0/1) and `deleted_at` (epoch millis or null).
- **Enums:** stored as `TEXT` codes with a Kotlin enum to keep them type-safe but migration-friendly.
- **Status colors / business rules:** stored as rows, never as enum literals, because they are user-configurable.

### SQLite / Room Notes
- Foreign keys are **enabled** (`PRAGMA foreign_keys = ON`) via `SupportSQLiteOpenHelper.Callback`.
- `WITHOUT ROWID` is not used — composite indexes cover uniqueness.
- All text uses UTF-8; Bangla is supported natively.

---

## 2. ER Diagram (Mermaid)

```mermaid
erDiagram
    DailyLedger ||--o{ Sales : "day"
    DailyLedger ||--o{ Purchases : "day"
    DailyLedger ||--o{ Expenses : "day"
    DailyLedger ||--o{ CustomerLoans : "day"
    DailyLedger ||--o{ ShopkeeperLoans : "day"
    DailyLedger ||--o{ LoanPayments : "day"
    DailyLedger ||--o{ CashAdjustments : "day"

    CustomerLoans ||--o{ GoldItems : "loan_items"
    CustomerLoans ||--o{ LoanPayments : "payments"
    ShopkeeperLoans ||--o{ GoldItems : "loan_items"
    ShopkeeperLoans ||--o{ LoanPayments : "payments"

    CustomerLoans }o--|| BagSettings : "stored_in"
    ShopkeeperLoans }o--|| BagSettings : "stored_in"

    Sales }o--|| JewelleryItems : "item_type"
    Purchases }o--|| JewelleryItems : "item_type"
    GoldItems }o--|| JewelleryItems : "item_type"
    Expenses }o--|| ExpenseCategories : "category"

    GoldRateHistory ||--o{ Sales : "rate_snapshot"
    GoldRateHistory ||--o{ Purchases : "rate_snapshot"
    GoldRateHistory ||--o{ CustomerLoans : "rate_snapshot"
    GoldRateHistory ||--o{ ShopkeeperLoans : "rate_snapshot"

    AuditLog }o--o| Sales : "subject"
    AuditLog }o--o| Purchases : "subject"
    AuditLog }o--o| CustomerLoans : "subject"
    AuditLog }o--o| Expenses : "subject"

    BusinessRules ||..|| StatusColors : "configures"
    ApplicationSettings ||..|| ShopInformation : "references"
```

> **Note on the abstract loan model:** `CustomerLoans` and `ShopkeeperLoans` are kept as **separate tables** (the spec mandates separate active bag lists, separate reports, and separate statistics). They share an identical column shape. In the Room layer they are separate entities; in the domain layer they implement a common `LoanRecord` interface to avoid code duplication without violating the separation rule.

---

## 3. Table Relationships

| Parent (1) | Child (N) | FK on child | Relationship | Cascade rule |
|---|---|---|---|---|
| `DailyLedger` | `Sales` / `Purchases` / `Expenses` / `CustomerLoans` / `ShopkeeperLoans` / `LoanPayments` / `CashAdjustments` | `daily_ledger_id` | One day → many transactions | `ON DELETE RESTRICT` (never orphan a transaction; soft delete instead) |
| `CustomerLoans` | `GoldItems` | `owner_loan_id` + `owner_type=customer` | One loan → many gold items | `ON DELETE CASCADE` |
| `CustomerLoans` | `LoanPayments` | `loan_id` + `loan_type=customer` | One loan → many payments | `ON DELETE RESTRICT` |
| `ShopkeeperLoans` | `GoldItems` | `owner_loan_id` + `owner_type=shopkeeper` | One loan → many gold items | `ON DELETE CASCADE` |
| `ShopkeeperLoans` | `LoanPayments` | `loan_id` + `loan_type=shopkeeper` | One loan → many payments | `ON DELETE RESTRICT` |
| `BagSettings` | `CustomerLoans` / `ShopkeeperLoans` | `bag_id` | One bag → many loans | `ON DELETE RESTRICT` (a bag in use cannot be hard-deleted; disable it instead) |
| `JewelleryItems` | `Sales` / `Purchases` / `GoldItems` | `item_type_id` | One item type → many usages | `ON DELETE RESTRICT` (rename/disable instead of delete) |
| `ExpenseCategories` | `Expenses` | `category_id` | One category → many expenses | `ON DELETE RESTRICT` |
| `GoldRateHistory` | `Sales` / `Purchases` / `CustomerLoans` / `ShopkeeperLoans` | `rate_snapshot_id` | Optional snapshot reference | `ON DELETE SET NULL` (transaction keeps its frozen values even if history row is gone) |
| `ShopInformation` | (singleton, row id = 1) | — | — | — |
| `ApplicationSettings` | (singleton, row id = 1) | — | — | — |
| `StatusColors` | (singleton, row id = 1) | — | — | — |
| `BusinessRules` | (singleton, row id = 1) | — | — | — |
| `BajusRates` | (latest row referenced by app) | — | — | Append-only history via separate rows |

> **No double-entry.** There are no journal/ledger pair tables. Cash movement is derived from transaction rows aggregated against a day, per the spec's "preserve handwritten notebook workflow" rule.

---

## 4. Complete Table Definitions

> Common columns on every transactional/config table: `id` (PK), `created_at`, `updated_at`, `is_deleted`, `deleted_at`. Reference-only lookup tables (BAJUS, GoldRateHistory, AuditLog, BackupHistory) omit `is_deleted` because they are append-only or system-managed.

### 4.1 `daily_ledger` — Daily Cash Book

**Purpose:** The heart of the app. One row per business day. Holds Opening/Closing Cash and rolled-up Money In/Out for that day. *(Spec: Daily Cash Book, Closing Cash formula)*

| Column | Type | Key | Constraints | Notes |
|---|---|---|---|---|
| `id` | INTEGER | PK | AUTOINCREMENT | |
| `business_date` | TEXT | UNIQUE, NOT NULL | `YYYY-MM-DD` (day bucket) | One row per day |
| `opening_cash` | INTEGER | NOT NULL | CHECK >= 0 | BDT minor units; = prior day's `closing_cash` by default |
| `opening_source` | TEXT | NOT NULL | CHECK in (`auto`, `manual`) | |
| `money_in` | INTEGER | NOT NULL DEFAULT 0 | CHECK >= 0 | Aggregated from transactions |
| `money_out` | INTEGER | NOT NULL DEFAULT 0 | CHECK >= 0 | Aggregated from transactions |
| `closing_cash` | INTEGER | NOT NULL | CHECK >= 0 | `opening_cash + money_in - money_out` |
| `opening_adjustment_reason` | TEXT | NULL | | Required when `opening_source = manual` |
| `is_closed` | INTEGER | NOT NULL DEFAULT 0 | 0/1 | Day-finalization flag |
| `created_at` | INTEGER | NOT NULL | epoch ms | |
| `updated_at` | INTEGER | NOT NULL | epoch ms | |
| `is_deleted` | INTEGER | NOT NULL DEFAULT 0 | 0/1 | |
| `deleted_at` | INTEGER | NULL | | |

**Indexes:** `idx_ledger_business_date` UNIQUE on `business_date`; `idx_ledger_is_deleted`.

**Business rules encoded:**
- Opening Cash = yesterday's Closing Cash (enforced in use-case, CHECK guards non-negativity).
- Manual opening adjustment requires a reason (enforced in repository; `opening_adjustment_reason` NOT NULL when `opening_source='manual'`).
- Closing Cash = Opening + In − Out (recomputed after every transaction).

---

### 4.2 `sales` — Jewellery Sales

**Purpose:** One row per jewellery sale. The **Reference Margin is informational only** and never affects cash; cash increases by `sale_price` only. *(Spec: Sales Module, Sales Business Rule)*

| Column | Type | Key | Constraints | Notes |
|---|---|---|---|---|
| `id` | INTEGER | PK | AUTOINCREMENT | |
| `sale_number` | TEXT | UNIQUE (where not deleted), NOT NULL | | e.g. `S0001` |
| `daily_ledger_id` | INTEGER | FK → daily_ledger.id, NOT NULL | | Day bucket |
| `sale_date` | TEXT | NOT NULL | `YYYY-MM-DD` | |
| `sale_time` | TEXT | NOT NULL | `HH:MM` | |
| `item_type_id` | INTEGER | FK → jewellery_items.id, NOT NULL | | Configurable item |
| `purity_code` | TEXT | NOT NULL | CHECK in karat/numeric/deshi codes | e.g. `22K`, `916`, `DESHI` |
| `weight_grams` | REAL | NOT NULL | CHECK > 0 | Stored as grams |
| `sale_price` | INTEGER | NOT NULL | CHECK >= 0 | BDT minor units — cash impact = this only |
| `reference_margin` | INTEGER | NOT NULL DEFAULT 0 | CHECK >= 0 | Informational; **never** added to cash |
| `making_charge_enabled` | INTEGER | NOT NULL DEFAULT 0 | 0/1 | Per-transaction override flag |
| `making_charge` | INTEGER | NULL | CHECK >= 0 | Present only if enabled |
| `rate_snapshot_id` | INTEGER | FK → gold_rate_history.id, NULL | | Frozen rate at sale time |
| `manual_rate_per_gram` | INTEGER | NULL | | Custom manual rate (overrides snapshot) |
| `notes` | TEXT | NULL | | |
| `status_color_override` | TEXT | NULL | | Optional per-row color |
| `created_at` | INTEGER | NOT NULL | | |
| `updated_at` | INTEGER | NOT NULL | | |
| `is_deleted` | INTEGER | NOT NULL DEFAULT 0 | | |
| `deleted_at` | INTEGER | NULL | | |

**Indexes:** `idx_sales_sale_number`; `idx_sales_date` on (`sale_date`,`is_deleted`); `idx_sales_ledger`; `idx_sales_item_purity` on (`item_type_id`,`purity_code`); `idx_sales_weight`; `idx_sales_price`.

**Unique (partial):** `sale_number` unique among non-deleted rows.

---

### 4.3 `purchases` — Gold Purchases

**Purpose:** Gold bought directly from customers. Total price only — never per-gram/per-bhori. Reduces cash. *(Spec: Purchases, Purchase Business)*

| Column | Type | Key | Constraints | Notes |
|---|---|---|---|---|
| `id` | INTEGER | PK | AUTOINCREMENT | |
| `purchase_number` | TEXT | NOT NULL | Unique among non-deleted | e.g. `P0001` |
| `daily_ledger_id` | INTEGER | FK, NOT NULL | | |
| `purchase_date` | TEXT | NOT NULL | | |
| `purchase_time` | TEXT | NOT NULL | | |
| `item_type_id` | INTEGER | FK → jewellery_items.id, NOT NULL | | |
| `purity_code` | TEXT | NOT NULL | | |
| `weight_grams` | REAL | NOT NULL | CHECK > 0 | |
| `purchase_price` | INTEGER | NOT NULL | CHECK >= 0 | Total price; cash impact (reduces cash) |
| `rate_snapshot_id` | INTEGER | FK → gold_rate_history.id, NULL | | |
| `manual_rate_per_gram` | INTEGER | NULL | | |
| `notes` | TEXT | NULL | | |
| `created_at` | INTEGER | NOT NULL | | |
| `updated_at` | INTEGER | NOT NULL | | |
| `is_deleted` | INTEGER | NOT NULL DEFAULT 0 | | |
| `deleted_at` | INTEGER | NULL | | |

**Indexes:** `idx_purchases_number`; `idx_purchases_date`; `idx_purchases_item_purity`; `idx_purchases_weight`; `idx_purchases_price`.

---

### 4.4 `expenses` — Business Expenses

**Purpose:** Money out. Reduces Closing Cash. Categories are configurable. *(Spec: Expenses, Expense Impact)*

| Column | Type | Key | Constraints | Notes |
|---|---|---|---|---|
| `id` | INTEGER | PK | AUTOINCREMENT | |
| `expense_number` | TEXT | NOT NULL | Unique among non-deleted | e.g. `E0001` |
| `daily_ledger_id` | INTEGER | FK, NOT NULL | | |
| `expense_date` | TEXT | NOT NULL | | |
| `expense_time` | TEXT | NOT NULL | | |
| `category_id` | INTEGER | FK → expense_categories.id, NOT NULL | | |
| `amount` | INTEGER | NOT NULL | CHECK >= 0 | Cash impact (reduces cash) |
| `notes` | TEXT | NULL | | |
| `created_at` | INTEGER | NOT NULL | | |
| `updated_at` | INTEGER | NOT NULL | | |
| `is_deleted` | INTEGER | NOT NULL DEFAULT 0 | | |
| `deleted_at` | INTEGER | NULL | | |

**Indexes:** `idx_expenses_number`; `idx_expenses_date`; `idx_expenses_category`; `idx_expenses_amount`.

---

### 4.5 `customer_loans` — Customer Gold Loans

**Purpose:** Customer pledges gold, borrows money. Gold stored in locker. Separate from shopkeeper loans. *(Spec: Loan Management, Customer Loan)*

| Column | Type | Key | Constraints | Notes |
|---|---|---|---|---|
| `id` | INTEGER | PK | AUTOINCREMENT | |
| `loan_number` | TEXT | NOT NULL | Unique among non-deleted | e.g. `L0001` |
| `daily_ledger_id` | INTEGER | FK, NOT NULL | | Day loan was created |
| `loan_date` | TEXT | NOT NULL | | Defaults to today |
| `loan_category` | TEXT | NOT NULL DEFAULT `'customer'` | CHECK = `'customer'` | Discriminator (kept for safety) |
| `customer_name` | TEXT | NOT NULL | | Customer/shop name |
| `relative_name` | TEXT | NULL | | |
| `address` | TEXT | NULL | | |
| `phone` | TEXT | NULL | | |
| `bag_id` | INTEGER | FK → bag_settings.id, NOT NULL | | Must be an active Customer bag |
| `purity_code` | TEXT | NOT NULL | | |
| `combined_weight_grams` | REAL | NOT NULL | CHECK > 0 | Entered once for all items |
| `principal` | INTEGER | NOT NULL | CHECK >= 0 | Cash out at creation (Money Out) |
| `monthly_interest_rate` | REAL | NOT NULL | CHECK >= 0 | Percent per 30-day month |
| `due_date` | TEXT | NOT NULL | CHECK > loan_date | |
| `status` | TEXT | NOT NULL DEFAULT `'active'` | CHECK in (`active`,`closed`,`overdue`) | |
| `rate_snapshot_id` | INTEGER | FK → gold_rate_history.id, NULL | | |
| `manual_rate_per_gram` | INTEGER | NULL | | |
| `notes` | TEXT | NULL | | |
| `gold_status` | TEXT | NOT NULL DEFAULT `'in_locker'` | CHECK in (`in_locker`,`returned`) | |
| `closed_at` | INTEGER | NULL | | Epoch ms when loan closed |
| `created_at` | INTEGER | NOT NULL | | |
| `updated_at` | INTEGER | NOT NULL | | |
| `is_deleted` | INTEGER | NOT NULL DEFAULT 0 | | |
| `deleted_at` | INTEGER | NULL | | |

**Indexes:** `idx_cloans_number`; `idx_cloans_customer` on (`customer_name`); `idx_cloans_phone`; `idx_cloans_date`; `idx_cloans_bag`; `idx_cloans_status`; `idx_cloans_purity_weight` on (`purity_code`,`combined_weight_grams`).

**Business rules encoded:** Loan interest uses **30-day month, ignore start date** (enforced in the Loan Calculator use case, not in SQL). Overdue loans remain active and keep accruing. Principal is Money Out at creation; on closure, principal returned + interest received are Money In.

---

### 4.6 `shopkeeper_loans` — Shopkeeper Loans

**Purpose:** Loan given to another jewellery shop. Identical shape to customer loans but separate active bag list, reports, and statistics. *(Spec: Shopkeeper Loan)*

| Column | Type | Key | Constraints | Notes |
|---|---|---|---|---|
| `id` | INTEGER | PK | AUTOINCREMENT | |
| `loan_number` | TEXT | NOT NULL | Unique among non-deleted | e.g. `SL0001` |
| `daily_ledger_id` | INTEGER | FK, NOT NULL | | |
| `loan_date` | TEXT | NOT NULL | | |
| `loan_category` | TEXT | NOT NULL DEFAULT `'shopkeeper'` | CHECK = `'shopkeeper'` | |
| `shop_name` | TEXT | NOT NULL | | |
| `contact_name` | TEXT | NULL | | Relative/contact name |
| `address` | TEXT | NULL | | |
| `phone` | TEXT | NULL | | |
| `bag_id` | INTEGER | FK → bag_settings.id, NOT NULL | | Must be an active Shopkeeper bag |
| `purity_code` | TEXT | NOT NULL | | |
| `combined_weight_grams` | REAL | NOT NULL | CHECK > 0 | |
| `principal` | INTEGER | NOT NULL | CHECK >= 0 | |
| `monthly_interest_rate` | REAL | NOT NULL | CHECK >= 0 | |
| `due_date` | TEXT | NOT NULL | CHECK > loan_date | |
| `status` | TEXT | NOT NULL DEFAULT `'active'` | CHECK in (`active`,`closed`,`overdue`) | |
| `rate_snapshot_id` | INTEGER | FK → gold_rate_history.id, NULL | | |
| `manual_rate_per_gram` | INTEGER | NULL | | |
| `notes` | TEXT | NULL | | |
| `gold_status` | TEXT | NOT NULL DEFAULT `'in_locker'` | CHECK in (`in_locker`,`returned`) | |
| `closed_at` | INTEGER | NULL | | |
| `created_at` | INTEGER | NOT NULL | | |
| `updated_at` | INTEGER | NOT NULL | | |
| `is_deleted` | INTEGER | NOT NULL DEFAULT 0 | | |
| `deleted_at` | INTEGER | NULL | | |

**Indexes:** same pattern as customer loans (`idx_sloans_*`), plus `idx_sloans_shop`.

---

### 4.7 `loan_payments` — Loan Repayments / Closures

**Purpose:** Records principal returned and interest received when a loan is closed (or partially repaid). **Interest is Money In and always increases cash; principal returned is also Money In.** *(Spec: Loan Closure Business Rule, Close Loan)*

| Column | Type | Key | Constraints | Notes |
|---|---|---|---|---|
| `id` | INTEGER | PK | AUTOINCREMENT | |
| `daily_ledger_id` | INTEGER | FK, NOT NULL | | Day of repayment |
| `payment_date` | TEXT | NOT NULL | | Repayment date |
| `payment_time` | TEXT | NOT NULL | | |
| `loan_type` | TEXT | NOT NULL | CHECK in (`customer`,`shopkeeper`) | |
| `loan_id` | INTEGER | NOT NULL | Composite with `loan_type` | Points to customer_loans or shopkeeper_loans |
| `loan_number` | TEXT | NOT NULL | | Denormalized for fast search/reports |
| `principal_returned` | INTEGER | NOT NULL | CHECK >= 0 | Money In |
| `interest_received` | INTEGER | NOT NULL | CHECK >= 0 | Money In — separate from principal |
| `total_repayment` | INTEGER | NOT NULL | = principal_returned + interest_received | |
| `duration_months` | INTEGER | NOT NULL DEFAULT 0 | | 30-day months computed (start date ignored) |
| `duration_days` | INTEGER | NOT NULL DEFAULT 0 | | Remaining days after full months |
| `manual_adjustment` | INTEGER | NOT NULL DEFAULT 0 | | Owner override delta |
| `manual_adjustment_reason` | TEXT | NULL | | |
| `rate_snapshot_id` | INTEGER | FK → gold_rate_history.id, NULL | | |
| `notes` | TEXT | NULL | | |
| `created_at` | INTEGER | NOT NULL | | |
| `updated_at` | INTEGER | NOT NULL | | |
| `is_deleted` | INTEGER | NOT NULL DEFAULT 0 | | |
| `deleted_at` | INTEGER | NULL | | |

**Indexes:** `idx_payments_loan` on (`loan_type`,`loan_id`); `idx_payments_loan_number`; `idx_payments_date`.

> The `loan_type` discriminator + `loan_id` is a **polymorphic association** (Room/SQLite has no inheritance). It is enforced in the repository and DAO layer. A composite CHECK could be added but is intentionally kept light for future migration flexibility (see §13).

---

### 4.8 `gold_items` — Pledged Gold Item Lines

**Purpose:** The itemized list of gold pieces inside a loan (name, quantity, unit). The combined weight is stored once on the loan. *(Spec: Gold Items)*

| Column | Type | Key | Constraints | Notes |
|---|---|---|---|---|
| `id` | INTEGER | PK | AUTOINCREMENT | |
| `owner_type` | TEXT | NOT NULL | CHECK in (`customer`,`shopkeeper`) | |
| `owner_loan_id` | INTEGER | NOT NULL | Composite with `owner_type` | |
| `item_type_id` | INTEGER | FK → jewellery_items.id, NOT NULL | | |
| `item_name` | TEXT | NOT NULL | | Free text if custom |
| `quantity` | INTEGER | NOT NULL | CHECK > 0 | |
| `unit` | TEXT | NOT NULL | CHECK in (`piece`,`pair`,`set`,`custom`) | |
| `sort_order` | INTEGER | NOT NULL DEFAULT 0 | | Display order |
| `created_at` | INTEGER | NOT NULL | | |
| `updated_at` | INTEGER | NOT NULL | | |
| `is_deleted` | INTEGER | NOT NULL DEFAULT 0 | | |
| `deleted_at` | INTEGER | NULL | | |

**Indexes:** `idx_gold_items_owner` on (`owner_type`,`owner_loan_id`); `idx_gold_items_type`.

---

### 4.9 `gold_rate_history` — Shop Gold Rate History

**Purpose:** Append-only history of Shop Gold Rates. Every update creates a new row. Never overwrite. Used as the **snapshot source** for transactions. *(Spec: Shop Gold Rate, Shop Rate History, Transaction Rate)*

| Column | Type | Key | Constraints | Notes |
|---|---|---|---|---|
| `id` | INTEGER | PK | AUTOINCREMENT | |
| `effective_at` | INTEGER | NOT NULL | epoch ms | When this rate became active |
| `customer_buy_rate_bhori` | INTEGER | NOT NULL | CHECK >= 0 | BDT per bhori |
| `jewellery_selling_rate_bhori` | INTEGER | NOT NULL | CHECK >= 0 | BDT per bhori |
| `customer_buy_rate_gram` | INTEGER | NOT NULL | | Derived: ÷ 11.664 (stored for stability) |
| `jewellery_selling_rate_gram` | INTEGER | NOT NULL | | Derived |
| `default_margin` | INTEGER | NOT NULL DEFAULT 0 | CHECK >= 0 | |
| `previous_rate_id` | INTEGER | FK → gold_rate_history.id, NULL | | Link to prior rate row |
| `updated_by` | TEXT | NOT NULL | | Owner/device id |
| `notes` | TEXT | NULL | | |
| `is_current` | INTEGER | NOT NULL DEFAULT 0 | 0/1 | Only one row = 1 at a time |
| `created_at` | INTEGER | NOT NULL | | |

**Indexes:** `idx_rate_hist_effective` on (`effective_at`); `idx_rate_hist_current` on (`is_current`).

> Append-only: no `is_deleted`. The current rate is the row with `is_current = 1`. When a transaction is created, the relevant rate columns are **also copied** onto the transaction (rate snapshot id + manual override) so historical transactions never change when today's rate changes. *(Spec: Historical transactions must never change.)*

---

### 4.10 `bajus_rates` — BAJUS Reference Rates

**Purpose:** Official BAJUS gold rates, reference only. Never used for calculations unless explicitly copied into Shop Rates. *(Spec: BAJUS Rate)*

| Column | Type | Key | Constraints | Notes |
|---|---|---|---|---|
| `id` | INTEGER | PK | AUTOINCREMENT | |
| `fetched_at` | INTEGER | NOT NULL | epoch ms | |
| `rate_22k` | INTEGER | NULL | | BDT per bhori (or gram; source-dependent) |
| `rate_21k` | INTEGER | NULL | | |
| `rate_18k` | INTEGER | NULL | | |
| `rate_traditional` | INTEGER | NULL | | Deshi/Sanatan |
| `source` | TEXT | NULL | | |
| `is_latest` | INTEGER | NOT NULL DEFAULT 0 | | Only the most recent = 1 |
| `created_at` | INTEGER | NOT NULL | | |

**Indexes:** `idx_bajus_latest` on (`is_latest`); `idx_bajus_fetched` on (`fetched_at`).

> Reference-only history. Append-only. The "Copy BAJUS → Shop Rate" action reads the `is_latest = 1` row and writes a new `gold_rate_history` row after the user adjusts.

---

### 4.11 `jewellery_items` — Configurable Item Types

**Purpose:** Configurable jewellery item list used across Sales, Purchases, Loans. Never hardcoded. *(Spec: Jewellery Item Management)*

| Column | Type | Key | Constraints | Notes |
|---|---|---|---|---|
| `id` | INTEGER | PK | AUTOINCREMENT | |
| `name_en` | TEXT | NOT NULL | | e.g. Ring, Chain |
| `name_bn` | TEXT | NULL | | Bangla label |
| `sort_order` | INTEGER | NOT NULL DEFAULT 0 | | |
| `is_enabled` | INTEGER | NOT NULL DEFAULT 1 | 0/1 | Disabled items hidden in entry forms |
| `is_system` | INTEGER | NOT NULL DEFAULT 0 | | "Other"/"Custom" cannot be deleted |
| `created_at` | INTEGER | NOT NULL | | |
| `updated_at` | INTEGER | NOT NULL | | |
| `is_deleted` | INTEGER | NOT NULL DEFAULT 0 | | |
| `deleted_at` | INTEGER | NULL | | |

**Indexes:** `idx_items_enabled_sort` on (`is_enabled`,`sort_order`).

---

### 4.12 `expense_categories` — Configurable Expense Categories

**Purpose:** Editable expense categories (create/rename/delete/disable/reorder). *(Spec: Expense Category Management)*

| Column | Type | Key | Constraints | Notes |
|---|---|---|---|---|
| `id` | INTEGER | PK | AUTOINCREMENT | |
| `name_en` | TEXT | NOT NULL | | |
| `name_bn` | TEXT | NULL | | |
| `sort_order` | INTEGER | NOT NULL DEFAULT 0 | | |
| `is_enabled` | INTEGER | NOT NULL DEFAULT 1 | | |
| `is_system` | INTEGER | NOT NULL DEFAULT 0 | | |
| `created_at` | INTEGER | NOT NULL | | |
| `updated_at` | INTEGER | NOT NULL | | |
| `is_deleted` | INTEGER | NOT NULL DEFAULT 0 | | |
| `deleted_at` | INTEGER | NULL | | |

**Indexes:** `idx_cat_enabled_sort` on (`is_enabled`,`sort_order`).

---

### 4.13 `bag_settings` — Bag Management

**Purpose:** A–Z default labels with **separate active lists** for Customer and Shopkeeper bags. Internal only — never on receipts. *(Spec: Bag Management)*

| Column | Type | Key | Constraints | Notes |
|---|---|---|---|---|
| `id` | INTEGER | PK | AUTOINCREMENT | |
| `label` | TEXT | NOT NULL | | e.g. A, B, C |
| `display_name` | TEXT | NULL | | Optional rename |
| `scope` | TEXT | NOT NULL | CHECK in (`customer`,`shopkeeper`) | Discriminator |
| `is_active` | INTEGER | NOT NULL DEFAULT 1 | | Only active bags shown in loan forms |
| `sort_order` | INTEGER | NOT NULL DEFAULT 0 | | |
| `created_at` | INTEGER | NOT NULL | | |
| `updated_at` | INTEGER | NOT NULL | | |
| `is_deleted` | INTEGER | NOT NULL DEFAULT 0 | | |
| `deleted_at` | INTEGER | NULL | | |

**Indexes:** `idx_bags_scope_active` on (`scope`,`is_active`,`sort_order`); `idx_bags_label`.

> When creating a Customer Loan, the DAO queries `scope='customer' AND is_active=1`; Shopkeeper Loan queries `scope='shopkeeper' AND is_active=1`.

---

### 4.14 `business_rules` — Configurable Business Rules (Singleton)

**Purpose:** All configurable business behavior. Stored as a single row (`id=1`). *(Spec: Business Rules Settings, Interest Rules)*

| Column | Type | Key | Constraints | Notes |
|---|---|---|---|---|
| `id` | INTEGER | PK | CHECK = 1 | Singleton |
| `use_30_day_month` | INTEGER | NOT NULL DEFAULT 1 | | Always 1 per spec (configurable flag for future) |
| `ignore_start_date` | INTEGER | NOT NULL DEFAULT 1 | | Always 1 per spec |
| `bhori_to_grams` | REAL | NOT NULL DEFAULT 11.664 | CHECK > 0 | Conversion constant |
| `default_margin` | INTEGER | NOT NULL DEFAULT 0 | | |
| `making_charge_enabled` | INTEGER | NOT NULL DEFAULT 0 | | Default Disabled |
| `default_making_charge` | INTEGER | NULL | | When enabled |
| `recycle_bin_retention_days` | INTEGER | NOT NULL DEFAULT 30 | | |
| `default_currency` | TEXT | NOT NULL DEFAULT `'BDT'` | | |
| `default_language` | TEXT | NOT NULL DEFAULT `'en'` | CHECK in (`en`,`bn`) | |
| `loan_period_preset_6m` | INTEGER | NOT NULL DEFAULT 1 | | Toggle presets |
| `loan_period_preset_1y` | INTEGER | NOT NULL DEFAULT 1 | | |
| `loan_period_preset_2y` | INTEGER | NOT NULL DEFAULT 1 | | |
| `loan_period_preset_3y` | INTEGER | NOT NULL DEFAULT 1 | | |
| `allow_custom_months` | INTEGER | NOT NULL DEFAULT 1 | | |
| `allow_custom_days` | INTEGER | NOT NULL DEFAULT 1 | | |
| `allow_manual_date` | INTEGER | NOT NULL DEFAULT 1 | | |
| `created_at` | INTEGER | NOT NULL | | |
| `updated_at` | INTEGER | NOT NULL | | |

**Indexes:** PK only (singleton).

---

### 4.15 `shop_information` — Shop Details (Singleton)

**Purpose:** Shop info shown on receipts/reports/exports. Only populated fields are displayed. *(Spec: Shop Information)*

| Column | Type | Key | Constraints | Notes |
|---|---|---|---|---|
| `id` | INTEGER | PK | CHECK = 1 | Singleton |
| `shop_name` | TEXT | NULL | | |
| `owner_name` | TEXT | NULL | | |
| `phone` | TEXT | NULL | | |
| `address` | TEXT | NULL | | |
| `logo_uri` | TEXT | NULL | | Local file path |
| `trade_license` | TEXT | NULL | | Optional |
| `email` | TEXT | NULL | | Optional |
| `created_at` | INTEGER | NOT NULL | | |
| `updated_at` | INTEGER | NOT NULL | | |

---

### 4.16 `status_colors` — Configurable Status Colors (Singleton row set)

**Purpose:** User-configurable colors per status/transaction type. Apply immediately. *(Spec: Status Colors)*

| Column | Type | Key | Constraints | Notes |
|---|---|---|---|---|
| `id` | INTEGER | PK | AUTOINCREMENT | |
| `key` | TEXT | NOT NULL UNIQUE | | e.g. `sale`, `purchase`, `expense`, `customer_loan`, `shopkeeper_loan`, `loan_closed`, `overdue`, `active`, `due_soon` |
| `color_argb` | INTEGER | NOT NULL | | Android ARGB int |
| `created_at` | INTEGER | NOT NULL | | |
| `updated_at` | INTEGER | NOT NULL | | |

**Indexes:** `idx_status_key` UNIQUE on `key`.

> Seeded on first run with the full key set from the spec. Color changes are audit-logged.

---

### 4.17 `cash_adjustments` — Manual Cash Adjustments

**Purpose:** Positive/negative manual cash corrections with reason. Every adjustment recorded in history. *(Spec: Cash Adjustment)*

| Column | Type | Key | Constraints | Notes |
|---|---|---|---|---|
| `id` | INTEGER | PK | AUTOINCREMENT | |
| `daily_ledger_id` | INTEGER | FK, NOT NULL | | |
| `adjustment_date` | TEXT | NOT NULL | | |
| `adjustment_time` | TEXT | NOT NULL | | |
| `direction` | TEXT | NOT NULL | CHECK in (`positive`,`negative`) | |
| `amount` | INTEGER | NOT NULL | CHECK > 0 | Always positive magnitude; direction sets sign |
| `reason` | TEXT | NOT NULL | | |
| `notes` | TEXT | NULL | | |
| `created_at` | INTEGER | NOT NULL | | |
| `updated_at` | INTEGER | NOT NULL | | |
| `is_deleted` | INTEGER | NOT NULL DEFAULT 0 | | |
| `deleted_at` | INTEGER | NULL | | |

**Indexes:** `idx_cadj_date`; `idx_cadj_reason`.

---

### 4.18 `audit_log` — Audit History

**Purpose:** Every important change creates an audit row (Create/Update/Delete/Restore) with previous & new values. Append-only. *(Spec: Audit Log, Audit History)*

| Column | Type | Key | Constraints | Notes |
|---|---|---|---|---|
| `id` | INTEGER | PK | AUTOINCREMENT | |
| `table_name` | TEXT | NOT NULL | | e.g. `sales`, `customer_loans` |
| `record_id` | INTEGER | NOT NULL | | PK of affected row |
| `action` | TEXT | NOT NULL | CHECK in (`create`,`update`,`delete`,`restore`) | |
| `previous_value` | TEXT | NULL | | JSON snapshot |
| `new_value` | TEXT | NULL | | JSON snapshot |
| `reason` | TEXT | NULL | | User-supplied reason for edit |
| `actor` | TEXT | NULL | | Owner/device (future multi-user) |
| `created_at` | INTEGER | NOT NULL | epoch ms | |

**Indexes:** `idx_audit_table_record` on (`table_name`,`record_id`); `idx_audit_created` on (`created_at`); `idx_audit_action`.

> Append-only: no `is_deleted`. The Recycle Bin is derived from transactional tables' `is_deleted = 1` + `deleted_at` within retention window; the audit log records *who/when/why*.

---

### 4.19 `backup_history` — Backup Metadata

**Purpose:** Tracks local backup files (metadata only — the backup itself is an encrypted file on disk). Filename `Backup_YYYY-MM-DD_HH-MM`. *(Spec: Backup, Backup Retention, Restore)*

| Column | Type | Key | Constraints | Notes |
|---|---|---|---|---|
| `id` | INTEGER | PK | AUTOINCREMENT | |
| `filename` | TEXT | NOT NULL UNIQUE | | `Backup_2026-06-23_14-30` |
| `file_path` | TEXT | NOT NULL | | Absolute path in app backup folder |
| `file_size_bytes` | INTEGER | NOT NULL | CHECK >= 0 | |
| `backup_type` | TEXT | NOT NULL | CHECK in (`automatic`,`manual`,`pre_restore`) | |
| `schema_version` | INTEGER | NOT NULL | | DB version at backup time |
| `retention_policy` | TEXT | NULL | | `keep_7`/`keep_30`/`keep_90`/`keep_all` |
| `created_at` | INTEGER | NOT NULL | | |

**Indexes:** `idx_backup_created`; `idx_backup_type`.

> Append-only metadata. Retention worker deletes files per policy and removes their rows. Corrupted backups are flagged/handled gracefully (spec: Corrupted Backup Handling).

---

### 4.20 `application_settings` — App Preferences (Singleton)

**Purpose:** UI/runtime preferences: language, theme, formats, remembered state. Distinct from business rules. *(Spec: General Settings, Preferences)*

| Column | Type | Key | Constraints | Notes |
|---|---|---|---|---|
| `id` | INTEGER | PK | CHECK = 1 | Singleton |
| `language` | TEXT | NOT NULL DEFAULT `'en'` | CHECK in (`en`,`bn`) | |
| `theme` | TEXT | NOT NULL DEFAULT `'system'` | CHECK in (`light`,`dark`,`system`) | |
| `currency` | TEXT | NOT NULL DEFAULT `'BDT'` | | |
| `number_format` | TEXT | NOT NULL DEFAULT `'bd'` | | Bangladeshi grouping |
| `date_format` | TEXT | NOT NULL DEFAULT `'dd/MM/yyyy'` | | |
| `time_format` | TEXT | NOT NULL DEFAULT `'hh:mm a'` | | |
| `backup_retention` | TEXT | NOT NULL DEFAULT `'keep_30'` | CHECK in (`keep_7`,`keep_30`,`keep_90`,`keep_all`) | |
| `last_open_screen` | TEXT | NULL | | Remembered navigation |
| `last_filters_json` | TEXT | NULL | | Remembered filters |
| `recent_searches_json` | TEXT | NULL | | Recent search terms |
| `created_at` | INTEGER | NOT NULL | | |
| `updated_at` | INTEGER | NOT NULL | | |

> Singletons are seeded on DB creation and read into a `Flow` via DataStore-backed cache for instant access (spec performance goals).

---

## 5. Room Entity Classes

> Package: `com.jewelleryledger.data.database.entity`. Each entity maps 1:1 to the tables above. Only the most important entities are shown in full; the rest follow the same pattern (Kotlin conventions, `@Entity`, indexed columns, soft-delete columns). Money is `Long` (minor units); weight is `Double` (grams).

### 5.1 Base columns (composition)

```kotlin
package com.jewelleryledger.data.database.entity

/** Common audit/soft-delete columns mandated by the spec for every transactional table. */
interface Auditable {
    val createdAt: Long
    val updatedAt: Long
    val isDeleted: Boolean
    val deletedAt: Long?
}
```

### 5.2 DailyLedger

```kotlin
@Entity(
    tableName = "daily_ledger",
    indices = [
        Index(value = ["business_date"], unique = true),
        Index(value = ["is_deleted"])
    ]
)
data class DailyLedgerEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val businessDate: String,                 // YYYY-MM-DD
    val openingCash: Long,                    // BDT minor units
    val openingSource: String,                // "auto" | "manual"
    val moneyIn: Long = 0,
    val moneyOut: Long = 0,
    val closingCash: Long,
    val openingAdjustmentReason: String? = null,
    val isClosed: Boolean = false,
    override val createdAt: Long,
    override val updatedAt: Long,
    override val isDeleted: Boolean = false,
    override val deletedAt: Long? = null
) : Auditable
```

### 5.3 Sales

```kotlin
@Entity(
    tableName = "sales",
    foreignKeys = [
        ForeignKey(
            entity = DailyLedgerEntity::class,
            parentColumns = ["id"],
            childColumns = ["daily_ledger_id"],
            onDelete = ForeignKey.RESTRICT
        ),
        ForeignKey(
            entity = JewelleryItemEntity::class,
            parentColumns = ["id"],
            childColumns = ["item_type_id"],
            onDelete = ForeignKey.RESTRICT
        ),
        ForeignKey(
            entity = GoldRateHistoryEntity::class,
            parentColumns = ["id"],
            childColumns = ["rate_snapshot_id"],
            onDelete = ForeignKey.SET_NULL
        )
    ],
    indices = [
        Index("sale_number"),
        Index(value = ["sale_date", "is_deleted"]),
        Index("daily_ledger_id"),
        Index(value = ["item_type_id", "purity_code"]),
        Index("weight_grams"),
        Index("sale_price"),
        Index("rate_snapshot_id")
    ]
)
data class SaleEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val saleNumber: String,
    @ColumnInfo(name = "daily_ledger_id") val dailyLedgerId: Long,
    val saleDate: String,
    val saleTime: String,
    @ColumnInfo(name = "item_type_id") val itemTypeId: Long,
    val purityCode: String,
    val weightGrams: Double,
    val salePrice: Long,                      // cash impact = this only
    val referenceMargin: Long = 0,            // informational; NEVER added to cash
    val makingChargeEnabled: Boolean = false,
    val makingCharge: Long? = null,
    @ColumnInfo(name = "rate_snapshot_id") val rateSnapshotId: Long? = null,
    val manualRatePerGram: Long? = null,
    val notes: String? = null,
    val statusColorOverride: Int? = null,
    override val createdAt: Long,
    override val updatedAt: Long,
    override val isDeleted: Boolean = false,
    override val deletedAt: Long? = null
) : Auditable
```

### 5.4 CustomerLoans & ShopkeeperLoans (shared shape)

```kotlin
@Entity(
    tableName = "customer_loans",
    foreignKeys = [
        ForeignKey(DailyLedgerEntity::class, ["id"], ["daily_ledger_id"], onDelete = ForeignKey.RESTRICT),
        ForeignKey(BagSettingsEntity::class, ["id"], ["bag_id"], onDelete = ForeignKey.RESTRICT),
        ForeignKey(GoldRateHistoryEntity::class, ["id"], ["rate_snapshot_id"], onDelete = ForeignKey.SET_NULL)
    ],
    indices = [
        Index("loan_number"),
        Index("customer_name"),
        Index("phone"),
        Index("loan_date"),
        Index("bag_id"),
        Index("status"),
        Index(value = ["purity_code", "combined_weight_grams"]),
        Index("rate_snapshot_id")
    ]
)
data class CustomerLoanEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val loanNumber: String,
    @ColumnInfo(name = "daily_ledger_id") val dailyLedgerId: Long,
    val loanDate: String,
    val loanCategory: String = "customer",     // discriminator, forced customer
    val customerName: String,
    val relativeName: String? = null,
    val address: String? = null,
    val phone: String? = null,
    @ColumnInfo(name = "bag_id") val bagId: Long,
    val purityCode: String,
    val combinedWeightGrams: Double,
    val principal: Long,                       // Money Out at creation
    val monthlyInterestRate: Double,           // percent per 30-day month
    val dueDate: String,
    val status: String = "active",             // active | closed | overdue
    @ColumnInfo(name = "rate_snapshot_id") val rateSnapshotId: Long? = null,
    val manualRatePerGram: Long? = null,
    val notes: String? = null,
    val goldStatus: String = "in_locker",      // in_locker | returned
    val closedAt: Long? = null,
    override val createdAt: Long,
    override val updatedAt: Long,
    override val isDeleted: Boolean = false,
    override val deletedAt: Long? = null
) : Auditable

/** ShopkeeperLoans mirrors CustomerLoans with shop_name + scope-specific bag list. */
@Entity(tableName = "shopkeeper_loans", /* same FK/index shape, customer_name -> shop_name */)
data class ShopkeeperLoanEntity(/* mirror of CustomerLoanEntity with loanCategory="shopkeeper" */)
```

### 5.5 LoanPayments (polymorphic via loan_type discriminator)

```kotlin
@Entity(
    tableName = "loan_payments",
    foreignKeys = [
        ForeignKey(DailyLedgerEntity::class, ["id"], ["daily_ledger_id"], onDelete = ForeignKey.RESTRICT),
        ForeignKey(GoldRateHistoryEntity::class, ["id"], ["rate_snapshot_id"], onDelete = ForeignKey.SET_NULL)
    ],
    indices = [
        Index(value = ["loan_type", "loan_id"]),
        Index("loan_number"),
        Index("payment_date"),
        Index("rate_snapshot_id")
    ]
)
data class LoanPaymentEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    @ColumnInfo(name = "daily_ledger_id") val dailyLedgerId: Long,
    val paymentDate: String,
    val paymentTime: String,
    val loanType: String,                      // customer | shopkeeper
    val loanId: Long,                          // polymorphic; resolved by loanType in repo
    val loanNumber: String,
    val principalReturned: Long,               // Money In
    val interestReceived: Long,                // Money In — always increases cash
    val totalRepayment: Long,
    val durationMonths: Int = 0,               // 30-day months, start date ignored
    val durationDays: Int = 0,
    val manualAdjustment: Long = 0,
    val manualAdjustmentReason: String? = null,
    @ColumnInfo(name = "rate_snapshot_id") val rateSnapshotId: Long? = null,
    val notes: String? = null,
    override val createdAt: Long,
    override val updatedAt: Long,
    override val isDeleted: Boolean = false,
    override val deletedAt: Long? = null
) : Auditable
```

### 5.6 GoldRateHistory (append-only)

```kotlin
@Entity(
    tableName = "gold_rate_history",
    indices = [Index("effective_at"), Index("is_current")]
)
data class GoldRateHistoryEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val effectiveAt: Long,
    val customerBuyRateBhori: Long,
    val jewellerySellingRateBhori: Long,
    val customerBuyRateGram: Long,
    val jewellerySellingRateGram: Long,
    val defaultMargin: Long = 0,
    @ColumnInfo(name = "previous_rate_id") val previousRateId: Long? = null,
    val updatedBy: String,
    val notes: String? = null,
    val isCurrent: Boolean = false,
    val createdAt: Long
)
```

### 5.7 AuditLog (append-only)

```kotlin
@Entity(
    tableName = "audit_log",
    indices = [
        Index(value = ["table_name", "record_id"]),
        Index("created_at"),
        Index("action")
    ]
)
data class AuditLogEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val tableName: String,
    val recordId: Long,
    val action: String,          // create | update | delete | restore
    val previousValue: String?,  // JSON
    val newValue: String?,       // JSON
    val reason: String?,
    val actor: String?,
    val createdAt: Long
)
```

### 5.8 Remaining entities (summary)

| Entity | Table | Notes |
|---|---|---|
| `PurchaseEntity` | `purchases` | Mirrors `SaleEntity` minus reference margin/making charge. |
| `ExpenseEntity` | `expenses` | `category_id` FK → `expense_categories`; FK RESTRICT. |
| `GoldItemEntity` | `gold_items` | Polymorphic (`owner_type`, `owner_loan_id`); `item_type_id` FK. |
| `BajusRateEntity` | `bajus_rates` | Append-only; `is_latest` flag. |
| `JewelleryItemEntity` | `jewellery_items` | `is_enabled`, `sort_order`, `is_system`. |
| `ExpenseCategoryEntity` | `expense_categories` | Same shape as JewelleryItemEntity. |
| `BagSettingsEntity` | `bag_settings` | `scope` (`customer`/`shopkeeper`), `is_active`. |
| `BusinessRulesEntity` | `business_rules` | Singleton `id=1`. |
| `ShopInformationEntity` | `shop_information` | Singleton `id=1`. |
| `StatusColorEntity` | `status_colors` | `key` UNIQUE, `color_argb`. |
| `CashAdjustmentEntity` | `cash_adjustments` | `direction`, `amount`>0, `reason` required. |
| `BackupHistoryEntity` | `backup_history` | Append-only file metadata. |
| `ApplicationSettingsEntity` | `application_settings` | Singleton `id=1`. |

---

## 6. DAO Interfaces

> Package: `com.jewelleryledger.data.database.dao`. All DAOs return `Flow<...>` for observable reads and `suspend` for writes. Soft-delete-aware queries filter `is_deleted = 0` by default; a separate `*RecycleBin*` method exposes soft-deleted rows.

### 6.1 DailyLedgerDao

```kotlin
@Dao
interface DailyLedgerDao {
    @Query("SELECT * FROM daily_ledger WHERE business_date = :date AND is_deleted = 0 LIMIT 1")
    fun observeByDate(date: String): Flow<DailyLedgerEntity?>

    @Query("SELECT * FROM daily_ledger WHERE business_date = :date LIMIT 1")
    suspend fun getByDate(date: String): DailyLedgerEntity?

    @Query("SELECT * FROM daily_ledger WHERE business_date < :date AND is_deleted = 0 ORDER BY business_date DESC LIMIT 1")
    suspend fun getPreviousDay(date: String): DailyLedgerEntity?

    @Upsert
    suspend fun upsert(ledger: DailyLedgerEntity): Long

    @Query("UPDATE daily_ledger SET money_in = money_in + :deltaIn, money_out = money_out + :deltaOut, closing_cash = opening_cash + money_in + :deltaIn - (money_out + :deltaOut), updated_at = :now WHERE id = :ledgerId")
    suspend fun applyCashDelta(ledgerId: Long, deltaIn: Long, deltaOut: Long, now: Long)
}
```

### 6.2 SalesDao (representative pattern)

```kotlin
@Dao
interface SalesDao {
    @Query("SELECT * FROM sales WHERE is_deleted = 0 ORDER BY sale_date DESC, sale_time DESC")
    fun observeAll(): Flow<List<SaleEntity>>

    @Query("""
        SELECT * FROM sales
        WHERE is_deleted = 0
          AND (:from IS NULL OR sale_date >= :from)
          AND (:to IS NULL OR sale_date <= :to)
          AND (:itemTypeId IS NULL OR item_type_id = :itemTypeId)
          AND (:purity IS NULL OR purity_code = :purity)
          AND (:query IS NULL OR sale_number LIKE '%' || :query || '%')
        ORDER BY sale_date DESC, sale_time DESC
        LIMIT :limit OFFSET :offset
    """)
    fun searchPaged(
        from: String?, to: String?, itemTypeId: Long?, purity: String?,
        query: String?, limit: Int, offset: Int
    ): Flow<List<SaleEntity>>

    @Query("SELECT * FROM sales WHERE id = :id AND is_deleted = 0")
    suspend fun getById(id: Long): SaleEntity?

    @Insert
    suspend fun insert(sale: SaleEntity): Long

    @Update
    suspend fun update(sale: SaleEntity)

    @Query("UPDATE sales SET is_deleted = 1, deleted_at = :now, updated_at = :now WHERE id = :id")
    suspend fun softDelete(id: Long, now: Long)

    @Query("UPDATE sales SET is_deleted = 0, deleted_at = NULL, updated_at = :now WHERE id = :id")
    suspend fun restore(id: Long, now: Long)

    @Query("SELECT * FROM sales WHERE is_deleted = 1 AND deleted_at < :expiry")
    suspend fun expiredForPurge(expiry: Long): List<SaleEntity>

    @Query("SELECT EXISTS(SELECT 1 FROM sales WHERE sale_number = :number AND is_deleted = 0 AND id != :excludeId)")
    suspend fun isNumberTaken(number: String, excludeId: Long = 0): Boolean
}
```

### 6.3 LoanDaos

`CustomerLoanDao` and `ShopkeeperDao` mirror `SalesDao` with loan-specific filters (loan number, name, phone, bag, status, purity, weight range). They also expose:

```kotlin
@Query("""
    SELECT * FROM customer_loans
    WHERE is_deleted = 0 AND status = 'active' AND gold_status = 'in_locker'
    ORDER BY due_date ASC
""")
fun observeLockerView(): Flow<List<CustomerLoanEntity>>

@Query("UPDATE customer_loans SET status = 'closed', gold_status = 'returned', closed_at = :now, updated_at = :now WHERE id = :id")
suspend fun markClosed(id: Long, now: Long)
```

### 6.4 LoanPaymentDao

```kotlin
@Dao
interface LoanPaymentDao {
    @Query("SELECT * FROM loan_payments WHERE loan_type = :type AND loan_id = :loanId AND is_deleted = 0 ORDER BY payment_date ASC")
    fun observePayments(type: String, loanId: Long): Flow<List<LoanPaymentEntity>>

    @Insert suspend fun insert(payment: LoanPaymentEntity): Long
    @Update suspend fun update(payment: LoanPaymentEntity)
    @Query("UPDATE loan_payments SET is_deleted = 1, deleted_at = :now, updated_at = :now WHERE id = :id")
    suspend fun softDelete(id: Long, now: Long)
}
```

### 6.5 ConfigDaos (lookup tables)

```kotlin
@Dao
interface JewelleryItemDao {
    @Query("SELECT * FROM jewellery_items WHERE is_deleted = 0 AND is_enabled = 1 ORDER BY sort_order ASC")
    fun observeActive(): Flow<List<JewelleryItemEntity>>

    @Query("SELECT * FROM jewellery_items WHERE is_deleted = 0 ORDER BY sort_order ASC")
    fun observeAll(): Flow<List<JewelleryItemEntity>>

    @Insert suspend fun insert(item: JewelleryItemEntity): Long
    @Update suspend fun update(item: JewelleryItemEntity)
    @Query("UPDATE jewellery_items SET is_deleted = 1, deleted_at = :now, updated_at = :now WHERE id = :id")
    suspend fun softDelete(id: Long, now: Long)
    @Query("UPDATE jewellery_items SET sort_order = :order, updated_at = :now WHERE id = :id")
    suspend fun reorder(id: Long, order: Int, now: Long)
}
```

`ExpenseCategoryDao`, `BagSettingsDao`, `StatusColorDao` follow the same CRUD+reorder+soft-delete pattern.

### 6.6 GoldRateDao

```kotlin
@Dao
interface GoldRateDao {
    @Query("SELECT * FROM gold_rate_history WHERE is_current = 1 LIMIT 1")
    fun observeCurrent(): Flow<GoldRateHistoryEntity?>

    @Query("SELECT * FROM gold_rate_history ORDER BY effective_at DESC")
    fun observeHistory(): Flow<List<GoldRateHistoryEntity>>

    @Transaction
    suspend fun setNewCurrent(newRate: GoldRateHistoryEntity) {
        // 1) clear previous is_current; 2) insert new; 3) mark is_current=1
    }
}
```

### 6.7 AuditLogDao (append-only)

```kotlin
@Dao
interface AuditLogDao {
    @Insert suspend fun insert(log: AuditLogEntity): Long
    @Query("SELECT * FROM audit_log WHERE table_name = :table AND record_id = :recordId ORDER BY created_at DESC")
    fun observeFor(table: String, recordId: Long): Flow<List<AuditLogEntity>>
}
```

### 6.8 BackupHistoryDao

```kotlin
@Dao
interface BackupHistoryDao {
    @Insert suspend fun insert(b: BackupHistoryEntity): Long
    @Query("SELECT * FROM backup_history ORDER BY created_at DESC")
    fun observeAll(): Flow<List<BackupHistoryEntity>>
    @Query("DELETE FROM backup_history WHERE id = :id") suspend fun deleteMeta(id: Long)
    @Query("SELECT * FROM backup_history WHERE backup_type = 'automatic' ORDER BY created_at ASC")
    suspend fun listAutomatic(): List<BackupHistoryEntity>
}
```

### 6.9 GlobalSearchDao (cross-table union search)

```kotlin
@Dao
interface GlobalSearchDao {
    /** Unified search across sales, purchases, expenses, loans via a @Query view-like UNION. */
    @Query("""
        SELECT 'sale' AS kind, id, sale_date AS date, sale_number AS title, sale_price AS amount,
               status_color_override AS color
        FROM sales WHERE is_deleted = 0 AND (sale_number LIKE '%' || :q || '%' OR notes LIKE '%' || :q || '%')
        UNION ALL
        SELECT 'purchase', id, purchase_date, purchase_number, purchase_price, NULL
        FROM purchases WHERE is_deleted = 0 AND (purchase_number LIKE '%' || :q || '%')
        UNION ALL
        SELECT 'expense', id, expense_date, expense_number, amount, NULL
        FROM expenses WHERE is_deleted = 0 AND (expense_number LIKE '%' || :q || '%')
        UNION ALL
        SELECT 'customer_loan', id, loan_date, loan_number, principal, NULL
        FROM customer_loans WHERE is_deleted = 0 AND
              (loan_number LIKE '%' || :q || '%' OR customer_name LIKE '%' || :q || '%' OR phone LIKE '%' || :q || '%')
        UNION ALL
        SELECT 'shopkeeper_loan', id, loan_date, loan_number, principal, NULL
        FROM shopkeeper_loans WHERE is_deleted = 0 AND
              (loan_number LIKE '%' || :q || '%' OR shop_name LIKE '%' || :q || '%' OR phone LIKE '%' || :q || '%')
        ORDER BY date DESC
        LIMIT :limit
    """)
    fun globalSearch(q: String, limit: Int = 100): Flow<List<SearchResultRow>>
}
```

A typed `SearchResultRow` POJO backs the UNION. *(Indexed columns keep this fast at 100k+ rows.)*

---

## 7. Repository Structure

> Package layout follows the spec's project structure: `domain/repository` (interfaces) + `data/repository` (implementations) + `data/mapper` (entity↔domain model). Use cases in `domain/usecase` orchestrate multi-table transactions and business-rule enforcement.

### 7.1 Layer diagram

```mermaid
flowchart TD
    UI["ui/screens (Compose)"] --> VM["ui/.../ViewModel"]
    VM --> UC["domain/usecase (business rules)"]
    UC --> REP["domain/repository (interfaces)"]
    REP -.impl.-> REPI["data/repository"]
    REPI --> DAO["data/database/dao"]
    DAO --> DB[("Room / SQLite")]
    REPI --> MAP["data/mapper (entity ↔ model)"]
    REPI --> AUDIT["AuditLogWriter"]
    UC --> CALC["domain/usecase/LoanCalculator\n(30-day month, ignore start date)"]
    UC --> CASH["domain/usecase/CashCalculator\n(Opening + In - Out)"]
```

### 7.2 Domain layer (interfaces)

```kotlin
// domain/repository/SaleRepository.kt
interface SaleRepository {
    fun observeAll(): Flow<List<Sale>>
    fun search(criteria: SaleSearchCriteria): Flow<PagingData<Sale>>
    suspend fun create(draft: SaleDraft): Result<Sale>
    suspend fun edit(id: Long, draft: SaleDraft, reason: String?): Result<Sale>
    suspend fun softDelete(id: Long, reason: String?): Result<Unit>
    suspend fun restore(id: Long): Result<Unit>
}
```

### 7.3 Data layer (implementation)

```kotlin
// data/repository/SaleRepositoryImpl.kt
class SaleRepositoryImpl @Inject constructor(
    private val saleDao: SalesDao,
    private val ledgerDao: DailyLedgerDao,
    private val auditDao: AuditLogDao,
    private val goldRateDao: GoldRateDao,
    private val businessRules: BusinessRulesProvider,
    private val clock: Clock,
    private val mapper: SaleMapper
) : SaleRepository {

    override suspend fun create(draft: SaleDraft): Result<Sale> = runCatching {
        // 1) Validate (spec: validation — weight>0, price>=0, purity, item)
        // 2) Freeze rate snapshot (spec: historical immutability)
        val rateSnapshot = goldRateDao.observeCurrent().first()
        val now = clock.epochMillis()
        // 3) Ensure day exists; get/create daily_ledger row
        val ledgerId = ledgerDao.ensureDay(draft.date, now)
        // 4) Insert sale (referenceMargin stored but NOT added to cash)
        val entity = mapper.toEntity(draft, ledgerId, rateSnapshot, now)
        val id = saleDao.insert(entity)
        // 5) Cash impact = salePrice ONLY (Money In)
        ledgerDao.applyCashDelta(ledgerId, deltaIn = draft.salePrice, deltaOut = 0, now = now)
        // 6) Audit
        auditDao.insert(AuditLogEntity(
            tableName = "sales", recordId = id, action = "create",
            previousValue = null, newValue = mapper.toJson(entity),
            reason = null, actor = null, createdAt = now
        ))
        mapper.toDomain(entity.copy(id = id))
    }
}
```

### 7.4 Cash aggregation strategy

`ClosingCash` is **derived and stored** on the `daily_ledger` row (denormalized for O(1) dashboard reads) and recomputed via `applyCashDelta` on every write. The `CashCalculator` use case guarantees:

> **Sale:** `money_in += salePrice` (margin excluded).
> **Purchase:** `money_out += purchasePrice`.
> **Expense:** `money_out += amount`.
> **New loan (customer/shopkeeper):** `money_out += principal`.
> **Loan closure:** `money_in += principalReturned + interestReceived` (interest included).
> **Cash adjustment positive:** `money_in += amount`. **Negative:** `money_out += amount`.

This single use case is the **only** code path that mutates cash, guaranteeing the spec's "Cash is king" and the margin-vs-interest rules cannot be violated by scattered writes.

### 7.5 Repositories to implement

`SaleRepository`, `PurchaseRepository`, `ExpenseRepository`, `CustomerLoanRepository`, `ShopkeeperLoanRepository`, `LoanPaymentRepository`, `GoldRateRepository`, `BajusRepository`, `DailyLedgerRepository`, `CashAdjustmentRepository`, `SearchRepository`, `BackupRepository`, plus config repositories: `JewelleryItemRepository`, `ExpenseCategoryRepository`, `BagSettingsRepository`, `StatusColorRepository`, `BusinessRulesRepository`, `ShopInformationRepository`, `SettingsRepository`, `AuditLogRepository`.

---

## 8. Database Versioning Strategy

```kotlin
@Database(
    version = 1,
    entities = [
        DailyLedgerEntity::class,
        SaleEntity::class, PurchaseEntity::class, ExpenseEntity::class,
        CustomerLoanEntity::class, ShopkeeperLoanEntity::class,
        LoanPaymentEntity::class, GoldItemEntity::class,
        GoldRateHistoryEntity::class, BajusRateEntity::class,
        JewelleryItemEntity::class, ExpenseCategoryEntity::class,
        BagSettingsEntity::class, BusinessRulesEntity::class,
        ShopInformationEntity::class, StatusColorEntity::class,
        CashAdjustmentEntity::class, AuditLogEntity::class,
        BackupHistoryEntity::class, ApplicationSettingsEntity::class
    ],
    exportSchema = true
)
abstract class JewelleryDatabase : RoomDatabase() {
    abstract fun dailyLedgerDao(): DailyLedgerDao
    abstract fun salesDao(): SalesDao
    /* ... all DAOs ... */

    companion object {
        const val DB_NAME = "jewellery_ledger.db"
    }
}
```

- **Schema export** (`exportSchema = true`) writes a JSON snapshot per version to `schemas/`. This is committed to version control so migrations are reviewable.
- **`DATABASE_VERSION`** is a single constant. Bumping it requires a matching `Migration`.
- **WAL mode** enabled (`journalMode = WRITE_AHEAD_LOGGING`) for concurrent reader/writer performance.
- **Foreign keys ON** via `SupportSQLiteOpenHelper.Callback.onOpen { db.execSQL("PRAGMA foreign_keys=ON") }`.

---

## 9. Migration Strategy

> Spec: *"Never rename database tables without migration. Never rename fields without migration."*

### 9.1 Migration objects

```kotlin
val MIGRATION_1_2 = object : Migration(1, 2) {
    override fun migrate(db: SupportSQLiteDatabase) {
        // Example: add a column with a default
        db.execSQL("ALTER TABLE sales ADD COLUMN discount INTEGER NOT NULL DEFAULT 0")
        // Recreate any affected indexes
        db.execSQL("DROP INDEX IF EXISTS idx_sales_date")
        db.execSQL("CREATE INDEX IF NOT EXISTS idx_sales_date ON sales(sale_date, is_deleted)")
    }
}

Room.databaseBuilder(context, JewelleryDatabase::class, DB_NAME)
    .addMigrations(MIGRATION_1_2 /*, MIGRATION_2_3, ... */)
    .fallbackToDestructiveMigrationOnDowngrade(false) // never silently destroy user data
    .build()
```

### 9.2 Migration rules (spec-enforced)
- Every schema change (add column, rename, add index, change constraint) ships with a tested `Migration`.
- **Renames** use the `ALTER TABLE ... RENAME` / Room's `@RenameColumn` / `@RenameTable` auto-migration annotations where possible.
- **Add column** with `NOT NULL` always includes a `DEFAULT`.
- **Index additions** run via `CREATE INDEX IF NOT EXISTS`.
- **Business rules are never changed silently** — any rule-affecting migration is documented in the Business Rules Guide and version-controlled schema JSON.
- **Pre-restore backup** (spec) ensures a failed migration can be rolled back from `Backup_...` files.

### 9.3 Auto-migration (Room 2.4+)
Prefer `@AutoMigration` for additive changes; reserve manual `Migration` for data backfills (e.g., computing a denormalized column).

---

## 10. Index Optimization

Per the spec's "Use indexed columns" and "100,000+ records" requirements:

| Table | Index | Purpose |
|---|---|---|
| `daily_ledger` | UNIQUE(`business_date`) | One row per day; fast lookup |
| `sales` / `purchases` | (`*_date`, `is_deleted`) | Default paged lists (most-recent-first) |
| `sales` / `purchases` | (`item_type_id`, `purity_code`) | Filter by item + purity |
| `sales` / `purchases` | `weight_grams`, `*_price` | Range searches |
| `*_loans` | `loan_number` | Exact/`LIKE` search |
| `*_loans` | `customer_name` / `shop_name`, `phone` | Name/phone search |
| `*_loans` | `bag_id`, `status` | Locker view + status filters |
| `*_loans` | (`purity_code`, `combined_weight_grams`) | Purity+weight search |
| `loan_payments` | (`loan_type`, `loan_id`) | Payment history join |
| `gold_rate_history` | `effective_at`, `is_current` | Current-rate lookup, history scroll |
| `audit_log` | (`table_name`, `record_id`), `created_at` | Per-record history |
| `jewellery_items` / `expense_categories` | (`is_enabled`, `sort_order`) | Active ordered list |
| `bag_settings` | (`scope`, `is_active`, `sort_order`) | Scope-specific active bags |

**Practices:**
- All foreign keys are indexed (Room creates these automatically when declared in `@Entity(foreignKeys=...)`).
- Composite indexes ordered by **selectivity** (most-filtering column first).
- `EXPLAIN QUERY PLAN` is run on every paginated query during profiling to confirm index usage; full scans are treated as bugs.

---

## 11. Search Optimization

### 11.1 Index-backed filtering
- Every filterable column in the spec's Search section has a dedicated index (see §10).
- Paginated queries use `LIMIT/OFFSET` (or keyset pagination on `*_date` for deep pages) to keep large datasets fast.

### 11.2 Global search
- `GlobalSearchDao.globalSearch()` uses a single `UNION ALL` across transaction tables, returning a typed `SearchResultRow` (`kind`, `id`, `date`, `title`, `amount`, `color`). This avoids N separate queries and lets the UI render grouped results in one pass.
- `LIKE '%' || :q || '%'` is used for substring matches on indexed identifier columns (`loan_number`, `*_number`). For free-text on `notes`/`customer_name`, the same `LIKE` is acceptable at the spec's scale; FTS can be introduced later without schema breakage (see §13).

### 11.3 Edge cases (spec)
Handled by the same queries: empty database (returns empty list), duplicate loan number (blocked at insert via `isNumberTaken` check + partial unique intent), deleted bag/item/category (referenced records remain; FK RESTRICT prevents hard delete of in-use lookups), zero interest/margin (CHECK allows `>= 0`), very long names/large weights (`TEXT`/`REAL` handle them; UI truncates display).

### 11.4 Future: FTS4
If free-text search on notes/customer names grows beyond the spec's performance envelope, add an `FTS4` virtual table mirroring searchable columns without touching the transactional schema — purely additive migration.

---

## 12. Backup Strategy

### 12.1 What is backed up
The **entire SQLite file** plus BLOBs of `logo_uri`-referenced files. Because all business data lives in Room, a file-level backup is complete and consistent. *(Spec: Backup, Automatic Local Backup.)*

### 12.2 Schedule
- **Automatic daily** via `WorkManager` (one execution per day, constraints: device idle, battery not low).
- **Manual "Backup Now"** button on the Backup screen.
- **Pre-restore automatic backup** — always created before any restore, so the user can roll back. *(Spec: Data Safety.)*

### 12.3 Filename & location
- Pattern: `Backup_YYYY-MM-DD_HH-MM` (+ `.db` / encrypted extension). *(Spec.)*
- Stored in the **application backup folder** (app-specific external storage), survivable across app updates.

### 12.4 Retention
Configurable: `keep_7`, `keep_30`, `keep_90`, `keep_all`. The `WorkManager` retention worker:
1. Lists `backup_history` rows of type `automatic`/`manual`.
2. Deletes oldest beyond policy, removes file + row.
3. Never deletes `pre_restore` backups automatically (kept for safety; user may delete manually).

### 12.5 Restore
- UI lists backups with date, time, size, Restore and Delete buttons; **confirms before restoring**. *(Spec.)*
- Flow: create `pre_restore` backup → close DB → replace file → reopen → run any pending migrations → verify schema version.

### 12.6 Integrity
- Backups are integrity-checked (`PRAGMA integrity_check`) before being listed as restorable.
- **Corrupted backup handling** (spec): corrupt files are shown as unavailable with an error state; restore is blocked; user can delete them.

### 12.7 Encrypted backups (future-ready)
Version 1.0 stores backups in app-private storage with standard Android sandboxing. The schema and DAOs are designed so a future `BackupCipher` wrapper (SQLCipher + AES file encryption) can be inserted behind `BackupRepository` without schema changes. *(Spec: Encrypted Backups — future.)*

### 12.8 Settings import/export
`ApplicationSettings`, `BusinessRules`, `jewellery_items`, `expense_categories`, `bag_settings`, `status_colors` are exported as a JSON bundle (spec) and importable on another device without touching transactional data.

---

## 13. Future Cloud Sync Considerations

The schema is designed so cloud sync can be added **without rewriting** the project (spec: Future Ready). All decisions below are **forward-compatible**; none change Version 1.0 business behavior.

### 13.1 Surrogate + natural keys
- Every table has a stable `Long` PK for local performance **and** is ready for a future `server_id`/`uuid` column (additive migration). `loan_number`, `sale_number`, etc. remain the natural keys.

### 13.2 Created/updated timestamps
- `created_at`/`updated_at` (epoch ms) on every row enable **last-write-wins** conflict resolution and incremental sync cursors.

### 13.3 Soft delete already in place
- `is_deleted` + `deleted_at` mean deletions are **replicated as tombstones**, not destructive — essential for sync correctness.

### 13.4 Append-only audit & rate history
- `audit_log`, `gold_rate_history`, `bajus_rates`, `backup_history` are append-only, giving a natural event log for sync deltas.

### 13.5 Polymorphic loan payments
- `loan_payments` uses `(loan_type, loan_id)` rather than two FK columns. If a strict relational model is later preferred for a server backend, this can be normalized via an additive migration that adds nullable `customer_loan_id` / `shopkeeper_loan_id` columns — no rewrite, no data loss.

### 13.6 Snapshot-on-transaction (historical immutability)
- Transactions already store `rate_snapshot_id` + `manual_rate_per_gram`, and settings are singletons whose effective values are captured per transaction. This means sync can stream rate/setting changes freely without ever altering historical rows — the spec's core immutability rule holds under sync.

### 13.7 Sync-ready extension points
- `actor` column in `audit_log` is reserved for future multi-user attribution.
- Singleton tables (`business_rules`, `shop_information`, `application_settings`, `status_colors`) are trivially mergeable as a config document.
- A future `sync_state` table (device id, last-sync cursor) can be added without touching business tables.

### 13.8 Encryption
- `SQLCipher` integration point: swap `SupportFactory` in the DB builder. Schema is unaffected. Encrypted backups plug in behind `BackupRepository`.

---

### Appendix: Spec-to-Table Traceability

| Spec section | Tables |
|---|---|
| Daily Cash Book | `daily_ledger`, `cash_adjustments` |
| Sales / Reference Margin | `sales` (margin stored, excluded from cash) |
| Purchases | `purchases` |
| Expenses | `expenses`, `expense_categories` |
| Customer Loans | `customer_loans`, `gold_items`, `loan_payments` |
| Shopkeeper Loans | `shopkeeper_loans`, `gold_items`, `loan_payments` |
| Loan Closure (principal+interest Money In) | `loan_payments` |
| Bag Management (internal only) | `bag_settings` |
| Pledged Gold (not inventory) | `*_loans.gold_status`, `gold_items` |
| 30-day month / ignore start date | `loan_payments.duration_months/duration_days` (computed in `LoanCalculator`) |
| Gold Rate System | `gold_rate_history`, `bajus_rates`, transaction snapshot columns |
| Historical immutability | snapshot columns on `sales`/`purchases`/`*_loans`/`loan_payments` |
| Reports | derived from transaction tables (no report tables) |
| Search | indexed columns + `GlobalSearchDao` UNION |
| Settings / Business Rules | `application_settings`, `business_rules`, `shop_information`, `status_colors`, lookups |
| Backup | `backup_history` (file metadata) |
| Audit / Recycle Bin (30 days) | `audit_log` (append-only) + `is_deleted`/`deleted_at` on transactional tables |

---

*End of Database Design. All tables, fields, constraints, and rules derive from `MASTER_PROMPT.md`. Business Rules > Architecture > UI.*
