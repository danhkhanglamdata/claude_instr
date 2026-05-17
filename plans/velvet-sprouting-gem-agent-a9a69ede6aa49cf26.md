# Phase 1 — Critical Foundation (Plan)

## Tasks

### 1.1 — MSW Default OFF
- **File:** `src/config/env.ts`
- **Change:** Line 2, `USE_MOCK: (import.meta as any).env.VITE_USE_MOCK !== 'false'` → `USE_MOCK: (import.meta as any).env.VITE_USE_MOCK === 'true'`
- **Meaning:** MSW disabled by default; only enabled when `VITE_USE_MOCK=true` is explicitly set.

### 1.2 — ErrorBoundary Component
- **File:** `src/components/shared/ErrorBoundary.tsx` (NEW)
- Class component with:
  - `getDerivedStateFromError` + `componentDidCatch`
  - Generic gray fallback UI (no branding)
  - Retry button → `window.location.href = '/'`
  - `console.error` in dev mode only
  - Full-viewport fixed overlay

### 1.3 — Wrap App in main.tsx
- **File:** `src/main.tsx`
- Wrap `<App />` inside `<ErrorBoundary>` around `QueryClientProvider`
- Before: `<QueryClientProvider><App /></QueryClientProvider>`
- After: `<ErrorBoundary><QueryClientProvider><App /></QueryClientProvider></ErrorBoundary>`

### 1.4 — Update .env.example
- **File:** `.env.example`
- Update comment for `VITE_USE_MOCK` to explain it's now opt-in, default `false`
- Keep `VITE_USE_MOCK=false` as default

## Execution Order
1. `src/config/env.ts` (line 2)
2. `src/components/shared/ErrorBoundary.tsx` (new file)
3. `src/main.tsx` (wrap)
4. `.env.example` (comment + default value)
5. Run typecheck

## Verification
- Read each file before modifying
- Match changes exactly as specified
- Run `tsc --noEmit` or equivalent after all changes