# ServeFlow — System Architecture

## 1. High-Level Topology

```
                         ┌─────────────────────────┐
                         │        Vercel            │
                         │  Next.js Web App (SSR)   │
                         └───────────┬──────────────┘
                                     │ HTTPS / REST + WS
                         ┌───────────▼──────────────┐
                         │   Fly.io / Railway        │
                         │   NestJS API (Node)       │
                         │  - REST controllers       │
                         │  - GraphQL gateway (thin) │
                         │  - WebSocket gateway      │
                         │  - Scheduling worker      │
                         └───┬──────────┬───────────┘
                             │          │
                 ┌───────────▼──┐   ┌───▼─────────────┐
                 │ PostgreSQL    │   │     Redis        │
                 │ (Supabase or  │   │ - job queue      │
                 │  Fly Postgres)│   │ - cache          │
                 │ - RLS per     │   │ - realtime pub/sub│
                 │   church_id   │   └──────────────────┘
                 └───────────────┘
                             │
                 ┌───────────▼──────────────┐
                 │  Storage: Supabase Storage │
                 │  or Cloudflare R2          │
                 └────────────────────────────┘

  External integrations (interfaces built now, wired later):
  Stripe (billing) · Resend (email, active in v1) · FCM (push) ·
  WhatsApp Business API · Google/Outlook/Apple Calendar sync
```

## 2. Why this stack

- **Next.js on Vercel** for the web app: SSR for the marketing/auth pages, React Server Components for data-heavy dashboards, edge caching for static church branding assets.
- **NestJS on Fly.io/Railway** rather than serverless functions for the API: the scheduling engine needs long-running compute (constraint solving over hundreds of volunteers) and a persistent WebSocket gateway for the live day-of dashboard — both fit poorly into short-lived serverless invocations.
- **Postgres as source of truth**, Redis for anything ephemeral (job queues via BullMQ, realtime pub/sub, rate-limit counters, cache). No business data ever lives only in Redis.
- **Prisma** for type-safe schema-to-code, migrations, and because the schema is genuinely complex (20+ related entities) and hand-written SQL access layers would be a maintenance liability at this scale.
- **REST as the primary API**, with a thin GraphQL layer reserved for the few genuinely nested read shapes (e.g., "dashboard summary" that joins across 6 entities) where round-tripping REST would be chatty. Mutations stay REST — simpler auditing, simpler rate limiting, simpler permission checks per-endpoint.

## 3. Multi-Tenancy Model

Every tenant-owned table carries a `church_id`. Two enforcement layers:

1. **Application layer:** every Prisma query goes through a request-scoped repository that injects `church_id` from the authenticated session — there is no code path that queries without it except System Owner/Platform Admin tooling, which is a separate, heavily audited service.
2. **Database layer:** Postgres Row-Level Security policies on every tenant table as a second line of defense, keyed off a `current_setting('app.current_church_id')` session variable set at the start of each request's transaction. This means even a bug in the application layer that forgets a `WHERE church_id = ...` clause cannot leak cross-tenant data — the database refuses the row.

Campuses nest under churches; ministries nest under campuses (or church-wide); this hierarchy is enforced the same way, one level down, using `campus_id`/`ministry_id` scoping combined with the RBAC permission tuples described in the PRD.

## 4. RBAC Enforcement

- Roles and permissions are data, not code: a `Permission` table of `(role, resource, action)` and a `Membership` table linking `user_id` to `(church_id, campus_id?, ministry_id?, role)`.
- A NestJS guard (`PermissionGuard`) resolves the caller's memberships and checks the requested action against resource scope before the controller method runs.
- Every mutation writes an `AuditLog` row: actor, action, resource, before/after diff, timestamp, IP. Audit logs are append-only (no update/delete grants at the DB role level).

## 5. Realtime Strategy

