# ServeFlow — Monorepo Folder Structure

Turborepo + pnpm workspaces. One repo, shared types end-to-end (Prisma-generated types flow into both API and web via a shared package).

```
serveflow/
├── apps/
│   ├── web/                        # Next.js app (Vercel)
│   │   ├── app/
│   │   │   ├── (auth)/login/
│   │   │   ├── (auth)/register/
│   │   │   ├── (dashboard)/dashboard/
│   │   │   ├── (dashboard)/services/[id]/
│   │   │   ├── (dashboard)/volunteers/
│   │   │   ├── (dashboard)/ministries/
│   │   │   ├── (dashboard)/equipment/
│   │   │   ├── (dashboard)/checklists/
│   │   │   ├── (dashboard)/messages/
│   │   │   ├── (dashboard)/analytics/
│   │   │   ├── (dashboard)/calendar/
│   │   │   └── layout.tsx
│   │   ├── components/             # app-specific components (compose from packages/ui)
│   │   ├── lib/
│   │   │   ├── api-client.ts       # typed fetch wrapper over apps/api's OpenAPI schema
│   │   │   ├── auth.ts
│   │   │   └── realtime.ts         # Socket.IO client wrapper
│   │   ├── hooks/                  # TanStack Query hooks per resource
│   │   ├── middleware.ts           # route protection, tenant resolution
│   │   └── package.json
│   │
│   └── api/                        # NestJS app (Fly.io/Railway)
│       ├── src/
│       │   ├── modules/
│       │   │   ├── auth/
│       │   │   ├── churches/
│       │   │   ├── campuses/
│       │   │   ├── ministries/
│       │   │   ├── volunteers/
│       │   │   ├── availability/
│       │   │   ├── services/
│       │   │   ├── scheduling/          # AI engine: solver, scoring, explainability
│       │   │   │   ├── solver/
│       │   │   │   ├── scoring/
│       │   │   │   └── jobs/            # BullMQ processors
│       │   │   ├── tasks/
│       │   │   ├── checklists/
│       │   │   ├── equipment/
│       │   │   ├── attendance/
│       │   │   ├── messaging/
│       │   │   ├── files/
│       │   │   ├── notifications/       # channel interfaces, only email active
│       │   │   ├── analytics/
│       │   │   ├── assistant/           # AI Q&A service
│       │   │   ├── realtime/            # WebSocket gateway
│       │   │   └── audit/
│       │   ├── common/
│       │   │   ├── guards/              # PermissionGuard, JwtAuthGuard
│       │   │   ├── decorators/
│       │   │   ├── interceptors/        # audit logging, response envelope
│       │   │   └── pipes/               # Zod validation pipe
│       │   ├── graphql/                 # read-only aggregation resolvers
│       │   └── main.ts
│       ├── test/
│       │   ├── unit/
│       │   └── integration/
│       └── package.json
│
├── packages/
│   ├── db/                         # Prisma schema + migrations + seed scripts
│   │   ├── prisma/schema.prisma
│   │   ├── prisma/migrations/
│   │   └── src/client.ts
│   ├── ui/                         # shared shadcn/ui-based component library
│   │   └── src/components/
│   ├── types/                      # shared Zod schemas + inferred TS types (source of truth for validation on both ends)
│   ├── config/                     # eslint, tsconfig, tailwind config presets
│   └── integrations/                # PaymentProvider, NotificationChannel, CalendarSyncProvider interfaces + stub impls
│
├── e2e/                            # Playwright tests against a running preview stack
├── .github/workflows/              # ci.yml, deploy-web.yml, deploy-api.yml, migrate.yml
├── docker-compose.yml              # local Postgres + Redis
├── turbo.json
├── pnpm-workspace.yaml
└── package.json
```

**Why a monorepo:** the API and web app share types end-to-end (Zod schemas in `packages/types` are the single source of truth for both request validation in NestJS and form validation in React Hook Form), and the `packages/integrations` boundary is what makes deferring Stripe/FCM/WhatsApp safe — swapping a stub for a real implementation touches one file, not call sites scattered across the app.
