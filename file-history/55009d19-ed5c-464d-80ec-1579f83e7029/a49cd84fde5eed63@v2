---
name: Frontend Hard Rules
description: Non-negotiable frontend constraints from project_in4/rules_for_CLAUDE.md — apply to every UI task
type: feedback
originSessionId: 90647889-4c65-44ff-87ba-cf191d93fb0e
---
Read `project_in4/BRAND_SYSTEM.md` before any UI work in this project.

**Why:** Project has a custom design token system. Violating these rules = wrong output, no exceptions.
**How to apply:** Check this list before writing any component, layout, or style code.

## Hard Constraints

| Rule | Why |
|------|-----|
| No hardcoded hex colors in components — Tailwind tokens only | Design system consistency |
| No hardcoded `font-size`/`font-weight`/`line-height` — type tokens from BRAND_SYSTEM | Typography consistency |
| No `useState` + `useEffect` for API data — React Query only | Performance, no race conditions |
| No `axios`/`fetch` directly in components — always via `services/` | Architecture separation |
| No direct plan/feature checks — wrap with `<FeatureSlot feature="...">` | Centralized gating logic |
| No full-page spinners — use `<Skeleton />` | UX standard |
| Buttons must be pill-shaped: `border-radius: 999px` minimum | Brand requirement |
| Small orange text on white bg: use `#C25220` not `#FF8F4C` | WCAG AA accessibility |
| All screens must test 4 states: Loading · Error · Empty · Success | Quality gate |
| All screens must test responsive at 375px (mobile) + 1280px (desktop) | Quality gate |

## Pre-task Checklist

Before writing frontend code, confirm:
1. Read `BRAND_SYSTEM.md` this session?
2. Which context: Host / Guest / Liveshow?
3. Need `<FeatureSlot>`?
4. Service + hook exist, or building component-first?
