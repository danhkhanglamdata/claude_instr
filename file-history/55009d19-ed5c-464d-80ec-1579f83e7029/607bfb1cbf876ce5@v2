---
name: Memoraize Project Context
description: Core project identity, stack, scope, and current phase — read at session start
type: project
originSessionId: 90647889-4c65-44ff-87ba-cf191d93fb0e
---
**Memoraize** — QR-based event media sharing platform. Hosts create events with QR codes; guests scan QR and upload photos/video/text without accounts. Media displays on a realtime liveshow screen.

**Why:** Vietnamese event culture (weddings, yearbooks, birthdays, conferences) needs a simple, beautiful shared memory tool.

**How to apply:** Frame all implementation decisions around this core UX — simplicity for guests, control for hosts.

---

## Current Phase

Phase 1 — Frontend MVP (in progress, ~70% complete)
- All APIs mocked via MSW (Mock Service Worker)
- No real backend yet
- Focus: Host dashboard + Guest upload UI (Admin → later)

## Stack

| Layer | Tech |
|-------|------|
| Framework | React 19 + TypeScript + Vite |
| Routing | React Router v7 |
| Server state | TanStack Query v5 |
| Client state | Zustand 5 (persisted via localStorage) |
| Styling | Tailwind CSS v4 + custom design tokens |
| Animations | Motion (Framer Motion v12) |
| HTTP | Axios + MSW (mock) |
| Icons | Lucide React |
| Notifications | react-hot-toast |
| Media storage | Cloudflare R2 (presigned URL flow — not yet real) |
| Package manager | npm |

## User Roles (in scope now)

- **Host**: Creates/manages events, uploads cover, configures occasions, moderates media, runs liveshow
- **Guest**: Scans QR → enters name → uploads photo/video/text → views gallery (no account needed)
- **Admin**: Out of scope for now

## Subscription Tiers

| Plan | Price | Key Limits |
|------|-------|-----------|
| Free | 0 | 1 occasion, 2GB, no anonymous, no export |
| Event | 199k VND/event | 5 occasions, 10GB, anonymous allowed, zip export |
| Business | 799k VND/month | Unlimited occasions, 50GB, all features |

## Key Source Paths

```
src/
  app/App.tsx              # BrowserRouter + route definitions
  features/
    auth/pages/            # Login, Register
    events/pages/host/     # Dashboard, EventNew, EventDetail, EventSetup, EventModeration, EventLiveshow
    events/pages/guest/    # EventPublic (guest upload)
    events/components/     # EventCard, LiveSlideshow, MobilePreview, CreateEventModal
    payment/pages/         # Payment (plan upgrade)
    landing/               # LandingPage
  components/ui/           # Button, Input, Modal, Badge, DatePicker, ImageLightbox
  components/layout/       # HostLayout
  hooks/api/               # useAuth, useEvents, useMedia
  services/api/            # client.ts, auth.api.ts, event.api.ts, media.api.ts
  services/mock/           # MSW handlers + mock data
  store/index.ts           # Zustand: useAuthStore, useEventStore
  types/index.ts           # All domain interfaces
  utils/index.ts           # cn(), formatDate(), formatTime()
  config/env.ts            # ENV.USE_MOCK, ENV.API_BASE_URL
```

## Design System Quick Ref

- Primary: #F97316 (orange) / brand: #FF8F4C
- Small orange text: #C25220 (WCAG AA)
- Fonts: "Be Vietnam Pro" (body), "Playfair Display" (headings)
- Button radius: 999px (pill, always)
- Card radius: 16px | Input height: 50px | Touch target: 44px min
- Breakpoints: 375px (mobile), 1280px (desktop)
- Docs: `./project_in4/BRAND_SYSTEM.md` (authoritative)
