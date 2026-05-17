# Phase 4 Implementation Plan — Memoraize Frontend

**Goal:** Fix Phase 4 readiness gaps (Host & Guest, NO Admin Panel)
**Bundle target:** Initial <200KB (from current 862KB) | **Accessibility:** WCAG AA

---

## Context

Scouting revealed critical gaps:
- Bundle: **862.91 KB** (way over target 200KB)
- MSW mock defaults ON → production risk
- No ErrorBoundary → full app crash on errors
- Input label not associated → WCAG fail
- Color contrast: `orange-500` on white = 2.9:1 (fails AA)
- Images missing `loading="lazy"` (EventCard, Landing, Header)
- Confetti library not installed, gallery glow not implemented

**Dependency order:** Phase 1 → 2 → 3 → 4 → 5

---

## PHASE 1: Critical Foundation

### 1.1 — MSW Default OFF
**File:** `src/config/env.ts` (line 2)

**Current:**
```ts
USE_MOCK: (import.meta as any).env.VITE_USE_MOCK !== 'false',
```
Logic: `undefined !== 'false'` = `true` → MSW ON by default

**Change to:**
```ts
USE_MOCK: (import.meta as any).env.VITE_USE_MOCK === 'true',
```
Logic: `undefined === 'true'` = `false` → MSW OFF by default

**Behavior:** When `USE_MOCK=false`, `prepare()` returns resolved Promise immediately (skip MSW init). App calls real API at `VITE_API_BASE_URL`.

**Developer note:** Add to `.env.local` (gitignored): `VITE_USE_MOCK=true` for local dev with mocks.

### 1.2 — ErrorBoundary Component
**New file:** `src/components/shared/ErrorBoundary.tsx`

Class component required (functional components cannot implement `getDerivedStateFromError`).

```tsx
import React, { Component, ReactNode } from 'react';

interface Props { children: ReactNode; }
interface State { hasError: boolean; error: Error | null; }

class ErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo): void {
    if (import.meta.env.DEV) {
      console.error('[ErrorBoundary] Uncaught error:', error, errorInfo);
    }
  }

  handleRetry = () => {
    this.setState({ hasError: false, error: null });
    window.location.href = '/';
  };

  render() {
    if (this.state.hasError) {
      return (
        <div style={{
          position: 'fixed', inset: 0,
          backgroundColor: '#F5F5F5',
          display: 'flex', alignItems: 'center', justifyContent: 'center', zIndex: 9999,
        }}>
          <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', textAlign: 'center', padding: '48px 32px', maxWidth: '400px' }}>
            {/* Error icon */}
            <svg width="64" height="64" viewBox="0 0 24 24" fill="none" style={{ marginBottom: '24px', color: '#9CA3AF' }}>
              <path d="M12 22C17.5228 22 22 17.5228 22 12C22 6.47715 17.5228 2 12 2C6.47715 2 2 6.47715 2 12C2 17.5228 6.47715 22 12 22Z" stroke="currentColor" strokeWidth="2"/>
              <path d="M15 9L9 15M9 9L15 15" stroke="currentColor" strokeWidth="2" strokeLinecap="round"/>
            </svg>
            <h2 style={{ fontSize: '20px', fontWeight: 700, color: '#374151', marginBottom: '8px' }}>Đã xảy ra lỗi</h2>
            <p style={{ fontSize: '15px', color: '#6B7280', marginBottom: '32px', lineHeight: '1.5' }}>Đã xảy ra lỗi không mong muốn. Vui lòng thử lại.</p>
            <button onClick={this.handleRetry} style={{
              backgroundColor: '#2563EB', color: '#FFFFFF', padding: '12px 32px',
              borderRadius: '8px', border: 'none', fontSize: '15px', fontWeight: 600,
              cursor: 'pointer', transition: 'background-color 0.2s',
            }}>Thử lại</button>
          </div>
        </div>
      );
    }
    return this.props.children;
  }
}
export default ErrorBoundary;
```

**Design decisions:**
- Generic gray fallback (user chose this over branded)
- `handleRetry` reloads full page via `window.location.href = '/'`
- Inline styles — avoids Tailwind dependency (Tailwind itself might be broken if error originated in global styles)

### 1.3 — Wrap App in ErrorBoundary
**File:** `src/main.tsx` (lines 25-33)

