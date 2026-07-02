# ServeFlow — API Specification (v1)

Base URL: `https://api.serveflow.app/v1`. All requests/responses are JSON. All endpoints except `/auth/*` and `/public/*` require `Authorization: Bearer <jwt>`.

**Note on this document:** sections marked "(Phase N — implemented)" reflect what's actually built and tested. Unmarked sections are still original Phase 0 planning and not yet built. Church-scoping note that applies throughout: routes nest under `/churches/:churchId/...` rather than flatter forms shown in early planning, because `PermissionGuard` resolves tenant scope from a `churchId` route param — a flat `/resource/:id` route has no churchId in the URL, so the guard can't verify the caller's membership is for the *same* church that owns that resource before a DB lookup happens.

## Conventions

- **Tenant scoping:** the JWT encodes the caller's `userId`; every request additionally resolves the caller's active `Membership` rows server-side. Endpoints under `/churches/:churchId/...` verify the caller has a membership in that church before touching data — this is enforced by `PermissionGuard`, not trusted from the URL.
- **Pagination:** cursor-based — `?limit=25&cursor=<opaque>`. Response envelope: `{ data: [...], nextCursor: string | null }`.
- **Filtering/sorting:** `?filter[status]=active&sort=-createdAt`.
- **Errors:** `{ error: { code: string, message: string, details?: object } }` with matching HTTP status. Codes are stable strings (e.g. `VALIDATION_ERROR`, `FORBIDDEN`, `NOT_FOUND`, `RATE_LIMITED`, `CONFLICT`).
- **Idempotency:** all `POST` endpoints that create a resource accept an optional `Idempotency-Key` header.
- **Versioning:** breaking changes bump the URL prefix (`/v2`); additive changes ship in place.

## Auth (Phase 1 — implemented)

| Method | Path | Description |
|---|---|---|
| POST | `/auth/register` | Create user + first church (Church Admin onboarding) |
| POST | `/auth/login` | Email/password login → access + refresh token |
| POST | `/auth/refresh` | Rotate refresh token |
| POST | `/auth/logout` | Revoke refresh token |

**Not implemented:** OAuth (Google/Apple/Microsoft), MFA enrollment, password reset via email. Local email/password JWT auth only — see serveflow/README.md.

## Churches & Campuses (Phase 1 — implemented)

| Method | Path | Description |
|---|---|---|
| GET | `/churches/:churchId` | Church profile + branding + subscription |
| PATCH | `/churches/:churchId` | Update branding/settings (Church Admin) |
| GET | `/churches/:churchId/campuses` | List campuses |
| POST | `/churches/:churchId/campuses` | Create campus |
| GET | `/churches/:churchId/campuses/:campusId` | Campus detail |

## Ministries & Teams (Phase 2 — implemented)

| Method | Path | Description |
|---|---|---|
| GET | `/churches/:churchId/ministries` | List ministries |
| POST | `/churches/:churchId/ministries` | Create ministry (name, category, campusId?, description?) |
| GET | `/churches/:churchId/ministries/:ministryId` | Ministry detail |
| PATCH | `/churches/:churchId/ministries/:ministryId` | Update ministry |
| GET | `/churches/:churchId/ministries/:ministryId/teams` | List teams in a ministry |
| POST | `/churches/:churchId/ministries/:ministryId/teams` | Create team |
| POST | `/churches/:churchId/ministries/:ministryId/volunteers/:volunteerId` | Ties a volunteer to a ministry (Phase 4 — needed so the scheduler knows who's eligible for that ministry's roles) |

## Volunteers (Phase 2 — implemented)

