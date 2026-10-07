# Globs Plan v2 (Reviewed + Execution-Ready)

> **Status note (checked against this repository's code on 2026-10-06):** planning document, kept as written. The MVP list below matches the code, with one qualification: the "local fallback puzzle" is only served when the requested date equals the sample's date, `2026-02-18` (`findSamplePuzzle` in `src/lib/puzzles/samplePuzzles.js`). A request for today's puzzle with no matching database row returns 404. The payload shape and the nine reducer actions below match `src/lib/puzzles/payload.js` and `src/lib/game/reducer.js`. None of the five "Next implementation phases" has been started: there is no merge endpoint, no `BIG` seed data, no code that writes `GameResult`, no job table, and no auth.

## What was strong in the original plan
- Core puzzle loop and merge rules are clearly defined.
- Data model captures hierarchy (`Puzzle` -> `PuzzleGroup`) and growth path.
- Delivery was phased and realistic for a production feature set.

## Gaps corrected in this revision
1. Scope was too broad for an initial build.
- Original scope bundled gameplay, auth, billing, AI generation, admin, and analytics.
- Revision defines an MVP slice that is playable immediately and still scales to the full roadmap.

2. Validation strategy needed a practical first step.
- Original proposal included encrypted labels and hash-based anti-cheat in v1.
- Revision starts with client-visible group metadata for speed, then hardens to server validation in Phase 2.

3. Runtime contracts were underspecified.
- Original plan described entities but not the exact payload/reducer contract.
- Revision locks a concrete payload shape and reducer action set.

4. Undo and persistence lacked implementation detail.
- Revision specifies undo snapshots and localStorage serialization boundaries.

## MVP definition (implemented in this repo)
- Next.js app with a playable daily mini puzzle.
- Merge engine with level checks, group checks, upgrades, mistakes, hints, sort, color tags, undo.
- Win detection and share text generation.
- Local persistence for resume/reload.
- PostgreSQL-ready Prisma schema and seed data.
- `GET /api/puzzles/daily` with DB-first lookup and local fallback puzzle.

## Runtime contract (MVP)

### Daily puzzle payload
```json
{
  "puzzleId": "string",
  "locale": "en-US",
  "size": "mini",
  "date": "YYYY-MM-DD",
  "title": "string",
  "groups": [
    {
      "token": "string",
      "level": 0,
      "parentToken": "string|null",
      "themeLabel": "string",
      "emojiHint": "string|null",
      "totalLeafCount": 4
    }
  ],
  "tiles": [
    {
      "id": "string",
      "leafId": "string",
      "level": 0,
      "label": "string",
      "groupToken": "string"
    }
  ]
}
```

### State actions
- `SELECT_TILE`
- `ATTEMPT_MERGE`
- `TOGGLE_COLOR`
- `SORT_ALPHA`
- `SHUFFLE`
- `USE_HINT`
- `UNDO`
- `HYDRATE`
- `CLEAR_FEEDBACK`

## Next implementation phases
1. Add server-authoritative merge endpoint for anti-cheat.
2. Add big puzzle support in seed + UI controls.
3. Add results submission API + streaks.
4. Add generation pipeline job table + admin queue.
5. Add auth and subscription gating after gameplay metrics stabilize.

---

## Where each MVP item lives in the code

Added during the 2026-10 docs pass. Line numbers refer to this snapshot.

| Plan item | Code | Notes |
|---|---|---|
| Playable daily mini puzzle | `src/app/page.js:6-33`, `src/components/globs/GameClient.js` | Only one puzzle exists, dated 2026-02-18 |
| Level checks, group checks | `src/lib/game/engine.js:106-122` | Each adds one mistake; mistakes never end the game |
| Upgrades | `engine.js:133-151` | Threshold is `totalLeafCount`, computed in `src/lib/puzzles/payload.js:40-82` |
| Hints | `engine.js:210-248` | `MAX_HINTS = 3` (`:1`) |
| Sort, shuffle, color tags | `engine.js:179-208`, `COLOR_TAGS` at `:2` | Shuffle uses `Math.random`, unlike the seeded initial order |
| Undo snapshots | `engine.js:45-55` (snapshot), `:173` (push), `:250-273` (restore) | Snapshots hold the whole board; only successful merges push one |
| Win detection | `engine.js:160` | One tile left and no parent group |
| Share text | `GameClient.js:40-53` | Copied via `navigator.clipboard` (`:55-66`) |
| localStorage boundaries | `src/lib/game/storage.js`, `src/lib/game/reducer.js:21-77` | Key `globs-session:<puzzleId>`; `groupsByToken` is not saved, it is rebuilt from the payload |
| Prisma schema + seed | `prisma/schema.prisma`, `prisma/seed.js` | No migrations folder; `npm run db:push` applies the schema |
| `GET /api/puzzles/daily` | `src/app/api/puzzles/daily/route.js`, `src/lib/puzzles/resolveDailyPuzzle.js:67-111` | DB first, then sample only for the same locale, size and date |

## What the "client-visible group metadata" decision costs

Gap 2 above chose speed over anti-cheat for v1. Concretely, `buildPuzzlePayload` sends:

- each tile's `groupToken` (`payload.js:121`), and tile ids prefixed with it (`:115`) — the full partition of tiles into groups;
- every group's `themeLabel` and `parentToken` (`:98-105`) — the whole tree, including the answers to the higher levels.

So Phase 1 ("server-authoritative merge endpoint") is not only about validating merges: the payload itself has to stop carrying membership. A minimal shape for that phase, consistent with the current engine:

1. Tiles get opaque ids; the server keeps the id → leaf mapping.
2. The client sends `{ puzzleId, sourceTileId, targetTileId }`; the server answers with the outcome the engine produces today (`mistake`, `merged`, `upgraded` with the new theme label, `complete`).
3. `groups` sent up front shrink to what the UI needs before a group is solved: the count of groups per level and the hint emojis, revealed one at a time.

Phase 3 (results + streaks) depends on this too. Today `GameResult` (`prisma/schema.prisma:60-75`) is never written, and if it were, the client-held state could be forged: `hydrateState` accepts any saved `status` and board (`reducer.js:39-77`), and undo can erase mistakes and even un-complete a finished puzzle (`engine.js:250-273`; the UI does not disable Undo after a win, `GameClient.js:190-193`).

## Phase exercises

Each has a **Goal** and a **Check**.

**Phase 1 — design check.**
*Goal:* write the request/response JSON for the merge endpoint in the shape sketched above and list which fields of today's payload the client must no longer receive.
*Check:* your list includes the tile `groupToken`, the tile id prefix, and the `themeLabel` of every group that is not yet solved.

**Phase 2 — big puzzles.**
*Goal:* add a `BIG` daily to `prisma/seed.js` with at least two levels of parents (leaf groups → level-1 groups → root).
*Check:* after `npm run prisma:seed`, `/api/puzzles/daily?size=big&date=<your date>` returns 200, and in the response the root group's `totalLeafCount` equals the total number of tiles.

**Phase 3 — results.**
*Goal:* add `POST /api/results` that writes a `GameResult` from `{ puzzleId, timeSeconds, mistakes, hintsUsed, moveCount, shareText }`, and reject a `puzzleId` that does not exist.
*Check:* posting a valid body creates one row (visible in `npx prisma studio`); posting an unknown `puzzleId` returns 404, not 500.

**Phase 4/5 — not started.** There is no job table, admin queue, auth or subscription code in this snapshot, so there is nothing to map yet.
