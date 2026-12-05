# System Architecture & Visual Flows (`ARCHITECTURE.md`)
> Single living visual map of how Money Manager works, why each tool was chosen, the canonical implementation code anchors, color-coded subsystem/flow diagrams, and safe extension recipes. *(Build and test commands live in root `AGENTS.md`.)*

## 1. High-Level Visual System Map
* **Plain-English Overview:** Mobile logging stays on the Realbyte Android app, which shares data over Wi-Fi (`:10000`) or Google Drive / Mega `.sqlite` files into Electron's Node main process (`better-sqlite3` WAL + CORS-free HTTP proxy), feeding the reactive Vue 3 + Pinia desktop workspace.

```mermaid
flowchart TB
    %% Color Definitions (Obsidian & GitHub compatible)
    classDef startNode fill:#1d4ed8,stroke:#1e3a8a,color:#ffffff
    classDef processNode fill:#0f766e,stroke:#115e59,color:#ffffff
    classDef outputNode fill:#15803d,stroke:#14532d,color:#ffffff

    subgraph Mobile["Android Mobile Anchor"]
        RealbyteApp(["Realbyte Money Manager"]):::startNode -->|writes locally| MobileSQLite[("money_android.sqlite")]:::outputNode
        MobileSQLite -->|serves LAN HTTP :10000| WifiServer["Realbyte Wi-Fi PC Manager"]:::processNode
    end

    subgraph CloudSync["Zero-Cost File Mirror"]
        DriveSync{"Google Drive or Mega Backup"}:::processNode
        MobileSQLite <-->|backup mirror| DriveSync
    end

    subgraph ElectronMain["Electron Main Process - Node 22 + better-sqlite3"]
        Proxy["realbyteProxy.ts: CORS-Free HTTP + Retry"]:::processNode
        BinaryReader["realbyteReader.ts: Read-Only Binary Reader"]:::processNode
        WalDb["sqliteService.ts: PRAGMA WAL + BEGIN IMMEDIATE"]:::processNode
        LocalDb[("money_manager.sqlite")]:::outputNode
        WifiServer -->|JSON pull| Proxy
        DriveSync -->|local .sqlite file| BinaryReader
        WalDb <-->|atomic reads/writes| LocalDb
    end

    subgraph Renderer["Vue 3 + Pinia + Tailwind Renderer"]
        Bridge["window.moneyApi via preload.ts"]:::processNode
        Store["Pinia Store: roundTaka + withSyncLock"]:::processNode
        Reconciler["reconcileRealbyteSync: 4-Tier Multiset"]:::processNode
        UI(["Adaptive Desktop Shell + Feature Flags"]):::outputNode
        Proxy -->|IPC| Bridge
        BinaryReader -->|IPC| Bridge
        Bridge <-->|hydrated state| Store
        Store -->|deduped merge| Reconciler
        Store -->|renders| UI
    end

    subgraph Legend["Legend (Color Guide)"]
        L1([Blue = User Capture Entry]):::startNode
        L2[Teal = Sync Proxy, IPC & Core Logic]:::processNode
        L3[(Green = Persistent SQLite & Rendered UI)]:::outputNode
    end
```

## 2. Tech Stack & Why We Chose It

| Layer | Active Technology | Plain-English Reason Why |
| :--- | :--- | :--- |
| **Mobile Capture Client** | **Realbyte Money Manager (Android)** | Preserves fast mobile logging and local `.sqlite` backup portability without building a separate mobile app first. |
| **Desktop Shell** | **Electron 45 + Vue 3.4 + TypeScript 5.4 + Tailwind CSS 3.4** | Eliminates WebView CORS blocks against Realbyte `:10000`, bundles offline `@fontsource/inter`, and ships a clean portable Windows `.exe`. |
| **Local Storage Engine** | **`better-sqlite3` 13 (`shared/schema/v1_core.sql`)** | Native WAL-mode SQLite persistence storing whole-Taka `INTEGER` money columns and reading real binary `money_android.sqlite` backups directly. |
| **Sync & Security** | **Node HTTP Proxy + WebCrypto AES-256-GCM** | Direct LAN HTTP polling with retry/HTML detection, 4-tier multiset deduplication, and passphrase-encrypted JSON vault backups. |
| **Build & Packaging** | **GitHub Actions + Vite 5 + esbuild + `electron-builder` 26** | Compiles the renderer, bundles Main/Preload, and packages `money-manager-windows-portable.exe` on `windows-latest` CI runners. |

