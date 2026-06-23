# Software Development Roadmap — Jewellery Ledger Android App

**Platform:** Android (Native Kotlin, Jetpack Compose, Material Design 3)
**Version Target:** 1.0 (Production)
**Source of Truth:** `MASTER_PROMPT.md`
**Estimate Basis:** 1 full-time Android engineer-equivalent; phased delivery; estimates are planning guidance, not commitments.

> This roadmap operationalizes the **Development Order** and **Completion Criteria** defined in Section 10 of the Master Prompt. No features or business rules are invented. Where a conflict exists, **Business Rules > Architecture > UI**.

---

## Table of Contents

- [How to Read This Roadmap](#how-to-read-this-roadmap)
- [Phase 1 — Project Setup](#phase-1--project-setup)
- [Phase 2 — Architecture](#phase-2--architecture)
- [Phase 3 — Database](#phase-3--database)
- [Phase 4 — Theme & Design System](#phase-4--theme--design-system)
- [Phase 5 — Navigation](#phase-5--navigation)
- [Phase 6 — Dashboard](#phase-6--dashboard)
- [Phase 7 — Daily Ledger](#phase-7--daily-ledger)
- [Phase 8 — Sales](#phase-8--sales)
- [Phase 9 — Purchases](#phase-9--purchases)
- [Phase 10 — Expenses](#phase-10--expenses)
- [Phase 11 — Customer Loans](#phase-11--customer-loans)
- [Phase 12 — Shopkeeper Loans](#phase-12--shopkeeper-loans)
- [Phase 13 — Gold Rate Center](#phase-13--gold-rate-center)
- [Phase 14 — Reports](#phase-14--reports)
- [Phase 15 — Search](#phase-15--search)
- [Phase 16 — Settings](#phase-16--settings)
- [Phase 17 — Backup & Restore](#phase-17--backup--restore)
- [Phase 18 — Testing](#phase-18--testing)
- [Phase 19 — Optimization](#phase-19--optimization)
- [Phase 20 — Production Release](#phase-20--production-release)
- [Milestones](#milestones)
- [Sprint Plan](#sprint-plan)
- [Task Breakdown](#task-breakdown)
- [Suggested Git Branch Strategy](#suggested-git-branch-strategy)
- [Release Checklist](#release-checklist)
- [Post-Launch Roadmap](#post-launch-roadmap)

---

## How to Read This Roadmap

Each phase lists **Goal · Description · Features · Deliverables · Estimated Complexity · Risks · Dependencies · Testing Checklist**, plus an estimated duration.

**Complexity key:** 🟢 Low · 🟡 Medium · 🟠 High · 🔴 Critical-High

**Duration units:** "w" = working week (1 FTE-engineer equivalent).

**Acceptance spine (applies to every phase):** the spec's absolute rules — *Sale Reference Margin never increases cash; Loan Interest always increases cash; 30-day month & ignore-start-date for interest; historical data is immutable; cash is king; no double-entry accounting; offline-first; configurable business rules.*

---

## Phase 1 — Project Setup

- **Goal:** Stand up a buildable Android skeleton with all required technologies wired end-to-end.
- **Description:** Per spec Section 10 (PHASE 1) and Section 7 (Architecture), initialize the Gradle project, enable Kotlin + Compose + Material 3, and integrate Hilt, Room, Navigation Compose, WorkManager, and DataStore. Establish CI, code style (Kotlin Coding Conventions), and tooling.
- **Features:** Empty app that compiles, launches, and shows a placeholder Compose screen; Hilt application class; DataStore wired; baseline ProGuard/R8 config; lint + detekt/ktlint in CI.
- **Deliverables:** Buildable `app/` module; `libs.versions.toml` version catalog; CI pipeline (build + test + lint); README skeleton; `.gitignore`, branching convention.
- **Estimated Complexity:** 🟢 Low
- **Risks:** Dependency version conflicts; Compose/AGP/ Kotlin matrix mismatch; Windows-path tooling quirks (this project lives on Windows).
- **Dependencies:** None (entry point).
- **Testing Checklist:** ☐ Clean build from CLI ☐ Debug APK installs & launches ☐ Hilt graph builds ☐ DataStore read/write smoke test ☐ CI green on a trivial unit test.
- **Duration:** ~1.0w

---

## Phase 2 — Architecture

- **Goal:** Establish the MVVM + Repository + Use Case (domain) layered skeleton with DI, coroutines/Flow, and base error/state handling.
- **Description:** Per spec Section 7, create package structure (`ui/theme/components/screens`, `domain/usecase/repository/model`, `data/repository/database/dao/entity/mapper`, `di`, `utils`, `navigation`). Define base `UiState` (Loading/Empty/Error/Retry — spec: Error Handling), `Result` wrappers, and a single-threading policy (never block main thread).
- **Features:** Layer scaffolding; Hilt modules; base `ViewModel`; `StateFlow` conventions; a generic CRUD use-case pattern; logging util; `Clock` abstraction (testability).
- **Deliverables:** Package tree matching the spec; DI modules; base classes; architecture overview doc snippet.
- **Estimated Complexity:** 🟡 Medium
- **Risks:** Over-engineering the domain layer; leaky abstractions between data/domain/ui.
- **Dependencies:** Phase 1.
- **Testing Checklist:** ☐ DI compiles & resolves ☐ Sample use case emits Loading→Content ☐ Main-thread blocking detector clean ☐ Packages match spec structure.
- **Duration:** ~1.0w

---

## Phase 3 — Database

- **Goal:** Production-ready Room database implementing the full schema with soft delete, audit, immutability, and indexing for 100k+ records.
- **Description:** Per spec Section 7 (Database) and the `DATABASE.md` design: all tables (DailyLedger, Sales, Purchases, Expenses, CustomerLoans, ShopkeeperLoans, LoanPayments, GoldItems, GoldRateHistory, BajusRates, BusinessRules, JewelleryItems, ExpenseCategories, BagSettings, StatusColors, ShopInformation, AuditLogs, Backups, Settings, CashAdjustments). Every table has PK + created/updated + soft delete + unique constraints. Foreign keys ON. WAL mode. `exportSchema = true`.
- **Features:** All entities, DAOs (Flow/suspend, soft-delete-aware), migration framework, seed data (default items, categories, A–Z bags, status colors, singletons), `GlobalSearchDao` UNION (stub), integrity-check helpers.
- **Deliverables:** Room database class v1; schema JSON v1 committed; seed/DAO unit tests; Database Guide doc.
- **Estimated Complexity:** 🔴 Critical-High (foundation for every business rule)
- **Risks:** Schema mistakes propagate everywhere; FK/RESTRICT choices affecting UX; migration complexity later.
- **Dependencies:** Phase 2.
- **Testing Checklist:** ☐ All entities compile ☐ FK constraints enforced ☐ Soft delete excludes from default queries ☐ Seed inserts defaults ☐ `PRAGMA foreign_keys=ON` & integrity_check pass ☐ Indexed query plans confirmed via EXPLAIN.
- **Duration:** ~2.0w

---

## Phase 4 — Theme & Design System

- **Goal:** Material Design 3 theming (Light/Dark/System), solid colors only, typography, spacing, and the shared component library.
- **Description:** Per spec Sections 1 (Material Design) & 8 (Design System): no gradients, no glassmorphism, rounded cards, large touch targets, accessible typography, English + Bangla string resources, Bangladeshi number formatting util. Build the component library (CashHeroCard, SummaryCard, TransactionRow, StatusChip, MoneyField, WeightField, PuritySelector, EmptyState, ErrorState, SkeletonLoader, StickyActionBar, etc.).
- **Features:** M3 color scheme (Light/Dark); type scale; spacing tokens; reusable components; `DecimalFormat` for Bangladeshi grouping; weight formatter (`XX.XX g`); en/bn `strings.xml`.
- **Deliverables:** Theme module; component library; formatter utils; component previews (Compose Preview, both themes, both languages).
- **Estimated Complexity:** 🟡 Medium
- **Risks:** Bangla text expansion breaking layouts; color contrast failures in dark mode; status-color overrides conflicting with theme.
- **Dependencies:** Phase 1.
- **Testing Checklist:** ☐ Light/Dark/System toggle works ☐ No gradients/glassmorphism ☐ Bangla strings render without truncation ☐ Number format = 1,00,000 ☐ Contrast AA on key surfaces.
- **Duration:** ~1.5w

---

## Phase 5 — Navigation

- **Goal:** Navigation Compose graph with the Bottom Nav (Dashboard, Daily Ledger, Loans, Reports, Settings), FAB Quick-Add, and deep-linkable destinations.
- **Description:** Per spec Section 8 (Primary Navigation). 5-tab NavigationBar; FAB → Quick Add bottom sheet (Sale/Purchase/Customer Loan/Shopkeeper Loan/Expense); type-safe routes; back-stack rules (forms return to origin; dirty forms confirm discard); remember "last open screen" (Preferences).
- **Features:** NavGraph; Bottom Nav; FAB + Quick Add sheet; route constants; deep-link scaffolding (future notifications/QR).
- **Deliverables:** Navigation module; working tab switching; Quick Add sheet.
- **Estimated Complexity:** 🟢 Low–🟡 Medium
- **Risks:** State loss on tab switches; nested nav (Loans tabs) complexity.
- **Dependencies:** Phases 2, 4.
- **Testing Checklist:** ☐ All 5 tabs reachable ☐ FAB opens Quick Add ☐ Back behavior correct ☐ "Last open screen" restored ☐ No broken navigation (spec quality checklist).
- **Duration:** ~1.0w

---

## Phase 6 — Dashboard

- **Goal:** Instant-opening home screen (<500 ms) showing the full daily snapshot and Quick Actions.
- **Description:** Per spec Section 5 (Dashboard) & Section 8 (Home Dashboard): Opening/Closing Cash hero, Today's Sales/Purchases/Expenses, Reference Margin Today, Loan Interest Today, Outstanding/Overdue Loans, Gold Rate card (Shop + BAJUS + Quick Update), Quick Actions, Recent Transactions. **Reference Margin and Loan Interest must display separately** and never be conflated.
- **Features:** Dashboard ViewModel aggregating from repositories; cash hero; summary grid; gold rate card (read-only until Phase 13); quick-action buttons; recent transactions list; empty/loading/error states.
- **Deliverables:** Dashboard screen + ViewModel; aggregation queries.
- **Estimated Complexity:** 🟠 High (depends on many repos not yet built — uses stubs initially, wired progressively)
- **Risks:** Aggregation queries slow at scale; showing margin as cash by mistake.
- **Dependencies:** Phases 3, 4, 5 (and progressively 7–13 as modules land).
- **Testing Checklist:** ☐ Opens <500 ms ☐ Closing Cash = Opening + In − Out ☐ Reference Margin NOT in cash ☐ Loan Interest shown separately ☐ Empty state shown on first run ☐ Quick Actions navigate correctly.
- **Duration:** ~1.5w (initial); revisited as modules ship.

---

## Phase 7 — Daily Ledger

- **Goal:** Per-day ledger page mirroring the paper notebook, with Opening/Closing Cash, Money In/Out, daily summary, and chronological transactions.
- **Description:** Per spec Section 2 (Daily Cash Book). Today's Opening Cash defaults to yesterday's Closing Cash; manual adjustment allowed with a reason (audit-logged). Closing Cash recomputed after every transaction. Daily summary fields (counts, loans given/closed, interest earned, reference margin earned). Transaction cards show time, type, description, amount, cash impact, notes, status color.
- **Features:** DailyLedger ViewModel; date selector; day summary card; transaction feed (union across types); "Adjust Opening Cash" sheet; Cash Calculator use case (the **single** code path mutating cash).
- **Deliverables:** Daily Ledger screen; `CashCalculator` use case (governs margin-vs-interest rules); audit integration.
- **Estimated Complexity:** 🔴 Critical-High (the heart of the app; every later module writes through here)
- **Risks:** Cash drift from incorrect aggregation; opening-cash adjustment logic errors.
- **Dependencies:** Phase 3 (schema), 4, 5.
- **Testing Checklist:** ☐ Opening = yesterday's Closing by default ☐ Manual adjustment requires reason + audit ☐ Closing = Opening + In − Out after each tx ☐ Daily summary fields accurate ☐ Chronological order ☐ Status colors applied.
- **Duration:** ~2.0w

---

## Phase 8 — Sales

- **Goal:** Full Sales CRUD with the **Reference Margin rule** enforced (margin stored but never added to cash; cash increases by Sale Price only).
- **Description:** Per spec Section 3 (Sales Module, Sales Business Rule). Sale Number auto (editable, unique), date/time, purity (Karat/Numeric/Deshi), item type (from Settings), weight (grams), Sale Price, Reference Margin, optional Making Charge (only if enabled), rate source (Latest/Historical/Manual — frozen on save), notes. Edit/Delete (→ Recycle Bin)/Restore/History. Cash impact = Sale Price only.
- **Features:** Add/Edit Sale forms; SaleRepository; rate snapshot on save; pagination + filters; CSV/PDF/PNG export stubs; recycle bin + audit.
- **Deliverables:** Sales screen(s) + ViewModel + repository + tests.
- **Estimated Complexity:** 🟠 High
- **Risks:** Margin accidentally flowing into cash; making-charge visibility logic.
- **Dependencies:** Phases 3, 4, 7 (cash writes), 16 (items/settings).
- **Testing Checklist:** ☐ Cash increases by Sale Price only ☐ Reference Margin stored but excluded from cash ☐ Duplicate Sale Number blocked ☐ Making Charge hidden when disabled ☐ Rate snapshot frozen ☐ Edit/Delete/Restore/History work ☐ Search by date/weight/purity/item/number/price.
- **Duration:** ~1.5w

---

## Phase 9 — Purchases

- **Goal:** Purchase CRUD; total price only (never per-gram/bhori); reduces cash.
- **Description:** Per spec Section 3 (Purchases). Purchase Number, date/time, purity, item, weight, **total** Purchase Price, rate source, notes. Reduces cash; updates ledger & reports.
- **Features:** Add/Edit Purchase forms; PurchaseRepository; pagination; export stubs; recycle bin + audit.
- **Deliverables:** Purchase screen(s) + ViewModel + repository + tests.
- **Estimated Complexity:** 🟡 Medium (reuses Sales patterns)
- **Risks:** Accidental per-gram entry UI; cash sign errors.
- **Dependencies:** Phases 3, 4, 7, 16.
- **Testing Checklist:** ☐ Cash decreases by total purchase price ☐ No per-gram/per-bhori entry ☐ Duplicate Purchase Number blocked ☐ CRUD/Restore/History work ☐ Search works.
- **Duration:** ~1.0w

---

## Phase 10 — Expenses

- **Goal:** Expense CRUD with configurable categories; reduces Closing Cash.
- **Description:** Per spec Section 3 (Expenses). Expense Number, date/time, category (from Settings), amount, notes. CRUD + Recycle Bin + History + reports.
- **Features:** Add/Edit Expense forms; ExpenseRepository; category integration; pagination; export stubs.
- **Deliverables:** Expense screen(s) + ViewModel + repository + tests.
- **Estimated Complexity:** 🟢 Low–🟡 Medium
- **Risks:** Disabled-category handling for historical expenses.
- **Dependencies:** Phases 3, 4, 7, 16.
- **Testing Checklist:** ☐ Cash decreases by amount ☐ Category required ☐ Disabled categories hidden in form but historical intact ☐ CRUD/Restore/History work.
- **Duration:** ~1.0w

---

## Phase 11 — Customer Loans

- **Goal:** Customer Loan lifecycle: create (with multiple gold items + combined weight), search, Locker View, **Close Loan** (30-day-month interest, principal + interest as Money In), and **bag-label-free receipts**.
- **Description:** Per spec Section 4 (Loan Management, Customer Loan, Interest Calculation, Close Loan, Loan Receipt). Loan Number auto (L0001…), party details, **Customer Active Bags only**, gold item list, combined weight, principal, monthly rate, duration presets, due date, status (Active/Closed/Overdue), gold status (In Locker/Returned). **Interest = simple interest, 30-day month, ignore start date** (verified against spec example: 28/04/2025→03/12/2025 = 7 months 5 days). Overdue stays active & keeps accruing.
- **Features:** New/Edit Loan form (multi-item editor, scope-specific bags); LoanDetails; Locker View; Close Loan screen (duration/interest/principal/total/manual adjustment); Receipt generator (PDF/PNG/Share) **without bag label**; repositories; search; reports hooks.
- **Deliverables:** Loan module (customer) + `LoanCalculator` use case + receipt rendering + tests.
- **Estimated Complexity:** 🔴 Critical-High
- **Risks:** Interest math drift from calendar months; bag label leaking onto receipts; closure cash wiring.
- **Dependencies:** Phases 3, 4, 7, 16; Phase 13 for rate snapshot (can stub initially).
- **Testing Checklist:** ☐ Only Customer Active Bags selectable ☐ Interest uses 30-day month + ignore start date (spec example passes) ☐ Overdue stays active, interest accrues ☐ Close Loan adds principal + interest as Money In (interest separate) ☐ Gold → Returned on close ☐ Receipt excludes bag label & includes all required fields ☐ Unique Loan Number ☐ CRUD/Restore/History work.
- **Duration:** ~2.5w

---

## Phase 12 — Shopkeeper Loans

- **Goal:** Shopkeeper Loans: same functionality, **separate active bag list, separate reports, separate statistics**.
- **Description:** Per spec Section 4 (Shopkeeper Loan). Mirror of Customer Loans with Shopkeeper Active Bags; separate tabs in the Loans list; isolated reporting.
- **Features:** Reuse loan components parameterized by scope; Shopkeeper Active Bags; separate stats headers; reports isolation.
- **Deliverables:** Shopkeeper loan variant + tests.
- **Estimated Complexity:** 🟡 Medium (leveraging Phase 11)
- **Risks:** Accidental cross-contamination of bags/reports between scopes.
- **Dependencies:** Phase 11.
- **Testing Checklist:** ☐ Only Shopkeeper Active Bags selectable ☐ Reports/stats separate from Customer ☐ Close Loan & receipt rules identical ☐ Loan list tabs separate.
- **Duration:** ~1.0w

---

## Phase 13 — Gold Rate Center

- **Goal:** Dual Gold Rate system: **Shop Rate (primary, for calculations)** and **BAJUS (reference only)**; append-only history; rate snapshot per transaction (historical immutability).
- **Description:** Per spec Section 5. Shop Rate fields (Customer Buy Rate, Jewellery Selling Rate, Default Margin, Last Updated, Updated By, notes); entry as Per-Bhori or Per-Gram with auto-conversion (**1 Bhori = 11.664 g**), storing both. Append-only history (never overwrite). Each Sale/Purchase/Loan selects Latest/Historical/Manual rate, frozen on save. BAJUS display (22K/21K/18K/Traditional) reference-only + "Copy BAJUS → Shop Rate".
- **Features:** Gold Rate screen; conversion use case; history list; Copy-BAJUS flow; rate-snapshot wiring into Sales/Purchases/Loans; dashboard card live.
- **Deliverables:** Gold Rate module + conversion/history use cases + tests.
- **Estimated Complexity:** 🟠 High
- **Risks:** Historical transactions re-evaluated when current rate changes (must never happen); BAJUS used for calc without explicit copy.
- **Dependencies:** Phases 3, 8–12 (snapshot wiring).
- **Testing Checklist:** ☐ Bhori↔Gram conversion exact (11.664) ☐ History append-only ☐ Rate snapshot frozen on transactions ☐ Changing current rate does NOT change historical tx ☐ BAJUS not used for calc until copied ☐ Dashboard card updates.
- **Duration:** ~1.5w

---

## Phase 14 — Reports

- **Goal:** Daily/Monthly/Yearly reports for all modules with filters and PDF/PNG/CSV export via Share Sheet.
- **Description:** Per spec Section 5 (Reports, Yearly Report, Report Filters, Export). Reports: Sales, Purchases, Expenses, Customer Loans, Shopkeeper Loans, Outstanding, Closed, Overdue, Cash, Reference Margin, Loan Interest, Gold Rate History. Filters: date/range/month/year/loan type/tx type/bag/customer/shopkeeper/purity/item. Yearly report = all 16 spec fields.
- **Features:** Reports hub; period selector; module cards; filter sheet; aggregation queries; export generators (PDF/PNG/CSV).
- **Deliverables:** Reports module + export utilities + tests.
- **Estimated Complexity:** 🟠 High
- **Risks:** Aggregation perf at 100k+; export fidelity; margin-vs-interest report separation.
- **Dependencies:** Phases 7–13.
- **Testing Checklist:** ☐ All report types present ☐ Yearly report has all 16 fields ☐ Filters apply correctly ☐ Reports match ledger totals ☐ PDF/PNG/CSV valid & shareable ☐ Reference Margin & Loan Interest reported separately.
- **Duration:** ~2.0w

---

## Phase 15 — Search

- **Goal:** Single global search across all transaction types, fast at 100k+ records, with grouped results and quick actions.
- **Description:** Per spec Section 5 (Global Search, Search Results, Performance). Single search bar; filters (date, range, loan number, customer/shopkeeper, phone, purity, bag, item, sale/purchase number, expense category, weight, status, tx type); results grouped by category with Open/Edit/Share.
- **Features:** Search screen; `GlobalSearchDao` UNION query; debounced input; indexed filters; result grouping; quick actions.
- **Deliverables:** Search module + perf-tested queries + tests.
- **Estimated Complexity:** 🟠 High
- **Risks:** LIKE-substring perf; result grouping correctness.
- **Dependencies:** Phases 3, 8–13.
- **Testing Checklist:** ☐ All spec fields searchable ☐ Results grouped by category ☐ Quick actions work ☐ Fast at 100k+ records ☐ Empty/no-results states shown.
- **Duration:** ~1.5w

---

## Phase 16 — Settings

- **Goal:** Fully configurable business rules & lookups — no hardcoded business values; changes affect future transactions only (historical immutability).
- **Description:** Per spec Section 6. General (language switch without restart, theme, currency, number/date/time formats), Business Rules (interest rules locked-on per spec, loan period presets, default margin, making charge toggle default Disabled, gold rate defaults, default language/currency), Jewellery Items, Expense Categories, Bag Management (separate Customer/Shopkeeper active lists), Status Colors (with preview, apply immediately), Shop Information (only populated fields downstream), Import/Export settings. All changes audit-logged.
- **Features:** Settings hub + all sub-screens; reorderable lists; color picker; settings import/export; audit logging.
- **Deliverables:** Settings module + tests.
- **Estimated Complexity:** 🟠 High
- **Risks:** Settings changes accidentally mutating historical records; language switch requiring restart.
- **Dependencies:** Phases 3, 4 (and most modules reference its lookups).
- **Testing Checklist:** ☐ Language switches without restart & data intact ☐ Theme applies immediately ☐ Status colors preview + apply immediately ☐ Bag lists separate per scope ☐ Making Charge default Disabled ☐ Settings changes audit-logged ☐ Historical records unchanged after setting changes.
- **Duration:** ~2.0w

---

## Phase 17 — Backup & Restore

- **Goal:** Reliable automatic daily local backup, manual backup, restore (with pre-restore auto-backup), retention, and corrupted-backup handling.
- **Description:** Per spec Section 6 (Backup, Retention, Restore, Data Safety). WorkManager daily backup; filename `Backup_YYYY-MM-DD_HH-MM`; retention (Keep 7/30/90/All); restore list (date/time/size + Restore/Delete); confirm before restore; **always auto-backup before restore**; integrity-check & corrupted-backup handling.
- **Features:** BackupRepository; WorkManager worker; restore flow; retention worker; integrity checks.
- **Deliverables:** Backup module + WorkManager integration + tests.
- **Estimated Complexity:** 🟠 High
- **Risks:** File I/O failures; restore corrupting live DB; large-file performance.
- **Dependencies:** Phase 3.
- **Testing Checklist:** ☐ Automatic daily backup creates correct filename ☐ Retention purges old ☐ Restore confirms + auto pre-restore backup ☐ Never overwrites without confirmation ☐ Corrupted backup flagged & restore blocked ☐ Large backup files handled.
- **Duration:** ~1.5w

---

## Phase 18 — Testing

- **Goal:** Comprehensive test coverage matching spec Section 9, with all business-rule validations passing.
- **Description:** Per spec Section 9 (Testing) & Section 7 (Testing). Unit, UI (Compose), repository, database, business-logic, **loan calculation**, **cash calculation**, backup, and search tests. Edge cases: empty DB, duplicate loan number, large money, zero interest/margin, long names, large weights, deleted bag/item/category, invalid dates.
- **Features:** Loan interest test suite (30-day month, ignore start date, partial/exact months, multi-year, varied rates/principals — including the spec example); cash-calculation suite asserting margin-excluded / interest-included; CRUD suites; recycle-bin 30-day purge; backup/restore; search perf.
- **Deliverables:** Full test suites; coverage report; edge-case matrix.
- **Estimated Complexity:** 🟠 High
- **Risks:** Undertesting the two critical cash rules; flaky UI tests.
- **Dependencies:** Phases 6–17.
- **Testing Checklist:** ☐ All spec test categories green ☐ Spec interest example passes ☐ Cash rules pass (margin out, interest in) ☐ Edge cases pass ☐ Recycle Bin 30-day purge verified.
- **Duration:** ~2.0w

---

## Phase 19 — Optimization

- **Goal:** Hit performance goals: cold start <2s, Dashboard <500 ms, instant search, 60 FPS scrolling, 100k+ record DB.
- **Description:** Per spec Section 7 (Performance) & Section 10 (Performance Goals). Profile and fix: query plans (EXPLAIN), pagination, keyset scrolling, image optimization (Coil), main-thread blocking, Compose recomposition, WorkManager scheduling, startup.
- **Features:** Perf benchmarks; index tuning; lazy column keys; baseline profiles; memory/DB profiling.
- **Deliverables:** Perf report; optimized queries; baseline profile.
- **Estimated Complexity:** 🟠 High
- **Risks:** Premature optimization; regressions during tuning.
- **Dependencies:** Phase 18 (tests as safety net).
- **Testing Checklist:** ☐ Cold start <2s ☐ Dashboard <500 ms ☐ Search instant ☐ 60 FPS scrolling ☐ 100k+ records load smoothly ☐ No main-thread DB I/O.
- **Duration:** ~1.5w

---

## Phase 20 — Production Release

- **Goal:** Ship a stable, signed, store-ready 1.0 that meets every Completion Criterion and Acceptance Criterion.
- **Description:** Per spec Section 10 (Completion Criteria) & Section 9 (Acceptance Criteria, Quality Checklist, Final QA Rule). Final QA pass, store assets, signing, versioning, release notes, crash reporting, and the "behaves like a digital Bangladeshi jewellery ledger, not generic finance" verification.
- **Features:** Signed release build; store listing; ProGuard/R8 finalized; crash/analytics hooks (privacy-respecting, offline-first); release notes.
- **Deliverables:** Production APK/AAB; store listing; release notes; post-launch monitoring plan.
- **Estimated Complexity:** 🟡 Medium
- **Risks:** Last-minute store-policy issues; signing/environment errors on Windows.
- **Dependencies:** Phases 18, 19.
- **Testing Checklist:** ☐ All Completion Criteria met ☐ All Acceptance Criteria green ☐ No crashes/placeholder buttons/fake data ☐ Offline mode verified ☐ EN + BN verified ☐ Light + Dark verified ☐ Material 3 verified.
- **Duration:** ~1.0w

---

## Milestones

| # | Milestone | Phase gate | Cumulative effort |
|---|---|---|---|
| **M1** | Buildable skeleton + architecture | Phases 1–2 | ~2.0w |
| **M2** | Database + design system + navigation | Phases 3–5 | ~6.5w |
| **M3** | Dashboard + Daily Ledger (cash core live) | Phases 6–7 | ~10.0w |
| **M4** | Sales / Purchases / Expenses | Phases 8–10 | ~13.5w |
| **M5** | Loan system (Customer + Shopkeeper) | Phases 11–12 | ~17.0w |
| **M6** | Gold Rate Center | Phase 13 | ~18.5w |
| **M7** | Reports + Search + Settings | Phases 14–16 | ~24.0w |
| **M8** | Backup & Restore | Phase 17 | ~25.5w |
| **M9** | Hardened: tested + optimized | Phases 18–19 | ~29.0w |
| **M10** | **Production Release 1.0** | Phase 20 | **~30.0w** |

> ~30 working weeks (~7 months) at 1 FTE-engineer equivalent; parallelization (2 engineers) typically compresses to ~16–18 weeks since Phases 8–10 and 11–12 have separable streams.

---

## Sprint Plan

**Sprint length:** 2 weeks. **Definition of Done (per task):** compiles, unit-tested, follows spec business rules, reviewed, merged to `develop`.

| Sprint | Window | Focus | Exit criteria |
|---|---|---|---|
| S1 | W1–2 | Phases 1–2: setup + architecture | M1 — buildable skeleton, DI wired |
| S2 | W3–4 | Phase 3 (pt 1): schema + entities + DAOs | Entities compile; seed data |
| S3 | W5–6 | Phase 3 (pt 2) + Phase 4: DB tests + design system | M2-partial: theme + components |
| S4 | W7–8 | Phase 5 + Phase 6 (start): nav + dashboard skeleton | M2 complete; Dashboard shell |
| S5 | W9–10 | Phase 7: Daily Ledger + Cash Calculator | M3 — cash core live & tested |
| S6 | W11–12 | Phases 8–9: Sales + Purchases | Margin-excluded/total-price rules verified |
| S7 | W13–14 | Phase 10 + Phase 11 (start): Expenses + Customer Loans (create/list) | Expenses live; loan creation works |
| S8 | W15–16 | Phase 11 (end) + Phase 12: Close Loan, receipts, Shopkeeper Loans | M5 — full loan system |
| S9 | W17–18 | Phase 13: Gold Rate Center (Shop + BAJUS + history + snapshots) | M6 — immutability verified |
| S10 | W19–20 | Phase 14: Reports + export | Yearly report has all 16 fields |
| S11 | W21–22 | Phase 15 + Phase 16 (start): Search + Settings (general, items, categories) | Search fast at scale |
| S12 | W23–24 | Phase 16 (end): Bags, Status Colors, Shop Info, Import/Export | M7 — settings complete |
| S13 | W25–26 | Phase 17: Backup & Restore + WorkManager | M8 — backup/restore reliable |
| S14 | W27–28 | Phase 18: full test suite + edge cases | All spec tests green |
| S15 | W29–30 | Phase 19 + Phase 20: optimization + production release | **M10 — 1.0 shipped** |

---

## Task Breakdown

> Indicative, ~5–10 tasks per phase. Each task = 1–3 days. "BR" tags mark tasks that touch a **business rule** and require extra review + tests.

**Phase 1 (Setup):** init Gradle · Compose+M3 · Hilt · Room · Navigation · WorkManager · DataStore · CI · README · ProGuard.

**Phase 2 (Architecture):** package tree · DI modules · base ViewModel/UiState · Result wrappers · threading policy · Clock util · logging.

**Phase 3 (Database):** entities ×20 · DAOs ×N · FK/indexes · soft-delete helpers · audit writer · seed defaults · migration framework · schema export v1 · GlobalSearchDao stub · integrity helpers.

**Phase 4 (Theme/DS):** M3 color schemes · type scale · spacing tokens · formatters (BDT grouping, weight) · en/bn strings · component library ×15 · previews (2 themes × 2 langs).

**Phase 5 (Navigation):** NavGraph · Bottom Nav ×5 · FAB + Quick Add sheet · routes/deep-links · "last open screen" persistence · discard-confirm.

**Phase 6 (Dashboard):** aggregation ViewModel · cash hero · summary grid · gold rate card (read-only) · quick actions · recent transactions · empty/loading/error.

**Phase 7 (Daily Ledger):** date selector · day summary · transaction union feed · **BR: CashCalculator use case** · **BR: opening-cash adjustment + audit** · status colors.

**Phase 8 (Sales):** Add/Edit forms · **BR: margin stored, excluded from cash** · rate snapshot · uniqueness · making-charge visibility · pagination/search · export · recycle bin + audit.

**Phase 9 (Purchases):** forms (total price only) · **BR: reduces cash** · uniqueness · CRUD · search · export.

**Phase 10 (Expenses):** forms · category integration · **BR: reduces Closing Cash** · disabled-category handling · CRUD · search.

**Phase 11 (Customer Loans):** multi-item editor · scope-specific bags · duration presets · **BR: LoanCalculator (30-day month, ignore start date)** · Locker View · Close Loan · **BR: principal + interest as Money In (interest separate)** · **BR: receipt excludes bag label** · search · reports hooks.

**Phase 12 (Shopkeeper Loans):** scope parameterization · Shopkeeper Active Bags · separate stats/reports · tabs.

**Phase 13 (Gold Rate):** Shop Rate form (bhori/gram) · **BR: conversion 11.664** · append-only history · **BR: rate snapshot frozen per transaction** · **BR: current-rate changes never alter history** · BAJUS display · Copy-BAJUS · dashboard card live.

**Phase 14 (Reports):** period selector · module cards · **BR: Reference Margin & Loan Interest reported separately** · filter sheet · aggregation queries · **Yearly Report 16 fields** · PDF/PNG/CSV export · Share Sheet.

**Phase 15 (Search):** single search bar · **GlobalSearchDao UNION** · filters · debounced input · grouped results · quick actions · perf at 100k+.

**Phase 16 (Settings):** general (lang/theme/formats) · **BR: language switch no restart** · Business Rules (locked interest rules) · Jewellery Items CRUD+reorder · Expense Categories · Bag Management (per scope) · Status Colors + preview · Shop Information · **BR: changes affect future only; historical immutable** · Import/Export · audit logging.

**Phase 17 (Backup):** WorkManager daily worker · filename format · retention worker · restore flow + confirm · **BR: auto-backup before restore** · integrity check · **corrupted-backup handling** · large-file perf.

**Phase 18 (Testing):** loan-interest suite (incl. spec example) · cash-rule suite · CRUD suites · recycle-bin purge · backup/restore · search perf · edge-case matrix.

**Phase 19 (Optimization):** EXPLAIN query tuning · keyset pagination · Compose recomposition audit · Coil/image · baseline profiles · startup · WorkManager scheduling.

**Phase 20 (Release):** signing · R8 finalize · store assets · release notes · crash/analytics (offline-first) · final QA · Completion/Acceptance criteria sign-off.

---

## Suggested Git Branch Strategy

Per spec Section 10 (Git Recommendation): feature branches + meaningful commits.

```mermaid
gitGraph
   commit id: "init"
   branch develop
   checkout develop
   commit id: "architecture"
   branch feature/dashboard
   checkout feature/dashboard
   commit id: "dashboard shell"
   checkout develop
   merge feature/dashboard tag: "M3"
   branch feature/loan-system
   checkout feature/loan-system
   commit id: "customer loans"
   commit id: "close loan + receipts"
   checkout develop
   merge feature/loan-system tag: "M5"
   branch release/1.0
   checkout release/1.0
   commit id: "rc1"
   checkout main
   merge release/1.0 tag: "v1.0.0"
```

**Branch model:**
- `main` — production-ready; only merged from `release/*` or hotfixes; tagged `vX.Y.Z`.
- `develop` — integration branch; all features merge here.
- `feature/<area>` — e.g. `feature/dashboard`, `feature/loan-system`, `feature/gold-rate`, `feature/reports`, `feature/settings`, `feature/backup` (per spec examples).
- `fix/<area>` — bug fixes.
- `release/<version>` — stabilization; only bug fixes here.
- `hotfix/<area>` — from `main` for urgent production fixes.

**Commit conventions (per spec):** `feat:`, `fix:`, `refactor:` prefixes. Example: `fix: correct 30-day interest calculation`.

**Rules:**
- No direct commits to `main`/`develop`; PRs only.
- Every PR: CI green (build + lint + tests) + at least one review.
- Business-rule PRs (BR-tagged) require explicit review against `MASTER_PROMPT.md`.
- Schema changes must include a Room migration + updated schema JSON.
- Never rename tables/fields without migration (spec: Consistency Rules).

---

## Release Checklist

Per spec Section 10 (Completion Criteria) & Section 9 (Acceptance Criteria / Quality Checklist):

**Build & signing**
- ☐ Signed release AAB/APK built on a clean machine
- ☐ R8/ProGuard finalized; no crashes in minified build
- ☐ Version code/name set; release notes written

**Business rules (absolute)**
- ☐ Sale Reference Margin **never** increases cash
- ☐ Loan Interest **always** increases cash (separate from principal)
- ☐ Interest uses 30-day month + ignore start date (spec example passes)
- ☐ Historical records unchanged by settings/rate changes
- ☐ Pledged gold never treated as inventory
- ☐ No double-entry accounting anywhere

**Functional**
- ☐ All modules compile & navigate without broken links
- ☐ Reports match ledger data
- ☐ Backup/restore reliable; corrupted-backup handled
- ☐ Search fast at 100k+ records
- ☐ Export PDF/PNG/CSV valid & shareable
- ☐ Bag label never on receipts

**Non-functional**
- ☐ Cold start <2s; Dashboard <500 ms; 60 FPS scrolling
- ☐ Offline-first: all core features work without network
- ☐ Minimal permissions; no unnecessary network access
- ☐ Database optimized for 100k+ records

**UX / i18n**
- ☐ Material Design 3, solid colors, no gradients/glassmorphism
- ☐ Light + Dark + System themes verified
- ☐ English + Bangla verified (no truncation)
- ☐ Empty/Error/Loading states on every screen
- ☐ One-handed, minimal-typing flows

**Quality**
- ☐ No crashes / placeholder buttons / fake data / hardcoded business values
- ☐ Full test suite green
- ☐ Behaves like a digital Bangladeshi jewellery ledger, not generic finance

---

## Post-Launch Roadmap

Drawn only from the spec's explicit **Future Ready** / **Future Modules** sections. The v1.0 architecture already provides extension points so these need no rewrite.

### v1.5 — Hardening & Convenience (~6–10w post-launch)
- Performance & stability tuning based on real-world usage.
- Additional report filters / export templates.
- **Encrypted local backups** (spec security goal: Encrypted Backups).
- Optional **BAJUS rate fetch** (still reference-only).
- UX refinements (one-handed use, faster entry, accessibility).
- Notification settings foundation (due-date/overdue reminders).

### v2.0 — Multi-Shop & Multi-User Foundation (~16–24w)
- **Multiple Users** with roles (e.g., scoped employee entry).
- **Multiple Shops** support.
- **Database Encryption** enabled by default (SQLCipher) (spec security goal).
- **Cloud Sync** foundation (tombstones via soft delete; epoch timestamps).
- **Inventory Management** (stock, SKU, valuation).
- **Barcode / QR** scanning & printing.
- **Bluetooth Thermal Printer** support.
- **Analytics** dashboards.
- **Bank Accounts** integration.

> v2.0 items come exclusively from the spec's "Future Modules" list. None introduce new business rules; all extend v1.0 extension points. *Business Rules > Architecture > UI* remains the priority throughout.

---

*End of Roadmap. All phases, milestones, and tasks derive from `MASTER_PROMPT.md`. Approve a phase only after it behaves exactly per the jewellery shop business rules — never merely because it compiles.*
