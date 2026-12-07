# AGENTS.md — Trade Flow Explorer (narunas.io)

Everything an agent (or human) needs to work in this repo. Read this before
changing anything. This project has been built agent-first across many
sessions; this file is the map.

## What this is

A static, keyless, free-data web app: pick two countries (or search a
product) and see their **direct trade** (goods, services, monthly, TiVA),
their **indirect trade** (estimated rerouting through intermediary
countries — our differentiator, nobody else ships this in a public UI),
and **product-level intelligence** (search, growth, unit prices, top
importers/exporters per product).

**Live site: https://narunas.io** — currently in **MAINTENANCE MODE**: the deploy
repo's `web/` contains only a single static maintenance page ("coming soon /
under maintenance due Lithuanian weather") + `CNAME`, and the Pages workflow
serves `web/` directly with no build. The full app is NOT lost — it lives in
this workdir AND in the deploy repo's git history (last app commit: `98bb721`).

**To restore the full app**: `git revert <maintenance-commit>` in the deploy
repo, or `git checkout 98bb721 -- web/ .github/workflows/deploy.yml`, then
commit and push. The workdir `web/` never changed — it is still the source of
truth for the app.

## Repo layout — two repos, one truth

- **THIS directory** = source of truth. Pipeline scripts, web app,
  python backend (legacy/local), tests, docs. All development happens
  here.
- **Deploy repo** = a clone at `/tmp/narunas` (WARNING: `/tmp` is
  wiped periodically — if missing, re-create: `gh repo clone
  ronakforcast/narunas /tmp/narunas`). Deploy = rsync `web/` into it
  (plus changed `scripts/`), commit, push. Nothing else lives there.

```
scripts/            python data pipeline (run order below)
server/             fastapi backend (local use only; live site is static)
tests/              python tests (pytest)
web/                the actual site (Vite + React + TS, static build)
web/public/data/    generated data (gitignored in workdir, shipped in deploy repo)
web/src/            app code
web/src/assets/     bundled JSON assets (hs6-names.json, country-ids.json)
.kimchi/docs/       session research notes + audit reports
.kimchi/plans/      the long-lived plan file (trade-flow-explorer.md)
AGENTS.md           this file
```

## Setup

```bash
make setup        # venv (.venv, pandas etc) + npm install in web/
```

Data pipeline (only needed when refreshing data, not for UI work):

```bash
make fetch            # download BACI/TiVA/BaTIS zips into data/raw (~2 GB)
make build-db         # build data/trade.db (~1 GB; ~3 min; rebuilds from scratch)
make build-indirect   # indirect_goods table (~2.5 min)
python3 scripts/gen_hs4_names.py   # hs4 names asset (after export-static)
python3 scripts/gen_hs6_names.py   # hs6-names.json (needs only data/extracted CSVs)
make export-static    # regenerate 233 country pair files -> web/public/data/pairs/
python3 scripts/export_products.py # regenerate 1,320 product files -> web/public/data/products/
```

## Pipeline details (current state)

- `build_db.py`: BACI HS12 V202601 (goods through 2024) → `direct_goods`
  (all years), `flows_goods_hs6` (HS6 detail for **2023+2024** with
  `qty` metric tons — needed for growth and unit prices), TiVA 2025
  edition (through 2022), BaTIS BPM6 services (through 2024).
- `build_indirect.py`: the indirect estimate per pair:
  `min(exports A→C, exports C→B)` over top-10 intermediaries, both
  directions, top-3 HS4 products per intermediary. Same heuristic as
  the CEPR/EBRD literature.
- `export_static.py`: per-country gzipped JSON (`web/public/data/pairs/
  {ISO3}.json.gz`, 39 MB total). Per partner: goods yearly series,
  **top-100 products per direction** as `[hs6, v2024, v2023, qty]`
  (descriptions are NOT shipped — joined client-side from the bundled
  hs6-names asset), lane product counts (`fn`/`tn`), services, indirect,
  TiVA.
- `export_products.py`: per-HS4-heading + per-chapter global files
  (`web/public/data/products/`, 1,320 files, 1.3 MB total): world totals
  + growth, top-20 importers (with their top-3 direct suppliers),
  top-20 exporters, top HS6 children. Powers the product-first landing
  mode.
- **Product-level indirect totals are deliberately NOT computed** —
  summing across all routes double-counts intermediary flows. Indirect
  lives per-pair only.