## 3. Core Subsystems & Visual Feature Flows
*(Diagrams are updated in place whenever a subsystem or flow changes — no separate visual changelog is kept.)*

### Adaptive Desktop Shell And Presentation Layer
The Vue 3 shell renders a persistent sidebar whose tabs are filtered by feature flags, a global keypad overlay reachable from any tab, and a shared whole-Taka money formatter.
* **Plain-English Walkthrough:** `App.vue` builds the visible tab list on every flag change, always keeping Daily, Transactions, Accounts, Statistics, and Settings, and appending Sanchaypatra and the Planning surface only when their flags are on. Global shortcuts open the keypad or toggle privacy mode without stealing focus from text inputs, and every amount on screen passes through the shared BDT formatters so Light and Dark themes show identical numbers.
* **Code Anchors:**
  * `src/App.vue :: visibleTabs`
  * `src/App.vue :: handleGlobalShortcut`
  * `src/components/TransactionKeypad.vue :: evaluateSafeMath`
  * `src/components/TransactionKeypad.vue :: applyFxConversion`
  * `src/components/TransactionsTab.vue :: sortedTransactions`
  * `src/components/CalendarTab.vue :: monthSummary`
  * `src/utils/format.ts :: formatBDT`
  * `src/store/index.ts :: openQuickKeypad`

### Accounts And Balance Engine
Pure TypeScript account math that groups accounts into Cash/Bank, MFS, and Liabilities, applies signed liability deltas for transfers, and rounds every amount to whole Taka.
* **Plain-English Walkthrough:** `buildAccountsHierarchy` splits the account list into asset and liability groups and sums net worth with the same sign convention the header uses. Transfers and expenses pass through the transfer engine, which detects liability accounts, computes the correct direction, and forces every value through `roundTaka` before it reaches the store, so a credit-card payment reduces debt while a cash advance increases it.
* **Code Anchors:**
  * `src/modules/accounts/manager.ts :: buildAccountsHierarchy`
  * `src/modules/accounts/transferEngine.ts :: roundTaka`
  * `src/modules/accounts/transferEngine.ts :: isLiabilityAccount`
  * `src/modules/accounts/transferEngine.ts :: computeAccountBalanceDelta`
  * `src/modules/accounts/transferEngine.ts :: applyTransactionToAccounts`
  * `src/modules/accounts/transferEngine.ts :: executeAccountTransfer`
  * `src/store/index.ts :: reconcileAccountBalance`
  * `src/store/index.ts :: editAccount`
  * `src/store/index.ts :: archiveAccount`
  * `src/store/index.ts :: deleteAccount`

### Electron SQLite WAL And Binary Bridge
Native `better-sqlite3` WAL database service in the Electron Main Process with automatic one-time `localStorage` migration and read-only Realbyte binary `.sqlite` inspection.
* **Plain-English Walkthrough:** `MoneySqliteService` opens `money_manager.sqlite` inside Electron's `userData` folder with `PRAGMA journal_mode=WAL`, `synchronous=NORMAL`, `busy_timeout=5000`, and `foreign_keys=ON`. Tables from `shared/schema/v1_core.sql` enforce whole-Taka `INTEGER` money columns across accounts, transactions, savings instruments, planning records, and `sync_logs`. Separately, `readRealbyteBinarySqlite` opens an Android `money_android.sqlite` file read-only so users never need manual SQL or JSON conversion.
* **Code Anchors:**
  * `shared/schema/v1_core.sql :: accounts`
  * `shared/schema/v1_core.sql :: transactions`
  * `shared/schema/v1_core.sql :: sync_logs`
  * `shared/schema/v1_core.sql :: app_settings`
  * `electron/db/sqliteService.ts :: MoneySqliteService`
  * `electron/db/sqliteService.ts :: saveFullState`
  * `electron/db/sqliteService.ts :: loadFullState`
  * `electron/db/realbyteReader.ts :: readRealbyteBinarySqlite`
  * `electron/main.ts :: registerIpcHandlers`
  * `electron/main.ts :: createMainWindow`
  * `electron/preload.ts :: contextBridge.exposeInMainWorld`

