# Phase 5 Micro-interactions — Implementation Plan

## Tasks

- [ ] 5.1 Install canvas-confetti (`npm install canvas-confetti`)
- [ ] 5.2 Create `src/hooks/useConfetti.ts`
- [ ] 5.3 Integrate confetti in `QrOverlay.tsx` (fire once on mount, 600ms delay)
- [ ] 5.4 Integrate confetti in `GuestUploadSheet.tsx` (fire when step === 3, 400ms delay)
- [ ] 5.5 Add `.gallery-glow` CSS class to `src/index.css`
- [ ] 5.6 Update `GuestGalleryView.tsx` motion div: scale 0.85→1, add gallery-glow class

## File paths (absolute)

1. `src/hooks/useConfetti.ts` — **NEW**
2. `src/features/events/components/live-slideshow/QrOverlay.tsx` — add useConfetti, useEffect, fire on mount
3. `src/features/events/pages/guest/components/GuestUploadSheet.tsx` — add useConfetti, fire on step 3
4. `src/index.css` — append `.gallery-glow` CSS
5. `src/features/events/pages/guest/components/GuestGalleryView.tsx` — update motion.div animation + glow class

## Execution order

1. `npm install canvas-confetti`
2. Write `src/hooks/useConfetti.ts`
3. Edit `QrOverlay.tsx`
4. Edit `GuestUploadSheet.tsx`
5. Edit `src/index.css`
6. Edit `GuestGalleryView.tsx`
7. Run `npm run typecheck` to verify