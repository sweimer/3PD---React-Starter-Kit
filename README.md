# 3PD React Starter Kit

A starter kit for building React micro-frontend applications that deploy as Drupal block modules inside the HUDX platform.

## What is this?

HUDX is a Drupal-based platform. Third-party developers (3PDs) extend it by building self-contained applications using one of the 3PD starter kits. Each app gets packaged as a Drupal module — no Drupal development experience required.

This starter is for apps that need a **full interactive React UI with a data layer** (forms, dynamic content, saved state). The app runs inside a Drupal block on any page.

**When to use this starter:**
- You need React with client-side routing and state
- Your app reads and writes data (forms, submissions, history)
- You need a persistent data store

**When to use a different starter:**
- Display-only content from Drupal → use the [Astro Static starter](https://github.com/sweimer/3PD---Astro-Static-Starter-Kit)
- Simple forms with Astro → use the [Astro Forms starter](https://github.com/sweimer/3PD---Astro-Forms-Starter-Kit)

---

## How it works

| Environment | Frontend | API | Data |
|---|---|---|---|
| Local dev | React (Vite) at `localhost:5173` | Express at `localhost:4000` | SQLite file |
| Deployed in Drupal | React bundle loaded as a Drupal library | PHP controller (auto-generated) | Drupal MySQL DB |

You build and test locally against Express + SQLite. When ready, one CLI command builds and packages everything as a Drupal module. The HUDX team installs it.

---

## Prerequisites

- Node.js v20+
- npm
- The 3PD CLI — see [3pd-ide](https://github.com/sweimer/sandbox-glazed) for installation instructions

You do **not** need Drupal, Lando, or Docker to develop locally.

---

## Getting started

**1. Get the starter**

Your HUDX project lead will scaffold your app using the 3PD CLI. If you are cloning this repo directly to explore:

```bash
git clone https://github.com/sweimer/3PD---React-Starter-Kit.git my-app
cd my-app
npm install
cp .env.example .env
```

**2. Pull current data** (if your app is already deployed)

Sync your local SQLite with live data before starting work:

```bash
3pd react db pull
```

**3. Start the dev server**

```bash
npm run dev
```

Opens two servers:
- **React (Vite)** at `http://localhost:5173` — your app UI
- **Express** at `http://127.0.0.1:4000` — local API

Edit files in `src/` — hot reload is active.

---

## Project structure

```
your-app/
├── src/
│   ├── main.jsx            ← React entry point (do not edit the mount logic)
│   ├── App.jsx             ← Root component — use MemoryRouter, not BrowserRouter
│   └── pages/
│       └── Home.jsx        ← Start here — your app UI
├── server/
│   ├── server.js           ← Express API (local dev only)
│   └── db/
│       ├── schema.sql      ← Define your data table here
│       └── app.sqlite      ← Local data (gitignored)
├── .env                    ← Local config (gitignored)
├── .env.example            ← Commit this — no secrets
└── package.json
```

**Where to start building:** `src/pages/Home.jsx` for the UI, `server/db/schema.sql` for your data shape, `server/routes/submissions.js` for your API endpoints.

---

## Packaging for Drupal

When your feature is ready to hand off:

```bash
3pd react module
```

This builds the React app and generates a Drupal module folder in your app directory. Commit that folder and push your feature branch. The HUDX team handles installation.

> **Do not run** `3pd react module --install` — that flag requires internal Drupal access and is for HUDX team use only.

---

## Important gotchas

- **Use `MemoryRouter`, not `BrowserRouter`.** BrowserRouter breaks when the app is embedded in a Drupal block. The module generator enforces this automatically but do not add BrowserRouter in your code.
- **Do not edit `APP_SLUG` in `.env`.** It is set when your app is scaffolded and must stay consistent.
- **`VITE_` prefix is required** for any env var you need in the React frontend (e.g. `VITE_API_BASE_URL`).
- **The Express server is local only.** In production, API routes are handled by an auto-generated PHP controller. Keep your Express routes simple and matching the PHP controller's expected interface.
