# Glitch Arcade

A mini “broken arcade cabinet” SPA where users play 3 tiny score-attack microgames (e.g., Reflex Tap, Falling Blocks, and Maze Dash) that periodically trigger harmless “glitch events” like inverted controls, color shifts, mirrored UI, or time-warp rounds. Each microgame is a self-contained component with its own rules, timer, and scoring, while a shared Arcade Shell manages game selection, global modifiers, sound toggles, and a localStorage leaderboard. The app includes a daily challenge seed (deterministic random glitches) so players can compete on the same conditions and share results.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
