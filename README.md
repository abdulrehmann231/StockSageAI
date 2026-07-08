# StockSage AI — Multi-Agent Stock Research Analyst

> **A production-grade, multi-agent AI platform** that automates financial research, sentiment scanning, and investment report generation for both Pakistani (PSX) and Global (US) markets.

StockSage AI uses a highly isolated, parallel-orchestrated agent network to fetch live market prices, compile multi-source news, and evaluate social community sentiment, compiling comprehensive investment reports with automated verdicts (Buy/Hold/Sell).

---

## 🗺️ Project Status & Progress Map

Our build plan is divided into 8 major phases. Here is the active living status of each system component:

| Phase / Component | Status | Description |
| :--- | :--- | :--- |
| **Phase 0: Infrastructure Setup** | ✅ Completed | Monorepo scaffolded, local PostgreSQL & Redis Docker environment ready, FastAPI core setup. |
| **Phase 1: Auth & Stock Search** | ✅ Completed | JWT auth with HttpOnly cookies, 88-stock seed database, fuzzy Client/Server search using `fuse.js`. |
| **Phase 2: Price Agent MVP** | ✅ Completed | yfinance (US) & Playwright Scraping (PSX) with Browser Pool (pinned-thread model) & 24h OHLC caching. |
| **Phase 3: News & Sentiment Agents** | ✅ Completed | Multi-source scrapers (Dawn, BR, Profit PK, Google News, Reddit, StockTwits, Telegram previews, Nitter). LLM-scoring. |
| **Phase 5: Orchestrator & Writer** | ✅ Completed | Concurrency (`asyncio.gather`), agent-level error isolation, LLM-based report generation & deterministic fallbacks. |
| **Phase 6: Chat, Watchlist & Alerts** | ✅ Completed | Persisted reports, chat-with-stock Q&A, watchlist CRUD, alert engine sweep with pre-fetch cooldown gating. |
| **Phase 4: Filings RAG Agent** | ⏳ Remaining | SEC EDGAR & PSX annual filings ingestion, Pinecone embeddings, and RAG grounded Q&A. |
| **Phase 7: Portfolio Tracker** | ⏳ Remaining | Multi-currency transactions ledger, portfolio modeling, and realized/unrealized gains tracking. |
| **Phase 8: Polish & Daily Briefings** | ⏳ Remaining | Daily briefings cron, macroeconomic context integration, and layout finalization. |

---

## 🛠️ What is Completed (Built So Far)

### 1. Robust Core Backend Architecture (FastAPI)
- **High-Performance Routing:** Modular routers across `api/` for Auth, Stocks, Watchlists, News, Sentiment, Reports, Chat, and Alerts.
- **Resilient Multi-Agent Orchestrator:** Fan-out architecture running Price, News, and Sentiment agents in parallel (`asyncio.gather`). If an individual agent fails, it isolates the failure and continues to generate the report with available details.
- **Intelligent Caching (Redis):** Speed-boosted workflows with strict TTLs (60s for prices, 30m for news, 2h for sentiment, 30m for reports). Cache read/write failures gracefully fall back to live fetching.
- **Advanced Social Scrapers:** Credential-free Reddit JSON parsing, Telegram public channel BeautifulSoup extraction, and best-effort X/Twitter web/official scraping.
- **Smart Report Writer:** Dynamic composite signals scoring (`[-1, +1]`) and LLM synthesis with multi-tiered deterministic fallbacks.
- **Pre-fetch Cooldown Gated Alerts:** Evaluations (`PRICE_RISE/DROP/TARGET`, `SENTIMENT_SHIFT`, `BIG_NEWS`) short-circuit early in the sweep if the alert is on a cooldown, preventing unnecessary external requests.
- **Deterministic Chat-With-Stock:** History-persistent Q&A that resolves factual inquiries (e.g., *"What's the P/E?"*) directly from stored data if LLM keys are absent.

### 2. Frontend Foundations (Next.js 14)
- **Unified App Routing:** Full page views for `/login`, `/signup`, `/dashboard`, and stock details `/dashboard/stocks/[ticker]`.
- **Search Component:** Client-side instant fuzzy search (`fuse.js`) with ARIA-accessible autocomplete roles.
- **Live Stock Pricing Card:** Real-time data updates utilizing TanStack Query auto-refetch polls.

---

## 🚧 What is Remaining & Codebase Gaps

To bring StockSage AI to full production-readiness, the following features and operational components remain to be built:

