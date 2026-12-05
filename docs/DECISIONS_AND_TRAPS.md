# Architectural Decisions, Waivers & Landmines (`DECISIONS_AND_TRAPS.md`)
> Records Money Manager's architectural pivots, who made each choice, the rejected alternatives, and the engineering traps never to touch. *(Implementation anchors are owned by `docs/ARCHITECTURE.md`; 1-line pointers stay in root `AGENTS.md`.)*

## 1. Architectural Decisions, Pivots & Audit Waivers

### Local Sanchaypatra Over Wall Street Bonds
Replaced international market bond tracking with localized Bangladesh National Savings Certificates (Sanchaypatra), FDR, and DPS modules.
* **Decision Maker:** Human
* **Options Considered:**
  * **Rejected / Waived:** Wall Street ticker/bond tracking — irrelevant to the user's actual domestic fixed-return instruments and carried needless market-data dependencies.
  * **Chosen:** Sanchaypatra, FDR, and DPS engines with government slab brackets, AIT withholding, and premature-encashment penalties.

### Electron Over Tauri Complete Migration
Migrated completely from Tauri 2 / Rust to Electron + `better-sqlite3` WAL + a Node HTTP proxy to eliminate WebView CORS blocks and support native binary `money_android.sqlite` reading.
* **Decision Maker:** Human
* **Options Considered:**
  * **Rejected / Waived:** Tauri 2 WebView + `localStorage` — browser `fetch()` inside the WebView hit CORS restrictions against Realbyte's embedded phone server, and binary `.sqlite` files required manual conversion scripts.
  * **Chosen:** Electron + `better-sqlite3` + Node HTTP proxy — the Main Process makes CORS-free LAN requests, reads binary Android `.sqlite` files directly, and persists app state in local WAL SQLite.
* **Visual Pivot Map (What Failed vs. What Works):**

```mermaid
flowchart LR
    %% Color Definitions (Obsidian & GitHub compatible)
    classDef failedNode fill:#b91c1c,stroke:#7f1d1d,color:#ffffff
    classDef activeNode fill:#15803d,stroke:#14532d,color:#ffffff

    subgraph Rejected["Tauri 2 WebView Track - Removed"]
        A1["WebView fetch to Phone :10000"]:::failedNode -->|blocked by| A2["CORS & timeout failures"]:::failedNode
        A3["Manual SQL/JSON dump"]:::failedNode -->|created friction| A4["Could not read binary .sqlite"]:::failedNode
    end

    subgraph Chosen["Electron + better-sqlite3 Track - Active"]
        B1["Node HTTP Proxy in Main Process"]:::activeNode -->|zero CORS| B2["Retry + HTML Guard + Probe"]:::activeNode
        B3["better-sqlite3 WAL + Binary Reader"]:::activeNode -->|native I/O| B4["Direct .sqlite sync & atomic WAL"]:::activeNode
    end

    subgraph Legend["Legend (Color Guide)"]
        L1["Red = Rejected / Broken Path"]:::failedNode
        L2["Green = Active / Working Path"]:::activeNode
    end
```

### Whole Taka Integer Rounding No Paisa
Stores and computes all BDT monetary amounts as whole integer Taka via `roundTaka()` instead of multiplying by 100 into paisa/cents.
* **Decision Maker:** Human
* **Options Considered:**
  * **Rejected / Waived:** Integer-paisa scaling (`* 100` / `/ 100` everywhere) — adds conversion noise across TypeScript, SQLite, and UI for a currency whose everyday cashflow is whole-Taka.
  * **Chosen:** Single `roundTaka()` boundary with `INTEGER` money columns, so every layer displays and stores the identical number.

### Modular Feature Flags Anti Feature Creep
Gates every lateral power module behind persisted `featureFlags` with 1-click Pure Realbyte Minimal Mode vs Full Suite presets.
* **Decision Maker:** Human
* **Options Considered:**
  * **Rejected / Waived:** Always-on full feature surface — made daily logging feel heavy and drifted away from Realbyte's fast, uncluttered feel.
  * **Chosen:** 13 persisted toggles plus two presets, so Sanchaypatra, Charts, Envelope Budgets, Goals, CC EMIs, IOU Khata, Multi-Currency, Receipts, Rules/Recurring, Bank Importers, Double-Entry, Vault Backup, and Privacy Mode are individually switchable.

---

## 2. Do-Not-Touch Engineering Landmines (Traps)

