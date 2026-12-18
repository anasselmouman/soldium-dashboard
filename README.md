# Soldium Dashboard — Admin Panel for a Telegram SMM Store

> A FastAPI web dashboard to run the Soldium business: manage the service catalog and providers, approve deposits and withdrawals, track orders, broadcast messages to users and monitor revenue and margins.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Jinja2](https://img.shields.io/badge/Jinja2-B41717?logo=jinja&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-aiosqlite-003B57?logo=sqlite&logoColor=white)
![Tests](https://img.shields.io/badge/tests-560%2B-brightgreen?logo=pytest)

Part of the **Soldium** platform:
[🤖 Bot](https://github.com/anasselmouman/soldium-bot) ·
[🛠 Admin Dashboard](https://github.com/anasselmouman/soldium-dashboard) ·
[🌐 Landing Page](https://github.com/anasselmouman/soldium-landing) ([live](https://soldium-landing.vercel.app))

---

<!-- Add a screenshot of the dashboard here, e.g.:
![Dashboard](docs/screenshots/dashboard.png)
-->

## Features

- 📊 **Analytics** — revenue, spend, margin and order volume over time.
- 🗂 **Catalog management** — a versioned catalog core (platforms → categories → services) with pricing rules, publication, and mapping of each service to a provider "execution source".
- 🔌 **Providers** — register multiple SMM provider accounts, check balances, discover and sync their services and prices.
- 💳 **Deposits & withdrawals** — review, approve or reject payments; balances are updated atomically and users are notified on Telegram.
- 📦 **Orders** — search and filter orders, manual orders, and scheduled orders.
- 📣 **Broadcasts** — compose messages to all or segmented users, with scheduling and auto-delete.
- 🚨 **Admin alerts** — background scanner for stuck orders, old pending deposits, low provider balance, stale prices and low-margin services, with optional Telegram alerts.
- 🔐 **Authentication** — session login with signed cookies and "remember me", protected by middleware.

## Architecture

```mermaid
flowchart LR
    Admin((Admin)) --> W[Web UI<br/>Jinja2 + JS]
    W --> API[FastAPI routers]
    API --> CC[catalog_core]
    API --> DB[(Shared SQLite)]
    CC --> DB
    API --> P[SMM providers API]
    API -. notify .-> T[Telegram Bot API]
    Bot[Soldium Bot] <--> DB
```

```
soldium-dashboard/
├── main.py            # FastAPI app, lifespan, background workers, health check
├── routers/           # REST API (orders, deposits, users, providers, catalog, analytics…) + web pages
├── catalog_core/      # Catalog domain: models, pricing, publication, provider mapping, migrations
├── middleware/        # Auth middleware
├── services/          # Provider registry & sync bridge
├── templates/         # Jinja2 pages
├── static/            # JS & images
└── tests/             # 560+ pytest tests
```

### Engineering highlights

- **Zero-downtime catalog migration** — the legacy catalog was migrated to a new catalog core in phases, with shadow reads, customer-parity checks, a controlled pilot and a rehearsed rollback before cutover.
- **Shared database contract** with the bot, guarded by schema checks at startup and migration locks.
- **Consistent API errors** — validation and DB conflicts are mapped to meaningful HTTP codes (e.g. 409) and surfaced in the UI.

## Tech stack

| Area | Tools |
|---|---|
| Backend | Python 3.12, FastAPI, Uvicorn |
| Frontend | Jinja2 templates, vanilla JavaScript |
| Data | SQLite via aiosqlite |
| Integrations | SMM provider REST APIs, Telegram Bot API (aiohttp) |
| Testing | pytest |

## Getting started

```bash
git clone https://github.com/anasselmouman/soldium-dashboard.git
cd soldium-dashboard
python -m venv .venv
.venv\Scripts\activate        # Windows  (Linux/macOS: source .venv/bin/activate)
pip install -r requirements.txt
cp .env.example .env          # set ADMIN_USERNAME, ADMIN_PASSWORD, SECRET_KEY, SOLDIUM_DB_PATH
uvicorn main:app --reload
```

Open <http://localhost:8000> and sign in. `SOLDIUM_DB_PATH` should point to the bot's database so both apps share the same data.

## Tests

```bash
pytest
```

## Author

**Anass El Mouman** — [GitHub](https://github.com/anasselmouman)