### Realbyte CORS Free Sync And Reconciliation
Node-level Realbyte HTTP proxy with endpoint probing, 90-day chunked historical fetching, HTML session-expired detection, and non-mutating Dry-Run reconciliation previews.
* **Plain-English Walkthrough:** Settings calls `probeRealbyteEndpoints` or starts a sync through the Electron Node proxy, splitting large date scopes into 90-day chunks while guarding against inactive HTML login screens. Incoming rows are normalized (transfer legs `DO_TYPE` 3/4 collapsed into one transfer), previewed safely in Dry-Run mode, then merged into `money_manager.sqlite` and recorded in `sync_logs` under a single async mutex.
* **Code Anchors:**
  * `electron/net/realbyteProxy.ts :: checkRealbyteConnection`
  * `electron/net/realbyteProxy.ts :: probeRealbyteEndpoints`
  * `electron/net/realbyteProxy.ts :: fetchRealbyteTransactions`
  * `src/modules/realbyte/client.ts :: RealbytePcManagerClient`
  * `src/modules/realbyte/client.ts :: fetchTransactionsChunked`
  * `src/modules/realbyte/client.ts :: normalizePcManagerData`
  * `src/modules/database/sqliteVault.ts :: parseRealbyteSqliteVault`
  * `src/modules/database/sqliteVault.ts :: collapseRealbyteTransferPairs`
  * `src/modules/sync/syncCoordinator.ts :: reconcileRealbyteSync`
  * `src/modules/sync/syncCoordinator.ts :: computeTransactionFingerprint`
  * `src/store/index.ts :: syncFromPcManager`
  * `src/store/index.ts :: syncFromSqliteVault`

### Sanchaypatra FDR DPS And Analytics
Cumulative slab Sanchaypatra engine with editable statutory tables, premature surrender calculator, FDR/DPS maturity math, and SVG cashflow/net-worth trend analytics.
* **Plain-English Walkthrough:** A certificate's principal is pushed through tiered statutory slabs whose cursor starts at the user's existing Sanchaypatra holdings, then 5% or 10% Advance Income Tax is withheld and payout dates are clamped to month-end. The same engine feeds the premature-encashment simulator, FDR/DPS maturity projections, and the SVG charts that plot category shares plus 6- and 12-month income/expense and net-worth trends.
* **Code Anchors:**
  * `src/modules/sanchaypatra/calculator.ts :: calculateSanchaypatraProfit`
  * `src/modules/sanchaypatra/calculator.ts :: calculateEarlyEncashment`
  * `src/modules/sanchaypatra/calculator.ts :: addMonthsClampedISO`
  * `src/modules/sanchaypatra/calculator.ts :: generatePayoutScheduleDates`
  * `src/modules/sanchaypatra/fdrDpsCalculator.ts :: calculateFdrMaturity`
  * `src/modules/sanchaypatra/fdrDpsCalculator.ts :: calculateDpsMaturity`
  * `src/modules/sanchaypatra/schemes.ts :: BANGLADESH_SANCHAYPATRA_SCHEMES`
  * `src/modules/statistics/analytics.ts :: computePeriodAnalytics`
  * `src/modules/statistics/analytics.ts :: computeMonthlyTrend`
  * `src/modules/statistics/analytics.ts :: computeNetWorthTrend`
  * `src/components/AnalyticsCharts.vue :: donutSegments`
  * `src/components/AnalyticsCharts.vue :: monthlyTrend`
  * `src/components/AnalyticsCharts.vue :: netWorthTrend`
  * `src/components/SanchaypatraTab.vue :: openEncashmentModal`

### Actual Budget Harvested Engines And Vault Crypto
Ported Actual Budget TypeScript rules, RFC-4180 CSV / OFX / QIF / CAMT.053 parsers, split/merge/recurring mechanics, a double-entry Beancount bridge, and WebCrypto PBKDF2 + AES-256-GCM vault encryption.
* **Plain-English Walkthrough:** Bank statements arrive as CSV, QIF, OFX, or ISO 20022 CAMT.053 XML and are mapped into deterministic transactions so re-imports never duplicate a row; rules then rewrite category, payee, and note fields on demand. Recurring schedules generate due transactions without auto-posting, splits and merges keep parent totals exact, and the ledger bridge emits balanced Beancount journals. Backups export as plain JSON or as a passphrase-encrypted envelope that rejects a wrong passphrase without touching current state.
* **Code Anchors:**
  * `src/modules/rules/engine.ts :: applyRulesToTransaction`
  * `src/modules/importers/csvParser.ts :: parseCsvStatement`
  * `src/modules/importers/qifParser.ts :: parseQifContent`
  * `src/modules/importers/ofxParser.ts :: parseOfxStatement`
  * `src/modules/importers/camtXmlParser.ts :: parseCamtXmlStatement`
  * `src/modules/transactions/recurringAndSplit.ts :: splitTransaction`
  * `src/modules/transactions/recurringAndSplit.ts :: mergeTransactions`
  * `src/modules/transactions/recurringAndSplit.ts :: processDueRecurringSchedules`
  * `src/modules/ledger/doubleEntryBridge.ts :: generateDoubleEntryJournal`
  * `src/modules/ledger/doubleEntryBridge.ts :: verifyLedgerTrialBalance`
  * `src/modules/ledger/doubleEntryBridge.ts :: exportJournalToBeancount`
  * `src/modules/exporters/vaultCrypto.ts :: encryptVaultJson`
  * `src/modules/exporters/vaultCrypto.ts :: decryptVaultJson`
  * `src/modules/exporters/csvExporter.ts :: exportTransactionsToCsv`