**Current:**
```tsx
prepare().then(() => {
  createRoot(document.getElementById('root')!).render(
    <StrictMode>
      <QueryClientProvider client={queryClient}>
        <App />
      </QueryClientProvider>
    </StrictMode>,
  );
});
```

**Change to:**
```tsx
prepare().then(() => {
  createRoot(document.getElementById('root')!).render(
    <StrictMode>
      <ErrorBoundary>
        <QueryClientProvider client={queryClient}>
          <App />
        </QueryClientProvider>
      </ErrorBoundary>
    </StrictMode>,
  );
});
```

### 1.4 — Update .env.example
**Current:**
```
VITE_USE_MOCK=true
```

**Change to:**
```
# MSW Mock Mode (default: false — use real API)
# Set to "true" to enable MSW mock interceptor for UI development
VITE_USE_MOCK=false
VITE_API_BASE_URL=http://localhost:3000
```

---

## PHASE 2: Route Lazy Loading

### 2.1 — App.tsx Lazy Loading Design

**All 15 pages — current are static imports (lines 4-15):**
```
Landing, Login, Register, Dashboard, EventDetail, EventNew,
EventSetup, EventModeration, EventLiveshow, EventPublic,
Payment, Blog
```

**Strategy: Lazy ALL except:**
- Landing (LCP, keep static)
- LoginPage, RegisterPage (tiny, render immediately)
- ProtectedRoute (tiny inline component)

**Refactor App.tsx:**

```tsx
import React, { Suspense, lazy } from 'react';
import { BrowserRouter as Router, Routes, Route, Navigate } from 'react-router-dom';
import { Toaster } from 'react-hot-toast';
import { useAuthStore } from '../store';

// Static imports (kept for performance)
import Landing from '../features/landing/LandingPage';
import LoginPage from '../features/auth/pages/LoginPage';
import RegisterPage from '../features/auth/pages/RegisterPage';
import EventPublicPage from '../features/events/pages/guest/EventPublicPage';

// Lazy imports (heavy pages)
const DashboardPage      = lazy(() => import('../features/events/pages/host/DashboardPage'));
const EventDetailPage    = lazy(() => import('../features/events/pages/host/EventDetailPage'));
const EventNewPage       = lazy(() => import('../features/events/pages/host/EventNewPage'));
const EventSetupPage     = lazy(() => import('../features/events/pages/host/EventSetupPage'));
const EventModerationPage = lazy(() => import('../features/events/pages/host/EventModerationPage'));
const EventLiveshowPage  = lazy(() => import('../features/events/pages/host/EventLiveshowPage'));
const PaymentPage        = lazy(() => import('../features/payment/pages/PaymentPage'));
const BlogPage           = lazy(() => import('../features/blog/pages/BlogPage'));

const ProtectedRoute = ({ children }: { children: React.ReactNode }) => {
  const isAuthenticated = useAuthStore(state => state.isAuthenticated);
  return isAuthenticated ? <>{children}</> : <Navigate to="/login" />;
};

// Skeleton fallback for Host pages
const PageSkeletonHost = () => (
  <div className="min-h-screen bg-cream-50 flex">
    <aside className="hidden md:flex flex-col w-[240px] shrink-0 bg-cream-100 border-r border-border-base sticky top-0 h-screen overflow-y-auto p-4">
      <div className="h-8 w-24 mb-6 skeleton" />
      {[1,2,3,4].map(i => <div key={i} className="h-9 w-full mb-2 rounded-[10px] skeleton" />)}
      <div className="mt-auto h-24 w-full rounded-xl skeleton" />
    </aside>
    <div className="flex-1 flex flex-col min-w-0">
      <main className="flex-1 p-4 md:p-8 max-w-7xl w-full mx-auto">
        <div className="h-6 w-1/3 mb-6 skeleton" />
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4 mb-6">
          {[1,2,3].map(i => <div key={i} className="h-40 rounded-card skeleton" />)}
        </div>
        <div className="space-y-2">
          {[1,2,3,4,5].map(i => <div key={i} className="h-12 skeleton" />)}
        </div>
      </main>
    </div>
  </div>
);

// Skeleton fallback for Public pages
const PageSkeletonPublic = () => (
  <div className="min-h-screen bg-cream-50 flex items-center justify-center p-4">
    <div className="w-full max-w-2xl space-y-4">
      <div className="h-10 w-2/3 mx-auto mb-8 skeleton" />
      <div className="h-64 rounded-card skeleton mb-6" />
      <div className="grid grid-cols-2 gap-4">
        {[1,2,3,4].map(i => <div key={i} className="h-32 rounded-card skeleton" />)}
      </div>
    </div>
  </div>
);
```

