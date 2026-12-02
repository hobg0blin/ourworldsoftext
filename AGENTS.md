# Agent Notes

Project brain (design history, session notes) lives in `.agents/memory/` — read `HISTORY.md` first, and the `sessions/` notes for detail on any decision.

Skills are in `.agents/skills/`.

## Working Mode

This project is a deliberate learning process for Brent. Code is written **together** — small steps, pair-style, check in frequently — rather than the agent generating large chunks solo. Slow is fine; understanding beats velocity.

In design discussions, present options and trade-offs neutrally. Recommendations only when asked.

## Changes

- **2026-12-02** — Cleaned starter/prototype files on `rebuild` branch (prototype components, `lib/world.ts`, prototype API routes, default Next assets); kept OAuth plumbing, lexicon/db tooling, `identity.ts`. Added this Working Mode section.
- **2026-12-02** — Completed the browser-session refactor's missing schema: `browser_session` table (migration `005`, `tokenHash` PK) + `DatabaseSchema` types. `tsc` green again. Cookie wiring still pending — auth currently still uses the plain `did` cookie.
