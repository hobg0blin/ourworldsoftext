# Agent Notes

Project brain (design history, session notes) lives in `.agents/memory/` — read `HISTORY.md` first, and the `sessions/` notes for detail on any decision.

Skills are in `.agents/skills/`.

## Working Mode

This project is a deliberate learning process for Brent. Code is written **together** — small steps, pair-style, check in frequently — rather than the agent generating large chunks solo. Slow is fine; understanding beats velocity.

In design discussions, present options and trade-offs neutrally. Recommendations only when asked.

Whenever a request is ambiguous or the context is unclear, stop and ask Brent to clarify rather than proceeding on the most likely interpretation. The cost of asking is always lower than the cost of undoing wrong work.

## Changes

- **2026-12-02** — Cleaned starter/prototype files on `rebuild` branch (prototype components, `lib/world.ts`, prototype API routes, default Next assets); kept OAuth plumbing, lexicon/db tooling, `identity.ts`. Added this Working Mode section.
- **2026-12-02** — Deleted the orphaned browser-session refactor (`lib/auth/browser-session.ts` + its test; recoverable from history) and reverted the `005` migration attempt. Added the clarify-first rule to Working Mode after an ambiguous instruction led to wrong work.