- WebSocket gateway (NestJS `@nestjs/websockets` on Socket.IO) for the Live Day-Of Dashboard: arrivals, task status, equipment faults, emergency alerts.
- Redis pub/sub fans out events across API instances (horizontal scaling means a client's socket may be on a different instance than the one that wrote the event).
- Clients fall back to 15s polling if the socket drops, so the dashboard degrades gracefully rather than going stale silently.
- Supabase Realtime was considered as a Postgres-native alternative; NestJS + Socket.IO + Redis was chosen instead so realtime channels can carry computed/aggregated events (e.g., "coverage % changed") rather than raw row changes, which keeps client logic simple.

## 6. AI Scheduling Engine — Architectural Placement

The engine runs as a worker process (BullMQ job) triggered by "Generate Schedule," not inline in the request/response cycle — schedule generation for a large service is a multi-second constraint-satisfaction computation and must not block an HTTP request or risk a gateway timeout. Progress is streamed to the requesting leader over the WebSocket channel. See `04-ai-scheduling-algorithm.md` for the algorithm itself; this section only covers where it lives in the system.

The AI Assistant (natural-language Q&A) is a separate, stateless service that translates a user's question into structured queries against the same Postgres data plus the scheduling engine's stored reasoning — it does not have separate write access, and every answer it gives is traceable to a query it ran, which is logged.

## 7. Security Architecture

- **Transport:** HTTPS everywhere (HSTS), TLS to Postgres and Redis.
- **AuthN:** Supabase Auth (or Clerk) issuing short-lived JWTs + refresh tokens; OAuth (Google/Apple/Microsoft) as additional identity providers, not replacements for the tenant/role model — social login still resolves to a `Membership` row.
- **AuthZ:** see §4.
- **Input handling:** Zod schemas validate every request body/query at the edge of the NestJS controller; Prisma parameterizes all queries (no raw SQL string interpolation) to remove SQL injection surface; output encoding + CSP headers mitigate XSS; CSRF tokens on cookie-based session flows (JWT-in-header flows are inherently CSRF-resistant but the web app also sets `SameSite=Strict` cookies for the refresh token).
- **Rate limiting:** Redis-backed sliding window per user/IP on auth endpoints and the scheduling-generation endpoint specifically (it's the most compute-expensive call in the system).
- **Secrets:** environment-injected via the hosting platform's secret manager, never committed; rotated on a schedule.
- **MFA:** TOTP-based, required for Church Admin and above by default (configurable per church).
- **Backups/DR:** automated daily Postgres snapshots with point-in-time recovery (Supabase/Fly Postgres native feature), tested restore quarterly.
- **GDPR:** data export endpoint (per volunteer, per church) and hard-delete workflow that cascades through Prisma relations and removes storage objects.

## 8. Deferred Integrations — Designed, Not Wired

Per the agreed build order, these are stubbed behind interfaces so no rework is needed later:

- `PaymentProvider` interface → Stripe implementation later; subscription/plan fields already exist on `Church` in the schema.
- `NotificationChannel` interface (`sendPush`, `sendSMS`, `sendWhatsApp`, `sendEmail`) → only `sendEmail` (Resend) is implemented now; FCM/WhatsApp/SMS are no-op implementations that log intent, so the messaging module's business logic doesn't change when they're turned on.
- `CalendarSyncProvider` interface → only ICS export (no external API needed) ships now; Google/Outlook/Apple two-way sync implement the same interface later.
- Mobile apps consume the exact same REST/WebSocket API as the web app — no separate mobile API is planned, which is why getting the API spec right now matters.

## 9. Environments & CI/CD

- **Environments:** local (docker-compose: Postgres + Redis), preview (per-PR Vercel preview + ephemeral Fly.io API + branched Postgres DB), staging, production.
- **CI:** GitHub Actions — lint, typecheck, unit tests (Vitest), integration tests against a real Postgres in CI, Playwright E2E against the preview deploy, Prisma migration diff check (fails CI if a migration would be destructive without an explicit `--force` label).
- **CD:** merge to `main` deploys API to Fly.io/Railway and web to Vercel; migrations run as a separate, gated CI step before the API deploy, never automatically on boot.
- **Observability:** Sentry (errors, both frontend and backend), PostHog (product analytics, feature flags), structured JSON logs shipped from Fly.io.
