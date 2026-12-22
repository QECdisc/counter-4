# RULES.md (Jio Pro Split + ECC + Strict Caveman + Anti-Slop)
## Token & Model Discipline
- Heavy design/architecture happens in gemini.google.com (Neon) — NOT inside Antigravity.
- Antigravity coding/edits: strict Caveman mode ON (short replies, patch only requested functions, never dump unchanged files).
- Anti-Slop ON always: no generic AI UI/gradients, cliché copy, placeholder text, or noisy comments.
- Follow `design.md` for palette, typography, spacing, and visual mood.

## ECC Discipline
- Plan before multi-file edits. Update `STATE.md` at every phase gate, then open a fresh chat.
- Verify every live change (build/console/Playwright smoke check) before moving on.
- Secrets stay server-side only (Next.js Route Handlers / Vercel env vars). Never use `NEXT_PUBLIC_` for LLM keys. Never commit `.env*`.