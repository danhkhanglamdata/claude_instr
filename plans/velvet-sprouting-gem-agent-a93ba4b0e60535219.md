# Plan: Phase 4 — Image Lazy Loading

## Task
Add native image loading attributes to 3 specific `<img>` tags across the codebase.

## Files & Changes

### 4.1 — EventCard.tsx
- **File:** `src/features/events/components/EventCard.tsx`
- **Line 71–76:** `<img>` inside `aspect-video` cover div
- **Change:** Add `loading="lazy"` attribute

### 4.2 — LandingPage.tsx
- **File:** `src/features/landing/LandingPage.tsx`
- **Line 139–144:** Hero `<img>` in the hero section
- **Change:** Add `fetchpriority="high"` and `loading="eager"` attributes

### 4.3 — EventDetailHeader.tsx
- **File:** `src/features/events/components/event-detail/EventDetailHeader.tsx`
- **Line 71–76:** 72×72 cover thumbnail `<img>`
- **Change:** Add `loading="lazy"` attribute

## Todo
- [ ] 4.1 Add `loading="lazy"` to EventCard.tsx img
- [ ] 4.2 Add `fetchpriority="high" loading="eager"` to LandingPage.tsx img
- [ ] 4.3 Add `loading="lazy"` to EventDetailHeader.tsx img
- [ ] Run `npm run build` to verify no errors

## Success Criteria
- All 3 attributes added without modifying any other code
- `npm run build` passes with 0 TypeScript errors
- No other changes made to these files
