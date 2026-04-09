# School Safety & Transport Tracking Platform — Architecture & Engineering Case Study

> **Confidentiality notice:** All business-specific identifiers, credentials, and proprietary logic have been omitted. This document focuses exclusively on architectural patterns, infrastructure decisions, and engineering trade-offs made during development.

---

## Executive Summary

This is a **multi-tenant, real-time safety and transport tracking platform** for K-12 schools, built as a production-grade monorepo. The system coordinates **four distinct client applications** (Web Admin, Driver Mobile, Parent Mobile, and IoT Access Gates) over a single NestJS API that orchestrates real-time GPS telemetry, multi-channel notifications, physical access control, and automated school attendance workflows.

Core technical bets: **event-driven decoupling** for access control side-effects, **WebSocket namespaces** for GPS live-tracking, **delayed BullMQ queues** for escalation workflows, and **JWKS-based Auth0 integration** for zero-secret-rotation authentication. The entire system is containerized and deployed to AWS with independent GitOps pipelines per workload.

---

## Tech Stack

### Backend
| Layer | Technology |
|---|---|
| Framework | NestJS 10 (TypeScript) |
| ORM | Prisma 5 |
| Database | PostgreSQL 15 |
| Job Queue | BullMQ + Redis 7 |
| Real-time | Socket.io 4 (WebSocket Gateway) |
| Auth | Auth0 (JWKS/RS256) + Passport JWT |
| Caching | `@nestjs/cache-manager` (in-memory TTL) |
| Rate Limiting | `@nestjs/throttler` (100 req/10s per IP) |
| Scheduler | `@nestjs/schedule` (Cron) |
| Events | `@nestjs/event-emitter` (in-process) |
| Validation | `class-validator` + `class-transformer` |
| API Docs | Swagger / OpenAPI 3 |
| Mailer | Nodemailer (SMTP) |
| Push | Expo Server SDK |
| Messaging | WhatsApp Cloud API (via Kapso) |

### Frontend — Admin Web
| Layer | Technology |
|---|---|
| Framework | Next.js 14 (App Router) |
| Styling | TailwindCSS 3 |
| UI Components | Radix UI (headless) |
| Maps | Leaflet + React-Leaflet |
| Charts | Recharts |
| Auth | `@auth0/auth0-react` |
| i18n | react-i18next |
| Animations | Framer Motion |
| Real-time | Socket.io-client |

### Mobile Applications
| App | Stack |
|---|---|
| Driver App | React Native 0.81 / Expo 54, Zustand, expo-location, expo-task-manager, Google Maps (iOS/Android native) |
| Parent App | React Native 0.81 / Expo 54, react-native-maps, expo-notifications |

### Infrastructure & DevOps
| Concern | Technology |
|---|---|
| Monorepo Manager | pnpm Workspaces |
| Frontend Deploy | SST v4 (Serverless Stack Toolkit) → AWS CloudFront + Lambda@Edge + S3 |
| Container Registry | Amazon ECR |
| Backend Hosting | AWS Elastic Beanstalk (Docker single-container) |
| CI/CD | GitHub Actions (path-filtered, per-workload pipelines) |
| Containerization | Docker multi-stage (Node 20 Alpine) |
| Secrets | GitHub Actions Secrets → AWS + Auth0 |

---

## System Architecture

