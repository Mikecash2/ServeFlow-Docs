# ServeFlow — Key User Flows

## 1. Church Onboarding (Church Admin)

1. Sign up → create Church (name, timezone, first campus) → `POST /auth/register`.
2. Wizard: upload logo/colors → set service-time templates → invite first Ministry Leaders by email.
3. Each invite creates a `Membership` in `PENDING`-equivalent state (isActive true, but user record created lazily on accept) and sends an email (Resend) with a signed invite link.
4. Church Admin lands on Dashboard — empty states guide next actions: "Add your first ministry," "Add volunteers," "Create your first service."

**Edge cases:** invite email bounces (surface in UI, allow resend); Church Admin invites an email already registered at another church (create a new Membership under the new church rather than erroring — one User can belong to multiple churches).

## 2. Weekly Scheduling Cycle (Ministry Leader + AI)

1. Recurring service instance auto-generates from its `recurrenceRule` (e.g. next Sunday) 6 weeks out, with `ServiceRole` requirements copied from the template.
2. Deadline reminder (configurable, default Tuesday) pushes volunteers to submit `Availability` for that date if they haven't.
3. Wednesday: Ministry Leader clicks "Generate Schedule" → `POST /services/:id/schedule-runs`.
4. Job runs async; leader sees a progress indicator over WebSocket (`assignment.updated` stream as roles get filled).
5. Result: assignments per `ServiceRole`, each with a score and stored reasoning. Leader reviews; for any assignment, clicking "Why?" calls `GET /assignments/:id/explain` and shows the factor breakdown in plain language.
6. Leader can drag-drop to override — `POST /assignments/:id/override`; system re-checks that the swap doesn't violate a hard constraint (e.g. required certification) and warns if it does, but allows the leader to confirm anyway (leader authority overrides AI, always, with the override logged).
7. Publish → notifications go out to assigned volunteers (email now; push/SMS/WhatsApp once wired) asking them to confirm or decline.
8. A decline triggers automatic re-solve for just that role, notifying the leader of the replacement.

**Edge cases:** a role has zero eligible volunteers (AI flags "coverage gap" rather than silently leaving it blank, and surfaces on the Dashboard "Missing volunteers" widget); a volunteer is assigned to two overlapping services (hard constraint — engine rejects this combination even if score would otherwise be high).

## 3. Volunteer Weekly Experience

1. Volunteer gets an availability-deadline reminder → opens app → sets status for upcoming dates (single tap for common cases, or defines a recurring pattern once, e.g. "unavailable every 2nd Sunday").
2. Gets notified of an assignment → confirms or declines in one tap; declining prompts an optional reason (used to refine future scheduling, e.g. repeated declines for early setup times feeds into workload/fatigue modeling).
3. Day-of: receives a reminder at T-minus configurable interval, checks in via QR code at the venue (`POST /services/:id/checkin`), sees their task list for the day, marks tasks complete with photo evidence where required by the checklist.
4. Views personal history: past services, reliability score trend, training still needed for roles they want.

## 4. Day-Of Setup → Service → De-rig

1. Setup phase opens at `setupStart`; assigned volunteers see their `Task` list filtered to `phase = SETUP`, ordered by dependency (e.g. "Power" before "Audio" before "Soundcheck").
2. Team Leader watches the Live Dashboard: real-time setup % (tasks completed / total), who's arrived vs. late, equipment checked out.
3. Equipment issues: volunteer reports a fault mid-setup (`POST /equipment/:id/faults`) → severity `HIGH`/`CRITICAL` triggers an immediate alert to the Team Leader and Ministry Leader over WebSocket, distinct from routine notifications.
4. Service runs; at `serviceEnd`, de-rig tasks (`phase = DERIG`) unlock, again dependency-ordered (e.g. "Streaming stopped" before "Cable teardown").
5. Shutdown checklist must be 100% complete before the service instance is marked `closed`; equipment auto-flags for check-in if it was checked out and not yet checked in.

**Edge cases:** a de-rig task depends on a setup task that was never marked complete (system still allows proceeding but flags the gap in the post-service summary); volunteer checks in from a GPS location far from the venue (flagged, not blocked — leader judgment call).

## 5. AI Assistant Query Flow

1. User types a natural-language question anywhere in the app (global assistant panel), e.g. "Who hasn't served in the last 6 weeks?"
2. Request hits `POST /churches/:churchId/assistant/query`. The service classifies intent, maps it to one or more parameterized queries against Postgres (never freeform SQL generation against production data — a fixed library of safe, parameterized query templates the model selects from and fills in arguments for).
3. Response includes the natural-language answer plus the underlying query/result set, so the leader can drill in ("show me the list") without re-asking.
4. Every assistant query and the templates it invoked are logged (same audit trail as any read, lighter-weight than write audit logging) for quality review and abuse monitoring.

**Edge cases:** ambiguous question ("who's free next week?" — free for what role, which campus?) → assistant asks one clarifying question rather than guessing; question requires data outside caller's RBAC scope → assistant answers only within what the caller is permitted to see, silently scoped, never revealing "there's more but you can't see it."