### Startup Hydration And LocalStorage Migration
Migrates existing browser data once into `money_manager.sqlite` on startup and protects all whole-Taka writes inside atomic WAL transactions.
* **Plain-English Walkthrough:** When the desktop window opens, the Pinia store asks the Electron main process to load saved state from `money_manager.sqlite`. If the database is empty on first launch, it copies any older browser `localStorage` data into SQLite so nothing is lost. Every later edit writes through an atomic `BEGIN IMMEDIATE / COMMIT` transaction in WAL mode, rolling back safely if an error occurs.

```mermaid
flowchart TD
    %% Color Definitions (Obsidian & GitHub compatible)
    classDef startNode fill:#1d4ed8,stroke:#1e3a8a,color:#ffffff
    classDef processNode fill:#0f766e,stroke:#115e59,color:#ffffff
    classDef outputNode fill:#15803d,stroke:#14532d,color:#ffffff
    classDef trapNode fill:#b91c1c,stroke:#7f1d1d,color:#ffffff

    Start([Start: Desktop App Launches]):::startNode -->|calls onMounted| Hydrate["hydrateFromElectronDb in Pinia Store"]:::processNode
    Hydrate -->|IPC db:loadState| LoadCheck{"SQLite initialized?"}:::processNode
    LoadCheck -->|No - first run| Migrate["hydrateState from localStorage + roundTaka"]:::processNode
    Migrate -->|IPC db:saveState| SaveTx["MoneySqliteService.saveFullState"]:::processNode
    LoadCheck -->|Yes - existing data| ApplyState["applyHydratedPayload"]:::processNode
    SaveTx -->|PRAGMA WAL + BEGIN IMMEDIATE| CommitDone([Output: Whole-Taka SQLite Saved]):::outputNode
    ApplyState --> Ready([Output: Desktop App Ready]):::outputNode
    SaveTx -.->|if write error occurs| Rollback["ROLLBACK Guard - Zero Partial Writes"]:::trapNode

    subgraph Legend["Legend (Color Guide)"]
        L1(["Blue = Startup Trigger"]):::startNode
        L2["Teal = Store & SQLite Processing"]:::processNode
        L3(["Green = Saved / Ready Output"]):::outputNode
        L4["Red = Atomic Rollback Guard"]:::trapNode
    end
```

* **Code Anchors:**
  * `src/store/index.ts :: hydrateFromElectronDb`
  * `src/store/index.ts :: hydrateState`
  * `src/store/index.ts :: applyHydratedPayload`
  * `src/store/index.ts :: persistState`
  * `electron/db/sqliteService.ts :: saveFullState`

### Realbyte Dual Path Collision Free Sync
Pulls phone records via the CORS-free Wi-Fi proxy or the binary `.sqlite` reader, previews diffs safely, and merges without duplicates or balance double-counting.
* **Plain-English Walkthrough:** Users sync from Realbyte Android either over Wi-Fi (port `10000`) through Electron's Node proxy or by picking a Google Drive / Mega `money_android.sqlite` backup file. Transfer leg pairs (`DO_TYPE` 3 and 4) collapse into one transfer, foreign keys are remapped, and a Dry-Run preview can be inspected before committing. Finally, 4-tier multiset reconciliation (`externalUid`, ID, post-remap fingerprint, and last-write-wins timestamp) updates the ledger and writes an entry to `sync_logs`.

