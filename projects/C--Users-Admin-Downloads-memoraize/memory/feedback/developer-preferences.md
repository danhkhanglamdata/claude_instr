---
name: Developer Preferences
description: How this developer likes to work — collaboration style, expectations, communication
type: feedback
originSessionId: 90647889-4c65-44ff-87ba-cf191d93fb0e
---
## Working Style

- Wants Claude to read memory at session start and apply it without being asked
- Expects memory to be updated after each significant session automatically
- Prefers discussing approach before jumping into implementation
- Values high-quality UI — not just functional, but visually polished
- Has provided rich project materials upfront (BRAND_SYSTEM, FRONTEND_SAAS_STANDARDS, rules_for_CLAUDE) — trusts Claude to apply them correctly

## Project Expectations

- Frontend quality is the priority — Host and Guest experiences must feel professional
- Admin panel is explicitly deferred — don't design for it now
- Architecture decisions are already made — follow them, don't reinvent
- Memory system should be a genuine help, not just ceremonial logging

## Memory Management

Never delete or remove existing content from memory files — only append new entries or update specific fields.
**Why:** Memory is a cumulative log; removing content loses history the user wants preserved.
**How to apply:** Use Edit to append to existing memory files. Only use Write when creating a brand-new file that doesn't exist yet.

## Communication

- Discusses intent and direction first, then wants Claude to drive implementation
- Gives feedback in conversational style (not formal specs)
- Expects Claude to surface concerns and gaps proactively
