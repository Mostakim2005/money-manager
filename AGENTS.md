# Project Operating Instructions (`AGENTS.md`)
> Inherits universal operating rules, tool routing, security boundaries, and delivery workflow from global `AGENTS.md`. Do not duplicate those rules here.

## 1. Run & Recover
- **Dev / Build web bundle:** `npm run build` (`vite build` + `vue-tsc`).
- **Compile Electron shell:** `npm run electron:compile`.
- **Run test suite:** `npm test` (`vitest run` across 12 suites in `src/tests/`).
- **Smoke check:** `npm run typecheck` and `npm test`.

## 2. Repository Identity & Stack
- **Project Name:** Money Manager
- **Verification Mode:** `GitHub-First (Remote Configured)` — `origin` is `https://github.com/Mostakim2005/money-manager.git`.
- **Runtime / Stack:** Node.js 22 (CI), TypeScript 5.4 (`vue-tsc` + `tsc -p tsconfig.electron.json`), ES modules (`"type": "module"`), Electron 45 + Vue 3.4 + Pinia 2.1 + Tailwind CSS 3.4 + `better-sqlite3` 13 (WAL mode) + Vite 5.
- **Target OS / Build Output:** Windows x64 portable `money-manager-windows-portable.exe` built by `electron-builder` into `release/` with `better-sqlite3` ASAR-unpacked.
- **Shared Libraries & Local Ports:** `@fontsource/inter` is bundled offline (no `SharedLibraries` assets). No fixed local listen port; outbound LAN HTTP calls target Realbyte Android PC Manager on port `10000`.

## 3. Verification & Build Commands
*(Mirrored in `.github/workflows/ci.yml` on push/PR.)*
- **Install:** `npm ci`
- **Typecheck / Lint:** `npm run typecheck` (`npm run lint` aliases `typecheck`)
- **Tests:** `npm test` (`vitest run`)
- **Build:** `npm run build`, `npm run electron:compile`, and `npm run electron:build` (tag/dispatch CI only)
- **Structure & Doc Parity:** `python scripts/validate-repo.py`.

## 4. Repository Layout
- `.github/workflows/` — `ci.yml` (`verify`, `docs-parity`, and tag/dispatch `build-windows`).
- `electron/` — `main.ts`, `preload.ts`, `db/sqliteService.ts`, `db/realbyteReader.ts`, `net/realbyteProxy.ts`, `types.ts`.
- `src/` — Vue 3 renderer (`components/`, `modules/`, `store/index.ts`, `types/`, `utils/`, `tests/`).
- `shared/` — `schema/v1_core.sql`, `constants/sanchaypatra_schemes.json`, `test-vectors/*.json`.
- `scripts/` — `build-electron.mjs`, `validate-repo.py`, `report-ci-failure.py`.
- `docs/` — Plain Markdown documentation (`PRODUCT.md`, `ARCHITECTURE.md`, `DECISIONS_AND_TRAPS.md`).
- `assets/icons/` — Packaged app icons referenced by `electron-builder`.

## 5. Critical Trap Warnings
*(Full rationale and code anchors live in `docs/DECISIONS_AND_TRAPS.md`.)*
- **Electron ASAR Unpack & Vite Relative Base:** Keep `base: './'` in `vite.config.ts` and the `better-sqlite3` ASAR unpack rule so portable builds do not blank-screen or fail loading `.node`.
- **Raw SQLite Concurrency & Journal Locking:** Every SQLite connection must use WAL + `BEGIN IMMEDIATE` and every sync must recompute fingerprints after foreign-key remapping.
- **Sanchaypatra Cumulative Slab & AIT Math:** Offset slab brackets by `existingHoldingsBDT`, clamp payout dates with `addMonthsClampedISO`, and apply 5%/10% AIT withholding.
- **Realbyte HTML Session Guard:** Never parse an HTML login page as JSON during a Realbyte pull — throw the session-inactive guard.
- **Never Create Deprecated Index Files:** Do not create `INDEX.md` or `00-INDEX.md`; documentation lives in plain `docs/` files only.