```mermaid
flowchart TD
    %% Color Definitions (Obsidian & GitHub compatible)
    classDef startNode fill:#1d4ed8,stroke:#1e3a8a,color:#ffffff
    classDef processNode fill:#0f766e,stroke:#115e59,color:#ffffff
    classDef outputNode fill:#15803d,stroke:#14532d,color:#ffffff
    classDef trapNode fill:#b91c1c,stroke:#7f1d1d,color:#ffffff

    StartWifi([Start: Wi-Fi Sync :10000]):::startNode -->|90-day chunks| Proxy["electron/net/realbyteProxy.ts"]:::processNode
    StartFile([Start: Open money_android.sqlite]):::startNode -->|read-only open| Reader["electron/db/realbyteReader.ts"]:::processNode
    Proxy -.->|if HTML page returned| HtmlGuard["Throw REALBYTE_SESSION_INACTIVE"]:::trapNode
    Proxy -->|JSON rows| Normalize["normalizePcManagerData + collapseRealbyteTransferPairs"]:::processNode
    Reader -->|table rows| Normalize
    Normalize -->|under withSyncLock| DryRun{"Dry-Run Preview?"}:::processNode
    DryRun -->|Yes| Preview([Output: Show +New / ~Updated / -Deleted Diff]):::outputNode
    DryRun -->|No - Commit| Reconcile["reconcileRealbyteSync: Remap FKs + Fingerprint + LWW"]:::processNode
    Reconcile -->|persist & audit| SyncLog([Output: Ledger Updated & Logged in sync_logs]):::outputNode

    subgraph Legend["Legend (Color Guide)"]
        L1(["Blue = Sync Trigger Source"]):::startNode
        L2["Teal = Proxy, Reader & Reconciler"]:::processNode
        L3(["Green = Preview or Committed Sync"]):::outputNode
        L4["Red = HTML Session Guard"]:::trapNode
    end
```

* **Code Anchors:**
  * `electron/net/realbyteProxy.ts :: fetchRealbyteTransactions`
  * `electron/net/realbyteProxy.ts :: probeRealbyteEndpoints`
  * `electron/db/realbyteReader.ts :: readRealbyteBinarySqlite`
  * `src/modules/database/sqliteVault.ts :: collapseRealbyteTransferPairs`
  * `src/modules/database/sqliteVault.ts :: parseRealbyteSqliteVault`
  * `src/modules/sync/syncCoordinator.ts :: reconcileRealbyteSync`
  * `src/modules/sync/syncCoordinator.ts :: computeTransactionFingerprint`

### Sanchaypatra Cumulative Slab And Early Encashment
Offsets Sanchaypatra slab tiers by existing holdings, applies 5%/10% AIT tax, and simulates premature surrender adjustments or bank FDR/DPS maturity in whole Taka.
* **Plain-English Walkthrough:** When adding a Sanchaypatra certificate, the calculator shifts the starting slab cursor by total existing Sanchaypatra holdings before computing tiered gross profit and subtracting 5% or 10% Advance Income Tax. Payout dates advance month-end safely without UTC drift, and an Early Encashment flow simulates reduced statutory rates plus clawback adjustments before depositing the settlement into the linked bank account.

```mermaid
flowchart LR
    %% Color Definitions (Obsidian & GitHub compatible)
    classDef startNode fill:#1d4ed8,stroke:#1e3a8a,color:#ffffff
    classDef processNode fill:#0f766e,stroke:#115e59,color:#ffffff
    classDef outputNode fill:#15803d,stroke:#14532d,color:#ffffff
    classDef trapNode fill:#b91c1c,stroke:#7f1d1d,color:#ffffff

    Input([Start: Principal, Scheme & Existing Holdings]):::startNode -->|offset cursor| SlabCalc["calculateSanchaypatraProfit"]:::processNode
    SlabCalc -->|apply 5% or 10% AIT| Schedule["addMonthsClampedISO Schedule"]:::processNode
    Schedule -->|normal payout| Payout([Output: Whole-Taka Bank Deposit]):::outputNode
    Schedule -.->|if encashed early| Early["calculateEarlyEncashment: Stepped Rate & Clawback Guard"]:::trapNode
    Early -->|net settlement| Payout

    subgraph Legend["Legend (Color Guide)"]
        L1(["Blue = Certificate Input"]):::startNode
        L2["Teal = Cumulative Slab & AIT Engine"]:::processNode
        L3(["Green = Linked Bank Account Credit"]):::outputNode
        L4["Red = Early Surrender Clawback Guard"]:::trapNode
    end
```

