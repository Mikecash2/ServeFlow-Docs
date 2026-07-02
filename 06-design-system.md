# ServeFlow — Design System

Visual language: Linear's restraint, Notion's warmth, Stripe Dashboard's data density, Monday.com's color-coded status, Framer's motion polish. Built on Tailwind CSS + shadcn/ui so tokens map directly to implementation.

## 1. Color Tokens

```
--sf-bg:            #FFFFFF   (dark: #0A0A0B)
--sf-surface:       #F7F7F8   (dark: #131316)
--sf-surface-raised: #FFFFFF  (dark: #1C1C1F)   /* cards */
--sf-border:        #E5E5E8   (dark: #2A2A2E)
--sf-text-primary:  #101012   (dark: #F5F5F6)
--sf-text-secondary:#6B6B70   (dark: #9A9AA0)

--sf-brand-600:     #4F46E5   (indigo — primary actions, links)
--sf-brand-500:     #6366F1
--sf-brand-100:     #E0E1FC

--sf-success-500:   #16A34A   (coverage full, task complete)
--sf-warning-500:   #D97706   (coverage partial, fault: medium)
--sf-danger-500:    #DC2626   (coverage gap, fault: critical, emergency alert)
--sf-info-500:      #0284C7   (AI recommendations, informational)
```

Church branding (logo + one accent color) overrides `--sf-brand-*` per tenant at the CSS-variable level — never hardcoded per-component, so white-labeling is a token swap, not a rebuild.

## 2. Typography

- **Font:** Inter (system-ui fallback stack).
- **Scale:** `text-xs` (12px, metadata) · `text-sm` (14px, body/table) · `text-base` (16px, default body) · `text-lg` (18px, card titles) · `text-xl`/`text-2xl` (section headers) · `text-3xl` (page titles).
- **Weight:** 400 body, 500 emphasis, 600 headings — never bolder than 600 in-app (700+ reserved for marketing pages).

## 3. Spacing & Radius

- 4px base spacing unit (Tailwind default scale, used as-is: `p-2`, `p-4`, `p-6`, `gap-4`, etc.)
- Card radius: `rounded-2xl` (16px) for primary cards, `rounded-lg` (8px) for inline controls/badges.
- Shadows: soft, low-opacity — `shadow-sm` for resting cards, `shadow-md` on hover/focus, never harsh drop shadows.

## 4. Core Components (shadcn/ui base, ServeFlow-specific variants)

- **StatCard** — big number + label + trend arrow (coverage %, availability %, etc.)
- **ProgressRing** / **ProgressBar** — setup %, de-rig %, checklist completion
- **AssignmentCard** — volunteer avatar, role, confirm/decline state, "why?" affordance
- **CoverageBadge** — green/amber/red pill showing filled vs. required per role
- **TaskRow** — checkbox, priority dot, dependency indicator, photo attach
- **EquipmentTile** — QR thumbnail, status dot, battery indicator
- **Timeline** — horizontal service-day timeline (setup → soundcheck → doors → service → de-rig)
- **AlertBanner** — emergency/critical, persistent until dismissed by someone with permission
- **AIRecommendationCard** — distinct glass/tinted treatment (subtle `--sf-info-500` tint + sparkle icon) so AI-sourced suggestions are visually distinct from human-entered data
- **ChatBubble** / **MentionPill** — messaging module
- **DataTable** — sortable/filterable, used for volunteer lists, equipment inventory, analytics breakdowns

## 5. Glassmorphism Usage

Used sparingly and only for overlay/contextual surfaces: the AI Assistant panel, modals over the live day-of dashboard, and notification toasts — `backdrop-blur-md` with `bg-white/70` (`bg-black/50` dark). Never on primary content cards — those stay opaque for legibility and print/export fidelity.

## 6. Motion (Framer Motion)

- Page transitions: 150ms fade + 8px slide, respects `prefers-reduced-motion`.
- Card entrance (dashboard widgets on load): staggered 40ms per card, 200ms ease-out.
- Real-time updates (task completed, volunteer checked in): brief highlight pulse on the affected row, not a full re-render flash.
- AI schedule generation progress: animated fill on a progress bar per role as `assignment.updated` events arrive over WebSocket, not a generic spinner — the leader should see it working, role by role.

## 7. Dark Mode

Token-driven (see §1), not a separate stylesheet. Default follows system preference; user can override per-session. All status colors (success/warning/danger/info) are tuned separately for dark backgrounds to maintain WCAG AA contrast, not just alpha-blended.

## 8. Accessibility

WCAG AA minimum: 4.5:1 text contrast, all interactive elements keyboard-reachable with visible focus rings (`focus-visible:ring-2 ring-[--sf-brand-500]`), status conveyed by icon + text + color (never color alone — important for coverage badges and fault severity), form errors announced via `aria-live`.
