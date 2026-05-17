# Phase 3 Plan — Accessibility WCAG AA (Frontend)

## Files to Modify

| File | Ownership | Changes |
|------|-----------|---------|
| `src/components/ui/Input.tsx` | Phase 3 | Label-input association, generated IDs, ARIA |
| `src/components/ui/Button.tsx` | Phase 3 | Contrast fix for ghost + secondary variants |
| `src/features/events/pages/host/EventNewPage.tsx` | Phase 3 | ARIA attributes on form controls |

## Implementation Steps

### 3.1 — Input.tsx Label-Input Association

- Add `id?: string` to `InputProps` interface
- Add `const generatedId = React.useId()` in component body
- Add `const inputId = providedId ?? generatedId`
- Add `htmlFor={inputId}` to `<label>`
- Add `id={inputId}` to `<input>`
- Add `aria-describedby={error ? `${inputId}-error` : undefined}` to `<input>`
- Add `role="alert"` to error `<p>` tag
- Apply identical changes to `Textarea` component

### 3.2 — Button.tsx Contrast Fix

- Change ghost variant: `text-warm-600` → `text-warm-900`
- Change secondary variant: `text-orange-500` → `text-orange-700`

### 3.3 — EventNewPage.tsx ARIA Audit

| Element | ARIA Attribute(s) |
|---------|-----------------|
| Camera button (line 203-207) | `aria-label="Tải ảnh lên"` |
| Template buttons (line 224-241) | `aria-pressed={form.coverImage === url}`, `aria-label={`Mẫu ảnh bìa ${idx + 1}`}` |
| Privacy dropdown button (line 283-290) | `id="privacy-dropdown-btn"`, `aria-expanded`, `aria-haspopup="listbox"`, `aria-controls="privacy-dropdown-list"` |
| Privacy dropdown menu (line 295) | `id="privacy-dropdown-list"`, `role="listbox"`, `aria-labelledby="privacy-dropdown-btn"` |
| Privacy options (line 296-315) | `role="option"`, `aria-selected={form.isPublic === true}` for public option |
| Date input (line 332-337) | `aria-label="Ngày tổ chức"` |
| Location input (line 354-360) | `aria-label="Địa điểm"` |
| Description textarea (line 368-374) | `aria-label="Mô tả sự kiện"` |

## Verification Steps

1. Run `npm run typecheck` to verify no compile errors
2. Inspect Input.tsx for correct id/hhtmlFor pairing
3. Inspect Button.tsx for updated variant classes
4. Inspect EventNewPage.tsx for all ARIA attributes

## Todo List

- [ ] 3.1 Input.tsx label-input association
- [ ] 3.2 Button.tsx contrast fix
- [ ] 3.3 EventNewPage.tsx ARIA audit
- [ ] Verify typecheck passes

## Success Criteria

- Input.tsx: all inputs have associated labels via htmlFor/id; errors have role="alert"
- Button.tsx: ghost uses warm-900, secondary uses orange-700 (WCAG AA contrast)
- EventNewPage.tsx: all interactive elements have accessible names and roles
- TypeScript compiles without errors