```mermaid
flowchart TD
    subgraph Clients
        WEB["🖥️ Admin Web\n(Next.js / SST → AWS CloudFront)"]
        DRIVER["📱 Driver App\n(React Native / Expo + Google Maps)"]
        PARENT["📱 Parent App\n(React Native / Expo)"]
        GATE["🚪 Physical Gate\n(IoT Device / x-gate-token)"]
    end

    subgraph API ["NestJS API (AWS Elastic Beanstalk)"]
        direction TB
        HTTP["REST Controllers\n(Swagger / OpenAPI)"]
        WS["WebSocket Gateway\n(/tracking namespace)"]
        CRON["Cron Scheduler\n(Midnight trip generation)"]
        EVENTS["Event Emitter\n(access.registered)"]
        QUEUE["BullMQ Queue\n(bus-absence-escalation)"]
        CACHE["Cache Manager\n(in-memory TTL)"]
        THROTTLE["Throttler Guard\n(Rate Limiting)"]
    end

    subgraph Data ["Data Layer"]
        PG[("PostgreSQL 15\n(Prisma ORM)")]
        REDIS[("Redis 7\n(BullMQ + delayed jobs)")]
    end

    subgraph Auth ["Identity"]
        AUTH0["Auth0\n(JWKS /.well-known/jwks.json)"]
    end

    subgraph Integrations ["Third-party Integrations"]
        EXPO_PUSH["Expo Push\nNotification Service"]
        KAPSO["Kapso / WhatsApp\nCloud API"]
        SMTP["SMTP\n(Email)"]
        GMAPS["Google Maps\nPlatform"]
    end

    %% Client → API flows
    WEB --"HTTPS + Bearer JWT"--> HTTP
    DRIVER --"HTTPS + Bearer JWT"--> HTTP
    DRIVER --"WSS + JWT handshake"--> WS
    DRIVER -->|"Telemetry"| GMAPS
    PARENT --"HTTPS + Bearer JWT"--> HTTP
    PARENT --"WSS (subscribe trip room)"--> WS
    GATE --"HTTPS + x-gate-token header"--> HTTP

    %% API internal flows
    HTTP --> EVENTS
    HTTP --> QUEUE
    HTTP --> CACHE
    HTTP --> THROTTLE
    CRON --> PG
    EVENTS --> EVENTS
    QUEUE --> REDIS

    %% Auth flow
    HTTP --"JWKS key fetch (cached)"--> AUTH0
    WS --"JWKS key fetch (cached)"--> AUTH0

    %% Data flows
    HTTP --> PG
    WS --> PG
    QUEUE --> PG

    %% Outbound notifications
    EVENTS --"push / email / WA"--> EXPO_PUSH
    EVENTS --> SMTP
    EVENTS --> KAPSO
    QUEUE --"delayed escalation"--> EXPO_PUSH
    QUEUE --> KAPSO

    %% WebSocket broadcast (HTTP→WS bridge)
    HTTP --"broadcastWaypointToRoom()"--> WS
```

---

## Technical Challenges & Solutions

### Challenge 1 — Secure Webhook Ingestion Without Replay Attacks

**Problem:** The platform receives inbound WhatsApp events from a third-party messaging gateway. Naive implementations either (a) trust any incoming POST, opening the API to spoofed payloads, or (b) re-serialize the parsed JSON body before verification, which mutates key ordering and breaks HMAC signatures.

**Solution:**
- NestJS is bootstrapped with `{ rawBody: true }`, capturing the original byte buffer *before* the JSON parser runs.
- A custom `CanActivate` guard computes `HMAC-SHA256(rawBody, WEBHOOK_SECRET)` and compares it against the `X-Webhook-Signature` header using **`crypto.timingSafeEqual()`** — eliminating timing-oracle vulnerabilities.
- The webhook handler implements an **in-memory idempotency cache** keyed by the `X-Idempotency-Key` header (falling back to the message ID), with a 1-hour TTL via `setTimeout`. Events already processed are silently dropped.
- The HTTP response (200 OK) is returned *immediately* and processing continues asynchronously, respecting the <10s SLA required by the messaging provider.

```
Incoming POST → KapsoWebhookGuard (HMAC verify) → Controller (200 OK) → Handler (async)
```

---

### Challenge 2 — Stateful Escalation Workflow with Cancellable Delays

**Problem:** When a school bus driver marks a student as absent, the system must: (1) immediately notify the teacher, (2) wait 15 minutes for manual resolution, and (3) if unresolved, automatically notify the parent. The delay must be *cancellable* at any point before it fires.

