# Product Intent & Feature Map (`PRODUCT.md`)
> Permanent source of truth for Money Manager — Realbyte daily-logging parity, localized Bangladeshi savings instruments (Sanchaypatra, FDR, DPS), modular feature flags, and collision-free Electron PC-to-phone sync. *(Implementation code anchors live in `docs/ARCHITECTURE.md`.)*

## 1. Core Vision & User Experience Intent
* **What This App Does (Plain English):** A desktop personal-finance and money manager built on Electron + Vue 3 + `better-sqlite3` WAL that delivers the seamless daily logging experience of Realbyte's "Money Manager Expense & Budget", complemented by localized Bangladesh savings trackers (Sanchaypatra, FDR, DPS), planning tools, and zero-cost PC-to-Android synchronization.
* **How It Must Feel to Use:** Fast, tactile, and uncluttered. Out of the box, users can stay in **Pure Realbyte Minimal Mode** (Daily Calendar, Transactions, Accounts, Stats, Quick Keypad) or selectively toggle lateral modules in Settings. Every amount is whole-Taka, every write is offline-first, and Light/Dark themes stay at WCAG-readable contrast.

## 2. Active Features (Do Not Break)

### Calendar Daily Grid View
A responsive month calendar displaying daily net income and expense totals beside a sticky Day Transaction Sheet.
* **User Intention (Non-Negotiable):** Replicate Realbyte's primary calendar UX on desktop with immediate day drilldown, Friday/Saturday Bangladesh weekend highlighting, quick-add, inline edit, and delete/undo.
* **Visual / UI Behavior:** The `Daily` tab renders a month grid; selecting a day pins a transaction sheet beside it, and totals refresh reactively as entries are added or edited.
* **Verified By:** `src/tests/calendar.test.ts :: buildMonthCalendarMatrix`

### Rapid Transaction Keypad
A single global 2-column calculator keypad modal (`N` or `Ctrl+K`) with safe arithmetic evaluation, subcategories, optional multi-currency FX conversion, and local receipt attachments.
* **User Intention (Non-Negotiable):** Frictionless entry under five seconds per transaction in whole-Taka integers, supporting Expense, Income, and Account-to-Account Transfers.
* **Visual / UI Behavior:** A global keypad overlay opens from any tab without losing context; it saves through the same store action as the calendar quick-add, so totals and account balances stay in sync.
* **Verified By:** `src/tests/batch5Features.test.ts :: useMoneyStore`

### Sortable Bulk Ledger
A dense sortable ledger table with multi-facet filtering (Type, Account, Category, Date Range), accessible column sorting, and bulk Merge / Re-categorize / Delete actions.
* **User Intention:** Enable rapid desktop auditing, receipt opening, splitting across two categories, and zero-duplicate merging without losing keyboard or screen-reader semantics.
* **Visual / UI Behavior:** The `Transactions` tab exposes filter chips above an `aria-sort` table; selecting rows reveals a bulk action bar for merge, recategorize, and delete.
* **Verified By:** `src/tests/harvestedEngines.test.ts :: mergeTransactions`

### Account And Asset Hierarchy
Hierarchical account management supporting Cash, Bank, MFS (bKash/Nagad), Credit Cards, Assets, and Liabilities with Edit, Archive, Delete, and 1-click Balance Reconciliation.
* **User Intention (Non-Negotiable):** Accurately track balances in whole Taka with signed liability math (`credit_card`, `liability`) and 1-click statement reconciliation as a `"Balance Adjustment"` delta transaction.
* **Visual / UI Behavior:** The `Accounts` tab groups accounts by Cash/Bank, MFS, and Liabilities, with per-row Edit, Archive, Delete, and Reconcile controls plus a live net-worth header.
* **Verified By:** `src/tests/accounts.test.ts :: buildAccountsHierarchy`, `src/tests/ledgerAndOfx.test.ts :: executeAccountTransfer`

### Sanchaypatra And Term Deposit Tracker
Specialized tracker for Bangladesh Sanchaypatra (editable statutory slab tables, cumulative holdings offsetting, AIT withholding, premature encashment simulation) plus FDR and DPS deposits.
* **User Intention (Non-Negotiable):** Replace complex equity tickers with accurate Bangladeshi fixed-income instruments, stepped early-surrender math, and 1-click bank profit/installment posting.
* **Visual / UI Behavior:** The `Sanchaypatra & FDR` tab (gated by `enableSanchaypatra`) lists certificates and deposits with editable slab rate inputs, an encashment simulator modal, and payout collection buttons that credit the linked bank account.
* **Verified By:** `src/tests/sanchaypatra.test.ts :: calculateSanchaypatraProfit`, `src/tests/batch5Features.test.ts :: calculateFdrMaturity`

### Cross Platform Free Sync
Dual-path collision-free sync via Electron's CORS-free Node HTTP proxy (port `10000`) with raw endpoint diagnostics, chunked historical pulls, Dry-Run preview modal, native binary `.sqlite` reader, and persistent `sync_logs`.
* **User Intention (Non-Negotiable):** Sync seamlessly with Realbyte Android over local Wi-Fi or Google Drive / Mega `money_android.sqlite` backups with zero duplicates, zero balance double-counting, and atomic WAL writes.
* **Visual / UI Behavior:** Settings hosts a sync card with phone IP / port fields, endpoint probe results, scope presets, a Dry-Run diff preview, and a history of recent `sync_logs` entries.
* **Verified By:** `src/tests/sync.test.ts :: reconcileRealbyteSync`, `src/tests/electronDbAndProxy.test.ts :: readRealbyteBinarySqlite`

### Modular Feature Flags And Power Suite
Toggleable `featureFlags` system (`Pure Realbyte Minimal Mode` vs `Full Suite`) gating Visual SVG Charts, Envelope Budgets, Savings Goals, CC EMIs, IOU Khata, Multi-Currency, Receipts, Rules/Recurring, Bank Importers, Double-Entry Beancount, AES-256-GCM Encrypted Vaults, and Privacy Mode (`Shift+P`).
* **User Intention (Non-Negotiable):** Deliver rich personal-finance capabilities without cluttering the core Realbyte experience for users who want minimalism.
* **Visual / UI Behavior:** Settings exposes two one-click presets plus 13 individual switches; hidden modules disappear from navigation and tab cards, while Privacy Mode masks displayed amounts and Backups offer plain JSON or passphrase-encrypted export.
* **Verified By:** `src/tests/batch5Features.test.ts :: encryptVaultJson`, `src/tests/auditRemediation.test.ts :: exportJournalToBeancount`

## 3. Planned Features & App-Merge Wishlist

### Outbound Push Sync Queue
Push desktop-logged entries back into the Realbyte Android database through the reserved `outbound_sync_queue` table, which exists in the schema but is not yet read or written by any code path.
* **User Intention:** Make desktop the authoritative ledger for entries created on PC without forcing a manual phone re-entry, completing the two-way story that the pull-only sync currently leaves open.

### Native Android Companion App
A first-party Android capture client to replace the Realbyte app dependency, deferred when the Tauri 2 mobile track was abandoned in favor of Electron on desktop.
* **User Intention:** Own the full mobile capture experience (tactile keypad and calendar) instead of depending on a proprietary app's schema and PC Manager server.