## Frontend map (web/src)

- `App.tsx` — deck layout, state machine, product-first mode
- `WorldMap.tsx` — d3-geo orthographic globe, drag-rotate, animated
  trade-route comets, country labels
- `FlowChart.tsx` — the sankey (direct + via intermediaries)
- `TopProducts.tsx` — **Product intelligence card**: product search,
  direction tabs, sort by value/growth/$ per kg, drill panel with
  chapter→heading breadcrumb, CSV export
- `ProductGlobal.tsx` + `ProductSearchInput.tsx` — product-first
  landing flow (search → global markets view → click market = B,
  exporter = A → pair view)
- `productSearch.ts` — typo-tolerant search over bundled HS6/HS4/
  chapter index; `products.ts` — growth/price/hierarchy helpers
- `hs.ts` — accessor for `assets/hs6-names.json` (5,202 HS6 + 1,225
  HS4 + 97 chapter titles)
- `api.ts` — static data layer (country/pair/product files, gzip via
  DecompressionStream with clone-fallback), Eurostat Comext monthly
  (browser-direct, CORS \*), Bing News RSS via `proxy.cors.dev` +
  GDELT fallback
- `PairPanel.tsx`, `BalanceBanner.tsx`, `TopPartners.tsx`,
  `MonthlyCard.tsx`, `NewsCard.tsx`, `CountrySlot.tsx`

Theme (command center): deep-space `#05070b`, amber `#ff8c00` (A),
cyan `#00e5ff` (B), Rajdhani + JetBrains Mono, HUD corner brackets.
**No watermarks anywhere** (user rule).

## The deploy ritual — NEVER skip the gate

1. `cd web && npx tsc --noEmit` (must be clean) and `npx vitest run`
   (**42 tests must pass** — a deploy once slipped through with a
   failing test; the gate exists because of that).
2. `rsync -a --delete --exclude node_modules --exclude dist --exclude .vite
   web/ /tmp/narunas/web/` then copy changed `scripts/*.py` too.
3. **Restore the CNAME**: `cd /tmp/narunas && git checkout HEAD --
   web/public/CNAME` (rsync deletes it; it only exists in the deploy
   repo — losing it breaks the narunas.io binding).
4. Secret scan the staged diff (no credentials anywhere, ever).
5. Commit (conventional one-liners, `Co-Authored-By: Kimchi
   <noreply@kimchi.dev>` trailer) and `git push origin main`.
6. Verify live after ~100 s: new bundle hash, pair + product files
   serve with expected shape.

## Verification anchors (use after any pipeline rebuild)

- World goods trade 2024: **≈ $22.89T** (DB sanity + product export)
- LTU→RUS goods 2024: **$688M** (matches Eurostat −0.3%)
- LTU→IND lane: 907 HS6 products, top-100 ≈ 95% of lane value
- 233 country files, 1,224 heading + 96 chapter product files
- Live spot: `data/products/3004.json.gz` → world $492B, top importer
  USA ($94.5B, from CHE/IND/IRL)

## Known constraints & gotchas

- **Free/keyless only** — no credentials in code, data, or repo. Ever.
- GDELT rate-limits this IP (persistent 429s; ~1 req/5 s when it works).
  News = Bing RSS via `https://proxy.cors.dev/` primary, GDELT fallback.
  allorigins dead (522), rss2json Cloudflare-blocked, Google News RSS
  blocks cors.dev.
- GitHub Pages = static: security headers only via meta (CSP,
  referrer). X-Frame-Options etc. impossible without moving hosting.
- `api.ts` gzip reader: server may decode in flight — we clone the
  response before gunzip and fall back to plain text.
- `/tmp` volatility also wiped QA tooling before; the CDP capture
  approach (headless Brave + Node WebSocket, no deps) is documented in
  `.kimchi/docs/` and easy to rebuild.
- Data vintages: goods/indirect 2024, TiVA 2022, monthly live (EU
  reporters via Comext). Annual refresh each Jan/Feb when BACI/BaTIS/
  TiVA publish.
- Python tests (`make test`) cover the pipeline; web tests cover the
  UI. Run both when touching either side.

## Deeper docs (read when relevant)

- `.kimchi/docs/` — data-sources research, comparable-sites analysis,
  security scans, product-intelligence research, php2shell audit
- `.kimchi/plans/trade-flow-explorer.md` — the running plan/decision log
- `README.md` — human-facing project readme