**Solution:**
- A **BullMQ delayed job** is enqueued with `delay: configurable_ms` (default 15 min, env-controlled for testing). Redis persistence guarantees the job survives server restarts.
- The `BusAbsenceAlert` entity tracks a `status` enum: `PENDING → RESOLVED | PARENT_NOTIFIED`.
- The processor's `process()` method re-fetches the alert before escalating — if `status === RESOLVED`, it **no-ops and exits**. No explicit cancel call is needed; the job fires but discovers it has nothing to do. This avoids the race condition present in `queue.removeJobs()` approaches.
- Redis is conditionally bootstrapped (`REDIS_ENABLED=true`) so the system degrades gracefully to push-only notifications in environments without Redis.

```
createAlert() → enqueue(delay=15min) → [teacher resolves?]
                                           YES → resolveAlert() sets RESOLVED
                                           NO  → processor fires, status=PENDING → escalateToParent()
```

---

### Challenge 3 — Real-time GPS Telemetry with Dual-Path Architecture

**Problem:** A driver may send GPS waypoints every few seconds from an unstable mobile connection. WebSockets are ideal for low-latency fan-out but unreliable for persistence. Meanwhile, parents need to see a complete trip path even when they open the map mid-trip.

**Solution:** A **dual-path** ingestion strategy:

1. **HTTP path (durable):** The driver app POSTs waypoints via REST. The controller persists each `TripWaypoint` to PostgreSQL and then calls `trackingGateway.broadcastWaypointToRoom(tripId, waypoint)` — bridging the HTTP request into the WebSocket namespace.
2. **WebSocket path (live):** Parents join a Socket.io room named `trip:<tripId>`. Any broadcast from the HTTP→WS bridge lands there instantly.
3. **Reconnect catch-up:** On room join, the parent receives the full list of existing waypoints from the REST API. New waypoints arrive via the `new-waypoint` socket event. The client merges both streams by `waypointId`.
4. **WS Authentication:** NestJS `@UseGuards()` does not fire on `handleConnection`. A dedicated `WsAuthService` validates the Auth0 JWT from the Socket.io handshake query/header, performs a JWKS key fetch, and disconnects unauthenticated sockets before they join any room.

---

### Challenge 4 — Multi-channel Notification Fan-out with Role-based Routing

**Problem:** A single business event (e.g., "child entered school") must trigger different notification types to different actors: a **push notification** to parents, an optional **WhatsApp message** to guardians with no smartphone, and an **email** to school administrators — without coupling business logic to transport infrastructure.

**Solution:** A **Facade + Strategy** pattern implemented as a global NestJS module:

- `NotificationService` is the single entry point injected everywhere via `@Global()`. Callers invoke `sendPushToUser()`, `sendWhatsApp()`, `sendEmail()` without knowing the transport.
- Each channel (`EmailChannel`, `WhatsAppChannel`, `PushNotificationsService`) is an independent provider implementing a common interface.
- `AttendanceNotificationService`, `WhatsAppNotificationService`, and `EmailNotificationService` are **domain-specific orchestrators** that compose channels with business rules (e.g., send push first; fall back to WhatsApp if no Expo token registered).
- `PushNotificationsService` fetches all `DeviceToken` records for a user and sends in **Expo chunks** (recommended batch size), automatically removes invalidated tokens from the DB on `DeviceNotRegistered` receipts.
- The `AccessEventListener` orchestrates the entire notification fan-out **asynchronously** via `@OnEvent('access.registered', { async: true })`, keeping the gate scan endpoint at sub-50ms response times.

---

## Scalability & Performance Design

