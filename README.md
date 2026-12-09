# SemakBelian

- **Demo video:** (https://drive.google.com/file/d/1qP0_-oZyQAuNOn-05gBKV8_2_EnMn-5u/view?usp=sharing)
- **Live demo:** https://semakbelian-v1-800464878357.asia-southeast1.run.app/ (no sign-in, synthetic sample data)
- **Code:** the app code here is exactly the submitted version (commit 9e3efe6)

## Why the live link changed

The live link in our submission (semakbelian-submission.onrender.com) stopped opening, so we moved the same submitted version to a new server. The app's code was not changed.

- **Cause:** the free Render server has 512 MB of memory. The submitted version keeps its demo database in memory and needs about 800 MB at start, so the server ran out of memory and the page did not load.
- **Fix:** we deployed the submitted code unchanged (commit [9e3efe6](https://github.com/derrick0214/SemakBelian-Submission/tree/9e3efe6c96c5331467e624e1fab3bc694b4b8f24)) to Google Cloud Run with 2 GB of memory, with the ILMU AI features turned on. No features were added and nothing was fixed in the code. This commit only updates this README, adds the final demo video and removes the old SUBMISSION.md.
- **First visit:** the server sleeps when nobody uses it, so the first page can take 10 to 30 seconds to load. Demo data is cleared when it sleeps.

To try it, open **Check a delivery** and upload the three sample files `PO-1001.pdf`, `DO-1001.pdf` and `INV-1001.pdf` from `backend/demo-data/`. SemakBelian shows **RM180.00 to query**.

## About SemakBelian

**SemakBelian** ("check the purchase" in Malay) helps Malaysian restaurants, cafés and other food and beverage businesses stop paying for goods they did not order or did not receive. It reads the purchase order (PO), the signed delivery order (DO) and the supplier's invoice, matches them line by line, and shows finance exactly what to query before the invoice is paid.

Three AI agents built on the [ILMU API](https://docs.ilmu.ai) from YTL AI Labs do the reading, checking and writing. Fixed rules calculate every amount, and finance makes the decision.

**Built with:** React, TypeScript, Node.js, PostgreSQL and the ILMU API (chat, vision, and text to speech for the demo narration).

## Problem statement

Restaurants pay supplier invoices every day without checking them line by line, so small overcharges get paid without anyone noticing.

Each purchase leaves three documents. The PO says what was ordered and at what price. The DO, signed at the back door, says what actually arrived. The invoice says what the supplier wants to be paid.

These three rarely get compared:

- **Invoices pile up.** The finance staff or owner who pays them is usually not the person who signed for the goods.
- **Documents are messy.** They come as PDFs, scans and phone photos, in English, Bahasa Malaysia or Chinese.
- **Names don't match.** The same product is "Minyak Masak 5L" on the invoice and "Cooking Oil 5L" on the PO.

So differences slip through: two cartons billed but never delivered, a unit price a few ringgit above what was agreed, or an item nobody ordered. Each one is small, but they repeat every day across every supplier. Spreadsheets and accounting software don't fix it, because the hard part is getting the lines off three different documents and lining them up, not the arithmetic.

## Solution

SemakBelian does the three-way match for the business, and a person makes every payment decision.

1. **Upload** the PO, the signed DO and the invoice as PDFs, scans or phone photos.
2. **The Document Agent reads them.** Text PDFs are read directly. Scans and photos are read by ILMU's vision model (`ilmu-vision-v1.3`). When the supplier names a product differently, ILMU (`ilmu-mini-v3.3`) suggests the matching PO line, and finance confirms it.
3. **The Audit Agent checks every line** with fixed, auditable rules using exact decimal money. It separates quantities not delivered from prices above the PO and links each figure back to the page it was read from. ILMU drafts an explanation and a message to the supplier in English, Bahasa Malaysia or Chinese.
4. **Finance decides.** They approve, or put the invoice on hold and send the message. An invoice cannot be approved until every difference is explained, and a supplier invoice can be approved only once.
5. **The Intelligence Agent learns from approved invoices only.** It builds a price history and writes purchasing and negotiation advice from those facts.

**Example from the demo:** the invoice charges 20 cartons of cooking oil at RM45.00. The PO agreed RM40.00 and the signed DO shows 18 cartons. SemakBelian flags **RM180.00 to query**: RM90.00 for the 2 cartons that never arrived, and RM90.00 for the price above the PO.

## Why choose SemakBelian

- **It catches money before it is paid.** Every check ends in a clear amount to query and where it comes from, not a vague warning.
- **AI never sets an amount.** ILMU reads documents, pairs product names and writes explanations. Every figure comes from the rule engine, and an AI draft that uses a number the rules did not calculate is rejected.
- **Every number has evidence.** Each difference links back to the PO, DO and invoice lines it came from and to the original file, so finance can show the supplier exactly what is wrong.
- **Built for how Malaysian kitchens buy.** It reads phone photos and scans, writes in English, Bahasa Malaysia and Chinese, and pairs products that suppliers name differently.
- **Finance stays in control.** Agents assist and people decide. An invoice can't be approved twice, and every agent step is logged.
- **Data stays close to home.** ILMU processes data in Malaysia, and each request asks ILMU not to keep the content (`X-ILMU-No-Capture`).

**Status:** a working prototype, tested so far only by our team with synthetic sample documents. Our next step is a trial with a food and beverage operator using anonymised supplier documents.

## Development

Use Node.js 22 or later and npm. From the repository root:

```sh
npm ci
npm test
npm run build
npm start
```

Open http://127.0.0.1:3001. To develop with live reload, run `npm run backend` and `npm run frontend` in separate terminals and open http://localhost:5173.

The three synthetic sample PDFs are in `backend/demo-data/`. Upload PO-1001, DO-1001 and INV-1001 together. The expected total reference amount is RM980 and the invoice difference is RM180. The difference consists of RM90 in excess quantity and RM90 in unit-price difference. Open the audit, place the unresolved invoice on hold and download the CSV.

## Local image extraction

English OCR for PNG, JPEG and scanned PDF pages runs on the server using Tesseract.js and bundled English language data. File contents stay on the server. Set `OCR_ENABLED=0` to disable OCR. To use a native Tesseract installation with additional language packs, set `TESSERACT_PATH` and `TESSERACT_LANGUAGES` in `backend/.env`.

After building, run `node backend/demo-data/verify-release.mjs --ocr` to verify the digital PDF workflow and the bundled synthetic PNG, JPEG and scan fixtures. Real supplier documents and mixed-language scans still need pilot testing.

## Persistent workspaces

Without a database setting the app starts in demo mode on an in-memory database, which is emptied when the server stops. The backend reads `backend/.env` and the root `.env.local` that `neon init` writes (see `docs/deployment.md` for the team's Neon project). For persistent local workspaces, set `PGLITE_DIR=.semak-data` in `backend/.env`. For a separate PostgreSQL server use `DATABASE_URL` instead. Configure `SEMAK_TENANTS` as a JSON array of unique workspace IDs and unique random tokens of at least 32 characters. Keep tokens in the local environment or deployment secrets. Persistent mode accepts a workspace token on the sign-in page or as a Bearer token at the API. It shows the most recent 30 reconciliations for that workspace.

After compiling, run `node backend/demo-data/verify-persistence.mjs` to test two synthetic workspaces on a disk-backed PostgreSQL engine. It verifies record and document recovery after restart, finance decisions, price histories, activity logs and isolation.

Every mode stores data in the business tables of `backend/database/migrations/001_core_schema.sql`: reconciliations, documents and their original files, lines, evidence, corrections, audit runs, findings, reviews, approved invoice keys, prices and agent logs, each with the workspace's `org_id`. The server applies new migration files at start-up. Each request reads only the records it needs and saves its changes in one transaction; a write is checked against the version of the record it read, so edits to different records never block each other. A supplier invoice number can be approved once per workspace, enforced by a unique key even when two approvals race.

Data from the first persistent version (one JSONB snapshot per workspace in `semak_workspace_state`) is moved into the business tables automatically at the first start, and the old table is kept as `semak_workspace_state_v1`. `npm run verify:migration` checks that move against real v1 data in `backend/demo-data/fixtures/`: every record, file, CSV, price and log must match what v1 served.

To verify a separate PostgreSQL server, run `DATABASE_URL=postgres://user:password@host:5432/database node backend/demo-data/verify-postgres.mjs` after building. Managed providers usually need `?sslmode=require` at the end of the URL. The script creates two synthetic workspaces with fresh IDs, uploads the three sample PDFs, checks the RM180 difference, hold, CSV, approval, duplicate-invoice block and price history, then restarts the app and checks that records, original PDFs, CSV and prices are recovered and that neither workspace can open the other's data. It deletes its two workspaces at the end unless `KEEP_VERIFY_DATA=1` is set. Set `RESTART_DATABASE_COMMAND` to a shell command that restarts PostgreSQL to also check that the running app reconnects.

A dedicated PostgreSQL instance, per-user roles, and private object storage still need deployment work and validation before using real supplier documents.

## AI with ILMU

The three agents use the [ILMU API](https://docs.ilmu.ai) (YTL AI Labs, hosted in Malaysia). The rule engine still calculates every amount; the model reads, matches and writes, and finance decides.

| Agent | What ILMU does | Guard |
|---|---|---|
| Document Agent | Reads scanned pages and photos (`ilmu-vision-v1.3`), then the rule-based parser reads the rows. Falls back to local OCR. | The transcription is flagged for review against the original. |
| Document Agent | Suggests which PO line a differently named line is ("Minyak Masak 5L" for "Cooking Oil 5L"). | Only names, quantities and units are sent. Suggestions change nothing until finance applies them. |
| Audit Agent | Drafts an explanation of each finding and a message to the supplier, in English, Bahasa Malaysia or Chinese. | A draft with any amount, decimal or percentage the engine did not calculate is refused. Nothing is saved or sent. |
| Intelligence Agent | Writes purchasing analysis and negotiation points from approved prices. | Price facts are computed from approved invoices and shown with the text; other figures are refused. |

- Set `ILMU_API_KEY` in `backend/.env` (see `.env.example`). Without it the AI buttons are hidden and everything else works; if ILMU fails, the request answers `503 AI_UNAVAILABLE` and the workflow carries on.
- `ILMU_MODEL` defaults to `ilmu-mini-v3.3`, available on pay-as-you-go; `nemo-super` needs a Claw plan. `ILMU_VISION_MODEL=off` keeps scans on local OCR.
- Every request sends `X-ILMU-No-Capture: true`, so ILMU keeps the usage record but not the content.
- `ILMU_API_KEY=sk-... npm run verify:ilmu` checks all four features with a real key and synthetic documents, for a few sen. Behind an HTTPS proxy also set `NODE_USE_ENV_PROXY=1`.

## API contract

`docs/openapi.json` describes the API the server implements, including the error code table and the typical call sequence. Build against it. The earlier target design is kept in `docs/openapi-target.json`.

- Every record write except upload and audit requires `expectedRevision`, the `revision` you last read. An old revision returns `409 REVISION_CONFLICT` with the current revision and status.
- Write endpoints accept an optional `Idempotency-Key` header. A retry with the same key and request returns the first response with `Idempotent-Replayed: true`; the same key with a different request returns `409 IDEMPOTENCY_KEY_REUSED`.
- Every error has `code`, `message` and `requestId`, and every response carries `X-Request-Id`.

## Checks

After `npm run build`:

```sh
npm run verify            # contract, PGlite persistence and release checks
npm run verify:postgres   # needs DATABASE_URL, see above
```

To deploy the team test environment on Render and check it with two workspaces, follow `docs/deployment.md`. `backend/demo-data/verify-deployment.mjs` runs the acceptance flow against any deployed URL, before and after a restart.

`npm run verify:contract` checks that every route is documented and that every status, error code and response body matches `docs/openapi.json`, including replayed and conflicting writes and five concurrent edits.
