---
name: Features Built
description: Log of implemented features — update after each feature session
type: project
originSessionId: 90647889-4c65-44ff-87ba-cf191d93fb0e
---
## Phase 1 — Frontend MVP (in progress)

### Completed

| Feature | Files | Notes |
|---------|-------|-------|
| Landing page | `src/features/landing/LandingPage.tsx` | Hero, feature grid, FAQ accordion, CTA |
| Auth (Login/Register) | `src/features/auth/pages/` | Mocked; demo creds pre-filled |
| Host dashboard | `src/features/events/pages/host/Dashboard.tsx` | Stats, event grid, empty state |
| Event creation form | `src/features/events/pages/host/EventNew.tsx` | Type selector, cover, occasions, MobilePreview |
| Event detail / settings | `src/features/events/pages/host/EventDetail.tsx` | Tabs: overview/album/liveshow/settings |
| Event setup (occasions) | `src/features/events/pages/host/EventSetup.tsx` | Configure occasions + custom fields |
| Event moderation | `src/features/events/pages/host/EventModeration.tsx` | Approve/reject media submissions |
| Liveshow host control | `src/features/events/pages/host/EventLiveshow.tsx` | Host-side liveshow controller |
| Guest upload interface | `src/features/events/pages/guest/EventPublic.tsx` | QR land → name → upload → gallery |
| Payment/pricing page | `src/features/payment/pages/Payment.tsx` | Plan comparison, mock payment flow |
| UI component library | `src/components/ui/` | Button, Input, Modal, Badge, DatePicker, ImageLightbox |
| Host layout shell | `src/components/layout/HostLayout.tsx` | Sidebar + header + user dropdown |
| LiveSlideshow component | `src/components/event/LiveSlideshow.tsx` | Auto-advance, floating BG, QR overlay, marquee |
| EventCard component | `src/components/event/EventCard.tsx` | Cover, status, media count, actions |
| TanStack Query hooks | `src/hooks/api/` | useAuth, useEvents, useMedia |
| API service layer | `src/services/api/` | client.ts (interceptors), auth/event/media APIs |
| MSW mock setup | `src/services/mock/` | browser.ts, events.ts, media.ts |
| Zustand stores | `src/store/index.ts` | useAuthStore (persisted), useEventStore |

### Not Yet Built

- Real backend integration (all APIs mocked)
- Error boundaries at route level
- Skeleton loading components (currently using Loader2 spinners)
- FeatureSlot component implementation
- Admin panel (out of scope for now)
- SSE-based realtime media delivery for liveshow
- Automated tests (unit + E2E)
