# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository shape

Single file: `index.html` (~890 lines). Everything — markup, CSS, JS, and the stock dataset — lives in this one file. No package.json, no build step, no tests, no dependencies beyond the Google Fonts CDN link in `<head>`. The UI is Korean (KOSPI stock analysis terminal).

## Running / previewing

Open `index.html` directly in a browser — there is nothing to build or serve. For a localhost URL (e.g. if testing relative fetches later), any static server works, e.g. `python -m http.server` from the repo root.

## Architecture

### Data model (lines ~446–616)
- `STOCKS`: object keyed by 6-digit KRX code (e.g. `'005930'`). Each entry carries price/change, valuation stats, `chart` (sparkline points), `yLabels`, `news[]`, analyst `ratings[5]` (적극매수/매수/중립/매도/적극매도), and `aliases[]` for search.
- `STOCK_ORDER`: controls the order stocks appear in the sidebar watchlist. **Adding a stock requires entries in both `STOCKS` and `STOCK_ORDER`** — otherwise it's searchable but invisible in the list.
- `chart` values are **already-scaled SVG Y coordinates** for the 800×240 viewBox (lower number = higher on screen), not prices. `yLabels` supplies the axis text independently — if you change `chart`, update `yLabels` to match visually.

### Render pipeline
- `renderStock(code)` is the single entry point that repopulates the hero panel. It writes into ~25 elements by ID (`price`, `tickerSymbol`, `chartLine`, `chartArea`, `ratingGrid`, `newsBody`, etc.). Any new data field must be wired through both the STOCKS schema and this function.
- `renderWatchlist()` builds the sidebar once on load; click handlers call `renderStock`.
- `buildChartPath` (main chart) and `buildSparkPath` (watchlist mini-chart) are the only SVG path generators.

### Search
- `findStock(query)` matches in priority order: exact code → exact name/alias → substring on name/code/alias. Used by the Analyze button.
- `searchStocks(query)` powers the autocomplete (substring, capped at 6).
- The Analyze input, chips, and watchlist rows are three parallel paths that all funnel into `renderStock`.

### Static vs dynamic content
Driven by JS (updates on stock change): hero card, analyst panel, news list, watchlist.
Hardcoded in HTML and never updated: top-bar market status (KOSPI/KOSDAQ/환율), sector heatmap, 급등락 mover list, breadcrumb label prefix. If a task asks to "update the market data," clarify which block — half of it lives only in the markup.

## Conventions

- **Color semantics are inverted from Western markets**: `--up` is red (`#FF4747`) and `--down` is blue (`#3B9FFF`) per Korean convention. Do not "fix" this.
- Prices and numeric stats use `font-family: 'Geist Mono'` via the `.mono` class and `toLocaleString('ko-KR')`. Keep the mono font on anything numeric for alignment.
- The minus sign used in change/percent formatting is the typographic `−` (U+2212), not ASCII `-` — see `fmtChange` / `fmtPct`. Match this if you add new formatters.
- Korean text in the UI uses Noto Sans/Serif KR; don't switch to Latin-only fonts for labels.