| Method | Path | Description |
|---|---|---|
| GET | `/churches/:churchId/volunteers?status=` | List volunteers (filter by status) |
| POST | `/churches/:churchId/volunteers` | Invite volunteer (creates/reuses User + VolunteerProfile + VOLUNTEER membership) |
| GET | `/churches/:churchId/volunteers/:volunteerId` | Full profile incl. skills, certifications, training records |
| PATCH | `/churches/:churchId/volunteers/:volunteerId` | Update emergency contact / notes |
| PATCH | `/churches/:churchId/volunteers/:volunteerId/status` | Active / inactive / suspended |
| POST | `/churches/:churchId/volunteers/:volunteerId/skills` | Add/update skill + experience level (upserts the skill by name) |
| POST | `/churches/:churchId/volunteers/:volunteerId/certifications` | Add certification |
| POST | `/churches/:churchId/volunteers/:volunteerId/training` | Record training completion |
| POST | `/churches/:churchId/volunteers/:volunteerId/preferred-roles` | Add a preferred role name (Phase 4 — feeds the scheduler's `preferenceMatch` factor) |

**Not implemented:** a dedicated attendance-history or assignments-history read endpoint — attendance is queried per-service (see Attendance below) and assignments per-schedule-run (see AI Scheduling below), not yet rolled up per-volunteer.

## Availability (Phase 2 — implemented; recurrence added Phase 10)

| Method | Path | Description |
|---|---|---|
| GET | `/churches/:churchId/volunteers/:volunteerId/availability?from=&to=` | Availability for a date range |
| POST | `/churches/:churchId/volunteers/:volunteerId/availability` | Submit availability for a single date |
| POST | `/churches/:churchId/volunteers/:volunteerId/availability/recurring` | Submit recurring availability: `{ recurrenceRule, status, from, to, note? }` — expands the RRULE into individual rows across `[from, to]` (see Calendar section) |
| PATCH | `/churches/:churchId/volunteers/:volunteerId/availability/:availabilityId` | Update status/note on a record |

**Not implemented:** holiday-mode toggle (bulk "I'm away these dates" shortcut) — use recurring or repeated single-date submission instead.

## Services (Phase 3 — implemented; recurrence added Phase 10)

| Method | Path | Description |
|---|---|---|
| GET | `/churches/:churchId/services?from=&to=&type=` | List services |
| POST | `/churches/:churchId/services` | Create service (accepts an optional `recurrenceRule`) |
| GET | `/churches/:churchId/services/:serviceId` | Full service detail (timeline fields) |
| PATCH | `/churches/:churchId/services/:serviceId` | Update timeline/details |
| DELETE | `/churches/:churchId/services/:serviceId` | Cancel service |
| POST | `/churches/:churchId/services/:serviceId/generate-recurring` | `{ count }` (max 26) — materializes real Service rows for the next `count` occurrences of this service's `recurrenceRule`, each timeline field shifted by the same delta. Does **not** copy ServiceRoles or Tasks onto the new occurrences — a leader adds those per-occurrence. 400s if the service has no `recurrenceRule`. |
| GET | `/churches/:churchId/services/:serviceId/roles` | List required roles for the service |
| POST | `/churches/:churchId/services/:serviceId/roles` | Add a required ServiceRole (e.g. "Camera 2", min/max) |
| PATCH | `/churches/:churchId/services/:serviceId/roles/:roleId` | Update role requirements |
| POST | `/churches/:churchId/services/:serviceId/roles/:roleId/skills` | Add a required skill + min experience level to a role |

## Tasks (Phase 3 — implemented)

| Method | Path | Description |
|---|---|---|
| GET | `/churches/:churchId/services/:serviceId/tasks?phase=` | List tasks, optionally filtered by SETUP/SERVICE/DERIG |
| POST | `/churches/:churchId/services/:serviceId/tasks` | Create task (priority, estimated duration, `dependsOnTaskId`) |
| PATCH | `/churches/:churchId/services/:serviceId/tasks/:taskId` | Update status/assignee (auto-stamps `startedAt`/`completedAt`); broadcasts `task.updated` over the realtime gateway |
| POST | `/churches/:churchId/services/:serviceId/tasks/:taskId/photos` | Attach a completion photo URL |

Task dependency (`dependsOnTaskId`) is stored and returned but not enforced as
a hard block on status transitions — a task can be marked complete even if
its dependency isn't. This matches docs/05-user-flows.md §4's edge case note:
the system should flag the gap, not prevent a leader from proceeding.

## Checklists (Phase 3 — implemented)

| Method | Path | Description |
|---|---|---|
| GET | `/churches/:churchId/checklist-templates?kind=` | List templates |
| POST | `/churches/:churchId/checklist-templates` | Create template |
| GET | `/churches/:churchId/checklist-templates/:templateId/items` | List template items |
| POST | `/churches/:churchId/checklist-templates/:templateId/items` | Add an item (label, sortOrder, isRequired) |
| GET | `/churches/:churchId/services/:serviceId/checklist-instances` | List checklist instances attached to a service |
| POST | `/churches/:churchId/services/:serviceId/checklist-instances` | Instantiate a template for a service |
| PATCH | `/churches/:churchId/services/:serviceId/checklist-instances/:instanceId/items/:itemId` | Mark an item complete (note, photo URL, auto-stamped completedBy/completedAt) |

## AI Scheduling (Phase 4 — implemented; confirm/decline added Phase 8)

| Method | Path | Description |
|---|---|---|
| POST | `/churches/:churchId/services/:serviceId/schedule-runs` | Generate a schedule. **Runs synchronously** (see serveflow/README.md deviation #3) — the full result, including assignments, comes back in the response; there is no separate "poll for completion" step needed in this build. Broadcasts `coverage.changed` over the realtime gateway. |
| GET | `/churches/:churchId/services/:serviceId/schedule-runs/:runId` | Fetch a past run's status/coverage/summary |
| GET | `/churches/:churchId/services/:serviceId/schedule-runs/:runId/assignments` | Resulting assignments with scores |
| GET | `/churches/:churchId/assignments/:assignmentId/explain` | Structured reasoning + a plain-language sentence: "why was John assigned to Camera 2" |
| POST | `/churches/:churchId/assignments/:assignmentId/override` | Manually reassign; records `MANUAL_OVERRIDE` source. **Not yet implemented:** warning back to the leader if the override target fails a hard constraint (docs/04-ai-scheduling-algorithm.md §7) — the override currently always succeeds silently against hard constraints, trusting leader judgment without surfacing the conflict. |
| POST | `/churches/:churchId/assignments/:assignmentId/confirm` | Marks `confirmedAt`. |
| POST | `/churches/:churchId/assignments/:assignmentId/decline` | Marks `declinedAt`, then runs a bounded re-solve for just that role (excludes volunteers already placed elsewhere in the same schedule run and the volunteer who declined) and emails the replacement if one was found. Returns `{ declined: true, replacement: Assignment \| null }` — `null` means the role is now a coverage gap. |

**Known gap:** confirm/decline aren't scoped to "your own assignment" — any
church member with `service:read` can act on any assignment in their church.
`PermissionGuard` doesn't yet support row-level self-ownership checks. Worth
hardening before this is leader-and-volunteer-facing in production.

## Equipment (Phase 6 — implemented)

Reservations are a separate sub-resource from checkout/checkin: `POST
.../reservations` books a time window (optionally tied to a `serviceId`);
checkout/checkin act on a specific reservation and also flip the equipment's
`status` between `AVAILABLE` and `IN_USE`.

| Method | Path | Description |
|---|---|---|
| GET | `/churches/:churchId/equipment?category=&status=` | List inventory |
| POST | `/churches/:churchId/equipment` | Add equipment — auto-generates a QR token (`SF-xxxxxxxxxxxx`) |
| GET | `/churches/:churchId/equipment/:equipmentId` | Detail incl. maintenance/reservation/fault history |
| GET | `/churches/:churchId/equipment/:equipmentId/qrcode` | Renders the QR token to a scannable PNG data URL (via the `qrcode` package, on demand — not stored as an image) |
| PATCH | `/churches/:churchId/equipment/:equipmentId/status` | Manually set status (AVAILABLE/IN_USE/UNDER_MAINTENANCE/RETIRED) |
| PATCH | `/churches/:churchId/equipment/:equipmentId/battery` | Update battery level % |
| POST | `/churches/:churchId/equipment/:equipmentId/reservations` | Reserve a time window, optionally for a service |
| POST | `/churches/:churchId/equipment/:equipmentId/reservations/:reservationId/checkout` | Check out (sets equipment status to `IN_USE`) |
| POST | `/churches/:churchId/equipment/:equipmentId/reservations/:reservationId/checkin` | Check in (sets equipment status to `AVAILABLE`) |
| POST | `/churches/:churchId/equipment/:equipmentId/faults` | Report a fault — broadcasts `equipment.fault_reported` over the realtime gateway |
| PATCH | `/churches/:churchId/equipment/:equipmentId/faults/:faultId/resolve` | Mark a fault resolved |
| POST | `/churches/:churchId/equipment/:equipmentId/maintenance` | Log a maintenance record |

**Not implemented:** barcode-driven lookup (the `barcode` column exists but there's no scan-to-find endpoint), consumables/accessories stock-level tracking (would need a quantity field the current model doesn't have).

## Attendance & Check-in (Phase 7 — implemented)

| Method | Path | Description |
|---|---|---|
| GET | `/churches/:churchId/services/:serviceId/attendance` | Roster: every volunteer assigned in the latest completed schedule run, joined with their check-in status |
| POST | `/churches/:churchId/services/:serviceId/attendance/checkin` | Check in (`{ volunteerProfileId, method: QR_CODE\|MANUAL\|GPS, gpsLat?, gpsLng? }`) — idempotent per volunteer per service; re-checking in just refreshes the timestamp. Broadcasts `checkin.recorded` over the realtime gateway. Lateness is `checkedInAt > service.serviceStart` — a single church-wide notion of "late," not per-assignment expected-arrival time. |
| POST | `/churches/:churchId/reliability/recompute` | Recomputes every volunteer's `reliabilityScore` from real attendance/no-show/decline history. **Runs on-demand, not nightly** — see serveflow/README.md deviation #5. |

## Messaging (Phase 8 — implemented, ANNOUNCEMENT/TEAM_CHAT only)

| Method | Path | Description |
|---|---|---|
| GET | `/churches/:churchId/channels` | List channels visible to the caller — admins see all; everyone else sees church-wide channels (`ministryId` null) plus their own ministries' channels |
| POST | `/churches/:churchId/channels` | Create a channel (`type: ANNOUNCEMENT\|TEAM_CHAT`, optional `ministryId`, `name`) |
| GET | `/churches/:churchId/channels/:channelId/messages?before=` | Message history, paginated (50/page, `before` is an ISO timestamp cursor) |
| POST | `/churches/:churchId/channels/:channelId/messages` | Send message (`body`, optional `mentionUserIds`, `attachmentUrls`). Posting to an ANNOUNCEMENT channel with a `ministryId` emails every member of that ministry (see Notifications below). |
| POST | `/churches/:churchId/channels/messages/:messageId/read` | Mark read (upserts a read receipt) |

**Not implemented:** DIRECT (1:1) channels — the type exists in the schema
enum, but there's no participants join table to know who's in a DM (a gap in
the original Phase 0 schema design, not introduced by Phase 8). Mentions are
stored (`mentionUserIds`) but don't trigger a dedicated notification yet —
only channel-wide announcements do.

## Notifications (Phase 8 — implemented)

| Method | Path | Description |
|---|---|---|
| GET | `/churches/:churchId/notifications` | Caller's own notifications (always scoped to the caller — not admin-visible for other users) |
| PATCH | `/churches/:churchId/notifications/:notificationId/read` | Mark read |

Every notification is recorded regardless of delivery outcome — `sentAt`
stays null if the channel couldn't actually deliver it (e.g. no
`RESEND_API_KEY` configured, see serveflow/README.md deviation #6), so "we
tried to tell someone" and "it definitely arrived" stay distinguishable.

## Files

Not implemented. Original plan:

| Method | Path | Description |
|---|---|---|
| POST | `/churches/:churchId/files` | Upload (returns signed storage URL to PUT to) |
| GET | `/churches/:churchId/files?category=` | List files |
| DELETE | `/files/:id` | Delete (GDPR-aware) |

## Analytics (Phase 9 — implemented)

| Method | Path | Description |
|---|---|---|
| GET | `/churches/:churchId/analytics/coverage?from=&to=` | One row per service in range: `coveragePct` from its most recent completed schedule run, or `null` if none has been generated yet |
| GET | `/churches/:churchId/analytics/reliability` | Active volunteers bucketed by `reliabilityScore`: 0.0-0.5, 0.5-0.7, 0.7-0.85, 0.85-1.0 |
| GET | `/churches/:churchId/analytics/burnout-risk` | Volunteers whose trailing-8-week assignment count is ≥1.5x their ministry's average — the same signal the Phase 4 scheduler's `workloadBalance` factor uses, surfaced for leaders directly |
| GET | `/churches/:churchId/analytics/equipment-usage` | Reservation and fault counts per equipment category |

## AI Assistant (Phase 9 — implemented, 4 question types)

| Method | Path | Description |
|---|---|---|
| POST | `/churches/:churchId/assistant/query` | `{ question: string }` → `{ answer, matchedIntent, data }`. Answers four question types from a fixed, safe query-template library (never freeform SQL): **who hasn't served recently** (`"...weeks"` in the question sets the window, default 6), **who can replace `<name>`** (fuzzy name match, then finds active volunteers with matching-or-better skills), **which volunteers need training** (no completed `TrainingRecord`), and **predict coverage shortages** (runs the same hard-constraint candidate resolution the scheduler uses against every role on services in the next 4 weeks, flags any with fewer eligible candidates than `minRequired`). Anything else returns `matchedIntent: "UNKNOWN"` with a list of what it can answer. |

**Deviation:** intent classification is keyword/regex matching
(`IntentClassifierService`), not an LLM — no LLM API key configured in this
sandbox. See serveflow/README.md deviation #7.

## Calendar (Phase 10 — implemented)

| Method | Path | Description |
|---|---|---|
| GET | `/churches/:churchId/calendar.ics` | ICS export feed (RFC5545, via the `ics` package) — one `VEVENT` per service, one year back to one year forward, all timestamps UTC |

Month/week/agenda views are implemented in the web app (`apps/web/app/calendar`), reading from the existing `GET /churches/:churchId/services?from=&to=` endpoint — no dedicated calendar-view API was needed. See Availability and Services sections above for the recurring-availability and recurring-service endpoints that share the same RRULE-expansion machinery (`RecurrenceService`, `apps/api/src/modules/recurrence`).

## Realtime (WebSocket) (Phase 5 — implemented; more events added Phase 6-7)

Namespace: `/realtime` (local dev: `ws://localhost:3001/realtime`). Client connects with the access token in the Socket.IO `auth` payload, then sends a `join` message with `{ churchId }` — the server checks the caller actually has a Membership in that church before adding them to the `church:{id}` room (see `apps/api/src/modules/realtime/realtime.gateway.ts`); an unauthorized join silently returns `{ joined: false }` rather than erroring, so a probing client can't distinguish "wrong church" from "network hiccup."

**Implemented:** `task.updated` (Phase 5, on every task status change), `coverage.changed` (Phase 5, on schedule-run completion and on a decline re-solve), `equipment.fault_reported` (Phase 6, on fault report), `checkin.recorded` (Phase 7, on check-in).
**Not implemented:** `assignment.updated`, `message.new`, `alert.emergency` (no dedicated emergency-alert feature). Room scoping is `church:{id}` only — `service:{id}`/`campus:{id}` sub-rooms aren't implemented, since nothing yet benefits from finer-grained subscription than "everyone in this church."

No Redis pub/sub adapter is wired in (see serveflow/README.md deviation #4) — events only reach clients connected to the single running API process. Fine for this build's scale; horizontal scaling needs `@socket.io/redis-adapter`.

## Dashboard aggregation (Phase 5 — implemented as REST, not GraphQL)

| Method | Path | Description |
|---|---|---|
| GET | `/churches/:churchId/dashboard` | Coverage %, availability %, setup/de-rig task progress, missing-role coverage gaps, and AI recommendations for the nearest upcoming service, plus a list of upcoming services — all in one call. |

The original plan (a GraphQL `dashboardSummary` resolver) was not built — a single REST endpoint achieves the same "one round trip, several concerns joined server-side" goal without standing up a whole GraphQL server for one resolver. No mutations are exposed here or planned to be; all writes stay on REST so audit logging and permission checks stay in one place.

## Webhooks (stubs for deferred integrations)

Reserved paths, not yet active: `/webhooks/stripe`, `/webhooks/whatsapp`. Present now so the URL contract is stable when billing/WhatsApp are wired in.