### 1. Missing Backend & Database Features
* **Phase 4: Filings RAG Agent:**
  - PDF/text scraping pipelines for SEC EDGAR and PSX annual financial reports.
  - Integration with **Pinecone Vector DB** and OpenAI/OpenRouter embeddings.
  - Background ingestion workers to parse, chunk, embed, and store reports.
  - PSX fundamental data enrichment (detailed dividends, EPS history) powered by the RAG context.
* **Phase 7: Portfolio Tracker:**
  - Multi-currency transactions ledger database schemas.
  - Calculations for aggregate asset valuations, performance, and realized/unrealized gains.
* **Phase 8: Macro & Daily Briefing Cron:**
  - Macroeconomic data scrapers (SBP rates, CPI, inflation, Federal Reserve indicators).
  - Background worker to send daily personalized briefings via email.

### 2. Missing Frontend UI Surfaces (The Dashboard Gaps)
While the backend has full REST endpoint APIs, the frontend needs the corresponding UI views:
* **Watchlist Manager UI:** A persistent panel or standalone page to add/remove and view tracked stocks.
* **Alerts Manager UI:** A user dashboard to set custom alert triggers (e.g., *"notify me if ENGRO drops below 400 PKR"*), configure thresholds, and view notification logs.
* **Interactive Analyst Chat Box:** A sidebar on the stock detail page hooked into the `/api/chat/{report_id}` endpoint for conversational stock analysis.
* **Detailed Reports Hub:** Visual list view of historical reports and an interface to request fresh on-demand report generations.

### 3. Cross-Cutting & Operational Improvements
* **Alembic Migrations:** Transition the local auto-creation `Base.metadata.create_all` database model setups to an Alembic migration management tree (`alembic init alembic`) before production deployment.
* **Email Provider Integration:** Implement an email gateway adapter in `services/notifier_service.py` using Resend or SendGrid APIs.
* **Celery Beat Scheduling:** Configure background schedule definitions for Daily Briefing crons and active Alert Engine sweeps.
* **Frontend Error Boundaries:** Wrap React components in global and block-level error boundaries to prevent app-wide crashes when external networks stall.
* **Frontend Network Error Handling:** Render friendly offline/network-error state notifications to users when the gateway times out.

---

## 🔑 What is Needed (Prerequisites & Keys)

To run the full suite of StockSage AI services locally or in production, you will need the following setups:

### 1. Local Stack & Services
* **Python 3.11+** and **Node.js 20+**
* **Docker Desktop / Engine** (to host PostgreSQL and Redis)
* **Playwright Browser binaries** (required by the scraping pool):
  ```bash
  python -m playwright install chromium
  ```

### 2. External Third-Party APIs (To Fill in `.env`)
Create a copy of `backend/.env.example` as `backend/.env` and supply the following keys:

| Key Name | Tier | Purpose |
| :--- | :--- | :--- |
| `OPENROUTER_API_KEY` | **Required** | Accesses LLM models (Claude, Gemini, Llama) for sentiment classification, news summary, and reports synthesis. |
| `NEWSAPI_KEY` | Optional | For general global news sourcing. |
| `REDDIT_CLIENT_ID` / `_SECRET` | Optional | Upgrades the Reddit search agent from public JSON scraping to the official API. |
| `X_BEARER_TOKEN` | Optional | Upgrades the Twitter/X scraper from public Nitter mirrors to the official search API. |
| `PINECONE_API_KEY` / `_INDEX_NAME` | Required for Ph4 | Ingestion and RAG indexing for financial filings. |
| `RESEND_API_KEY` | Optional | For trigger email delivery. |

---

## 🚀 Quick Start Setup

### Step 1: Spin up local Database and Cache
```bash
docker compose up -d
```

### Step 2: Spin up FastAPI Backend
```bash
cd backend
python -m venv .venv

# Windows activation
.venv\Scripts\activate
# Linux/macOS activation
source .venv/bin/activate

pip install -r requirements.txt
python -m playwright install chromium

cp .env.example .env # Fill in keys!
uvicorn main:app --reload
```

### Step 3: Spin up Next.js Frontend
```bash
cd frontend
npm install
cp .env.local.example .env.local
npm run dev
```
Open **[http://localhost:3000](http://localhost:3000)** in your browser.

---

## 🧪 Running Tests

The backend includes a comprehensive, 260-test offline suite. Tests do not make external HTTP requests unless explicitly flagged.

1. Create a local test database:
   ```bash
   psql -U postgres -c "CREATE DATABASE stocksage_test OWNER stocksage;"
   ```
2. Create `backend/.env.test` using `backend/.env.example` as a baseline.
3. Run the offline test suite:
   ```bash
   cd backend
   pytest
   ```
4. Run live network scraping tests (Playwright, yfinance, etc.):
   ```bash
   pytest -m live
   ```
