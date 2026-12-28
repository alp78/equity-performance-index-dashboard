# Global Exchange Monitor

Global Exchange Monitor is a financial dashboard for tracking and comparing global stock market indices. It runs on Google Cloud with SvelteKit, FastAPI, BigQuery and DuckDB. A single JSON manifest configures the index coverage: any equity index with public end-of-day prices can be added.

## Dashboard Modes

**Index Benchmarks**

- Normalized percentage change of all configured indices, in local currency or adjusted to USD
- Performance statistics table
- Pearson correlation heatmap
- News feed
- Economic calendar

**Sector Analysis**

- Comparison of one sector across indices, or breakdown of one index by sector
- Industry detail with donut charts
- Best and worst stocks per sector
- Return overlays weighted by sector

**Stock Browser**

- Candlestick chart of a stock with moving averages
- Technical indicators: RSI, MACD, Bollinger Bands, ATR and Beta
- Largest movements by return
- Most active stocks by volume surge

**Macro Context**

- Risk dashboard: VIX, MOVE, credit spreads, yield curve and USD index
- Live BTC, gold and EUR/USD prices through WebSocket
- FX cross-rates
- Central bank interest rates
- Economic calendar

## Architecture

![System Architecture](docs/Diagram.jpg)

### Data Pipeline

1. **Ingestion**

   A Cloud Function runs daily via Cloud Scheduler, fetching end-of-day prices from Yahoo Finance with exchange-calendar-aware gap detection. Data is archived as NDJSON in Cloud Storage and appended to BigQuery.

2. **Cache Hydration**

   On ingestion completion, a webhook triggers the backend to pull fresh data from BigQuery into an in-memory DuckDB instance. Two-phase startup loads priority indices first, then remaining indices in parallel.

3. **Serving**

   FastAPI on Cloud Run exposes 40+ REST endpoints with per-endpoint TTL caching, singleflight deduplication, and stale-while-revalidate headers. A WebSocket feed broadcasts live crypto and macro instrument ticks.

4. **Presentation**

   SvelteKit SPA on Firebase Hosting consumes REST snapshots and WebSocket streams. Svelte 5 runes update only the prices that change on the page.

### Key Technical Decisions

**DuckDB in memory**

- Analytical queries run in under a millisecond, without a BigQuery cost per request.
- A read-write lock protects reads during write operations.

**Circuit breakers**

- Each data provider is isolated, with a configurable failure threshold and automatic recovery.

**Precomputed sector series**

- Sector and industry time series are computed in DuckDB at startup, so a change of mode or sector needs no new calculation.

**Hybrid data model**

- End-of-day history comes from BigQuery, and live intraday prices come from external WebSocket feeds.

**USD adjustment**

- Daily ECB exchange rates convert all index prices and returns to USD for comparison between markets.

## Project Structure

```
global-exchange-monitor/
├── backend/                  # FastAPI + DuckDB serving layer
│   ├── main.py               # API server: endpoints, startup, WebSocket feeds
│   ├── index_config.py       # Index configuration loader
│   ├── sql/                  # SQL template files for all queries
│   └── config/               # indices.json (synced copy from root)
├── ingestion/                # Cloud Function, daily EOD price sync
│   └── main.py               # Gap detection, Yahoo Finance download, BigQuery load
├── frontend/                 # SvelteKit 5 + Tailwind v4 dashboard
│   ├── src/lib/
│   │   ├── stores.js         # Svelte stores, persistence, global state
│   │   ├── data-loaders.js   # Data fetching with SWR caching
│   │   ├── cache.js          # In-memory + localStorage cache layer
│   │   ├── format.js         # Shared number/date formatters
│   │   ├── index-registry.js # Index metadata derived from indices.json
│   │   ├── theme.js          # Color tokens, sector palette, theme utilities
│   │   ├── styles/           # Design tokens, dark/light themes, responsive breakpoints
│   │   └── components/
│   │       ├── ui/           # Primitive UI components (Card, Badge, Stat, Tooltip, etc.)
│   │       ├── sidebar/      # Navigation + mode-specific sidebar panels
│   │       ├── shared/       # Cross-mode components (PriceChart, LiveTicker)
│   │       ├── stock/        # Stock browsing panels
│   │       ├── sector/       # Sector analysis panels
│   │       └── macro/        # Macro/overview panels
│   └── src/routes/           # Single-page dashboard orchestrator
├── config/
│   └── indices.json          # Single source of truth for all index metadata
└── docs/                     # Architecture diagram
```

### Backend API

The backend serves market data through REST endpoints and live prices through a WebSocket.

**Stock data**

- `/summary`
- `/data`
- `/rankings`
- `/most-active`
- `/technicals/{symbol}`

**Index data**

- `/index-prices/data`
- `/index-prices/stats`
- `/index-prices/single/{symbol}`

**Sectors**

- `/sector-comparison/table`
- `/sector-comparison/sectors`
- `/sector-comparison/industries`

**Macro**

- `/correlation`
- `/news`
- `/macro/calendar`
- `/macro/risk-summary`
- `/macro/fx`
- `/macro/rates`

**Real-time**

- `WS /ws`: live crypto and macro instrument prices

**System**

- `/health`
- `/api/admin/refresh/{index}`

### Frontend Design System

- **Fonts:** Geist + Geist Mono (CDN-loaded), Inter fallback
- **Themes:** Dark (primary) and light, toggled via `data-theme` attribute
- **Tokens:** CSS custom properties for spacing, radius, shadows, chart palette, numeric font sizes
- **Responsive:** 7 breakpoints from 375px to 1920px+, container queries for component-level adaptation
- **Charts:** TradingView lightweight-charts for time series, ECharts for pie/donut visualizations

## Tech Stack

**Frontend**

- SvelteKit 2
- Svelte 5
- Tailwind CSS v4
- lightweight-charts
- ECharts

**Backend**

- FastAPI
- DuckDB
- pandas
- httpx
- WebSockets

**Data**

- BigQuery
- Cloud Storage
- Yahoo Finance
- Binance
- Finnhub
- FRED
- Frankfurter

**Infrastructure**

- Cloud Run
- Cloud Functions
- Cloud Scheduler
- Firebase Hosting
