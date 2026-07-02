# ServeFlow — Product Requirements Document

**Version:** 0.1 (Foundation Phase)
**Status:** Draft for engineering kickoff
**Owner:** Product/Engineering

## 1. Vision

ServeFlow is a multi-tenant SaaS platform that runs the operational side of church volunteer teams: who is serving, what needs to be set up and torn down, what equipment exists, and whether the church has enough trained people to cover its services. The wedge is the AI scheduling engine — every other module (volunteers, services, tasks, equipment, availability) exists to feed that engine good data and to act on its output.

**Tagline:** "The intelligent volunteer management platform for churches."

**Design targets:** thousands of churches, multi-campus, multi-timezone, tens of thousands of volunteers, sub-second dashboard loads, 99.9% uptime for the core scheduling path.

## 2. Problem Statement

Church production/volunteer teams today run on spreadsheets, WhatsApp groups, and a signup sheet in the lobby. This produces four recurring failures: nobody knows if a service is fully staffed until Sunday morning, the same 20% of volunteers get burned out because scheduling isn't workload-aware, equipment goes missing or breaks because there's no chain of custody, and leaders spend hours each week manually building rosters instead of pastoring people.

## 3. Users and Roles (RBAC)

| Role | Scope | Representative permissions |
|---|---|---|
| System Owner | Entire platform | Manage all tenants, billing, feature flags, impersonation for support |
| Platform Admin | Entire platform | Support tooling, tenant health, no billing changes |
| Church Admin | One church, all campuses | Manage campuses, ministries, subscription, all volunteers/services |
| Campus Admin | One campus | Manage ministries/services/volunteers within their campus only |
| Ministry Leader | One ministry, one or more campuses | Manage team roster, approve availability, build schedules for their ministry |
| Team Leader | One team within a ministry | Assign tasks day-of, mark attendance, escalate issues |
| Volunteer | Self | Submit availability, view assignments, check in, message team |
| Guest | Read-only, scoped | View public service info, no PII access |

Permissions are modeled as `(role, resource, action, scope)` tuples so a Ministry Leader in Media cannot see Security ministry rosters, and a Campus Admin at Campus A cannot edit Campus B. Every permission check is enforced server-side; the frontend only uses role data to hide UI, never to gate access.

## 4. Core Modules (scope for v1 GA)

1. **Dashboard** — coverage %, availability %, setup/de-rig progress, equipment alerts, AI recommendations, quick actions.
2. **Church & Campus Management** — multi-campus, branding, timezone, service-time templates, subscription plan.
3. **Ministry Management** — Media, Production, Worship, Hospitality, Children, Security, Ushering, Prayer, Cleaning, plus custom ministries with their own leaders/teams/schedules.
4. **Volunteer Management** — full profile, skills/certifications/training, availability, reliability score, attendance history, status (active/inactive/suspended).
5. **Service Management** — recurring and one-off services (Sunday, Wednesday, prayer meeting, conference, wedding, funeral, special event) with a full timeline (setup start → soundcheck → doors → start → end → de-rig).
6. **Availability Module** — available / unavailable / late / leave-early / maybe, recurring availability, holiday mode, deadline reminders.
7. **AI Scheduling Engine** — generates and explains rosters; see 04-ai-scheduling-algorithm.md.
8. **Task Management** — setup/service/de-rig tasks with priority, duration, dependencies, checklists, photo evidence.
9. **Equipment Management** — inventory, QR/barcode, maintenance/warranty history, check-in/check-out, fault reporting.
10. **Checklists** — leader-authored templates for setup/service/emergency/shutdown/de-rig.
11. **Live Day-Of Dashboard** — realtime arrivals, task completion, equipment faults, emergency alerts.
12. **Attendance** — QR check-in, manual check-in, late-arrival tracking, history.
13. **Messaging** — announcements, team chat, DMs, mentions, read receipts (push/email in v1; SMS/WhatsApp deferred — see roadmap).
14. **File Management** — training guides, manuals, policies, media.
15. **Analytics** — engagement, reliability, burnout risk, setup/de-rig duration trends, equipment usage.
16. **AI Assistant** — natural-language interface over the same data the scheduling engine uses.
17. **Calendar** — month/week/day/agenda views, ICS export (Google/Outlook/Apple sync deferred to a later phase — see roadmap).

Mobile apps (iOS/Android) and payment/notification integrations (Stripe, FCM, WhatsApp) are in-scope for the product but **deferred** past the foundation phase per the agreed build order — the backend is designed so these are additive, not architectural changes (see 02-architecture.md §8).

## 5. Non-Functional Requirements

- **Multi-tenancy:** hard data isolation between churches (row-level security by `church_id`), no cross-tenant queries possible even under application bugs.
- **Security:** RBAC everywhere, audit log on every write to sensitive resources, MFA available for admin roles, encrypted at rest and in transit, OWASP Top 10 mitigations, GDPR-ready data export/delete.
- **Performance:** dashboard first paint < 1.5s on cached data; schedule generation for a 50-volunteer service < 5s.
- **Availability:** 99.9% for read paths, graceful degradation of realtime features (poll fallback if WebSocket drops).
- **Accessibility:** WCAG AA across the web app.
- **Auditability:** every AI-generated assignment stores the scoring inputs that produced it, so "why was John assigned to Camera 2" is answerable from data, not re-computed guesswork.

## 6. Success Metrics

Coverage rate (% of required roles filled per service), time-to-schedule (leader hours spent per week building rosters), volunteer burnout rate (volunteers exceeding fatigue threshold), equipment fault MTTR, week-4 and week-12 retention of churches after signup.

## 7. Out of Scope for Foundation Phase

Stripe billing execution, FCM push delivery, WhatsApp/SMS integration, native iOS/Android apps, Google/Outlook/Apple calendar two-way sync. These are designed for (interfaces exist) but not implemented until core web app + scheduling engine are solid — see 08-roadmap.md.
