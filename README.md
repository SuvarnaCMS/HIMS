# HIMS Client Management System

Internal tool for tracking HIMS client sites: hospital/client master data, contact
persons, application & SQL Server infrastructure, remote access details, installed
modules, licenses/AMC, support history, and documents — in one place.

Stack: **Node.js / Express** backend, **SQL Server** database, **vanilla HTML/CSS/JS**
frontend served by Express as a single deployable folder.

## 1. Prerequisites

- Node.js 18+
- SQL Server (local, on-prem, or Azure SQL) with a login that can create databases/tables

## 2. Database setup

Run the schema script against your SQL Server instance:

```bash
sqlcmd -S <server> -U <user> -P <password> -i sql/schema.sql
```

This creates the `HIMS_CMS` database, all tables, indexes, and seeds a default
admin user:

- **Username:** `admin`
- **Password:** `Admin@123`

Change this password (or create a new admin user and disable this one) after first login.

## 3. Backend setup

```bash
npm install
cp .env.example .env
# edit .env with your SQL Server connection details and a real JWT_SECRET
npm start        # or: npm run dev (with nodemon, requires npm install -D nodemon)
```

The server listens on `PORT` (default `4000`) and serves both the REST API
(`/api/...`) and the frontend (`/public`) from the same process — no separate
frontend build/deploy step.

Open **http://localhost:4000** and sign in with the seeded admin account.

## 4. Project structure

```
hims-cms/
├── server/
│   ├── config/db.js           SQL Server connection pool
│   ├── middleware/auth.js     JWT auth + role guard
│   ├── controllers/           Route handlers (client master, child resources, reports)
│   ├── routes/                Express routers
│   ├── utils/crudFactory.js   Generic one-to-one / one-to-many CRUD helpers
│   └── server.js              App entry point
├── public/                    Frontend (served statically by Express)
│   ├── index.html             Login
│   ├── dashboard.html         Stat tiles + recent clients
│   ├── clients.html           Client list, search/filter, create
│   ├── client-detail.html     Tabbed client record (10 sections)
│   ├── reports.html           Expiry reports + breakdowns
│   ├── css/style.css
│   └── js/                    Page logic + shared api.js / layout.js
├── sql/schema.sql             Full SQL Server schema + seed admin user
├── uploads/                   Document uploads land here (created at runtime)
└── .env.example
```

## 5. What's implemented

- JWT auth with roles (Admin / Support Engineer / Manager); Admin-only user
  creation and client deletion.
- Client Master: full CRUD, search by name/code/city, filter by state/status/module.
- Per-client tabs: General, Contacts, Server, SQL Server, Remote Access, Modules
  (17 HIMS modules as toggles), License/AMC, Support History, Documents (file
  upload to `/uploads`), Notes.
- Dashboard: total/active clients, expired AMC count, pending issues, recent clients.
- Reports: AMC expiry, SSL expiry, warranty expiry (next 30 days), clients by
  state, open tickets by engineer, clients by installed module.

## 6. Notes / next steps to harden before production use

- `SQL Server password` and other credential fields are stored as plain text in
  `Client_Database.PasswordEncrypted` / remote-access fields — wire up real
  application-level encryption (e.g. Node `crypto` with a key from a secrets
  manager) before storing real credentials.
- `/uploads` is served statically without an auth check — put it behind the
  API (streamed with `requireAuth`) or a signed-URL scheme before deploying
  outside a trusted network.
- Add audit logging writes (the `Audit_Log` table exists in the schema but
  nothing writes to it yet) if you need change history.
- Consider server-side pagination on `/api/clients` once the client list grows
  large — it currently returns all matching rows.