**Route wrapping pattern (use Suspense OUTSIDE ProtectedRoute):**
```tsx
<Route path="/dashboard" element={
  <Suspense fallback={<PageSkeletonHost />}>
    <ProtectedRoute>
      <DashboardPage />
    </ProtectedRoute>
  </Suspense>
} />
```

**NOT this pattern (causes nested Suspense issues):**
```tsx
<Route path="/dashboard" element={
  <ProtectedRoute>
    <Suspense fallback={<PageSkeletonHost />}>
      <DashboardPage />
    </Suspense>
  </ProtectedRoute>
} />
```

### 2.2 — vite.config.ts Vendor Chunking

**Current:** No `manualChunks` configured

**Add:**
```ts
build: {
  rollupOptions: {
    output: {
      manualChunks: {
        'vendor-react': ['react', 'react-dom'],
        'vendor-router': ['react-router-dom'],
        'vendor-query': ['@tanstack/react-query', '@tanstack/react-query-devtools'],
        'vendor-motion': ['motion'],
        'vendor-icons': ['lucide-react'],
      },
    },
  },
},
```

**Add visualizer plugin:**
```bash
npm install --save-dev rollup-plugin-visualizer
```

```ts
import { visualizer } from 'rollup-plugin-visualizer';
// Enable only when VISUALIZER=1 npm run build
...(process.env.VISUALIZER === '1' ? [visualizer({ open: true, gzipSize: true })] : []),
```

### 2.3 — Bundle Size Estimation

| Chunk | Est Size | Gzipped |
|-------|----------|---------|
| Initial (shell) | ~120-150 KB | ~40-50 KB |
| vendor-react | ~130 KB | ~45 KB |
| vendor-router | ~30 KB | ~12 KB |
| vendor-query | ~40 KB | ~15 KB |
| vendor-motion | ~80 KB | ~25 KB |
| vendor-icons | ~35 KB | ~12 KB |

**Target: Initial <200KB (from 862KB) — ~82-86% reduction**

---

## PHASE 3: Accessibility — WCAG AA

### 3.1 — Input.tsx Label-Input Association Fix
**File:** `src/components/ui/Input.tsx`

**Change:** Use React 18 `useId()` for auto-generated unique IDs

```tsx
// Add at top of component
const generatedId = React.useId();
const inputId = id ?? generatedId;  // explicit prop wins if provided

// Label: add htmlFor
<label htmlFor={inputId} className="text-sm font-medium text-warm-900 ml-1">

// Input: add id
<input id={inputId} .../>

// Error: add aria-describedby + role="alert"
aria-describedby={error ? `${inputId}-error` : undefined}
<p id={`${inputId}-error`} className="text-xs text-error ml-1" role="alert">
```

**Textarea:** Same pattern — auto-generated id + htmlFor

### 3.2 — Button.tsx Ghost + Secondary Contrast Fix
**File:** `src/components/ui/Button.tsx` (line 17-18)

**Change ghost:**
```tsx
ghost: 'bg-cream-100 text-warm-900 hover:bg-cream-200',
```
(From `text-warm-600` → `text-warm-900`: 4.2:1 → ~13.7:1)

**Change secondary:**
```tsx
secondary: 'bg-white text-orange-700 ring-2 ring-orange-500 hover:bg-orange-50',
```
(From `text-orange-500` → `text-orange-700`: 2.9:1 → ~5.9:1, passes AA)

### 3.3 — EventNewPage.tsx ARIA Audit

**Camera button (line ~202):**
```tsx
<button onClick={handleImageChange} aria-label="Tải ảnh lên" ...>
```

**Template buttons (line ~224):**
```tsx
<button aria-pressed={form.coverImage === url} aria-label={`Mẫu ảnh bìa ${idx + 1}`} ...>
```
Apply to all 5 template buttons.

**Privacy dropdown (line ~283):**
```tsx
<button
  id="privacy-dropdown-btn"
  aria-expanded={isPrivacyDropdownOpen}
  aria-haspopup="listbox"
  aria-controls="privacy-dropdown-list"
  ...
>
```
Dropdown menu (line ~295):
```tsx
<div id="privacy-dropdown-list" role="listbox" aria-labelledby="privacy-dropdown-btn" ...>
```
Options (line ~296, 306):
```tsx
<button role="option" aria-selected={form.isPublic === true} ...>
```

