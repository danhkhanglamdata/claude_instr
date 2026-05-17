---
name: Architecture Decisions
description: Key architectural decisions made for Memoraize and the reasoning behind them
type: project
originSessionId: 90647889-4c65-44ff-87ba-cf191d93fb0e
---
## AD-001 — Feature-based folder structure (not layer-based)

Each feature owns its components, hooks, and local types. No cross-feature imports.

**Why:** Scales better for SaaS; features can be developed/deleted independently.
**How to apply:** New code goes in `src/features/{feature}/`. Shared-only code goes in `src/components/` or `src/hooks/`.

---

## AD-002 — TanStack Query for server state, Zustand for client state

React Query handles all API data (cache, background sync, pagination). Zustand handles auth tokens and ephemeral UI state.

**Why:** Avoids the useState+useEffect anti-pattern; clean separation between server and client concerns.
**How to apply:** Never fetch API data with useEffect. Never store server responses in Zustand.

---

## AD-003 — Presigned URL upload to Cloudflare R2

Upload flow: component → `mediaApi.presign()` → PUT to R2 presigned URL → `mediaApi.confirm()`. Server never handles file bytes.

**Why:** Offloads bandwidth from server; enables direct-to-CDN delivery.
**How to apply:** Media upload always uses 3-step presign→upload→confirm. Progress via XHR callback.

---

## AD-004 — Guest session without authentication

Guests get a random `session_id` stored in localStorage. No account required. `X-Session-ID` header sent on all guest requests.

**Why:** Friction-free guest UX is core to the product. Requiring login kills conversion.
**How to apply:** Guest identity tracked by `session_id` + localStorage keys `event_joined_{code}` and `guest_name_{code}`.

---

## AD-005 — MSW (Mock Service Worker) for frontend-only development

`VITE_USE_MOCK=true` (default) loads MSW worker; all API calls intercepted with realistic mock responses.

**Why:** Enables full frontend development with no backend. Shapes match real API contracts.
**How to apply:** All new API endpoints need a corresponding MSW handler in `src/services/mock/`.

---

## AD-006 — FeatureSlot pattern for plan gating

Plan-gated features wrapped in `<FeatureSlot feature="...">` — never check `plan_name` directly in components.

**Why:** Decouples business logic from rendering; single place to update gating rules.
**How to apply:** Before rendering any premium feature, check if `FeatureSlot` should wrap it.

---

## AD-007 — Token refresh queue in Axios interceptor

When a 401 fires, pending requests are queued while one refresh attempt runs. On success all queued requests retry; on failure auth is cleared.

**Why:** Prevents race condition where multiple parallel requests each trigger a refresh.
**How to apply:** Do not add retry logic in individual hooks — rely on the interceptor in `src/services/api/client.ts`.
