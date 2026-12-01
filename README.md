# 🐕 React Watchdog
<img width="800" height="500" alt="watchdog-dashboard" src="https://github.com/user-attachments/assets/283ac36b-e62d-42a3-877a-63649f6b21c2" />

**React Watchdog** is a lightweight, self-hosted error monitoring tool for React apps. A small TypeScript SDK captures runtime errors and unhandled promise rejections in the browser, an Express + PostgreSQL API stores them, and a Next.js dashboard shows what is breaking and where.

**Live:** [Dashboard](https://watchdog-dashboard.vercel.app/) · [Docs](https://watchdog-docs-nu.vercel.app/docs) · [Landing page](https://watchdog-landing-hazel.vercel.app/) · [npm: react-watchdog-sdk](https://www.npmjs.com/package/react-watchdog-sdk)

---

## Why this exists

Hosted tools like Sentry are excellent, but they are a paid, third-party dependency that receives your users' URLs and stack traces. Watchdog is the smallest useful version you can run yourself: one SDK call in your app, one table in your own Postgres, one dashboard. It was also a way to work through the whole lifecycle of a developer tool: a published npm package, an ingestion API, a dashboard, docs and CI.

---

## 🛠 Features

- **Runtime error tracking**: automatic capture of `window.onerror` and `unhandledrejection` events, plus `captureError()` for manual reporting.
- **Rich metadata**: stack trace, page URL, timestamp and user agent on every event.
- **Dashboard**: totals, unique issues, last 24 hours / last hour, and an error list with stack traces and delete (Next.js, shadcn/ui, TanStack Query).
- **Typed SDK**: ships as CJS, ESM and a browser IIFE build with type definitions, published to npm through Changesets.
- **Docker ready**: Postgres, API and dashboard run with Docker Compose.

---

## 🏗 Architecture

```mermaid
flowchart LR
    subgraph Browser["Your React app"]
        SDK["react-watchdog-sdk<br/>onerror + unhandledrejection"]
    end

    subgraph API["packages/api (Express)"]
        POST["POST /errors"]
        GET["GET /errors<br/>GET /errors/:id<br/>DELETE /errors/:id"]
    end

    DB[("PostgreSQL<br/>errors table")]
    DASH["packages/dashboard<br/>Next.js + TanStack Query"]

    SDK -- "sendBeacon / fetch keepalive" --> POST
    POST --> DB
    GET --> DB
    DASH -- "polls" --> GET
```

A monorepo managed with **pnpm workspaces** and **Turborepo**:

```bash
Watchdog/
├── packages/
│   ├── sdk/              # react-watchdog-sdk: browser SDK (tsup → cjs, esm, iife)
│   ├── api/              # Ingestion API (Express + pg)
│   ├── dashboard/        # Monitoring dashboard (Next.js + shadcn/ui)
│   ├── docs/             # Documentation site (Next.js)
│   ├── landing/          # Marketing site (Next.js)
│   ├── types/            # Shared TypeScript contracts (WatchdogEvent, ErrorRecord)
│   ├── ui/               # Shared UI components
│   └── tailwind-config/, tsconfig/   # Shared config
├── .github/workflows/    # SDK publishing (Changesets) + API keep-alive
└── docker-compose.yml
```

---

## ⚖️ Design decisions & trade-offs

- **`navigator.sendBeacon` first, `fetch` with `keepalive` as fallback.** Errors often happen just before a user navigates away, and a beacon survives page unload. The trade-off: beacons can't carry custom headers, so the optional `headers` config only applies on the fetch path. That is one reason the API doesn't use header-based auth yet.
- **The SDK fails silently.** A monitoring tool must never break the app it watches, so network errors in the SDK are swallowed and an SSR guard makes `initMonitor` a no-op on the server.
- **Shared types package.** `WatchdogEvent` and `ErrorRecord` live in `packages/types`, so the SDK, API and dashboard can't drift apart on the event shape.
- **One Postgres table, two indexes.** `project_id` and `created_at DESC` are indexed for the dashboard's main query (latest errors for a project). The schema is created on API start-up (`CREATE TABLE IF NOT EXISTS`) as well as by the Docker init script, so local runs don't need a migration step. A real migration tool is the next step once the schema changes.
- **Grouping happens in the dashboard, not the database.** "Unique issues" groups events by message on the client. That is simple and fine at demo volume, but it would move into SQL (or a fingerprint column) as data grows.
- **Free-tier hosting.** The API runs on Render's free tier, so a GitHub Action pings `/health` every 15 minutes to stop it sleeping. Cheap, at the cost of a cold start if the ping is missed.
- **Pagination is capped.** `GET /errors` takes `limit` (max 500) and `offset`, so one request can't pull the whole table.

### Known limitations

- **No authentication yet.** Anyone with the API URL can read or delete events. Per-project API keys (sent in the request body, since beacons can't send headers) are the planned fix.
- **No rate limiting or payload sampling**, so a noisy app could flood the database.
- **Stack traces are minified** until source map support lands.
- `window.onerror` is assigned directly, so it replaces any existing handler rather than chaining to it.

---

## 🚀 Quick start (Docker)

```bash
docker compose up --build
```

- **API**: [http://localhost:4000](http://localhost:4000)
- **Dashboard**: [http://localhost:3001](http://localhost:3001)
- **Docs**: [http://localhost:3002](http://localhost:3002)
- **pgAdmin**: [http://localhost:5050](http://localhost:5050) (login: `admin@watchdog.com` / `admin`)
- **PostgreSQL**: `localhost:5445`

## 💻 Local development

Prerequisites: Node.js 22+, pnpm 9+, Docker (for PostgreSQL).

```bash
pnpm install
docker compose up postgres -d
pnpm dev
```

Copy `.env.example` to `.env` and set `DATABASE_URL` if you are not using the default local database.

### Testing

The SDK has a Vitest suite covering initialisation, global handlers, manual capture and teardown:

```bash
pnpm --filter react-watchdog-sdk test
```

---

## 📦 Using the SDK

```bash
npm install react-watchdog-sdk
```

```tsx
import { initMonitor, captureError } from "react-watchdog-sdk";

initMonitor({
  projectId: "my-awesome-app",
  endpoint: "https://watchdog-api-pvq7.onrender.com/errors",
});

// Optional: report a handled error yourself
captureError(new Error("Payment form failed to load"));
```

---

## 🛡 Tech stack

- **SDK**: TypeScript, tsup, Vitest, Changesets
- **API**: Node.js, Express, PostgreSQL (`pg`), Docker
- **Dashboard, docs, landing**: Next.js, React, Tailwind CSS, shadcn/ui, TanStack Query
- **Tooling**: pnpm workspaces, Turborepo, GitHub Actions, Vercel, Render

---

## 🗺 Roadmap

- [ ] Per-project API keys and rate limiting
- [ ] Error fingerprinting and grouping in the database
- [ ] Source map support (resolve minified stack traces)
- [ ] User session tracking and breadcrumbs (types already defined)
- [ ] Email and Slack notifications
- [ ] Issue assignment and status (resolved / ignored)
- [ ] Performance metrics (LCP, INP, CLS)

License: MIT