**Form field aria-labels (Date, Location, Description):**
```tsx
<input type="date" aria-label="Ngày tổ chức" ... />
<input type="text" aria-label="Địa điểm" ... />
<textarea aria-label="Mô tả sự kiện" ... />
```

---

## PHASE 4: Image Lazy Loading

### 4.1 — EventCard.tsx
**File:** `src/features/events/components/EventCard.tsx` (line ~71)

**Add:**
```tsx
<img
  src={...}
  alt={event.title}
  loading="lazy"
  referrerPolicy="no-referrer"
/>
```

### 4.2 — LandingPage.tsx
**File:** `src/features/landing/LandingPage.tsx` (line ~139)

**Hero image (LCP — above fold):**
```tsx
<img
  src={...}
  alt="Dashboard Mockup"
  fetchpriority="high"
  loading="eager"
  referrerPolicy="no-referrer"
/>
```
Note: Other images (brand logos, avatars) are external — no changes needed.

### 4.3 — EventDetailHeader.tsx
**File:** `src/features/events/components/event-detail/EventDetailHeader.tsx` (line ~71)

**Add:**
```tsx
<img src={...} loading="lazy" referrerPolicy="no-referrer" />
```

---

## PHASE 5: Micro-interactions

### 5.1 — Install canvas-confetti
```bash
npm install canvas-confetti
```
Runtime dependency (not devDependency) — browser-side animation.

### 5.2 — useConfetti Hook
**New file:** `src/hooks/useConfetti.ts`

```ts
import { useCallback, useRef } from 'react';
import confetti from 'canvas-confetti';

type ConfettiType = 'qr' | 'upload';

const PRESETS: Record<ConfettiType, { particleCount: number; spread: number; originY: number; colors: string[] }> = {
  qr: { particleCount: 80, spread: 70, originY: 0.6, colors: ['#FF6B35', '#FFD9A8', '#22C55E'] },
  upload: { particleCount: 60, spread: 60, originY: 0.7, colors: ['#FF6B35', '#DCFCE7', '#FFD9A8'] },
};

export function useConfetti() {
  const hasFiredRef = useRef<Record<ConfettiType, boolean>>({ qr: false, upload: false });

  const fireConfetti = useCallback((type: ConfettiType) => {
    if (hasFiredRef.current[type]) return;
    hasFiredRef.current[type] = true;

    const config = PRESETS[type];
    confetti({
      particleCount: config.particleCount,
      spread: config.spread,
      origin: { x: 0.5, y: config.originY },
      colors: config.colors,
      startVelocity: 30,
      gravity: 0.8,
      scalar: 1.0,
      drift: 0,
      ticks: 200,
    });
  }, []);

  return { fireConfetti };
}
```

### 5.3 — QrOverlay.tsx Confetti
**File:** `src/features/events/components/live-slideshow/QrOverlay.tsx`

**Add import:**
```tsx
import { useConfetti } from '../../../../hooks/useConfetti';
```

**Add in component:**
```tsx
const { fireConfetti } = useConfetti();
const hasFiredRef = useRef(false);

React.useEffect(() => {
  if (hasFiredRef.current) return;
  hasFiredRef.current = true;
  const t = setTimeout(() => fireConfetti('qr'), 600); // wait for QR animation
  return () => clearTimeout(t);
}, [fireConfetti]);
```

### 5.4 — GuestUploadSheet Confetti
**File:** `src/features/events/pages/guest/components/GuestUploadSheet.tsx`

**Add import:**
```tsx
import { useConfetti } from '../../../../../hooks/useConfetti';
```

**Add in component:**
```tsx
const { fireConfetti } = useConfetti();
const hasFiredSuccessRef = useRef(false);

React.useEffect(() => {
  if (step !== 3) return;
  if (hasFiredSuccessRef.current) return;
  hasFiredSuccessRef.current = true;
  const t = setTimeout(() => fireConfetti('upload'), 400); // sync with check icon spring
  return () => clearTimeout(t);
}, [step, fireConfetti]);
```

### 5.5 — Gallery Glow Effect
**File:** `src/index.css`

**Add:**
```css
/* Gallery item glow — orange brand accent on hover */
.gallery-glow {
  box-shadow: 0 0 0 3px rgba(255, 107, 53, 0.35), 0 0 16px 2px rgba(255, 107, 53, 0.18);
  transition: box-shadow 200ms ease;
}
.gallery-glow:hover {
  box-shadow: 0 0 0 3px rgba(255, 107, 53, 0.5), 0 0 20px 4px rgba(255, 107, 53, 0.25);
}
```

