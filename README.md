# Auctions Panel — Backend

Backend for an internal platform of a car import company that buys vehicles at European B2B car auctions: Alcopa Auction, AUTO1, Ayvens Carmarket, Athlon Car Plaza, VPauto and Fraikin Ventes VO.

The company holds a limited number of paid auction accounts but has many managers and partner dealers who need to work in them. Instead of sharing passwords, the platform opens the auction website in a **remote headless browser on the server and streams it to the user over WebRTC**. Users work in the auction as usual, but they never see the credentials, can only go where their rules allow, and can only press "Buy" if their access status permits it. Every action is logged.

Around this core the panel also covers the company's day-to-day work: a CRM for clients, customs cost calculation, market analytics by VIN, orders, won cars, stock, car pipeline and client balances.

Frontend: [auctions-panel-fe](https://github.com/danylo-manuliak/auctions-panel-fe)

## Architecture

```
                         ┌──────────────────────────────┐
 React SPA ── HTTPS ───▶ │  API (NestJS)                │── PostgreSQL (Prisma): users, groups, access,
    │  (httpOnly cookies)│  REST + Swagger /api/docs    │   sessions, logs, audit, CRM clients
    │                    │  Socket.IO gateways          │── MySQL/MariaDB (company DBs): cars, bets,
    │ Socket.IO          │  Cron jobs                   │   orders, customs tables, payments, stock
    │ (signaling,        └──────────────┬───────────────┘
    │  notifications)                   │ RabbitMQ
    │                                   │ start/stop session, per-user rules, WebRTC signaling,
    │                                   │ activity, session logs, worker errors
    │                    ┌──────────────▼───────────────┐
    └──── WebRTC ──────▶ │  Browser Worker (NestJS)     │── Playwright (Chromium) ─[proxy]─▶ auction site
      video (VP8) +      │  CDP screencast → ffmpeg →   │
      DataChannel input  │  RTP → werift WebRTC         │
                         └──────────────────────────────┘
```

The repository is a **NestJS monorepo** with two apps:

| App | Role |
|---|---|
| `apps/auctions-panel-be` | HTTP API, WebSocket gateways, access model, business logic, cron jobs |
| `apps/browser-worker` | RabbitMQ microservice (durable queue, prefetch 1) that runs the browsers and streams them |

## Key features

### Remote browser sessions
- **Shared session per account**: one Playwright context per auction account. Several users can watch it at once, each in a separate tab with its own page, its own video stream and **its own rules** (`SessionConnection`). The maximum number of viewers is a global setting
- **Streaming**: Chrome DevTools Protocol screencast → JPEG frames → **ffmpeg** (libvpx, realtime) → RTP → **WebRTC** video track (werift). FPS, JPEG quality and bitrate are set in global settings and sent to the worker for each session
- **Works behind NAT/Docker**: private container addresses in SDP and ICE candidates are replaced with the public IP (`WEBRTC_ANNOUNCED_IP`); STUN/TURN servers are configurable
- **Remote input**: mouse, wheel and keyboard events arrive over a WebRTC DataChannel and are replayed with Playwright, through a queue for each client
- **Automatic login**: a strategy for each auction (6 sites) logs in with stored credentials behind a blurred overlay, so the user never sees the login form. Strategies plug into `AuthStrategyRegistry` by hostname
- **Proxy for each auction**: for sites that block the server's IP, the browser goes through a proxy. The proxy URL is stored encrypted and never returned by the API
- **Session lifecycle** with a recorded end reason: `Admin` (ended by an administrator), `Inactivity` (timeout, checked every minute), `NoConnections` (everyone left), `Error` (browser or worker failure, with the error text; open sessions are marked failed when the worker restarts)
- **Race-safe limits**: joining a session runs in a transaction with row locks (`SELECT … FOR UPDATE` on the auction group and the account), so parallel connections never exceed limits or seats

### Session limits
Checked before every connection, from the most specific level up:
- **personal** limit for each user (number of open tabs)
- **user group** limit (sessions used by all members together)
- **auction group** limit (browsers running for that group of auctions)
- **global** limit for the whole system

### Access model
- **Roles**: `SuperAdmin`, `Admin` (group administrator, GA), `User`
- **User groups** (dealer teams): administrator, members, session limit, visible profile fields, block/unblock (a blocked group loses all access, personal grants included), whether the GA may manage rules
- **Access chain** `AuctionGroup → Auction → Account`: every level has to be granted explicitly, to the user's group **or** to the user personally; a grant on a parent does not open its children. An account can be **denied** to one member of a group, and a personal grant from the SuperAdmin still works
- **Access status** of a user: read only / purchases / purchases + sales / purchases without sales. It controls the "Buy" buttons inside auctions and access to sales in the stock module. Blocking is a separate flag, so unblocking brings back the previous status

### Action rules inside auction sites
- Rule types: **route** (full URL with everything below it, a path on any domain, or a `*` pattern) and **selector** (CSS)
- **Rule levels**: global and per auction → user group → single user. The most specific level wins; on the same level a ban is stronger than an exception (`Allow`). Rules can be set for all auctions or for one. A GA can manage rules for their group if the SuperAdmin allows it
- **Allowed pages list**: if it is set, only those pages and the auction home page are reachable
- Enforced on three layers: network (`context.route` aborts the request), SPA navigation (`history.pushState`/`replaceState` are patched) and an injected script that blocks clicks and keys on forbidden elements and greys them out
- **Buy selectors** (`isBuyAction`) are lifted only for users whose access status allows purchases
- Every blocked attempt becomes a **Critical incident** in the session log and sends an alert

### Monitoring and audit
- **Session log**: navigation, clicks with an element description, text input, forbidden actions, errors, with severity and an incident flag. The SuperAdmin sees all sessions; a GA sees sessions of their own group. Old logs are deleted after a configurable number of days (`SESSION_RETENTION_DAYS`)
- **Audit log** of logins/logouts (successful and failed, with IP) and of administrators' changes. Admin endpoints are marked with an `@Audit()` decorator (45 endpoints) and written by an interceptor; passwords, tokens and secrets are stripped from the details

### Users
- Employee **control card**: contract number, deposit amount and method, admin comment (visible only to the SuperAdmin and the GA of the user's group), activity, status
- Personal session limit, block/deactivate, roles, profile, password reset by email

### Notifications
- Notification types with thresholds, per-user settings by channel, mandatory notifications for each group
- Delivery: **in-app in real time** (Socket.IO, a room per user) and **email** (SendGrid). Telegram and Viber channels are in the data model; senders are planned
- **Auction end reminders**: the user sets how long before the end to be reminded; a cron job sends due reminders every minute

### CRM and business modules
- **Clients**: personal client records with a sales pipeline (new → searching → negotiation → purchased → delivered → closed). A User sees their own clients, a GA sees the group's, the SuperAdmin sees all
- **Visibility of company data**: clients from the company database are assigned to users, so processes and balances follow the same "own / group / all" rule
- **In stock**: cars for sale with photos, brands and models, owner, statuses (available / reserved / sold) and a "sell" action allowed only by access status
- **Customs calculator**: brand → model → type → year from the customs value tables (Europe / USA / electric cars); import duty (full or reduced rate), excise by engine size, fuel type and age (battery capacity for EVs), VAT, broker fee, in EUR and USD (covered by unit tests)
- **Sold cars archive**, **market analytics by VIN** (prices, mileage, auction types, countries), **won cars**, **orders**, **processes** (car pipeline, documents, inspection protocols), **balances** (client debts in USD/EUR/PLN/UAH)
- **Uploads**: images (JPG/PNG/WEBP/GIF) are stored on the same server (`UPLOADS_DIR`) under random UUID file names

### Security
- JWT access token plus **rotating refresh tokens** stored in the database, both in `httpOnly`/`secure` cookies; expired tokens are cleaned up by cron
- **WebSocket auth** with the same cookie and checks as HTTP; a `userId` sent by the client is never trusted, and blocking is checked on every event
- Passwords hashed with **Argon2**; auction credentials and proxy URLs **encrypted with AES-256-CBC** (key derived with scrypt)
- **Cloudflare Turnstile** on login, CORS origins from env
- Global JWT guard with `@Public()` opt-out, roles guard, request validation with zod
- Exception filter that turns validation and known Prisma errors into 400/404/409 with a clear message instead of 500

## Testing

- **Access e2e suite** (`test/access`, about 85 tests): access matrix, personal grants and denials, session limits, shared sessions, CRM visibility, notifications, audit fixes. It runs against isolated infrastructure from `docker-compose.test.yml` (PostgreSQL in tmpfs, RabbitMQ, MariaDB) on non-default ports
- **Unit tests**: worker page rules and URL matching, SDP/ICE address rewriting, customs calculation

```bash
docker compose -f docker-compose.test.yml up -d
npm run test:e2e:access
npm test
```

## Tech stack

**API:** NestJS 11 · TypeScript · Prisma (PostgreSQL) · mysql2 · RabbitMQ (`@nestjs/microservices`) · Socket.IO · Passport JWT · Argon2 · zod · SendGrid · Swagger · `@nestjs/schedule` · Jest + Supertest
**Worker:** NestJS microservice · Playwright (Chromium) · Chrome DevTools Protocol · ffmpeg · werift (WebRTC)
**Infra:** Docker Compose (API, worker, PostgreSQL, RabbitMQ, MariaDB) · GitHub Actions → VPS auto-deploy

## Main API groups

Full interactive docs: `GET /api/docs` (Swagger).

| Prefix | Purpose |
|---|---|
| `/api/auth` | login (Turnstile), refresh, logout, me |
| `/api/users`, `/api/profile` | users, control card, access status, profile, password reset |
| `/api/user-groups` | user groups, members, block/unblock, granting auction groups, auctions and accounts |
| `/api/auction-groups`, `/api/auctions` | auction groups and auctions, allowed/forbidden paths, selectors, proxy |
| `/api/auction-auth` | encrypted auction accounts, account selection |
| `/api/access-rules` | route and selector rules on global, group and user level |
| `/api/sessions` | my active sessions, sessions per account, terminate |
| `/api/dispatcher/sessions`, `/api/dispatcher/logs` | monitoring, forbidden actions, incidents |
| `/api/audit-log` | audit log |
| `/api/notifications` | notifications, settings, group requirements, auction reminders |
| `/api/global-settings` | timeouts, limits, viewers per session, log retention, stream quality |
| `/api/training` | training materials and info pages |
| `/api/clients`, `/api/crm-clients` | CRM clients, assignment of company clients to users |
| `/api/calc`, `/api/analytics` | customs calculator, customs tables, sold cars, VIN analytics |
| `/api/in-stock`, `/api/orders`, `/api/purchases`, `/api/processes`, `/api/balance` | company operations |
| `/api/uploads` | image uploads |

WebSocket events: `join_auction`, `leave_auction`, `webrtc_signal` (client → API); `session_ready`, `webrtc_signal_from_worker`, `new_notification` (API → client).

## Getting started

```bash
npm install
cp .env.example .env
cp apps/auctions-panel-be/.env.example apps/auctions-panel-be/.env   # fill in the values
npx prisma migrate deploy
npx prisma generate

# everything with Docker
docker compose up -d --build

# or run apps separately (needs PostgreSQL + RabbitMQ)
npm run start:dev                     # API  → http://localhost:8000/api
npx nest start browser-worker --watch # worker
```

The worker needs `ffmpeg` and Playwright Chromium (`npx playwright install chromium`). In Docker these come with `Dockerfile.worker`; give the container enough shared memory (`shm_size`). UDP ports `10000–10050` must be reachable for WebRTC.

The company MySQL databases are initialized from SQL dumps that `docker-compose.yml` and `docker-compose.test.yml` mount. The dumps contain company data and are **not stored in git**: put them next to the compose files locally.

### Environment variables

All variables are listed with comments in `.env.example` (worker / Docker) and `apps/auctions-panel-be/.env.example` (API).

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection (Prisma) |
| `JWT_SECRET`, `JWT_EXPIRES_IN` | Access tokens |
| `ENCRYPT_PASS`, `ENCRYPT_SALT` | Key for encrypting auction credentials and proxies |
| `RABBITMQ_URL` | RabbitMQ connection |
| `FRONTEND_URL`, `CORS_ORIGINS` | Frontend address and allowed origins |
| `TURNSTILE_SECRET_KEY` | Cloudflare Turnstile |
| `SENDGRID_API_KEY` | Email |
| `UPLOADS_DIR` | Folder for uploaded images |
| `CLIENT_DB_MAIN`, `CLIENT_DB_CRM`, `DB_<NAME>_HOST/USER/PASS` | Company MySQL databases |
| `WEBRTC_ANNOUNCED_IP`, `WEBRTC_STUN_URLS`, `WEBRTC_TURN_*` | WebRTC networking |
| `STREAM_FPS`, `STREAM_JPEG_QUALITY`, `STREAM_BITRATE_KBPS` | Default stream quality |
