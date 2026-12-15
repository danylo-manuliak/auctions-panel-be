# Auctions Panel — Backend

Backend for an internal platform of a car import company that buys vehicles at European B2B car auctions (Alcopa Auction, AUTO1, Ayvens Carmarket).

The company holds a limited number of paid auction accounts but has many managers and partner dealers who need to work in them. Instead of sharing passwords, the platform opens the auction website in a **remote headless browser on the server and streams it to the user over WebRTC**. Users work in the auction as usual, but they never see the credentials, can only go where they are allowed, and can only press "Buy" if they have that right. Every action is logged.

Around this core the panel also covers the company's day-to-day work: customs cost calculation, market analytics by VIN, orders, won cars, stock and client balances.

Frontend: [auctions-panel-fe](https://github.com/danylo-manuliak/auctions-panel-fe)

## Architecture

```
                         ┌──────────────────────────────┐
 React SPA ── HTTPS ───▶ │  API (NestJS)                │── PostgreSQL (Prisma): users, groups,
    │                    │  REST + Swagger /api/docs    │   auctions, accounts, sessions, logs
    │ Socket.IO          │  Socket.IO gateways          │── MySQL/MariaDB (company DBs): cars,
    │ (signaling,        │  Cron jobs                   │   bets, orders, customs tables, payments
    │  notifications)    └──────────────┬───────────────┘
    │                                   │ RabbitMQ
    │                                   │ start/stop session, WebRTC signaling,
    │                                   │ session logs, notifications
    │                    ┌──────────────▼───────────────┐
    └──── WebRTC ──────▶ │  Browser Worker (NestJS)     │── Playwright (Chromium) ──▶ auction site
      video (VP8) +      │  CDP screencast → ffmpeg →   │
      DataChannel input  │  RTP → werift WebRTC         │
                         └──────────────────────────────┘
```

The repository is a **NestJS monorepo** with two apps:

| App | Role |
|---|---|
| `apps/auctions-panel-be` | HTTP API, WebSocket gateways, business logic, cron jobs |
| `apps/browser-worker` | RabbitMQ microservice (durable queue, prefetch 1) that runs the browsers and streams them |

## Key features

### Remote browser sessions
- **Shared session per account**: one Playwright persistent context per auction account, up to 5 viewers at once (`maxConnections`), each with its own page and its own video stream
- **Streaming**: Chrome DevTools Protocol `Page.startScreencast` → JPEG frames → **ffmpeg** (libvpx) → RTP → **WebRTC** video track (werift); handles backpressure when ffmpeg can't keep up
- **Remote input**: mouse, wheel and keyboard events from the user arrive over a WebRTC DataChannel and are replayed with Playwright, through a queue for each client
- **Automatic login**: a strategy for each auction (Alcopa, AUTO1, Ayvens) logs in with stored credentials behind a blurred overlay, so the user never sees the login form. New strategies plug into `AuthStrategyRegistry`
- **Session lifecycle**: 2-hour expiry, reconnect without losing the slot, delayed close after the last viewer leaves, cron cleanup of expired sessions, forced termination by an admin

### Access control inside the auction site
- **Forbidden routes**: navigation is blocked at three levels: network (`context.route` aborts the request), SPA (`history.pushState`/`replaceState` are patched) and link clicks; popups and `target="_blank"` stay in the same tab
- **Forbidden selectors**: an injected script blocks mouse and keyboard events on the matching elements and greys them out
- **Buy rights**: selectors marked `isBuyAction` are only lifted for users with `Buy`/`All` session rights, so a manager can watch a lot but not bid on it
- Every blocked attempt becomes a **Critical incident** in the session log and an email/in-app alert

### Users, roles and groups
- Roles: `SuperAdmin`, `Admin` (group administrator), `User`; data rights (`Read`/`Write`/`All`) and session rights (`Read`/`Buy`/`Sell`/`All`)
- **Auction groups** (dealer teams) with their own auctions, session limit, visible profile fields, access to company accounts, and block/unblock for the whole group
- Per-user session limit, block/deactivate, an employee "control card" with activity and status
- Global settings: inactivity timeout, global session limit, logging policy, whether group admins can appoint other admins

### Auction accounts
- Credentials for each auction account are **encrypted at rest with AES-256-CBC** (key derived with scrypt) and decrypted only when a browser session starts
- Access check before every session: the user must be explicitly assigned to the auction or belong to its group

### Session monitoring (dispatcher)
- `SessionLog` events from the worker: navigation, button clicks with an element description, text input, forbidden actions, errors
- Severity (`Info`/`Warning`/`Critical`) and an incident flag, indexed for fast filtering
- Dispatcher endpoints: active sessions, full log, forbidden actions only, incidents only

### Notifications
- Notification types with configurable thresholds; per-user settings by channel; mandatory notifications for each group
- Delivery: **in-app in real time** (Socket.IO, a room per user) and **email** (SendGrid). Telegram and Viber channels are in the data model; senders are planned

### Business modules (company MySQL databases)
Connected through a pool manager that opens one MySQL connection pool per company database, configured by env variables.
- **Customs calculator**: brand → model → type → year lookup in the customs value tables (Europe / USA / electric cars), then the full cost: import duty (full or reduced rate), excise by engine size, fuel type and age (battery capacity for EVs), VAT, broker fee, all in EUR and USD
- **Sold cars archive**: years and months, sorting, parsing of mileage, money and date formats
- **Market analytics by VIN**: price, mileage and sale date stats for comparable cars, split by auction type and country
- **Won cars (purchases)**: won lots with the highest bid, assigned/unassigned totals, status changes
- **Orders**: car order CRUD
- **In stock**: cars for sale with available/reserved/sold status
- **Processes**: car pipeline (documents, registration numbers, inspection protocols)
- **Balances**: what each client owes for transport, in USD/EUR/PLN/UAH, filtered by date

### Training & information
- Training materials with images, publishing, visibility for everyone or one group, allowed roles
- Information pages by slug (rules, FAQ)

### Security
- JWT access token plus **rotating refresh tokens** stored in the database, both in `httpOnly`/`secure` cookies; cron cleanup of expired tokens
- Passwords hashed with **Argon2**
- **Cloudflare Turnstile** on login
- Global JWT guard with `@Public()` opt-out, a roles guard with `@RolesDecorator()`
- Password reset by email link with expiring tokens

## Tech stack

**API:** NestJS 11 · TypeScript · Prisma (PostgreSQL) · mysql2 · RabbitMQ (`@nestjs/microservices`) · Socket.IO · Passport JWT · Argon2 · SendGrid · Cloudinary · Swagger · `@nestjs/schedule`
**Worker:** NestJS microservice · Playwright (Chromium) · Chrome DevTools Protocol · ffmpeg · werift (WebRTC)
**Infra:** Docker Compose (API, worker, PostgreSQL, RabbitMQ, MariaDB) · GitHub Actions → VPS auto-deploy

## Main API groups

Full interactive docs: `GET /api/docs` (Swagger).

| Prefix | Purpose |
|---|---|
| `/api/auth` | login (Turnstile), refresh, logout, me |
| `/api/users`, `/api/profile` | users, control card, status, profile, password reset |
| `/api/auction-groups` | groups, members, block/unblock, account access |
| `/api/auctions` | auctions, users, allowed/forbidden paths, forbidden selectors |
| `/api/auction-auth` | encrypted auction accounts, account selection |
| `/api/sessions` | my active sessions, sessions per account, terminate |
| `/api/dispatcher/sessions`, `/api/dispatcher/logs` | monitoring, forbidden actions, incidents |
| `/api/notifications` | notifications, settings, group requirements |
| `/api/training` | training materials and info pages |
| `/api/global-settings` | platform-wide settings |
| `/api/calc` | customs calculator, customs tables, sold cars |
| `/api/analytics` | VIN market analytics |
| `/api/orders`, `/api/in-stock`, `/api/purchases`, `/api/processes`, `/api/balance` | company operations |

WebSocket events: `join_auction`, `leave_auction`, `webrtc_signal` (client → API); `session_ready`, `webrtc_signal_from_worker`, `new_notification` (API → client).

## Getting started

```bash
npm install
npx prisma migrate deploy
npx prisma generate

# everything with Docker
docker compose up -d --build

# or run apps separately (needs PostgreSQL + RabbitMQ)
npm run start:dev                     # API  → http://localhost:8000/api
npx nest start browser-worker --watch # worker
```

The worker needs `ffmpeg` and Playwright Chromium (`npx playwright install chromium`). In Docker these come with `Dockerfile.worker`; give the container enough shared memory (`shm_size`).

### Environment variables

| Variable | Description |
|---|---|
| `PORT` | API port |
| `DATABASE_URL` | PostgreSQL connection (Prisma) |
| `JWT_SECRET`, `JWT_EXPIRES_IN` | Access tokens |
| `RABBITMQ_URL` | RabbitMQ connection |
| `ENCRYPT_PASS`, `ENCRYPT_SALT` | Key for encrypting auction credentials |
| `SENDGRID_API_KEY` | Email |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Image uploads |
| `TURNSTILE_SECRET_KEY` | Cloudflare Turnstile |
| `DB_<NAME>_HOST`, `DB_<NAME>_USER`, `DB_<NAME>_PASS` | One set for each company MySQL database |