**File:** `src/features/guest/components/GuestGalleryView.tsx` (line ~130)

**Add to motion.div className:**
```tsx
className="relative aspect-square overflow-hidden cursor-zoom-in group gallery-glow"
```

### 5.6 — Apply media-enter Animation
**File:** `GuestGalleryView.tsx` (line ~130)

**Current:**
```tsx
initial={{ opacity: 0 }}
whileInView={{ opacity: 1 }}
```

**Change to use media-enter keyframe + scale:**
```tsx
initial={{ opacity: 0, scale: 0.85 }}
whileInView={{ opacity: 1, scale: 1 }}
viewport={{ once: true }}
transition={{ duration: 0.35, ease: 'ease-out' }}
```

The `media-enter` keyframe already exists in index.css (line 81):
```css
@keyframes media-enter { from { opacity: 0; transform: scale(0.85); } to { opacity: 1; transform: scale(1); } }
.animate-media-enter { animation: media-enter 350ms ease-out; }
```

---

## File Changes Summary

| Phase | File | Type |
|-------|------|------|
| 1 | `src/config/env.ts` | Modify |
| 1 | `src/components/shared/ErrorBoundary.tsx` | **NEW** |
| 1 | `src/main.tsx` | Modify |
| 2 | `src/app/App.tsx` | Modify |
| 2 | `vite.config.ts` | Modify |
| 3 | `src/components/ui/Input.tsx` | Modify |
| 3 | `src/components/ui/Button.tsx` | Modify |
| 3 | `src/features/events/pages/host/EventNewPage.tsx` | Modify |
| 4 | `src/features/events/components/EventCard.tsx` | Modify |
| 4 | `src/features/landing/LandingPage.tsx` | Modify |
| 4 | `src/features/events/components/event-detail/EventDetailHeader.tsx` | Modify |
| 5 | `package.json` | Modify |
| 5 | `src/hooks/useConfetti.ts` | **NEW** |
| 5 | `src/index.css` | Modify |
| 5 | `src/features/events/components/live-slideshow/QrOverlay.tsx` | Modify |
| 5 | `src/features/guest/components/GuestUploadSheet.tsx` | Modify |
| 5 | `src/features/guest/components/GuestGalleryView.tsx` | Modify |

## Status: ✅ ALL PHASES IMPLEMENTED

All 5 phases verified as complete by verification agent:
- Phase 1: MSW OFF, ErrorBoundary, main.tsx wrapper, .env.example ✅
- Phase 2: App.tsx lazy loading, vite.config.ts chunks, visualizer ✅
- Phase 3: Input.tsx labels, Button.tsx contrast, EventNewPage ARIA ✅
- Phase 4: EventCard/Landing/Header lazy loading ✅
- Phase 5: canvas-confetti, useConfetti hook, gallery glow ✅

**Total: 17 files (2 new, 15 modified)**

---

## Verification Checklist

| Phase | Check |
|-------|-------|
| 1 | No MSW in console on fresh load; ErrorBoundary catches route errors |
| 2 | DevTools Network shows route chunks; initial bundle <400KB |
| 3 | Input label click focuses input; Lighthouse accessibility ≥90 |
| 4 | Images load on scroll; Lighthouse performance improves ≥5 |
| 5 | QR confetti fires; upload confetti fires; gallery orange glow on hover |

---

## Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| Route lazy loading breaks navigation | Suspense fallback ensures pages still render |
| MSW default off breaks local dev | Document `VITE_USE_MOCK=true` for local dev |
| canvas-confetti bundle bloat | Only `confetti()` function used; Vite tree-shakes |
| Image lazy hurts LCP | Hero uses `fetchpriority="high"` + `loading="eager"` |
| ErrorBoundary hides dev bugs | Console.error in dev mode only |

---

## Decisions

- **Pre-load Dashboard:** NO — lazy load only, simpler
- **Login/Register static:** YES — keep static (tiny, render immediately)
- **EventPublicPage skeleton:** NO — use existing PublicSkeleton

---

## Unresolved Questions

1. ~~Pre-load DashboardPage~~ → decided: NO
2. ~~Login/Register static~~ → decided: YES
3. ~~EventPublicPage skeleton~~ → decided: NO, use PublicSkeleton