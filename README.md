# Soldium Dashboard — Back Office for a Telegram SMM Store

> The FastAPI back office that runs the whole Soldium business: a **tree-structured service catalog of any depth** with a publish workflow, multi-provider mapping, deposits & withdrawals, orders, recurring jobs, broadcasts, financial analytics and automatic alerts.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Jinja2](https://img.shields.io/badge/Jinja2-B41717?logo=jinja&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-aiosqlite-003B57?logo=sqlite&logoColor=white)
![Tests](https://img.shields.io/badge/tests-560%2B-brightgreen?logo=pytest)
![Endpoints](https://img.shields.io/badge/API%20endpoints-130%2B-blue)

Part of the **Soldium** platform:
[🤖 Bot](https://github.com/anasselmouman/soldium-bot) ·
[🛠 Admin Dashboard](https://github.com/anasselmouman/soldium-dashboard) ·
[🌐 Landing Page](https://github.com/anasselmouman/soldium-landing) ([live](https://soldium-landing.vercel.app))

---

<!-- Add a screenshot of the dashboard here, e.g.:
![Dashboard](docs/screenshots/dashboard.png)
-->

## At a glance

| | |
|---|---|
| **20+ admin pages** | catalog, orders, users, deposits, withdrawals, providers, analytics, broadcasts… |
| **130+ REST endpoints** | grouped in 17 FastAPI routers |
| **560+ automated tests** | catalog rules, money flows, migrations, alerts |
| **Shared database** | the [Telegram bot](https://github.com/anasselmouman/soldium-bot) reads what this dashboard publishes |

---

## ⭐ The Catalog engine

The heart of the project. Services are not stored in a fixed *platform → category → service* list: they live in a **tree of unlimited depth**, where the admin can create any number of headings and sub-headings and place services at any level.

*Example structure:*

```
📁 Instagram
├── 📁 Followers
│   ├── 📁 Arab followers
│   │   ├── 🛒 Followers — real accounts      (per 1000 · 25.00 MAD)
│   │   └── 🛒 Followers — no refill          (per 1000 · 12.00 MAD)
│   └── 🛒 Followers — worldwide              (per 1000 ·  9.00 MAD)
├── 📁 Reels
│   └── 📁 Views
│       └── 📁 Fast delivery
│           └── 🛒 Reel views — instant       (per 1000 ·  1.50 MAD)
📁 TikTok
└── …
```

### How the tree is modeled

- **Headings (nodes)** and **services** are separate entities, placed in the tree through a single `entries` table (`parent_entry_id` + `sort_order`). A database `CHECK` guarantees each entry is *either* a heading *or* a service.
- Ancestor / descendant queries power breadcrumbs, filtering a whole branch, and moving sub-trees.
- Structural safety: placement checks detect **cycles** and **broken ancestor chains** before anything reaches customers.

### Managing the tree (admin UI)

- Create, rename, archive and **move** headings and services anywhere in the tree; **reorder** siblings.
- Search and filter services by branch, status or provider.
- **Delete preview** — shows what a deletion would affect before it happens; archive / restore instead of losing data.
- Side inspector with tabs for details, price, provider source, readiness and history.

### Service model

Each service carries its own commercial profile:

- **Type** (followers, likes, views, comments, shares, saves, members, live viewers…)
- **Ordering mode** — by quantity or as a fixed package, with min / max quantity
- **Pricing mode** — per 1000, per unit or fixed package; amounts stored as **integer millimes** to avoid floating-point errors
- **Fulfillment** — automatic through a provider, or manual by an admin
- **Target policy** — which kind of link the customer must send (profile, post, video…)

### From draft to customer: the publish pipeline

```mermaid
flowchart LR
    D[Draft service] --> R{Readiness checks}
    R -- fail --> D
    R -- pass --> P[Publish<br/>immutable snapshot]
    P --> S[Storefront projection]
    S --> B[Telegram bot]
    P -. unpublish .-> X[Hidden from customers]
```

- **7 readiness checks** before publishing: basic info, placement in the tree, commercial profile, provider source, price, target policy, fulfillment mode.
- **Publish preview** shows exactly what customers will see.
- Publishing stores an **immutable snapshot** (name, price, limits, provider, full location path, content fingerprint). Customers only see published services, placed by their published location path, so admins can rework the live tree **without breaking the storefront** until they publish again.
- Full **publication history** with publish / unpublish events.

### Price & provider history

- Price changes never overwrite: the old price becomes *historical* with its validity period, giving a complete **price history**.
- Each service has one active **execution source** (provider + account + provider service ID). Switching provider keeps the old source as history and writes an **append-only audit event** (who, when, from what, to what).

### Provider discovery & mapping

- Take a **snapshot** of each provider's catalog (a failed fetch is never treated as an empty catalog).
- **Review** provider services, **map** them to Soldium services, preview the effect of applying a mapping, then apply or unmap — with mapping history.
- Several Soldium services can share the same provider service.

---

## Other modules

| Module | What it does |
|---|---|
| 👥 **Users** | Search users, full profile with activity logs, adjust balance, change referral level |
| 💳 **Deposits** | Queue of pending deposits — approve / reject; balance credited atomically and the user notified on Telegram |
| 💸 **Withdrawals** | Approve / reject referral and balance withdrawals |
| 📦 **Orders** | Browse and filter all orders, correct statuses |
| ✋ **Manual orders** | Queue for services fulfilled by hand: complete, reject (with refund) or notify the customer |
| 🔁 **Scheduled orders** | Recurring provider orders every *N* days, with optional **random quantity range**; pause, resume, run now, run history |
| 🔌 **Providers** | Register multiple SMM providers and accounts, check balances |
| 📣 **Broadcasts** | Message all users or selected users, parallel delivery tracked as jobs, optional auto-delete, **timed announcements** shown on every `/start` while active |
| 📊 **Analytics** | Cash-flow, payment-gateway breakdown, daily net profit (sales − provider cost − referral cost), order status, **liquidity** (deposits, withdrawals, liabilities, free cash), top services & customers |
| 🚨 **Alerts** | Background scanner: stuck orders, stale submitted orders, old manual orders, old deposits / withdrawals, low provider balance, stale prices, low-margin services — with severity levels and optional Telegram alerts |
| 🔔 **Notifications** | Admin notification center with read / unread state |
| 🔐 **Auth** | Login with HMAC-signed session cookies and "remember me", enforced by middleware |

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
├── main.py          # FastAPI app, workers, health check
├── routers/         # REST API + web pages
├── catalog_core/    # Catalog domain: tree, pricing, publication, providers
├── middleware/      # Auth middleware
├── services/        # Provider registry & sync bridge
├── templates/       # Jinja2 pages
├── static/          # JS & images
└── tests/           # 560+ pytest tests
```

### Engineering highlights

- **Zero-downtime catalog migration** — the old flat catalog was moved to the new tree engine in phases: dry-run import with a read-only guard, reconciliation reports, shadow comparison of both storefronts, customer-parity checks, a controlled pilot, a rehearsed rollback, then cutover behind a feature flag.
- **Database-level guarantees** — `CHECK` constraints, foreign keys and partial unique indexes enforce valid states (exactly one active price and one active provider source per service, valid entry types, each heading/service placed once).
- **Shared database contract** with the bot, verified by schema checks at startup and cross-process migration locks.
- **Clear API errors** — validation and DB conflicts are mapped to meaningful HTTP codes (e.g. 409) and shown in the UI.

## Tech stack

| Area | Tools |
|---|---|
| Backend | Python 3.12, FastAPI, Uvicorn, asyncio |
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