### Electron Asar Unpack And Vite Relative Base
Packaging Electron without `base: './'` in Vite or without unpacking `better-sqlite3` from ASAR produces a blank window or a native `.node` load crash in portable builds.
* **Strict Rule:** **NEVER** remove `base: './'` from `vite.config.ts` or drop `"asarUnpack": ["node_modules/better-sqlite3/**/*"]` from `package.json`.
* **Why This Trap Exists (Plain English):** A portable `.exe` loads its renderer from `file://`, so absolute asset URLs resolve to the wrong drive root and render nothing, while native `.node` binaries cannot be loaded from inside an ASAR archive at all.
* **Protected Code Anchors:**
  * `vite.config.ts :: base`
  * `package.json :: asarUnpack`

### Raw SQLite Concurrency And Journal Locking
Always enforce `PRAGMA journal_mode=WAL`, `BEGIN IMMEDIATE` / `COMMIT`, post-foreign-key-remap fingerprint computation, and `reconcileRealbyteSync` to prevent DB locks, duplicate rows, or double-counted balances.
* **Strict Rule:** **NEVER** open a SQLite connection without the WAL pragmas, write outside an atomic transaction, or compute a fingerprint before foreign keys are remapped.
* **Why This Trap Exists (Plain English):** The phone and the desktop can both be written between syncs; a fingerprint taken before FK remapping changes the moment the row lands locally, so the same transaction looks new on the next pull and gets inserted twice. WAL plus `BEGIN IMMEDIATE` keeps concurrent readers and the single writer from locking or corrupting the file mid-merge.
* **Protected Code Anchors:**
  * `electron/db/sqliteService.ts :: MoneySqliteService`
  * `electron/db/sqliteService.ts :: saveFullState`
  * `src/modules/sync/syncCoordinator.ts :: reconcileRealbyteSync`
  * `src/modules/sync/syncCoordinator.ts :: computeTransactionFingerprint`
  * `src/store/index.ts :: withSyncLock`
  * `src/store/index.ts :: syncFromPcManager`
  * `src/store/index.ts :: syncFromSqliteVault`

### Sanchaypatra Cumulative Slab And AIT Math
Offset tiered slab brackets by existing cumulative Sanchaypatra holdings, clamp month-end payout dates without UTC drift, and apply 5%/10% AIT withholding.
* **Strict Rule:** **NEVER** restart slab tiers at zero for a new certificate, skip AIT withholding, or compute payout dates with naive `Date.setMonth()` arithmetic.
* **Why This Trap Exists (Plain English):** Bangladeshi savings-certificate tax brackets apply to a taxpayer's cumulative holdings, so each new certificate begins where the previous ones ended; ignoring that understates profit and tax. Month-end issue dates (e.g. the 31st) silently roll into the next month under naive date math, shifting every future payout.
* **Protected Code Anchors:**
  * `src/modules/sanchaypatra/calculator.ts :: calculateSanchaypatraProfit`
  * `src/modules/sanchaypatra/calculator.ts :: calculateEarlyEncashment`
  * `src/modules/sanchaypatra/calculator.ts :: addMonthsClampedISO`

### Realbyte Html Session Guard
A Realbyte pull must throw `REALBYTE_SESSION_INACTIVE` when the phone returns an HTML page, never parse it as JSON or treat it as zero transactions.
* **Strict Rule:** **NEVER** remove or soften the HTML-response guard in the proxy, and never fall back to an empty result when HTML arrives.
* **Why This Trap Exists (Plain English):** Realbyte's PC Manager server answers with a login HTML page when the phone app has gone to the background. A naive `JSON.parse` either crashes with a confusing syntax error or, worse, is caught and reported as a successful sync — making the user believe their data is up to date when nothing was pulled.
* **Protected Code Anchors:**
  * `electron/net/realbyteProxy.ts :: REALBYTE_SESSION_INACTIVE`
  * `electron/net/realbyteProxy.ts :: fetchRealbyteTransactions`
  * `src/modules/realbyte/client.ts :: fetchTransactionsChunked`

### Reintroducing Deprecated Index Files
Never recreate `INDEX.md` or `00-INDEX.md`; every documentation node lives in `docs/` behind a self-describing slug header.
* **Strict Rule:** **NEVER** add a hand-maintained index file or store line numbers in documentation — scan with `grep -n -A 1 "^### \[" docs/` and compute live line bounds on demand.
* **Why This Trap Exists (Plain English):** A stored index or recorded line numbers go stale on the first edit and silently point readers at the wrong section, so the index becomes misinformation that looks authoritative.
* **Protected Code Anchors:**
  * None — this is a documentation-process trap with no code surface.