| Concern | Approach | Target |
|---|---|---|
| API Throughput | Stateless NestJS containers behind EB load balancer | ~250 RPS per instance |
| Database Queries | Prisma with selective `include`/`select`, composite indexes (`@@index`) | <20 ms p99 query latency |
| Hot Paths | `@nestjs/cache-manager` in-memory cache on frequently read credentials | ~40 ms reduction on gate scans |
| Rate Limiting | Global `ThrottlerGuard` (100 req / 10s per IP) | Protects against burst abuse |
| Job Processing | Redis-backed BullMQ workers, horizontally scalable | Delays accurate to ±1s |
| WebSocket Rooms | Socket.io namespace `/tracking` with named rooms | Isolated fan-out per active trip |
| Mobile Updates | Expo OTA Updates (`expo-updates`) | Zero App Store review for JS patches |
| Trip Generation | Single daily cron at 00:01 (America/Santiago), idempotent upsert | No duplicate trips via `@@unique([scheduledTripId, scheduledDate])` |
| Image Size | Multi-stage Docker build (builder → runner), non-root user | ~180 MB final image |

---

## Engineering Practices

### CI/CD — Independent GitOps Pipelines

Two GitHub Actions workflows, each triggered **only when their relevant paths change** (`paths:` filter), preventing unnecessary deploys:

- **Backend pipeline:** `push → ECR (image tagged by git SHA) → Elastic Beanstalk (Dockerrun.aws.json)`. The commit SHA is injected into `Dockerrun.aws.json` at deploy time, providing full deployment traceability.
- **Frontend pipeline (SST):** `push → SST deploy → AWS CloudFront + Lambda@Edge + S3`. SST v4 manages the entire Next.js deployment through infrastructure-as-code, handling build optimization, static file caching policies, and CDN edge functions.

Both pipelines follow **least-privilege IAM** (GitHub OIDC or static keys scoped to ECR+EB only).

### Containerization

Multi-stage `Dockerfile` (Alpine Linux):
- **Stage 1 (builder):** Full toolchain with pnpm, Prisma CLI, TypeScript compiler.
- **Stage 2 (runner):** Only the `pnpm deploy --prod` bundle + compiled `dist/`. Non-root user (`nestjs:nodejs`). Timezone pre-configured to `America/Santiago`.

### Authentication Architecture

```
Client                           API                         Auth0
  │                               │                            │
  │── Bearer <JWT> ──────────────>│                            │
  │                               │── GET /.well-known/jwks ──>│
  │                               │<── Public keys (cached) ───│
  │                               │    RS256 verify locally     │
  │                               │    validate iss + aud       │
  │                               │    extract auth0Id          │
  │                               │── DB lookup (role) ─────>  DB
  │                               │    RolesGuard + SchoolGuard │
```

Key design decisions:
- **JWKS key caching** (5 req/min rate limit) eliminates per-request network calls to Auth0.
- **Role resolution is DB-authoritative**, not JWT-claim-authoritative — roles assigned inside Auth0 tokens can diverge from the system; the DB is the single source of truth.
- **IoT gates** authenticate via a custom `x-gate-token` header (hashed secret stored in DB), decoupled from the JWT flow for devices that cannot run OAuth.
- **Internal service-to-service** calls use a separate `ApiKeyGuard` (M2M pattern) for backend-to-backend operations without user context.

### Code Quality
- TypeScript strict mode across all packages.
- ESLint + Prettier enforced as pre-step in CI.
- `class-validator` + `class-transformer` on all NestJS DTOs with `whitelist: true, forbidNonWhitelisted: true` globally — rejects unexpected fields at the API boundary.
- Shared `@chubai/i18n` workspace package extracts i18n strings from both web and native apps.

---

## Monorepo Structure

```
/
├── apps/
│   ├── backend/          # NestJS API (25+ domain modules)
│   ├── admin-app/        # Next.js 14 Web Dashboard (deployed via SST)
│   ├── driver-app-native/  # Expo — School bus driver with Google Maps
│   └── parent-app-native/  # Expo — Student guardian
├── packages/
│   └── i18n/             # Shared translation strings
├── sst.config.ts         # IaC: AWS CloudFront + Lambda@Edge deployment
└── pnpm-workspace.yaml   # Monorepo dependency graph
```

---

*This case study documents architectural decisions made in an active production system. Implementation details that constitute trade secrets have been intentionally omitted.*
