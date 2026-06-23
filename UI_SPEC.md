# UI / UX Specification — Jewellery Ledger Android App

**Design System:** Material Design 3 (Material You)
**Source of Truth:** `MASTER_PROMPT.md`
**Target Devices:** Small phones → Foldables → Tablets; Portrait & Landscape

> This is a **visual and interaction specification only**. No code. Every screen, component, state, and rule is derived from the Master Prompt specification — nothing is invented. The guiding design philosophy from the spec is *"A handwritten jewellery ledger that became smart"*, **never** a banking app, QuickBooks, or generic accounting software.

---

## Table of Contents

- [Design Principles](#design-principles)
- [1. Splash Screen](#1-splash-screen)
- [2. Dashboard](#2-dashboard)
- [3. Daily Ledger](#3-daily-ledger)
- [4. Add Sale](#4-add-sale)
- [5. Add Purchase](#5-add-purchase)
- [6. Add Expense](#6-add-expense)
- [7. Customer Loan List](#7-customer-loan-list)
- [8. Shopkeeper Loan List](#8-shopkeeper-loan-list)
- [9. New Loan](#9-new-loan)
- [10. Loan Details](#10-loan-details)
- [11. Close Loan](#11-close-loan)
- [12. Gold Rate Center](#12-gold-rate-center)
- [13. Reports](#13-reports)
- [14. Search](#14-search)
- [15. Backup](#15-backup)
- [16. Settings](#16-settings)
- [17. Business Rules](#17-business-rules)
- [18. Jewellery Item Management](#18-jewellery-item-management)
- [19. Expense Categories](#19-expense-categories)
- [20. Bag Management](#20-bag-management)
- [21. Status Colors](#21-status-colors)
- [22. Shop Information](#22-shop-information)
- [23. About](#23-about)
- [Navigation Flow](#navigation-flow)
- [Bottom Navigation](#bottom-navigation)
- [FAB Actions](#fab-actions)
- [Dialogs](#dialogs)
- [Bottom Sheets](#bottom-sheets)
- [Color Palette](#color-palette)
- [Typography](#typography)
- [Iconography](#iconography)
- [Component Library](#component-library)
- [Responsive Behavior](#responsive-behavior)
- [Tablet Layout](#tablet-layout)

---

## Design Principles

*(From spec: Design Principles, Material Design, Final UI Rule)*

1. **Speed first** — Dashboard opens instantly (<500 ms); avoid unnecessary animations; smooth but subtle transitions.
2. **Clarity & large numbers** — Closing Cash and money figures dominate visually.
3. **Minimal typing** — Dropdowns, date pickers, numeric keyboards, sensible defaults.
4. **One-hand operation** — primary actions in thumb-reachable zones; large touch targets (≥48dp).
5. **Professional business appearance** — solid colors only; **no gradients, no glassmorphism**.
6. **Familiarity** — mirror a modern digital jewellery ledger, never a banking/QuickBooks UI.
7. **Consistency** — identical spacing, typography, iconography, and card design across every module.
8. **Always handle states** — Loading, Empty, Error, Retry, and graceful recovery on every screen.
9. **Bilingual** — English and Bangla switchable without restart; layouts must not break on Bangla text (typically ~30% longer).
10. **Business Rules > Architecture > UI** — UI must reflect jewellery business rules exactly.

---

## 1. Splash Screen

- **Purpose:** Instant brand impression while the local Room DB warms up. Never blocks; the spec demands a fast cold start (<2s).
- **Layout:** Full-bleed solid `surface` background; centered shop logo (if set in Shop Information) else app monogram; app name in Display typography; a slim linear `LinearProgressIndicator` at the bottom.
- **Components:** Logo image, app title, progress indicator. No buttons.
- **User Flow:** Launch → (≤2s) → auto-navigate to Dashboard. No interaction required.
- **Validation:** None.
- **Empty State:** N/A.
- **Error State:** If DB fails to open, show a full-screen error with a **Retry** action (never crash).
- **Loading State:** The screen *is* the loading state — indicator animates until ready.
- **Navigation:** Forward-only to Dashboard. Back press exits the app.
- **Accessibility:** Logo has content description; no auto-dismiss timing relied upon for screen readers.
- **Dark Mode Behavior:** Background = `surface` (dark), logo/logomark auto-adjusts to a light variant; progress track uses M3 outline variant.

---

## 2. Dashboard

- **Purpose:** The Home Screen. Opens instantly; a single-glance snapshot of today's business and entry points to every action. *(Spec: Dashboard, Quick Actions)*
- **Layout (top → bottom, single scrollable column on phones):**
  1. **Top App Bar** — Shop name (left), Gold Rate quick-chip (right) → opens Gold Rate Center.
  2. **Cash Hero Card** — Closing Cash as the largest element; Opening Cash as secondary. Tappable → Daily Ledger.
  3. **Today Summary Grid (2-up cards)** — Today's Sales, Today's Purchases, Today's Expenses, Reference Margin Today, Loan Interest Today, Outstanding Loans, Overdue Loans. *(Spec: Home Dashboard)*
  4. **Gold Rate Card** — Customer Buy Rate, Selling Rate, Default Margin, BAJUS rate, Last Updated, **Quick Update** button. *(Spec: Gold Rate Dashboard Card)*
  5. **Quick Actions** — New Sale, New Purchase, New Customer Loan, New Shopkeeper Loan, New Expense, Gold Rates, Reports.
  6. **Recent Transactions** — latest 5–10 entries (time, type icon, description, amount, status color).
- **Components:** Large hero card, summary cards (filled), quick-action chips/buttons, list items, FAB (Quick Add).
- **User Flow:** Open app → read closing cash → tap a quick action → return. Hero card → Daily Ledger.
- **Validation:** None (read-only).
- **Empty State (no data yet):** Friendly illustration + "Welcome. Record your first sale to begin." with a **New Sale** button. Never a blank screen.
- **Error State:** If a query fails, show error card with **Retry**; cash hero shows last known value if available.
- **Loading State:** Skeleton placeholders for hero and summary cards; Bottom Nav and FAB are immediately interactive.
- **Navigation:** Bottom Nav (Dashboard active), Top App Bar chip → Gold Rate, hero → Daily Ledger, quick actions → respective forms.
- **Accessibility:** All figures as `contentDescription`; status colors accompanied by icon + label (not color alone); 48dp targets.
- **Dark Mode Behavior:** Hero card uses `primaryContainer`/`onPrimaryContainer`; summary cards use `surfaceContainer`; BAJUS chip uses tertiary tonal to distinguish from Shop Rate.

---

## 3. Daily Ledger

- **Purpose:** "One of the most important screens." Each day is its own ledger page mirroring the paper notebook. *(Spec: Daily Ledger, Daily Summary)*
- **Layout:**
  1. **Date selector** at top (prev/next day, tap to pick). Defaults to today.
  2. **Day Summary card** — Opening Cash, Total Money In, Total Money Out, Closing Cash (largest).
  3. **Counts strip** — Sales / Purchase / Expense counts, Loans Given, Loans Closed.
  4. **Chronological transaction list** — each card: time, type icon, description, amount, **cash impact** (in/out), status color, notes.
  5. **Edit Opening Cash** affordance (opens Cash Adjustment sheet).
- **Components:** Date picker header, summary card, count chips, transaction list items, "Adjust Opening Cash" button.
- **User Flow:** Pick date → review day → tap a transaction to open its detail; adjust opening cash if needed (requires reason).
- **Validation:** Opening cash adjustment requires a **Reason** (e.g., bank deposit, withdrawal, correction) and is audit-logged.
- **Empty State (no transactions that day):** "No transactions on this day yet." with quick-action shortcuts.
- **Error State:** Query error → error card + Retry; date navigation remains usable.
- **Loading State:** Skeleton list; date header shown immediately.
- **Navigation:** Bottom Nav (Daily Ledger active); each item → its module detail; adjust button → Cash Adjustment sheet.
- **Accessibility:** Money values grouped and announced; in/out indicated by icon + sign, not color alone.
- **Dark Mode Behavior:** In (Money In) uses `primary` tonal; Out uses `error`/`tertiary` tonal; closing cash emphasized in `primaryContainer`.

---

## 4. Add Sale

- **Purpose:** Record a jewellery sale. **Reference Margin is informational and never added to cash; cash increases by Sale Price only.** *(Spec: Sales Module, Sales Business Rule)*
- **Layout:** Full-screen form with a Top App Bar (back + Save). Fields in thumb-friendly order:
  - Purity (segmented/dropdown: 18K/21K/22K/24K · 750/875/916/999 · Deshi/Sanatan)
  - Item Type (dropdown from Settings; "+ Add" shortcut)
  - Weight (numeric keyboard, grams, `XX.XX g`)
  - **Sale Price** (numeric keyboard, BDT, Bangladeshi grouping)
  - **Reference Margin** (numeric; helper text: "For reports only — does not affect cash")
  - Making Charge (only if enabled in Settings; default value pre-filled, editable)
  - Rate source (Latest / Historical / Manual) — collapsed by default
  - Notes
  - **Cash Impact preview**: "Cash will increase by [Sale Price]" (margin excluded, made explicit)
  - Save / Cancel buttons
- **Components:** Outlined dropdowns, numeric text fields, segmented buttons, rate source expander, sticky bottom action bar.
- **User Flow:** Fill → live cash preview → Save → returns to source list; cash updates immediately.
- **Validation:** Weight > 0; Sale Price ≥ 0; Reference Margin ≥ 0; purity & item required. Inline error text on Submit. Sale Number auto-generated, editable, **no duplicates**.
- **Empty State:** N/A (form).
- **Error State:** Inline field errors; Save disabled until valid; duplicate sale number → error message.
- **Loading State:** Save button shows spinner; screen not dismissed until persisted.
- **Navigation:** Back = Cancel (discard confirmation if dirty); on Save → return to previous screen.
- **Accessibility:** Numeric keyboards auto-focus; field labels associated; status color preview announced.
- **Dark Mode Behavior:** Form fields on `surface`; cash preview in `primaryContainer`; error text in `error`.

---

## 5. Add Purchase

- **Purpose:** Record gold bought from customers. **Total price only — never per-gram or per-bhori.** Reduces cash. *(Spec: Purchases, Purchase Price)*
- **Layout:** Full-screen form:
  - Purity, Item Type, Weight (grams), **Purchase Price** (total, with helper "Total only — do not enter per gram"), Rate source, Notes, **Cash Impact preview**: "Cash will decrease by [Purchase Price]".
- **Components:** Same family as Add Sale (dropdowns, numeric fields, sticky action bar).
- **User Flow:** Fill → preview cash decrease → Save.
- **Validation:** Weight > 0; Purchase Price ≥ 0; purity & item required. Purchase Number auto, editable, unique.
- **Empty/Error/Loading:** Mirror Add Sale.
- **Navigation:** Back cancels (confirm if dirty); Save returns to source.
- **Accessibility & Dark Mode:** Same as Add Sale; cash decrease shown in error/tertiary tonal.

---

## 6. Add Expense

- **Purpose:** Record an expense. Reduces Closing Cash. Categories configurable. *(Spec: Expenses, Expense Impact)*
- **Layout:** Compact form:
  - Category (dropdown from Settings; "+ Add" shortcut)
  - Amount (numeric, BDT)
  - Date (defaults today)
  - Notes
  - **Cash Impact preview**: "Cash will decrease by [Amount]".
- **Components:** Dropdown, numeric field, date picker, sticky Save/Cancel.
- **User Flow:** Pick category → amount → Save.
- **Validation:** Amount ≥ 0 (positive); category required. Expense Number auto, editable, unique.
- **Empty/Error/Loading:** Standard pattern.
- **Navigation:** Save returns to Dashboard or Daily Ledger.
- **Accessibility & Dark Mode:** Standard.

---

## 7. Customer Loan List

- **Purpose:** Browse/search Customer Loans. *(Spec: Loan List, Locker View)*
- **Layout:** Tabbed (Customer / Shopkeeper — see also §8). Search bar + filters (date, date range, bag, purity, weight, status). Sortable list; each card shows Loan Number, Name, Bag, Weight, Principal, Status (color), Due Date. Overflow → Edit / History / Delete.
- **Components:** Search field, filter chips, list cards with status color stripe, sort menu, Locker View toggle.
- **User Flow:** Search/filter → tap card → Loan Details. Toggle **Locker View** to see all active pledged gold (loan #, customer, bag, weight, purity, items, dates, status).
- **Validation:** Filters apply client-side; invalid date range → inline note.
- **Empty State:** "No customer loans yet." + **New Customer Loan** button.
- **Error State:** Query error → Retry.
- **Loading State:** Skeleton cards; search bar interactive immediately.
- **Navigation:** FAB → New Loan (Customer). Item → Loan Details. Top App Bar → Locker View.
- **Accessibility:** Status color + label + icon; due dates announced with relative phrasing.
- **Dark Mode Behavior:** Status colors come from the configurable Status Colors table (works in both themes via tonal pairs).

---

## 8. Shopkeeper Loan List

- **Purpose:** Browse/search Shopkeeper Loans with **separate active bag list, reports, and statistics.** *(Spec: Shopkeeper Loan)*
- **Layout:** Identical structure to §7 but the active tab is Shopkeeper; only Shopkeeper Active Bags appear in filters and forms. Separate statistics header.
- **Components:** Same as §7.
- **User Flow:** Same as §7.
- **Validation / Empty / Error / Loading:** Same as §7 (empty state: "No shopkeeper loans yet.").
- **Navigation:** FAB → New Loan (Shopkeeper).
- **Accessibility & Dark Mode:** Same as §7.

---

## 9. New Loan

- **Purpose:** Create a Customer or Shopkeeper loan. Two separate loan types with the same field shape but **scope-specific active bag lists**. *(Spec: Loan Form, Bag Management)*
- **Layout:** Stepper or long scroll form:
  1. **Loan basics** — Loan Number (auto L0001…, editable, unique), Loan Date (default today), Loan Category (locked to the entry point: Customer or Shopkeeper).
  2. **Party** — Customer/Shop Name, Relative/Contact Name, Address, Phone.
  3. **Gold** — Purity, **Gold Item List** (add multiple: item name, quantity, unit — piece/pair/set/custom; item types from Settings), **Combined Weight** entered once (`XX.XX g`).
  4. **Terms** — Bag (**only active bags for this scope**), Principal, Monthly Interest Rate, Loan Duration (6M / 1Y / 2Y / 3Y / Custom Months / Custom Days / Manual Date), Due Date (auto-derived, editable).
  5. **Rate source** — Latest / Historical / Manual.
  6. **Notes**.
  7. **Cash Impact preview**: "Cash will decrease by [Principal]" (new loan = Money Out).
  8. Save / Cancel.
- **Components:** Outlined fields, numeric keyboards, date pickers, repeating gold-item editor, segmented duration buttons, sticky action bar.
- **User Flow:** Fill sections → live Due Date from duration → Save.
- **Validation (spec: Validation, Date Validation):** Loan Date not empty; Due Date > Loan Date; Principal ≥ 0; Interest Rate ≥ 0; Weight > 0; Bag required; Phone format check (warning, not block); **no duplicate Loan Number**. Repayment/Due dates never before Loan Date.
- **Empty State:** N/A.
- **Error State:** Inline errors per field; Save disabled until valid.
- **Loading State:** Save spinner.
- **Navigation:** Back cancels (confirm if dirty); Save → Loan Details.
- **Accessibility:** Section headers as landmarks; numeric fields announce units (g, BDT, %).
- **Dark Mode Behavior:** Section cards alternate `surfaceContainer` / `surfaceContainerHigh`; duration buttons use `secondaryContainer`.

---

## 10. Loan Details

- **Purpose:** Full view of a loan; entry point to edit, close, or generate a receipt. *(Spec: Loan Details)*
- **Layout:**
  - Header: Loan Number, status chip (Active/Overdue/Closed with configurable color), Due Date.
  - Party card: Customer/Shop, Phone (tap to call), Address, Relative.
  - Gold card: Gold Item List, Combined Weight, Purity, **Bag (visible here, internal only)**, Gold Status (In Locker / Returned).
  - Terms card: Principal, Interest Rate, Loan Date, Due Date.
  - **Live Interest estimate** (30-day month, ignore start date) — labelled as estimate until closed.
  - **Payment History** list (principal returned / interest received, dates).
  - Action row: **Edit · Close Loan · Generate Receipt · Share**.
- **Components:** Status chip, info cards, list, primary/secondary buttons, overflow menu (History, Delete → Recycle Bin).
- **User Flow:** Review → Close Loan or Generate Receipt.
- **Validation:** None (read-only) except guardrails before closing.
- **Empty State (no payments):** "No repayments yet." with a hint to use Close Loan.
- **Error State:** Load error → Retry.
- **Loading State:** Skeleton sections; action buttons disabled until loaded.
- **Navigation:** Edit → New Loan prefilled; Close Loan → §11; Generate Receipt → Share Sheet (PDF/PNG).
- **Accessibility:** Phone number is a link; status conveyed by chip text + icon + color.
- **Dark Mode Behavior:** Status colors from config; interest estimate in `tertiaryContainer`.

---

## 11. Close Loan

- **Purpose:** Close a loan: compute duration/interest, allow manual adjustment, confirm. On close: loan → Closed, gold → Returned, **Money In: principal returned + interest received** (interest separate from principal; both increase cash). *(Spec: Close Loan, Loan Closure Business Rule)*
- **Layout:** Focused screen:
  - Repayment Date (picker; cannot be before Loan Date).
  - Computed **Duration** (months + remaining days, 30-day month, start date ignored).
  - **Interest** (full-month + remaining-day split shown).
  - **Principal** (returned).
  - **Total Repayment** = Principal + Interest (largest).
  - **Manual Adjustment** field + reason (optional).
  - **Cash Impact preview**: "Cash will increase by [Total Repayment]".
  - Confirm / Cancel.
- **Components:** Date picker, read-only computed rows, adjustment field, sticky Confirm bar.
- **User Flow:** Pick repayment date → review computation → optionally adjust → Confirm.
- **Validation (spec):** Repayment Date ≥ Loan Date; adjustment reason required if adjustment ≠ 0. Interest computed via the configured 30-day-month/ignore-start-date rule.
- **Empty State:** N/A.
- **Error State:** Inline errors; computation failure → Retry.
- **Loading State:** Confirm spinner; loan not marked closed until persisted.
- **Navigation:** Cancel → Loan Details; Confirm → Loan Details (status Closed) + toast.
- **Accessibility:** Computed rows announced as a summary; confirm button labeled "Close loan".
- **Dark Mode Behavior:** Total Repayment in `primaryContainer`; interest split in `tertiaryContainer`.

---

## 12. Gold Rate Center

- **Purpose:** Manage the **Shop Gold Rate (primary)** and view **BAJUS rate (reference only)** — never mixed. Maintain append-only history. *(Spec: Gold Rate System)*
- **Layout:**
  - **Shop Rate card** (primary): Customer Buy Rate, Jewellery Selling Rate, Default Margin, Last Updated, Updated By. Entry toggle: **Per Bhori / Per Gram** (auto-convert 1 Bhori = 11.664 g, store both). **Quick Update** button.
  - **BAJUS card** (reference): 22K, 21K, 18K, Traditional Gold, Last Updated, Source. Read-only + **Copy BAJUS → Shop Rate** button.
  - **Rate Comparison** strip (Shop vs BAJUS).
  - **History** list (append-only; date/time, buy, sell, margin, previous → new, notes).
- **Components:** Toggle for entry unit, numeric fields, comparison chips, history list, copy button, update bottom sheet.
- **User Flow:** Update Shop Rate (creates a history row) OR Copy BAJUS → adjust → save. History is read-only.
- **Validation:** Rates ≥ 0; conversion shown before save; "Never overwrite history" — each update appends.
- **Empty State (first run):** "Set your Shop Gold Rate to begin." + **Quick Update**.
- **Error State:** Save error → Retry; conversion errors shown inline.
- **Loading State:** History skeleton; current rate card cached for instant display.
- **Navigation:** Top App Bar back; from Dashboard Gold Rate chip; deep-linked by Quick Update.
- **Accessibility:** Per-Bhori/Per-Gram toggle announced; BAJUS marked "reference only".
- **Dark Mode Behavior:** Shop Rate card = `primaryContainer`; BAJUS card = `surfaceVariant` (visually subordinate).

---

## 13. Reports

- **Purpose:** Daily/Monthly/Yearly reports across all modules with filters and export. *(Spec: Reports, Yearly Report, Report Filters, Export)*
- **Layout:**
  - Period selector: Daily / Monthly / Yearly.
  - Module cards: Sales, Purchases, Expenses, Customer Loans, Shopkeeper Loans, Outstanding, Closed, Overdue, Cash, Reference Margin, Loan Interest, Gold Rate History.
  - Filters: date, date range, month, year, loan type, transaction type, bag, customer, shopkeeper, purity, item type.
  - Each report view: summary figures + breakdown list/chart.
  - **Export bar**: PDF · PNG · CSV (uses Android Share Sheet).
  - **Yearly Report** special view: all 16 fields from the spec (opening/closing cash, totals, reference margin, interest earned, outstanding, loans created/closed/overdue, customer vs shopkeeper loans, cash adjustments, gold bought/sold weights).
- **Components:** Tab/segmented period selector, filter chips + sheet, report cards, simple bar/summary visuals (solid colors, no gradients), export buttons.
- **User Flow:** Choose period + module → apply filters → review → export.
- **Validation:** Date range valid; filters mutually consistent.
- **Empty State:** "No data for this period." with guidance.
- **Error State:** Query error → Retry per card.
- **Loading State:** Per-card skeletons; period selector interactive.
- **Navigation:** Bottom Nav (Reports active); export → Share Sheet / file save.
- **Accessibility:** Figures as tables/labels; charts have text equivalents.
- **Dark Mode Behavior:** Chart fills use M3 tonal palette (solid); cards on `surfaceContainer`.

---

## 14. Search

- **Purpose:** Single global search across all transaction types, fast at 100k+ records. *(Spec: Global Search, Search Results, Search Validation)*
- **Layout:**
  - **Single search bar** (autofocus) at top.
  - Filter chips: Date, Date Range, Loan Number, Customer/Shopkeeper, Phone, Purity, Bag, Item, Status, Transaction Type.
  - **Results grouped by category** (Sales, Purchases, Expenses, Customer Loans, Shopkeeper Loans).
  - Each result: transaction type icon, date, title, amount, status color; quick actions **Open · Edit · Share**.
- **Components:** Search field, filter bottom sheet, grouped result lists, result row with trailing quick-action buttons.
- **User Flow:** Type/select filters → results stream in → Open/Edit/Share.
- **Validation:** Empty query allowed (shows recent); invalid date range → note.
- **Empty State:** Recent searches chips + "Search by loan number, customer, phone, date…" guidance.
- **No Results State:** "No matches. Try a broader filter."
- **Error State:** Query error → Retry.
- **Loading State:** Debounced search; skeleton rows.
- **Navigation:** Reachable from Top App Bar search icon on every main screen; result → detail screen.
- **Accessibility:** Result type labeled; quick actions have tooltips/content descriptions.
- **Dark Mode Behavior:** Group headers on `surfaceContainerHigh`; status colors from config.

---

## 15. Backup

- **Purpose:** Manage local backups, restore, retention. Automatic daily backup + manual + pre-restore. *(Spec: Backup, Backup Retention, Restore, Data Safety)*
- **Layout:**
  - **Status card**: last automatic backup timestamp + next scheduled.
  - **Backup Now** primary button.
  - **Retention selector**: Keep Last 7 / 30 / 90 / All.
  - **Backup list**: each row — date, time, file size, type badge (Automatic/Manual/Pre-restore), **Restore** + **Delete** buttons.
- **Components:** Status card, segmented retention selector, list rows, confirm dialogs.
- **User Flow:** Backup Now → see new row; Restore → confirm (auto-creates pre-restore backup) → app reloads; Delete → confirm.
- **Validation:** Restore requires confirmation; never overwrite without confirmation; retention applies on next automatic run.
- **Empty State:** "No backups yet. Tap Backup Now." + button.
- **Error State:** Corrupted backup → row shown as unavailable with error badge; Restore disabled; Delete enabled. *(Spec: Corrupted Backup Handling)*
- **Loading State:** Row spinner during backup/restore; progress indicator for large files.
- **Navigation:** From Settings → Backup; deep-linkable.
- **Accessibility:** Sizes announced with units; type badges labeled.
- **Dark Mode Behavior:** Type badges use tonal variants; Pre-restore badge = `tertiary`.

---

## 16. Settings

- **Purpose:** Hub for all configuration. **Everything configurable; no hardcoded business values.** *(Spec: Settings Screen, General Settings, Preferences)*
- **Layout:** Grouped list:
  - **General** — Language (English/Bangla), Theme (Light/Dark/System), Currency, Number Format, Date Format, Time Format.
  - **Business Rules** → §17
  - **Gold Rates** → §12
  - **Jewellery Items** → §18
  - **Expense Categories** → §19
  - **Bag Management** → §20
  - **Status Colors** → §21
  - **Shop Information** → §22
  - **Backup** → §15
  - **About** → §23
- **Components:** Large list items with leading icons and trailing chevrons; switches for toggles; dialogs/sheets for selectors.
- **User Flow:** Tap section → configure → changes apply immediately (e.g., language switch with no restart, theme switch live).
- **Validation:** Selectors constrained to valid values.
- **Empty State:** N/A.
- **Error State:** Save error → toast + Retry.
- **Loading State:** Sections load instantly from cached settings.
- **Navigation:** Bottom Nav (Settings active); each row → sub-screen.
- **Accessibility:** Each row is a labeled control; switches have state announcements.
- **Dark Mode Behavior:** Follows selected theme; list on `surface`.

---

## 17. Business Rules

- **Purpose:** Configure interest rules, loan period presets, default margin, making charge, gold rate defaults, default language/currency. *(Spec: Business Rules, Loan Period Presets, Making Charge)*
- **Layout:** Form sections:
  - **Interest Rules** — 30-Day Month (on, locked per spec), Ignore Start Date (on, locked per spec) — shown as enabled with explanatory text.
  - **Loan Period Presets** — toggles for 6M/1Y/2Y/3Y/Custom Days/Custom Months/Manual Date.
  - **Default Margin**, **Gold Rate Defaults**.
  - **Making Charge** toggle (default **Disabled**); when enabled, reveal default value field.
  - **Default Language**, **Default Currency**.
- **Components:** Switches, numeric fields, segmented selectors.
- **User Flow:** Toggle/enter → Save. **Changes affect future transactions only; historical records are never modified.**
- **Validation:** Numeric fields ≥ 0 where applicable.
- **Empty State:** N/A.
- **Error State:** Inline errors.
- **Loading State:** Save spinner.
- **Navigation:** Back to Settings; all changes audit-logged.
- **Accessibility:** Locked spec-mandated switches announced as "required".
- **Dark Mode Behavior:** Standard form theming.

---

## 18. Jewellery Item Management

- **Purpose:** Manage configurable jewellery items used across Sales/Purchases/Loans. *(Spec: Jewellery Item Management)*
- **Layout:** Reorderable list (drag handle) of items with enabled/disabled switch, rename, delete; **Add Item** button. Defaults: Ring, Chain, Necklace, Bracelet, Bangle, Coin, Pendant, Locket, Earring, Other. "Other" is system (non-deletable).
- **Components:** Reorderable list rows, switches, edit/delete icons, FAB/inline Add.
- **User Flow:** Add/Rename/Reorder/Disable/Delete. Deleting a used item is blocked or soft-handled (historical records unchanged).
- **Validation:** Name non-empty and unique; system items cannot be deleted.
- **Empty State:** "Add your first jewellery item."
- **Error State:** Inline.
- **Loading State:** Skeleton list.
- **Navigation:** Back to Settings.
- **Accessibility:** Drag reorder accessible via menu "Move up/down"; switches labeled.
- **Dark Mode Behavior:** Standard.

---

## 19. Expense Categories

- **Purpose:** Manage expense categories (create/rename/delete/disable/reorder). *(Spec: Expense Category Management)*
- **Layout:** Reorderable list mirroring §18. Defaults: Salary, Electricity, Rent, Internet, Tea, Transport, Maintenance, Repair, Miscellaneous, Other.
- **Components / Flow / Validation / States / Navigation / Accessibility / Dark Mode:** Same pattern as §18.

---

## 20. Bag Management

- **Purpose:** Configure A–Z default bag labels with **separate active lists** for Customer and Shopkeeper bags. Bag labels are **internal only — never on receipts**. *(Spec: Bag Management)*
- **Layout:** Two sections (Customer Bags / Shopkeeper Bags), each a list of labels (A–Z default) with Active switch, optional Rename, Reorder. Only active bags appear when creating loans.
- **Components:** Section headers, reorderable rows, switches, rename field.
- **User Flow:** Toggle active per scope → rename (optional) → reorder. Delete disabled for in-use bags.
- **Validation:** Label unique within scope; cannot disable the last active bag in a scope.
- **Empty State:** N/A (defaults seeded).
- **Error State:** Inline.
- **Loading State:** Skeleton.
- **Navigation:** Back to Settings.
- **Accessibility:** Scope headers as landmarks; active state announced.
- **Dark Mode Behavior:** Customer section tinted `primaryContainer`, Shopkeeper section `secondaryContainer` for visual separation.

---

## 21. Status Colors

- **Purpose:** Configure status/transaction-type colors with live preview; changes apply immediately app-wide. *(Spec: Status Colors)*
- **Layout:** List of keys (Sale, Purchase, Expense, Customer Loan, Shopkeeper Loan, Loan Closed, Overdue, Active, Due Soon); each row shows current color swatch + **Edit** (opens color picker). **Preview** area shows sample chips/cards before saving.
- **Components:** Color swatch rows, color picker (M3 tonal palette + custom), preview panel, Save/Reset.
- **User Flow:** Tap swatch → pick color → preview → Save (applies immediately).
- **Validation:** Contrast check warning if a color fails accessibility against its container.
- **Empty State:** N/A (seeded).
- **Error State:** Inline.
- **Loading State:** Save spinner.
- **Navigation:** Back to Settings; changes audit-logged.
- **Accessibility:** Colors paired with labels (never color-only); contrast warnings surfaced.
- **Dark Mode Behavior:** Preview toggles Light/Dark so the user verifies both; stored as ARGB applied per theme.

---

## 22. Shop Information

- **Purpose:** Edit shop details shown on receipts/reports/exports; **only populated fields are displayed** downstream. *(Spec: Shop Information)*
- **Layout:** Form: Shop Name, Owner Name, Phone, Address, Logo (image picker), Email (optional), Trade License (optional).
- **Components:** Text fields, logo picker with preview/crop, Save.
- **User Flow:** Enter fields → Save → reflected on receipts/reports.
- **Validation:** Phone format check (warning); logo size limit.
- **Empty State:** N/A.
- **Error State:** Inline.
- **Loading State:** Save spinner; logo upload progress.
- **Navigation:** Back to Settings.
- **Accessibility:** Logo has content description; fields labeled.
- **Dark Mode Behavior:** Standard form; logo preview adapts.

---

## 23. About

- **Purpose:** App metadata and links. *(Spec: Documentation — minimal metadata screen.)*
- **Layout:** App icon, name, version, build, "Business Rules Guide" / "Database Guide" links (local), licenses, contact (from Shop Information).
- **Components:** Simple list/cards.
- **User Flow:** Read-only; tap links.
- **Validation / Empty / Error:** Minimal.
- **Loading State:** Instant.
- **Navigation:** Back to Settings.
- **Accessibility & Dark Mode:** Standard.

---

## Navigation Flow

```mermaid
flowchart LR
  Splash --> Dashboard
  Dashboard --> DailyLedger["Daily Ledger"]
  Dashboard -->|Quick Action| AddSale["Add Sale"]
  Dashboard -->|Quick Action| AddPurchase["Add Purchase"]
  Dashboard -->|Quick Action| AddExpense["Add Expense"]
  Dashboard -->|Quick Action| NewCustomerLoan["New Loan (Customer)"]
  Dashboard -->|Quick Action| NewShopLoan["New Loan (Shopkeeper)"]
  Dashboard -->|Quick Action| GoldRate["Gold Rate Center"]
  Dashboard -->|Quick Action| Reports
  Dashboard -->|Top chip| GoldRate
  Dashboard -->|Hero card| DailyLedger
  Loans["Loans (Bottom Nav)"] --> CustomerList["Customer Loan List"]
  Loans --> ShopList["Shopkeeper Loan List"]
  CustomerList --> LoanDetails
  ShopList --> LoanDetails
  LoanDetails --> CloseLoan
  LoanDetails --> NewLoanEdit["New Loan (Edit)"]
  LoanDetails --> Receipt["Receipt (PDF/PNG)"]
  Settings --> BusinessRules & GoldRate & Items["Jewellery Items"] & Categories["Expense Categories"] & Bags["Bag Management"] & StatusColors & ShopInfo["Shop Information"] & Backup & About
```

- **Back stack:** Forms return to their origin (Dashboard or list). Dirty forms confirm before discard.
- **Deep links:** Quick Actions, search results, and notifications (future) deep-link into the right detail screen.

---

## Bottom Navigation

*(Spec: Primary Navigation — Bottom Navigation)*

| Tab | Icon | Destination |
|---|---|---|
| **Dashboard** | `dashboard` | Home/Dashboard |
| **Daily Ledger** | `book` | Daily Ledger (today) |
| **Loans** | `handshake` | Loans (Customer/Shopkeeper tabs) |
| **Reports** | `assessment` | Reports |
| **Settings** | `settings` | Settings |

- 5 destinations, M3 NavigationBar. Active item uses `onSecondaryContainer` pill on `secondaryContainer`.
- Search is a Top App Bar icon (available on Dashboard, Loans, Reports), not a tab.

---

## FAB Actions

*(Spec: Floating Action Button — Quick Add)*

- A single **Extended/standard FAB** on Dashboard and Loans screens expands to a **Quick Add** menu (bottom sheet) with:
  - New Sale
  - New Purchase
  - New Customer Loan
  - New Shopkeeper Loan
  - New Expense
- Context FABs:
  - Loan List (Customer tab) → **New Customer Loan**.
  - Loan List (Shopkeeper tab) → **New Shopkeeper Loan**.
  - Backup → **Backup Now**.
  - Item/Category/Bag management → **Add**.
- FAB collapses on scroll (M3 behavior) to keep large numbers visible.

---

## Dialogs

All M3 AlertDialogs. *(Spec: Data Safety — never overwrite without confirmation.)*

| Dialog | Trigger | Primary action |
|---|---|---|
| **Confirm Discard** | Back on dirty form | Discard / Keep editing |
| **Confirm Delete** | Delete any record | Delete (→ Recycle Bin, 30-day) / Cancel |
| **Confirm Restore (Backup)** | Restore a backup | Restore (auto pre-restore backup) / Cancel |
| **Confirm Delete Backup** | Delete a backup file | Delete / Cancel |
| **Adjust Opening Cash** | Daily Ledger → Adjust | Requires Reason; audit-logged |
| **Validation Error** | Invalid form submit | OK (inline field focus) |
| **Rate Conversion Preview** | Gold Rate save | Shows bhori↔gram; Confirm |
| **Copy BAJUS → Shop Rate** | BAJUS card button | Copy (then editable) / Cancel |

---

## Bottom Sheets

M3 ModalBottomSheet / StandardBottomSheet.

| Sheet | Purpose |
|---|---|
| **Quick Add** | FAB menu (5 actions). |
| **Filters** | Reports & Search filters (dates, loan type, bag, purity, status, item). |
| **Rate Source Picker** | Sale/Purchase/Loan: Latest / Historical / Manual. |
| **Gold Item Editor** | Add/edit multiple gold items in a loan. |
| **Duration Picker** | Loan duration presets + custom. |
| **Color Picker** | Status Colors with preview. |
| **Export** | PDF / PNG / CSV + Share Sheet target. |
| **Transaction Quick Actions** | Open / Edit / Share from search results. |

---

## Color Palette

Material Design 3 tonal system, **solid colors only**. *(Spec: Material Design, Theme, Status Colors)*

| Role | Light | Dark | Usage |
|---|---|---|---|
| `primary` / `onPrimary` | Deep gold/amber tone | Lighter amber | Primary actions, brand |
| `primaryContainer` / `onPrimaryContainer` | Soft amber surface | Deep amber surface | Cash hero, totals, customer loans |
| `secondary` / `onSecondaryContainer` | Teal | Teal | Secondary actions, shopkeeper loans |
| `tertiary` / `tertiaryContainer` | Green | Green | Money In / Loan Interest (income) |
| `error` / `errorContainer` | Red | Red | Money Out / Expenses / overdue (status from config) |
| `surface` / `onSurface` | Warm off-white | Near-black | Screen background |
| `surfaceContainer` / `surfaceContainerHigh` | Light gray | Charcoal | Cards, list rows |
| `outline` / `outlineVariant` | Gray | Gray | Dividers, field outlines |

- **Money In** → tertiary (green); **Money Out** → error (red); **Reference Margin** → secondary tonal (never green, never red — visually "informational").
- **Status colors** (Sale, Purchase, Expense, Customer Loan, Shopkeeper Loan, Loan Closed, Overdue, Active, Due Soon) are **user-configurable** and applied per theme; defaults respect the above.
- **No gradients, no glassmorphism** anywhere.

---

## Typography

M3 type scale. *(Spec: Large Numbers, Professional Typography, Accessible Typography)*

| Style | Use |
|---|---|
| `DisplayLarge/Medium` | Closing Cash on Dashboard, Total Repayment on Close Loan |
| `HeadlineSmall/Medium` | Screen titles, card totals |
| `TitleMedium/Large` | Card headers, list item titles |
| `BodyLarge` | Descriptions, notes |
| `BodyMedium/Small` | Secondary text, helper text |
| `LabelLarge` | Buttons, chips, status labels |
| `LabelMedium/Small` | Timestamps, badges |

- Bangla renders via system Noto Bangla; sizes verified for ~30% expansion.
- Money always Bangladeshi-grouped (1,00,000); weights always `XX.XX g`.

---

## Iconography

Material Symbols (rounded) for consistency. *(Spec: Consistent Icons, Transaction Types — each has its own icon & configurable status color.)*

| Concept | Symbol |
|---|---|
| Dashboard | `dashboard` |
| Daily Ledger | `menu_book` / `book` |
| Loans | `handshake` |
| Reports | `assessment` |
| Settings | `settings` |
| Search | `search` |
| Sale | `sell` / `shopping_bag` |
| Purchase | `shopping_cart` / `payments` |
| Expense | `money_off` / `receipt_long` |
| Customer Loan | `person` + `handshake` |
| Shopkeeper Loan | `store` + `handshake` |
| Loan Closure | `task_alt` / `check_circle` |
| Cash Adjustment | `tune` / `sync_alt` |
| Gold Rate | `trending_up` / `gold` |
| Bag | `inventory_2` / `backpack` |
| Locker | `lock` |
| Backup | `cloud_off` (offline) / `save` / `restore` |
| Money In | `north_east` (tertiary) |
| Money Out | `south_west` (error) |
| Add (FAB) | `add` |

- Each transaction type pairs its icon with its **configurable status color**.

---

## Component Library

Reusable M3 components used across all screens:

- **CashHeroCard** — large display figure + secondary figure + tap target.
- **SummaryCard** — filled card: label, value, optional delta, optional status color stripe.
- **TransactionRow** — time, type icon, title, amount, status color, notes; trailing quick actions.
- **StatusChip** — label + icon + configurable color.
- **MoneyField** — numeric keyboard, BDT grouping, helper text, live formatting.
- **WeightField** — numeric keyboard, `XX.XX g` formatting.
- **PuritySelector** — segmented/dropdown across Karat/Numeric/Deshi.
- **DateRangePickerField** — M3 date range picker.
- **ReorderableListRow** — drag handle, switch, edit/delete.
- **EmptyState** — illustration + message + primary action.
- **ErrorState** — message + Retry.
- **SkeletonLoader** — per-card shimmer-free placeholder (subtle).
- **StickyActionBar** — Save/Cancel (or Confirm/Cancel) pinned within thumb reach.
- **SectionHeader** — landmark header with optional action.
- **ExportBar** — PDF/PNG/CSV buttons.
- **ConfirmDialog** — reusable for delete/restore/discard.

All components are theme-aware (Light/Dark/System) and locale-aware (en/bn).

---

## Responsive Behavior

*(Spec: Responsive Design — small phones, large phones, foldables, tablets, landscape, portrait.)*

- **Breakpoints:** compact (<600dp), medium (600–840dp), expanded (>840dp).
- **Phones (compact):** single-column; full-screen forms; Bottom Nav + FAB.
- **Large phones / foldables (medium):** 2-up grids for summary cards and report tiles; forms remain single-column for focus.
- **Landscape phones:** forms become two-column (labels left, inputs right) where it reduces scrolling; Bottom Nav converts to a Navigation Rail on wide layouts.
- **Adaptive show/hide:** secondary info (e.g., rate source, notes) collapses behind "More".
- **Touch targets:** ≥48dp everywhere; spacing scales up on larger screens.
- **No layout breakage** on Bangla text (tested at compact width).

---

## Tablet Layout

- **Navigation:** Bottom Nav replaced by a permanent **NavigationRail** (or NavigationDrawer on expanded ≥1240dp). Dashboard remains the start screen.
- **Two-pane (master-detail):**
  - Loans: left = list, right = Loan Details/Close Loan.
  - Reports: left = module/filter pane, right = report + export.
  - Search: left = query/filters, right = grouped results.
  - Daily Ledger: left = day selector + summary, right = transaction list.
- **Dashboard:** multi-column grid — cash hero spans full width; summary cards in 3–4 columns; Quick Actions as a persistent rail; Gold Rate card side-by-side with Recent Transactions.
- **Forms:** two-column layout (fields paired) with sticky action bar; less scrolling, more overview.
- **Gold Rate Center:** Shop Rate and BAJUS cards side-by-side; history in a side panel.
- **Settings:** two-pane (categories left, editor right).
- Theming, status colors, accessibility, and bilingual support are identical to phone; only density and pane arrangement change.

---

*End of UI/UX Specification. All screens, components, states, and rules derive from `MASTER_PROMPT.md`. Business Rules > Architecture > UI.*
