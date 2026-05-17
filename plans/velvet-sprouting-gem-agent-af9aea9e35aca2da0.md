# Phase 2: Route Lazy Loading — Implementation Plan

## Tasks

### 2.1 — App.tsx Lazy Loading
**File:** `src/app/App.tsx`

- Convert 8 page imports to `React.lazy()`:
  - `DashboardPage`, `EventDetailPage`, `EventNewPage`, `EventSetupPage`, `EventModerationPage`, `EventLiveshowPage`, `PaymentPage`, `BlogPage`
- Keep these static (no lazy): `Landing`, `LoginPage`, `RegisterPage`, `EventPublicPage`, `ProtectedRoute`
- Add inline `PageSkeletonHost` and `PageSkeletonPublic` fallback components
- Wrap each lazy route in `<Suspense>` OUTSIDE `<ProtectedRoute>`:
  ```tsx
  <Route path="/dashboard" element={
    <Suspense fallback={<PageSkeletonHost />}>
      <ProtectedRoute>
        <DashboardPage />
      </ProtectedRoute>
    </Suspense>
  } />
  ```

### 2.2 — vite.config.ts Vendor Chunking
**File:** `vite.config.ts`

- Import `visualizer` from `rollup-plugin-visualizer` (after install in 2.3)
- Add `manualChunks` config with 5 vendor bundles

### 2.3 — Install visualizer
**Command:** `npm install --save-dev rollup-plugin-visualizer`

## Verification
- `npm run lint` (tsc --noEmit) passes
- All imports resolve, no runtime crashes expected

## Unresolved Questions
- PageSkeletonPublic: used for public lazy routes (PaymentPage, BlogPage) — is this acceptable or should they use a different skeleton?