* **Code Anchors:**
  * `src/modules/sanchaypatra/calculator.ts :: calculateSanchaypatraProfit`
  * `src/modules/sanchaypatra/calculator.ts :: calculateEarlyEncashment`
  * `src/modules/sanchaypatra/calculator.ts :: addMonthsClampedISO`
  * `src/modules/sanchaypatra/fdrDpsCalculator.ts :: calculateFdrMaturity`
  * `src/modules/sanchaypatra/fdrDpsCalculator.ts :: calculateDpsMaturity`
  * `src/store/index.ts :: addSanchaypatra`
  * `src/store/index.ts :: collectSanchaypatraPayout`
  * `src/store/index.ts :: encashSanchaypatra`

### Adaptive Desktop Shell Feature Flags And Encrypted Vault
Controls workspace complexity through persisted `featureFlags` presets, global shortcuts, and PBKDF2 + AES-256-GCM encrypted backup vaults.
* **Plain-English Walkthrough:** Toggling **Pure Realbyte Minimal Mode**, **Full Suite**, or individual switches in Settings immediately updates the persisted flag set, so unused tabs and power cards disappear while logging via the global keypad (`N` / `Ctrl+K`) and Privacy Mode (`Shift+P`) stay available. Backups export either as plain JSON or encrypted with a user passphrase using PBKDF2-SHA256 and AES-256-GCM.

```mermaid
flowchart TD
    %% Color Definitions (Obsidian & GitHub compatible)
    classDef startNode fill:#1d4ed8,stroke:#1e3a8a,color:#ffffff
    classDef processNode fill:#0f766e,stroke:#115e59,color:#ffffff
    classDef outputNode fill:#15803d,stroke:#14532d,color:#ffffff
    classDef trapNode fill:#b91c1c,stroke:#7f1d1d,color:#ffffff

    UserAction([Start: Feature Preset, Shortcut or Vault Export]):::startNode -->|updates store| Flags["setFeatureFlag / applyFeaturePreset"]:::processNode
    Flags -->|filters nav & cards| Shell([Output: Minimal Realbyte UI or Full Power Suite]):::outputNode
    UserAction -->|export or restore| Crypto["vaultCrypto: PBKDF2-SHA256 + AES-GCM"]:::processNode
    Crypto -->|valid passphrase| VaultDone([Output: Encrypted Backup Restored / Saved]):::outputNode
    Crypto -.->|wrong passphrase| PassError["Reject Decryption & Preserve Current State"]:::trapNode

    subgraph Legend["Legend (Color Guide)"]
        L1(["Blue = User Toggle or Export Trigger"]):::startNode
        L2["Teal = Flag Routing & WebCrypto Cipher"]:::processNode
        L3(["Green = Tailored UI or Secured Vault"]):::outputNode
        L4["Red = Passphrase Verification Guard"]:::trapNode
    end
```

* **Code Anchors:**
  * `src/store/index.ts :: DEFAULT_FEATURE_FLAGS`
  * `src/store/index.ts :: applyFeaturePreset`
  * `src/store/index.ts :: setFeatureFlag`
  * `src/store/index.ts :: togglePrivacyMode`
  * `src/store/index.ts :: setBudgetMode`
  * `src/App.vue :: visibleTabs`
  * `src/modules/exporters/vaultCrypto.ts :: encryptVaultJson`
  * `src/modules/exporters/vaultCrypto.ts :: decryptVaultJson`

## 4. Recipes: How to Add New Things Safely
* **To add a new gated module:**
  1. Add the flag to `src/types/index.ts :: FeatureFlags` and `src/store/index.ts :: DEFAULT_FEATURE_FLAGS`.
  2. Expose a toggle in `src/components/SettingsTab.vue :: featureFlagItems` and filter the surface in `src/App.vue :: visibleTabs`.
  3. Add a Vitest case under `src/tests/` and record it as the feature's `Verified By:` anchor in `docs/PRODUCT.md`.
* **To add a new statement importer:**
  1. Create `src/modules/importers/<format>Parser.ts` returning the shared parsed-transaction shape.
  2. Wire it through `src/modules/importers/ofxParser.ts :: mapParsedStatementToTransactions` conventions so fingerprints stay deterministic.
  3. Add a parser test and update the `Actual Budget Harvested Engines And Vault Crypto` anchors above.
* **To add a new SQLite column or table:**
  1. Edit `shared/schema/v1_core.sql` (rounded `INTEGER` for every BDT amount).
  2. Mirror it in `electron/db/sqliteService.ts :: saveFullState` and `:: loadFullState`.
  3. Run `npm test` — WAL and round-trip behavior is asserted by `src/tests/electronDbAndProxy.test.ts :: MoneySqliteService`.
