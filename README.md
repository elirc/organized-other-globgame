# GlobGame

Globs is a daily hierarchical merge puzzle game built with Next.js 16, React 19, JavaScript, Prisma 6, and PostgreSQL.

You merge word tiles that belong to the same group. When a group is complete, its tiles collapse into one tile showing the group's theme, one level up. Merge all the themes into the final root group and the puzzle is solved.

## High-level architecture

### Runtime flow
1. User opens `/` and the server page (`src/app/page.js`) calls `resolveDailyPuzzle` with the `locale`, `size` and `date` query parameters. Missing values default to `en-US`, `mini`, and today's UTC date.
2. The resolver looks for a published `DAILY` puzzle in Postgres through Prisma, matching that locale, size and UTC day.
3. If a row with groups exists, it is transformed to the game payload format (`src/lib/puzzles/payload.js`).
4. If the database query throws (for example, Postgres is not running) or finds nothing, the resolver looks for an in-repo sample puzzle with the **same locale, size and date**. There is one sample, dated `2026-02-18` (`src/lib/puzzles/samplePuzzles.js`). On any other date the resolver returns `null`, and the page shows "No puzzle available" (the API returns 404).
5. Client game engine runs merges, hints, undo, completion, and local persistence.

### Component boundaries
- `src/app/page.js`
  - Entry page. Loads puzzle data and renders game UI, or a "No puzzle available" message when the resolver returns `null`.
- `src/app/api/puzzles/daily/route.js`
  - Public API endpoint for daily puzzle payload. Returns 404 with `{ error }` when no puzzle matches.
- `src/lib/puzzles/resolveDailyPuzzle.js`
  - DB-first puzzle resolver with a same-date sample fallback.
- `src/lib/puzzles/payload.js`
  - Converts puzzle/group records into client runtime payload (`puzzleId`, `locale`, `size`, `date`, `title`, `groups`, `tiles`). Group ids are replaced with SHA-256-derived tokens, tile ids are built from those tokens, and the tile order is a shuffle seeded by puzzle id and date, so every player gets the same starting layout.
- `src/components/globs/GameClient.js`
  - Main UI and interaction layer, including the timer and share text.
- `src/lib/game/engine.js`
  - Core merge/upgrade rules, hints (`MAX_HINTS = 3`), color tags, sorting and undo.
- `src/lib/game/reducer.js`
  - State transitions and action handling (`HYDRATE`, `SELECT_TILE`, `ATTEMPT_MERGE`, `TOGGLE_COLOR`, `SORT_ALPHA`, `SHUFFLE`, `USE_HINT`, `UNDO`, `CLEAR_FEEDBACK`).
- `src/lib/game/storage.js`
  - `localStorage` session save/restore under the key `globs-session:<puzzleId>`. Storage errors are ignored.
- `src/lib/prisma.js`
  - Shared Prisma client singleton (cached on `globalThis` outside production).

### Data model (Prisma)
- `Puzzle`
  - Top-level puzzle metadata (`locale`, `size` = `MINI`/`BIG`, `type` = `DAILY`/`CLASSIC`/`THEMED`, `date`, `isPublished`). Unique on `locale + size + date + type`.
- `PuzzleGroup`
  - Hierarchical group tree per puzzle (`level`, `groupIndex`, `members` as JSON, `themeLabel`, `emojiHint`, parent relation).
- `GameResult`
  - Completion/stats record model for future scoreboard and streak features. No code writes to it yet.

Schema file: `prisma/schema.prisma`. There is no `prisma/migrations/` folder; the schema is applied with `db push`.

## Game rules (from `src/lib/game/engine.js`)

