<div align="center">

# To-Do List

**A Full-Stack "Card Catalog" Task Manager Built with Express 5, PostgreSQL & Vanilla JS**

Register, log in, and organize personal task cards stamped `Pending`, `Completed`, or `Expired` — with strict server-side per-user isolation and zero frontend build steps.

[![Live Demo](https://img.shields.io/badge/Live_Demo-todos--app--2gcd.onrender.com-2F5233?style=for-the-badge&logo=render&logoColor=white)](https://todos-app-2gcd.onrender.com)
[![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Node.js](https://img.shields.io/badge/Node.js_18+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org)
[![Express 5](https://img.shields.io/badge/Express_5-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org)

[Live App](https://todos-app-2gcd.onrender.com) · [Screenshots](#-product-screenshots) · [Features](#-key-features) · [API](#-api-reference) · [Local Setup](#-local-setup)

<br />

<img src="docs/screenshots/dashboard.png" alt="To-Do List Card Catalog Dashboard" width="100%" />

</div>

---

## Overview

Instead of yet another generic white dashboard, **To-Do List** reimagines personal task tracking as a tactile **library card catalog** — forest-green desk felt, ruled cream index cards, punched corners, and status stamps (`Pending`, `Completed`, `Expired`). Under the hood sits a clean, production-ready **Express 5 + PostgreSQL** REST API with JWT authentication, per-user row scoping, advisory-locked schema migrations, and an automated smoke-test suite.

> [!NOTE]
> The hosted demo runs on a free-tier Render instance — initial load may take **30–60 seconds** while the server wakes up. The dashboard screenshot above renders the real `frontend/dashboard.html` UI with sample tasks.

---

## Key Features

- **Card Catalog Desk UI** — Zero-framework HTML/CSS/JS frontend styled with `Zilla Slab` and `Courier Prime`, ruled index cards, status filter chips (`All`, `Pending`, `Completed`, `Expired`), inline status dropdowns, Edit Modal, delete confirmation dialogs, and HTML escaping before DOM injection.
- **Secure Authentication** — Signup & login powered by `bcryptjs` (cost `10`), case-insensitive unique email index (`users_email_lower_key`), password bounds (6 chars min, ≤ 72 UTF-8 bytes), timing-safe dummy hash comparison on missing emails, signed JWTs (default expiry `7d`), and automatic logout/redirect on HTTP `401`.
- **Strict Per-User Isolation** — Every CRUD query scopes strictly by `req.user.id` from the verified JWT (never trusting client-supplied IDs). Non-numeric task IDs cleanly return `404`.
- **Resilient PostgreSQL Operations** — Auto-runs idempotent `db/schema.sql` on boot inside a transaction guarded by `pg_advisory_xact_lock(727274)` with up to 5 retries; auto-detects TLS for remote hosts like Neon; shuts down gracefully on `SIGTERM`/`SIGINT`.
- **Same-Origin Production Hosting** — Express serves `../frontend` directly so frontend and API share one origin in production, configured via `render.yaml`.
- **End-to-End Smoke Tests** — `npm run smoke-test` validates health checks, signup validation & duplicates, login, JWT protection, cross-user isolation, full CRUD, and CORS rules.

---

## Product Screenshots

### Login Page
<img src="docs/screenshots/login.png" alt="To-Do List Login Card" width="100%" />
<p align="center"><em>Pull your file from the drawer — timing-safe bcrypt verification &amp; JWT sign-in.</em></p>

<br />

### Sign Up Page
<img src="docs/screenshots/signup.png" alt="To-Do List Signup Card" width="100%" />
<p align="center"><em>Inline form validation, case-insensitive unique emails, and instant account creation.</em></p>

---

## Architecture

```mermaid
flowchart LR
    Browser["Browser<br/>index · login · signup · dashboard"] -->|"Same-origin /user & /todo<br/>Bearer JWT"| Express["Express 5 Server<br/>backend/index.js"]
    Express --> Auth["JWT Middleware<br/>middleware/auth.js"]
    Auth --> DB[("PostgreSQL (Neon)<br/>users & todos tables")]
```

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Vanilla HTML5, CSS3, ES JavaScript (no framework, no build step), `Zilla Slab` & `Courier Prime` |
| **Backend** | Node.js `>=18` (ESM), Express `^5.2.1`, `bcryptjs` `^3.0.3`, `jsonwebtoken` `^9.0.3`, `cors`, `dotenv` |
| **Database** | PostgreSQL (`pg` `^8.13.1`), auto-TLS pooling, advisory-locked SQL migrations |
| **Testing & Deploy** | Custom E2E smoke test (`backend/scripts/smoke-test.js`), Render Web Service (`render.yaml`) |

---

## API Reference

| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/health` | No | DB liveness check (`SELECT 1`) |
| `POST` | `/user/signup` | No | Register user (`201`, `400`, `409`) |
| `POST` | `/user/login` | No | Authenticate & return `{ token, user }` |
| `POST` | `/todo/create` | JWT | Create task (`title` 1–200 chars, `description` ≤ 2000, `status`) |
| `GET` | `/todo/get` | JWT | List authenticated user's tasks (`created_at DESC`) |
| `PUT` | `/todo/update/:id` | JWT | Partial update via `COALESCE` (`Pending` / `Completed` / `Expired`) |
| `DELETE` | `/todo/delete/:id` | JWT | Delete task owned by authenticated user |

---

## Local Setup

```bash
git clone https://github.com/Amlan0p/Todo-List.git
cd Todo-List/backend

createdb todos
cp .env.example .env
# Set DATABASE_URL and JWT_SECRET in .env

npm install
npm start          # Auto-runs schema.sql migration & serves app at http://localhost:5000
```

Run end-to-end API smoke tests against a running server:

```bash
npm run smoke-test
```

### Environment Variables

| Variable | Required | Default | Description |
| :--- | :---: | :---: | :--- |
| `DATABASE_URL` | Yes | — | PostgreSQL connection string (Neon or local) |
| `JWT_SECRET` | Yes | — | Secret key for signing JWTs (server exits if missing) |
| `JWT_EXPIRES_IN` | No | `7d` | Token expiration duration |
| `PORT` | No | `5000` | HTTP server port |
| `FRONTEND_URL` | Prod | — | Comma-separated CORS allowlist (no trailing slash) |
| `DATABASE_SSL` | No | auto | Force `true` or `false` (auto-enabled for remote hosts) |
| `DB_POOL_MAX` | No | `10` | Maximum PostgreSQL pool connections |

---

## Project Structure

```text
Todo-List/
├── render.yaml                  # Render web service Blueprint (external Postgres via DATABASE_URL)
├── backend/
│   ├── .env.example
│   ├── index.js                 # Express 5 API + static frontend server
│   ├── db/
│   │   ├── pool.js              # pg.Pool with auto-SSL detection
│   │   ├── schema.sql           # users & todos DDL with constraints & indexes
│   │   └── migrate.js           # Transactional advisory-locked schema runner
│   ├── middleware/auth.js       # Bearer JWT verifier & numeric ID guard
│   └── scripts/smoke-test.js    # End-to-end API test suite
└── frontend/
    ├── index.html               # Token-based redirect to login or dashboard
    ├── login.html, signup.html  # Auth pages
    ├── dashboard.html           # Create panel, status filter chips, card grid, edit modal
    ├── css/style.css            # Card Catalog theme
    └── js/{config,auth,todo}.js # API config, auth forms & dashboard logic
```

---

## Author

Built by **Amlan Kar** — B.Tech CSE Student, Narula Institute of Technology

[![Portfolio](https://img.shields.io/badge/Portfolio-amlan0p.github.io-6D28D9?style=flat-square&logo=googlechrome&logoColor=white)](https://amlan0p.github.io/Portfolio/)
[![GitHub](https://img.shields.io/badge/GitHub-Amlan0p-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Amlan0p)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Amlan_Kar-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amlan-kar-961b7b43b)
[![Email](https://img.shields.io/badge/Email-amlankar00%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:amlankar00@gmail.com)
