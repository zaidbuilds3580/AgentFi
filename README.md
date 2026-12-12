# AgentFi

**An AI-powered multi-agent finance operations assistant for Small and Medium Enterprises (SMEs).**

> **Academic Project:** Vishwakarma Institute of Technology (TY-CS-E-04), Academic Year 2026–27.

---

## Table of Contents

- [Overview](#overview)
- [Core Principle](#core-principle)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [The Multi-Agent System](#the-multi-agent-system)
- [Safety and Reliability](#safety-and-reliability)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Team and Responsibilities](#team-and-responsibilities)
- [Getting Started](#getting-started)
- [AI Model Configuration](#ai-model-configuration)
- [Demo Guide](#demo-guide)
- [API Overview](#api-overview)
- [Testing](#testing)
- [Deployment](#deployment)
- [Limitations and Future Scope](#limitations-and-future-scope)
- [Acknowledgements and License](#acknowledgements-and-license)

---

## Overview

Small and medium enterprises often track their finances across disconnected spreadsheets, bank statements, and invoice lists. Answering simple daily questions—such as *"How much cash will we have next month?"*, *"Which customers are overdue?"*, or *"Did any expenses jump unexpectedly?"*—takes manual spreadsheet work, and using a general-purpose AI chatbot directly on raw numbers risks calculation errors or made-up figures.

**AgentFi** solves this by separating deterministic math from AI explanation:
1. You upload your business CSVs (bank transactions, invoices, and expenses) or sync the mock bank feed.
2. A deterministic Python finance engine cleans, validates, and stores the records, then computes all KPIs, cash flow forecasts, invoice ageing buckets, and expense anomalies.
3. When you ask a question in natural language, a team of specialized AI agents reads those exact Python-computed metrics and explains them in plain English.
4. When follow-up action is needed (such as sending an overdue payment reminder email), the system drafts a proposal that a human must review and approve before anything is sent.

---

## Core Principle

> **"Python calculates, AI explains, humans approve."**

- **Python calculates:** All totals, balances, forecasts, overdue days, and anomaly checks are computed deterministically by `finance_engine/` and backend services—never by an LLM.
- **AI explains:** Language models are used strictly to route ambiguous questions and turn verified numbers into clear, plain-language summaries and recommendations.
- **Humans approve:** External or consequential actions (like sending customer reminder emails) are created as pending proposals and require explicit human sign-off (`owner` or `admin`) before execution.

---

## Key Features

- **CSV Upload and Cleaning:** Upload transactions, invoices, and expenses with automatic header alias mapping, strict schema validation, deduplication, and row-level error reporting.
- **Dashboard KPIs:** View total inflows, outflows, net cash flow, cash balances, top expense categories, and period-over-period comparisons.
- **Cash Flow Forecast:** Project short-term cash balances (e.g., 30-day horizon) with risk-level assessment and data-coverage indicators.
- **Invoice Ageing and Overdue Tracking:** Track unpaid and overdue invoices grouped by ageing buckets and customer.
- **Expense Anomaly Detection:** Automatically flag unusual spending spikes, category surges, or unexpected recurring expenses.
- **Multi-Agent AI Chat:** Ask plain-English questions in a persisted multi-turn chat interface with structured 7-part responses (`summary`, `evidence`, `caveats`, `recommendations`, `missing_parts`, `report_type`, `currency`).
- **Daily and Monthly Reports:** Synthesize cross-domain findings into executive daily or monthly summaries.
- **Human-Approved Actions:** Review, approve, reject, cancel, or execute AI-proposed payment reminder emails with a dry-run mode enabled by default.
- **Audit Log:** Track sensitive operations—logins, imports, chat usage, proposal decisions, and email dispatches—with metadata-only audit events isolated per business tenant.

---

## Architecture

```mermaid
flowchart LR
    A["Upload CSV / Mock Bank"] --> B["Clean & Store (ETL + PostgreSQL)"]
    B --> C["Finance Engine (Deterministic Python)"]
    C --> D["Query Router"]
    D --> E["Specialist Agents (Cash Flow, Invoice, Expense)"]
    E --> F["Intelligence & Reporting Agents"]
    F --> G["Proposed Action (Draft)"]
    G --> H["Human Approval (Owner / Admin)"]
    H --> I["Email Outbox / SMTP"]
```

### Layer Breakdown

- **Frontend (`frontend/`):** Next.js 15 web application providing login/registration, CSV upload, financial records browser, KPI dashboard, AI chat, and the human-in-the-loop approvals queue.
- **Backend API (`backend/`):** FastAPI REST service enforcing JWT authentication, role-based access control (`owner`, `admin`, `viewer`), strict `business_id` tenant isolation, rate limits, and database persistence via SQLAlchemy 2.0 and Alembic.
- **Data & Finance Engine (`finance_engine/`):** Canonical Pydantic schemas, ETL pipeline (clean, normalize, deduplicate, validate), period resolution, and deterministic financial calculations.
- **Orchestration & Agents (`graph/`, `agents/`):** LangGraph state workflow that routes user queries to specialist agents, synthesizes cross-domain intelligence, and generates structured executive reports.
- **Integrations (`backend/integrations/`):** Mock bank feed synchronization and an approval-gated email adapter (`outbox` dry-run by default, with optional SMTP delivery).

---

## The Multi-Agent System

AgentFi uses six specialized components connected through a **LangGraph** `StateGraph` (`graph/workflow/full_graph.py`):

- **Query Router (`graph/router/`):** Inspects the user's question (first via deterministic keyword rules, then via LLM structured output if needed) to select one or more specialist agents without doing any math.
- **Cash Flow Agent (`agents/cashflow/`):** Reads financial summary and cash flow forecast metrics to explain inflows, outflows, balances, and projected runway.
- **Invoice Agent (`agents/invoice/`):** Reads overdue invoice and receivables ageing data to highlight unpaid balances and customer follow-up priorities.
- **Expense Agent (`agents/expense/`):** Reads expense anomaly metrics to explain unusual spending spikes or category trends.
- **Financial Intelligence Agent (`agents/intelligence/`):** Synthesizes findings across specialist agents into an overall financial health view and action-gated recommendations.
- **Reporting Agent (`agents/reporting/`):** Formats the combined intelligence and specialist evidence into a structured daily or monthly executive response.

### How LangGraph Connects Them

1. `START` enters the **`router`** node, which classifies the intent and builds a `todo_agents` list (one specialist for focused questions, or all three for broad/health questions).
2. Unclear or empty queries branch directly to **`unclear` -> `END`**; router failures branch to **`failure` -> `END`**.
3. Otherwise, the **`specialist`** node loops through `todo_agents` one by one, appending each `AgentResult` to state. If every specialist fails, it branches to **`failure` -> `END`**.
4. Once specialists finish, execution flows sequentially through **`intelligence` -> `reporting` -> `finalize` -> `END`**, always returning a consistent 7-key response.

---

## Safety and Reliability

- **Tools-Only Numbers:** Agents never compute financial figures in prompts; all numbers are copied directly from deterministic `finance_engine` tool outputs (`agents/tool_source.py`).
- **Numeric Hallucination Guard (`agents/number_guard.py`):** Before returning any AI-generated explanation, the guard extracts every number in the LLM text and verifies that it matches the tool-provided metrics (ignoring ISO dates and years). If an unverified figure is detected, the AI text is discarded.
- **Template Fallback:** If the AI API key is missing, the model times out, the provider errors out, or the number guard rejects the output, each agent automatically falls back to a deterministic template built strictly from tool numbers.
- **Human-in-the-Loop Approval:** Proposed actions (such as overdue invoice email reminders) are persisted as `pending` in `action_proposals` and can only be approved and executed by an `owner` or `admin`. By default, `ACTION_EXECUTION_MODE=dry_run` and `EMAIL_LIVE_ENABLED=false`, so no real emails leave the system unless explicitly configured with a two-key switch (`ACTION_EXECUTION_MODE=live`, `EMAIL_LIVE_ENABLED=true`, and `EMAIL_PROVIDER=smtp`).

---

## Tech Stack

| Layer | Technologies Used |
|---|---|
| **Frontend** | Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS v4, Recharts, `lucide-react` |
| **Backend** | Python 3.12, FastAPI, Pydantic v2, `pydantic-settings`, Uvicorn, `python-jose` (JWT), `bcrypt` |
| **Database** | Managed PostgreSQL (Supabase Session Pooler), SQLAlchemy 2.0, `psycopg` (v3), Alembic |
| **AI & Orchestration** | LangGraph, `langchain-core`, `openai` Python SDK (OpenAI-compatible API) |
| **Finance & Testing** | Deterministic Python (`finance_engine/`), `pytest`, `httpx` |
| **Deployment** | Vercel (Frontend), Railway / Render (Backend), Supabase (PostgreSQL) |

---

## Project Structure

```text
.
├── agents/            # Specialist, intelligence, reporting agents, action planner, and number guard
├── backend/           # FastAPI app, REST routes, JWT auth, SQLAlchemy models, Alembic migrations, services
├── config/            # Application settings (pydantic-settings) and DEMO_AS_OF_DATE handling
├── data/              # Raw, processed, and sample CSV datasets (including data/samples/biz_001)
├── docs/              # API contract inventory, OpenAPI specs, DB schema, ETL, and architecture docs
├── finance_engine/    # Canonical schemas, ETL pipeline, period helpers, and deterministic calculations
├── frontend/          # Next.js 15 web application (login, dashboard, imports, records, chat, approvals)
├── graph/             # LangGraph state definitions, query router, and full/minimal workflow graphs
├── scripts/           # CLI utilities for ETL runs, fixture generation, reports, and cloud DB checks
├── tests/             # Unit, contract, security/tenant-isolation, and integration test suites
├── .env.example       # Template for backend, database, AI, and safety environment variables
├── pytest.ini         # Pytest configuration and integration/live_llm markers
└── requirements.txt   # Core AI and agent runtime Python dependencies
```

---

## Team and Responsibilities

**Internal Guide:** Nagaraju Bogiri

| Team Member | Area of Responsibility |
|---|---|
| **Shraddha Handi** | Frontend (Next.js UI, dashboard charts, CSV import UI, chat, and approvals interface) |
| **Himanshu Chindhalore** | Backend and Database (FastAPI REST API, Supabase PostgreSQL, Alembic, JWT auth, tenant isolation, HITL & integrations) |
| **Hiba Soudagar** | Data and Finance Engine (Canonical schemas, ETL cleaning/validation pipeline, deterministic calculations, and finance tools) |
| **Zaid Hussain** | AI and Multi-Agent System (LangGraph workflow, query router, specialist/intelligence/reporting agents, number guard, and action planner) |

---

## Getting Started

### Prerequisites

- **Python 3.12**
- **Node.js** (v20+ recommended) and `npm`
- **Git**
- A **Supabase** project (for PostgreSQL via the Session Pooler)

### 1. Clone the Repository

```bash
git clone <repository-url>
cd edi_v
```

### 2. Install Backend & AI Dependencies

```bash
python3.12 -m venv .venv312
source .venv312/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
pip install -r backend/requirements.txt
```

### 3. Install Frontend Dependencies

```bash
cd frontend
npm install
cd ..
```

### 4. Environment Setup

Copy the root environment template and the frontend environment template:

```bash
cp .env.example .env
cp frontend/.env.local.example frontend/.env.local
```

Configure `.env` (never commit real secrets or keys). Key variables from `.env.example`:

| Variable | Description |
|---|---|
| `OPENAI_API_KEY` | API key for the OpenAI-compatible LLM provider (optional; system falls back to keyword routing and templates if empty) |
| `OPENAI_BASE_URL` | Base URL for an OpenAI-compatible endpoint (leave empty for default OpenAI, or set to another provider's endpoint) |
| `OPENAI_MODEL` | Model name to use (default: `gpt-4o-mini`) |
| `RAW_DATA_DIR` / `PROCESSED_DATA_DIR` | Directories for raw and ETL-processed CSV data (`data/raw`, `data/processed`) |
| `DEMO_AS_OF_DATE` | Fixed reference date (`YYYY-MM-DD`, default `2026-11-05`) for reproducible demos; leave empty to use system date |
| `DATABASE_URL` | PostgreSQL connection string using Supabase Session Pooler (`postgresql+psycopg://...`) |
| `USE_TRANSACTION_POOLER` / `DB_POOL_SIZE` | Database pooling options (`false` / `5` by default) |
| `JWT_SECRET_KEY` / `JWT_ALGORITHM` / `ACCESS_TOKEN_EXPIRE_MINUTES` | JWT signing secret (64+ chars in production), algorithm (`HS256`), and token expiry (`60`) |
| `CORS_ORIGINS` | Comma-separated allowed frontend URLs (e.g., `http://localhost:3000`) |
| `MAX_UPLOAD_MB` / `MAX_IMPORT_ROWS` / `USE_M3_ETL` | CSV upload limits (`10` MB, `50000` rows) and ETL mode |
| `FINANCE_ENGINE_MODE` / `FINANCE_ENGINE_TIMEOUT_SECONDS` | Finance engine provider mode (`auto`, `engine`, `interim`) and timeout (`20.0`) |
| `CHAT_TIMEOUT_SECONDS` / `CHAT_MAX_CONCURRENCY` / `CHAT_RATE_LIMIT_PER_MINUTE` / `CHAT_DAILY_LIMIT_PER_BUSINESS` | Chat execution timeout, concurrency cap, and per-user/per-business rate limits |
| `ACTION_EXECUTION_MODE` / `ACTION_PROPOSAL_TTL_DAYS` / `ACTION_ALLOWED_AGENTS` | Proposal execution mode (`dry_run` by default), TTL (`7` days), and allowed agent names |
| `MOCK_BANK_ENABLED` / `MOCK_BANK_MAX_WINDOW_DAYS` / `MOCK_BANK_MAX_ROWS_PER_SYNC` | Mock bank sync feature toggle and bounds |
| `EMAIL_PROVIDER` / `EMAIL_LIVE_ENABLED` / `EMAIL_SMTP_*` / `EMAIL_ALLOWED_RECIPIENTS` | Email outbox/SMTP settings and daily/cooldown safeguards |

In `frontend/.env.local`:
- `NEXT_PUBLIC_API_URL=http://localhost:8000` (URL of the FastAPI backend, without trailing slash or `/api`).

### 5. Run Database Migrations and Load Demo Data

```bash
# Apply Alembic migrations to PostgreSQL
alembic -c backend/alembic.ini upgrade head

# Seed demo business, user, accounts, transactions, invoices, and expenses
python backend/scripts/seed_demo.py

# Optionally seed sample pending action proposals
python backend/scripts/seed_demo_proposals.py
```

You can also run the standalone ETL pipeline on the sample business folder (`data/samples/biz_001`):

```bash
python -m scripts.run_etl --today 2026-11-05
```

### 6. Start the Backend and Frontend

In one terminal (from the repository root):

```bash
uvicorn backend.main:app --reload --port 8000
```

In a second terminal:

```bash
cd frontend
npm run dev
```

- **Frontend:** `http://localhost:3000`
- **Backend API Docs (Swagger):** `http://localhost:8000/docs`
- **Health Check:** `http://localhost:8000/api/health`

---

## AI Model Configuration

AgentFi connects to language models through the standard **OpenAI-compatible interface** (`openai` Python SDK in `agents/*/agent.py` and `graph/router/router.py`), reading configuration from `config/settings.py`:

- `OPENAI_API_KEY`: Your provider API key.
- `OPENAI_BASE_URL`: The OpenAI-compatible base URL of your chosen provider.
- `OPENAI_MODEL`: The target model identifier (defaults to `gpt-4o-mini`).

Because all model calls go through these three environment variables, you can switch providers—for example, pointing to **Google Gemini** via its OpenAI-compatible endpoint—simply by updating `OPENAI_BASE_URL`, `OPENAI_MODEL`, and `OPENAI_API_KEY` in `.env` without changing any application code. If `OPENAI_API_KEY` is left empty, AgentFi still runs using deterministic keyword routing and template-based responses.

---

## Demo Guide

### End-to-End Walkthrough

1. **Sign In:** Open `http://localhost:3000/login` and sign in with the seeded demo owner account (or register a new SME business).
2. **Upload CSVs (`/imports`):** Upload transaction, invoice, or expense CSVs (or download templates directly from the page) and inspect any row-level validation errors.
3. **Explore the Dashboard (`/dashboard` & `/records`):** View headline KPIs, cash flow trend charts, category breakdowns, and filterable transaction/invoice/expense tables.
4. **Ask in Chat (`/chat`):** Ask a finance question in plain English and inspect the structured summary, supporting evidence, caveats, and recommendations.
5. **Review Proposed Actions (`/approvals`):** When overdue invoices or follow-up actions are proposed, review the draft reminder details and click **Approve**, then **Execute** (runs in safe `dry_run` / `outbox` mode by default).

### Why `DEMO_AS_OF_DATE` Exists

`DEMO_AS_OF_DATE` (defaulting to `2026-11-05` in `.env.example` and `config/settings.py`) pins the reference "today" date used by the finance engine and agents. Because the sample and seeded demo datasets cover fixed historical dates, pinning `DEMO_AS_OF_DATE` ensures that invoice overdue counts, ageing buckets, current-month KPIs, and 30-day cash flow forecasts remain consistent and reproducible whenever the demo is run. Leaving `DEMO_AS_OF_DATE` empty falls back to the system's current date.

### Sample Questions to Try in Chat

1. *"What is our current cash flow and 30-day forecast?"*
2. *"Which customer invoices are overdue right now?"*
3. *"Are there any unusual expense spikes this month?"*
4. *"Give me a monthly financial health summary and report."*

---

## API Overview

All domain endpoints are mounted under `/api` (see `docs/api-contract-inventory.md` and `docs/openapi.json` for full schemas):

| Area | Key Endpoints | Purpose |
|---|---|---|
| **Health** | `GET /api/health`, `GET /api/health/db` | Liveness and PostgreSQL connectivity checks |
| **Auth** | `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me` | Business registration, JWT login, current user profile |
| **Imports** | `POST /api/imports`, `GET /api/imports`, `GET /api/imports/templates/{import_type}`, `GET /api/imports/{batch_id}/errors` | CSV upload, batch history, CSV templates, row-level errors |
| **Records & Lookups** | `GET /api/transactions`, `GET /api/invoices`, `GET /api/expenses`, `GET /api/accounts`, `GET /api/customers`, `GET /api/vendors`, `GET /api/categories`, `GET /api/meta/data-range` | Paginated, tenant-scoped financial records and dropdown lookups |
| **Financial Summary** | `GET /api/financial-summary`, `GET /api/businesses/{business_id}/financial-summary` | Deterministic KPIs, balances, receivables ageing, and category totals |
| **Chat & Conversations** | `POST /api/chat`, `GET /api/chat/status`, `GET/PATCH/DELETE /api/conversations` | Multi-agent Q&A and persisted user-scoped conversation history |
| **Action Proposals** | `GET /api/action-proposals`, `GET /api/action-proposals/summary`, `POST /api/action-proposals/{id}/approve\|reject\|cancel\|execute` | Human-in-the-loop approval queue and execution |
| **Audit & Integrations** | `GET /api/audit-events`, `POST /api/integrations/mock-bank/sync`, `GET /api/integrations/status`, `GET /api/email-outbox` | Audit log, mock bank sync, integration status, and email outbox |

---

## Testing

AgentFi uses `pytest` (configured in `pytest.ini`) with markers separating offline unit tests from live database (`integration`) and live LLM (`live_llm`) tests.

### Run Offline Unit & Contract Tests (No DB or OpenAI Credits Required)

```bash
python -m pytest -m "not integration and not live_llm" -q
```

In a verification run on macOS (Python 3.12), `941` tests were collected in total: `70` tests marked `integration` or `live_llm` were deselected, `870` passed, and `1` test (`tests/test_backend_import_unit.py::test_sanitize_filename`) failed on POSIX because `os.path.basename` does not treat Windows backslashes as path separators.

### Run Live Database Integration Tests

Requires a valid `DATABASE_URL` in `.env`:

```bash
python -m pytest -m integration
```

### What the Test Suite Covers

- **Finance Engine & ETL:** Canonical schemas, validation rules, deduplication, period calculations, forecasting, receivables ageing, and anomaly detection.
- **Agents & Graph:** Query router, specialist agents, number guard, template fallbacks, action planner, and full LangGraph workflow execution.
- **Backend & Security:** Auth/JWT security, role matrix, tenant isolation (`business_id` scoping), API contract freeze checks (`docs/openapi.frozen.json`), imports, chat orchestration, conversations, action proposals, and mock bank/email outbox adapters.

---

## Deployment

- **Frontend (Vercel):** Deploy the `frontend/` directory to Vercel, set `NEXT_PUBLIC_API_URL` to your deployed backend URL, and add the Vercel domain to `CORS_ORIGINS` on the backend.
- **Backend (Railway / Render):** Deploy the FastAPI service (`uvicorn backend.main:app`) with both `requirements.txt` and `backend/requirements.txt` installed (so `langgraph`, `langchain-core`, and `openai` are available to `/api/chat`).
- **Database (Supabase):** Connect via the Supabase PostgreSQL **Session Pooler** (`DATABASE_URL` on port `5432`) and apply schema changes using `alembic -c backend/alembic.ini upgrade head`.
- **Scheduled Maintenance (Optional):** Retention and cleanup scripts (such as `backend/scripts/purge_old_conversations.py --yes` and `backend/scripts/expire_stale_proposals.py --yes`) can be run via external cron or Railway/Render scheduled jobs.

---

## Limitations and Future Scope

### Current Limitations

- **Prototype Status:** Built as an academic prototype (2026–27) and not yet hardened as a commercial accounting suite.
- **Mock Banking & Safe Email Defaults:** Bank synchronization uses a deterministic mock bank adapter (`POST /api/integrations/mock-bank/sync`), and email reminders default to `dry_run` / `outbox` persistence rather than live SMTP delivery.
- **Baseline Forecasting:** Cash flow forecasting uses deterministic baseline calculations from historical inflows/outflows rather than full double-entry accrual accounting or ML time-series models.

### Future Scope

- Live bank account aggregation (e.g., Account Aggregator / open banking APIs).
- GST, TDS, and tax compliance calculations and filing helpers.
- Additional specialist agents (e.g., vendor negotiation, inventory, or payroll).
- Voice-based financial queries and a dedicated mobile app.

---

## Acknowledgements and License

- Developed by **Group TY-CS-E-04** at **Vishwakarma Institute of Technology** (2026–27) under the guidance of **Nagaraju Bogiri**.
- **License:** No `LICENSE` file is currently included in this repository; this codebase is maintained as an academic project.