- Select two tiles to merge them. They must be at the same level and belong to the same group.
- A different level ("Tiles must be at the same level.") or a different group ("Wrong merge.") adds one mistake. Mistakes are counted but never end the game.
- When a merged tile holds every leaf of its group, it upgrades: it moves up one level and shows the group's theme label.
- The puzzle is complete when one tile remains and it belongs to no parent group.
- Hints: up to 3 per puzzle. A hint reveals the emoji hint of one unsolved, not-yet-hinted level-0 group (or "Hint unlocked." when that group has no emoji). Hints are not refunded by undo.
- Undo restores the state from before the last successful merge. Wrong merges do not create undo snapshots (only the success path at `engine.js:173` pushes one), and the snapshot carries `mistakes` (`engine.js:48`), so undoing past a wrong merge also erases that mistake from the count. Exercise 2 below has you confirm this.
- Color tags cycle through none, rose, sky, emerald and amber. They are visual only.

## Database setup (PostgreSQL)

### Option A: local Postgres with Docker (quickest)
Windows Command Prompt (`^` continues a line in `cmd`; in PowerShell use a backtick, in bash use `\`):
```bat
docker run --name globgame-postgres ^
  -e POSTGRES_USER=postgres ^
  -e POSTGRES_PASSWORD=postgres ^
  -e POSTGRES_DB=globgame ^
  -p 5432:5432 ^
  -d postgres:16
```

### Option B: existing Postgres instance
Use your own host/db/user/password and set `DATABASE_URL` accordingly.

### Configure env
This repository has no `.env.example`. Create `.env` in the project root with one line:
```env
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/globgame?schema=public"
```

`prisma/schema.prisma` reads `DATABASE_URL`. Nothing else in the code reads environment variables except `NODE_ENV`.

### Initialize schema and seed data
```bash
npm install
npm run prisma:generate
npm run db:push
npm run prisma:seed
```

If `prisma:seed` fails with authentication errors, your Postgres credentials in `.env` are incorrect.

The seed (`prisma/seed.js`) upserts one puzzle: the `en-US` mini daily for `2026-02-18`, with four leaf groups (Cheeses, Planets, Shakespeare Plays, Programming Languages) under one level-1 root group, "Things with many varieties".

## Run application
```bash
npm run dev
```
Open `http://localhost:3000/?date=2026-02-18`.

Without the `date` parameter the page asks for today's puzzle. Unless you have added a published `DAILY` puzzle for today's UTC date to the database, it shows "No puzzle available". This is true with or without a database.

## Useful routes
- Game UI: `/?date=2026-02-18`
- Daily puzzle API: `/api/puzzles/daily` (404 unless a puzzle exists for today)
- Daily puzzle API with filters: `/api/puzzles/daily?locale=en-US&size=mini&date=2026-02-18`

## Current implementation status
- Playable daily mini puzzle (one puzzle, dated 2026-02-18).
- Merge validation, upgrades, mistakes, hints, undo, sort/shuffle, color tags.
- Completion screen and share text generation (copied with the "Copy Share" button).
- Local session persistence.
- DB-first puzzle loading with a same-date sample fallback.
- No automated tests; `npm run lint` is the only check script.

## Notes
- If Postgres is not running or configured, the sample puzzle still loads, but only for `date=2026-02-18`. The server logs `Falling back to sample puzzle:` with the Prisma error.
- Current seed includes mini puzzle data only. `size=big` normalises to `BIG`, and no `BIG` puzzle exists.
- An unparseable `date` value silently becomes today's date (`normalizeDateInput` in `resolveDailyPuzzle.js`).
- Reviewed implementation roadmap: `docs/globs-plan-v2.md`.

## Code walkthrough (with line numbers)

Read in this order; each step feeds the next.

1. **Request in.** `src/app/page.js:6-12` reads `locale`, `size`, `date` from `searchParams` (awaited — in Next 16 `searchParams` is a promise) and calls the resolver. `:14-26` renders "No puzzle available" for `null`. `export const dynamic = "force-dynamic"` (`:4`) stops Next from pre-rendering the page at build time, which matters because "today" changes. The API twin is `src/app/api/puzzles/daily/route.js:7-22`.
2. **Resolve.** `src/lib/puzzles/resolveDailyPuzzle.js`
   - `:9-24` `normalizeDateInput`: `YYYY-MM-DD` passes through untouched (`:14`), anything `Date` can parse is converted, anything else becomes today.
   - `:26-31` builds a half-open UTC day `[start, end)` because `Puzzle.date` is a `DateTime`, not a date.
   - `:33-44` `normalizeSize`: anything other than `MINI`/`BIG` silently becomes `MINI`.
   - `:72-90` the Prisma query (`type: "DAILY"`, `isPublished: true`, newest `updatedAt` first, groups included); `:92-94` only uses the row if it has groups.
   - `:95-98` catches *any* error, logs a warning and falls through to `findSamplePuzzle` (`:100-110`).
3. **Shape the payload.** `src/lib/puzzles/payload.js`
   - `:85-90` sorts groups by `level`, then `groupIndex`.
   - `:40-82` `computeLeafCounts`: a leaf group counts its `members`; a parent counts the leaves of its children (memoised recursion). This is what `totalLeafCount` — the upgrade threshold — comes from.
   - `:15-18` `tokenFromParts`: first 16 hex chars of SHA-256 of `"group:<puzzleId>:<groupId>"`.
   - `:98-105` the `groups` array sent to the browser, including every `themeLabel` and `parentToken`.
   - `:107-124` one tile per member of each level-0 group, id `<groupToken>-<n>`, **carrying its `groupToken`**.
   - `:20-38` `seededShuffle`: an xorshift generator seeded from the hash of `"<puzzleId>:<date>"`, then Fisher-Yates. Same puzzle + date → same starting order for everyone.
4. **Play.** `src/components/globs/GameClient.js`
   - `:69` `useReducer(gameReducer, puzzle, createInitialState)`.
   - `:74-80` on mount, load `localStorage` and dispatch `HYDRATE`; `:82-89` save after every later state change, skipping the first run via `skipPersistRef`.
   - `:91-98` a 1-second clock while not completed; `:113-116` elapsed time is `(completedAt || now) - startTime`.
   - `:126-142` tap logic: first tap selects, tapping the same tile deselects, a second different tile dispatches `ATTEMPT_MERGE`.
   - `:40-53` share text: one coloured row per completed group, in completion order.
5. **Rules.** `src/lib/game/engine.js:82-177` `applyMerge`, checked in this order: completed puzzle → no-op (`:83`); same/missing tile → message, no mistake (`:87-104`); level mismatch → mistake (`:106-113`); group mismatch → mistake (`:115-122`); otherwise merge leaves and fragments (`:133-145`), upgrade when the merged tile holds `totalLeafCount` leaves (`:135`, `:147-151`), and complete when one tile is left with no parent group (`:160`).
6. **Persistence.** `src/lib/game/reducer.js:21-37` `serializeState` and `:39-77` `hydrateState`, which discards a save whose `schemaVersion` or `puzzleId` differs (`:44-50`) and coerces numbers with `Number(...) || 0`.

## Review findings

Verified by reading this snapshot; none of this was run.

- **The answer key is in the payload.** Every tile carries its `groupToken` (`payload.js:121`) and tile ids start with it (`:115`), so tiles that belong together share a visible prefix in the DOM and in `GET /api/puzzles/daily`. `groups` also includes every `themeLabel` (`:102`). Anyone who opens dev tools can solve the puzzle. `docs/globs-plan-v2.md` accepts this deliberately for the MVP ("client-visible group metadata"), with server-side validation as Phase 1 of the roadmap.
- **Undo works after you win.** The Undo button is only disabled when `undoStack` is empty (`GameClient.js:190-193`), and `undo` restores `status` and `completedAt` from the snapshot (`engine.js:265-266`). Pressing Undo on the completion screen puts the puzzle back to `IN_PROGRESS`; the clock resumes from the original `startTime`.
- **Mistakes can be laundered with undo** (see Game rules) — the share text then reports fewer mistakes than were made.
- **The timer is wall-clock time since first load.** `startTime` is restored from `localStorage` (`reducer.js:64`), so a puzzle started yesterday and finished today reports about a day in its share text.
- **Saved games are trusted.** `hydrateState` accepts `status: "COMPLETED"`, any `undoStack` array and any board that has ids and labels (`reducer.js:8-18`, `:63`, `:72`). Editing `localStorage` lets a player "complete" a puzzle; this only matters once results are submitted to a server (plan Phase 3).
- **Hints can point at solved groups.** When no unsolved, unhinted level-0 group is left, `consumeHint` falls back to *any* group not yet revealed (`engine.js:231`), including solved ones and the root, and still spends a hint.
- **Bad input is silently rewritten.** `size=huge` becomes `MINI`, `date=garbage` becomes today, and the page message then echoes the *original* query string (`page.js:20-22`), so the user is told no puzzle matched `size=huge` when `MINI` was actually searched.
- **Every DB error looks like "no database".** The `catch` at `resolveDailyPuzzle.js:95-98` treats a wrong password, a missing table and a typo in the query the same way, then 404s for any date other than the sample's.
- **Uniqueness has a hole for undated puzzles.** `@@unique([locale, size, date, type])` (`prisma/schema.prisma:37`) includes the nullable `date`; PostgreSQL treats NULLs as distinct, so any number of `CLASSIC`/`THEMED` puzzles with no date can share a locale and size. For `DAILY` puzzles the unique key is the exact timestamp, not the day, which is why the resolver queries a day range and orders by `updatedAt`.
- **No tests.** There is no test runner in `package.json`. `engine.js` and `payload.js` are pure functions (payload only needs `node:crypto`) and are the obvious first targets.

## Exercises

Each has a **Goal** and a **Check** you can observe.

1. **Find the answer key yourself.**
   *Goal:* with the dev server running, open `http://localhost:3000/api/puzzles/daily?date=2026-02-18`.
   *Check:* group the 16 tiles by the part of their `id` before the last `-`. You get four sets of four, and each set matches one of the four level-0 `groups` entries' `token` — Cheeses, Planets, Shakespeare Plays, Programming Languages.
2. **Confirm mistake laundering.**
   *Goal:* in the game at `/?date=2026-02-18`, make one correct merge, one wrong merge (two tiles from different groups), one more correct merge, then press Undo twice.
   *Check:* the Mistakes counter goes 0 → 1 → 1 → 1 → **0**.
3. **Block undo after completion.**
   *Goal:* make `undo` (or the reducer) return the state unchanged when `status === "COMPLETED"`, and disable the button in that case.
   *Check:* finish the puzzle; the Undo button is disabled and the completion panel stays after a page reload.
4. **Stop leaking group membership.**
   *Goal:* in `buildPuzzlePayload`, give tiles opaque ids (for example a hash of `puzzleId`, group id and member index, salted with a server-side secret) and drop `groupToken` from tiles. Sketch, in a short design note, how `ATTEMPT_MERGE` would then be validated (the plan's Phase 1: a server merge endpoint).
   *Check:* in the API response, no two tile ids share a prefix and no tile object has a `groupToken` key.
5. **Make bad input visible.**
   *Goal:* have the API return 400 for a `size` other than `mini`/`big` or a `date` that is not a valid `YYYY-MM-DD`, instead of rewriting it.
   *Check:* `/api/puzzles/daily?size=huge` and `/api/puzzles/daily?date=2026-13-45` both return status 400 with an `error` message; `?date=2026-02-18` still returns the puzzle.
6. **First unit test.**
   *Goal:* add a test runner and one test that builds the sample payload (`buildPuzzlePayload(SAMPLE_PUZZLES[0])`), merges all four tiles of one group, and asserts an upgrade.
   *Check:* the test passes, and the merged tile's `label` equals that group's `themeLabel` with `level` 1.

## About this snapshot

This repository is a single-commit snapshot import of the Globs project (the same game is also kept at [elirc/globgame](https://github.com/elirc/globgame), which may have moved on since). Everything above was checked against the code in this snapshot only.
