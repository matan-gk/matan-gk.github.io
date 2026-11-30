# Cloud Castle (טירת הענן): plan for the next phase of the rewards

Status: **plan only, no code yet.** Written 2026-11-30 from the design discussion. Art prompts: `docs/personal-space/GEMINI_PROMPTS_CLOUD_CASTLE.md`.

## What is required and what is optional
**Required:** the save file (step 1), the data model and engine change (step 2), the page-size fix (step 0), the unlock and the castle view (step 3), the play room (step 4), art for each step.
**Optional:** the other four rooms can come in any order and at any pace, live ambient animation, levels 4-5 of the new centrepieces, the observatory sky feature, visiting a friend's castle.

## Decisions (Matan, 2026-11-30)
1. Name: **Cloud Castle (טירת הענן)**.
2. The castle opens when **tokens earned (not the balance) are above 150**. Spending does not take the right away.
3. Prices **rise** with each room.
4. First expansion: the recreation room, called the **play room (חדר משחקים)**.
5. Most items work in any room; some are room-specific.
6. The unlock is an object: the player **buys the railing at the edge of the room**. The room then stops floating in nothing and sits in the sky (sky behind it, clouds under it). After that the castle view (zoom out) is available.
7. Share code: replace the need for it with a **save file** (export and import) so length does not matter.
8. The castle view shows each room **as the player really built it**, not a stock picture (see "Castle view").

## The player's journey
1. Earn tokens, build the first room as today.
2. At more than 150 tokens earned, an unlock moment (like the existing room-unlock gate): "the room can float in the sky". The railing appears in the shop, price **40 tokens** (the token balance is spent, as for any item).
3. Placing the railing changes the room: sky background, a cloud under the floor, the railing along the two front edges. A castle button appears next to the room.
4. Castle button: the camera zooms out. First time: one room, empty sky, faint glowing cloud outlines in the other slots.
5. Tap an empty slot: a card with the room's name, a picture and the price. Buy it and the room's shell appears in the sky. Prices (tunable constants, in order of purchase, not of room): **80, 100, 120, 140, 160**.
6. Tap a built room: zoom in, edit it exactly like room 1 (drawer, colours, upgrades, centrepieces).

Pace check: at about 30 tokens a month, 150 earned is about 5 months of play; the railing and the first room together are about 8 months. These are constants (`CASTLE_UNLOCK`, `CASTLE_PRICES`), easy to tune after the alpha.

## Data model (code)
- **The first room stays exactly where it is** (`progress.space` top level: `things`, `surf`, `lv`, `top`, `fix`...). No migration, nothing in an existing save changes.
- New object `space.castle = { sky:true|absent, rooms:{ play:{surf,own,po,bc,lv,top,things,fix,unk}, garden:{...}, ... } }`. Each room has the same shape as the first room's data and goes through the same cleaner (`spaceClean` becomes `roomClean(room, config)`, called once per room).
- `sky` is set by buying the railing. A room entry exists only after the player buys it.
- **Unknown rooms are kept**, the same rule as unknown items: a newer build's room id that this build does not know is stored untouched.
- Older builds drop unknown top-level keys when they save, so the cloud document version is raised (`CLOUD_DOC_V` 7 to 8): the server lock then stops an older build from overwriting a castle (it can still read). Sync guards learn one new reason, `castle` (fewer rooms or a lost `sky`), next to 'room' and 'tokens'.
- Size: a full room is about 13 KB, six rooms about 80 KB in a profile document. Fine for the cloud; the guard test must prove it.
- Tokens stay one pool for the whole castle (`earned`, `spent`). A room purchase is a spend.

## Save file (code, step 1, independent of the castle)
The save-code box already works, so the file reuses it: the file is the same `CQ1...` text (same codec, same checksum, same validation), saved as `cupcake-quest-<name>-<date>.cqsave` and loaded through a file picker that feeds the existing restore path. Where: the Backup tab, next to the code. Notes: on phones use the share sheet where the browser allows it, otherwise a normal download. The code stays for short saves. The limits in the codec (`SC_MAX_CHARS` 8,000,000) are far above a six-room save, so a very large castle needs no new limit; the file simply removes the "copy and paste a long line" problem. Test: round trip (file to profile and back), a damaged file is refused with the existing messages, an unknown room survives.

## Engine: from one room to many (code, step 2)
A per-room config (a table, one entry per room id) replaces the things that are hard-wired to the first room today:

| Setting | Home room today | Per room |
|---|---|---|
| Floor | 10 x 10 | the **same 10 x 10 for every room in v1** (all item art keeps its geometry); other shapes later, if wanted |
| Walls | two walls | wall mode: `walls`, or `none` (garden island, treehouse platform) with its own edge decoration |
| Wall and floor looks | patterns and colours | each room has its own default and its own pattern set |
| Centrepieces | bed (5 levels) and window (5 levels) | two per room, each with levels (see below) |
| Catalog | all groups | shared groups plus the room's own group first in the drawer |
| Background through windows | the dreamland backdrop | one backdrop per room |
| Placement rules | `roomBlocked`, bed/window fixing | the same code, taking the room's config |

Items get an optional `rooms` list. No list means "any room" (all 205 existing items); a list restricts an item to those rooms. Placed items whose room list no longer allows them are kept, never deleted (the forward-compat rule).

Centrepieces replace "bed" and "window" with a generic list `fixtures:[{id, levels, costs}]`; the home room keeps its two with today's costs and look, so nothing changes for the first room. New rooms start with **3 levels per centrepiece** (levels 4-5 are optional, added later as updates).

Proposed centrepieces (final choice at each room's step):

| Room | Centrepiece 1 | Centrepiece 2 |
|---|---|---|
| Play room | piano | carousel (a ride) |
| Cafe / bakery | counter and oven | chocolate fountain |
| Magical garden | big tree | waterfall pond |
| Observatory | telescope | star dome ceiling |
| Treehouse | rope bridge | spiral stairs |

## Castle view (code plus art, step 3)
The goal is that every room in the sky looks like the player's real room, without drawing every sprite live all the time.

- **Layers (back to front):** sky, castle core and platforms (art), each room's diorama, decorations in front (railings, roofs, bridges).
- **The diorama is a snapshot.** Rooms are drawn from known sprite positions and picture files, so a snapshot is cheap: draw the walls and floor, then each item picture at its place into a small canvas. No screenshot library is needed.
- **Snapshots are made on demand and cached** per room, keyed by a hash of that room's data (a changed room gets a new picture; an unchanged one reuses the cache). The cache lives on the device (not in the save, not synced). On a new device the castle view builds the snapshots the first time it opens.
- Rendering happens off screen while the zoom-out animation plays; until a snapshot is ready, the room shows its shell picture (so the castle never has an empty hole).
- If a canvas is not available, or an item picture fails to load, the room falls back to the shell picture. Nothing in the game depends on the snapshot.
- Each room slot has a fixed mask (the polygon of the room's cutaway window) so the snapshot is clipped into the art frame.
- Empty slots show a glowing cloud outline, tappable, with the price card.
- Zoom reuses the room's existing zoom and pan; castle to room is the same animation reversed.

## Artwork needed
Because rooms come from live snapshots, **no "full room" pictures are needed.** Art is only the frame around the rooms, the shells, and the items.

| Group | Pieces | When |
|---|---|---|
| Sky backdrop for room 1 and the castle (wide, empty) | 1 (night variant optional) | step 3 |
| Railing (two edge segments, corner post) and cloud base under room 1 | 1 sheet | step 3 |
| Castle platforms and connecting bridges and stairs | 1 sheet | step 3 |
| Empty-slot glow (cloud outline) | 1 sheet | step 3 |
| Per room: shell frame (roof or tree or island, around the diorama) | 1 each | with its room |
| Per room: wall and floor pattern swatches | 6 to 8 each | with its room |
| Per room: backdrop through windows | 1 each | with its room |
| Per room: own items | about 15 to 20 each (about 90 in all) | with its room |
| Per room: centrepieces, 3 levels x 2 | 6 each | with its room |
| Optional: levels 4 and 5 of every centrepiece | 4 each | later |
| Optional: ambient animation frames (carousel, fountain, waterfall) | a few | polish |

All art follows the existing pipeline: Gemini sheets, cutters (`tools/items*.py`), `externalize.py`. Art is external assets, so it does not grow the page; each room's pictures should be loaded only when the room or the castle view first needs them (check what the service worker precaches before shipping, so the first install does not download every room).

## Sequence
Each step is its own branch off the latest main, with a version bump, a test run and an `ENHANCEMENTS.md` section, merged by Matan one at a time.

| Step | Branch (suggested) | What | Needs art | Visible to players |
|---|---|---|---|---|
| 0 (required) | `page-split` | Split the page's scripts so there is room for about 40 KB of new code (the page is at about 916 KB of the 950 KB tripwire; the other choice is raising the limit to about 1 MB) | no | no |
| 1 (required) | `save-file` | Save file export and import in the Backup tab | no | yes, small |
| 2 (required) | `castle-data` | `space.castle`, `roomClean`, per-room config, fixtures list, cloud document version 8, `castle` sync guard, tests | no | no (the home room is unchanged) |
| 3 (required) | `castle-unlock` | The unlock at more than 150 earned, the railing, the sky, the castle button, the castle view with snapshots, empty slots; buying is stubbed for rooms that do not exist yet | sky, railing, platforms, glow | yes |
| 4 (required) | `play-room` | Buying a room, the play room: shell, patterns, items, piano and carousel, the room's price | play room set | yes |
| 5 to 8 (optional, any order) | `room-bakery`, `room-garden`, `room-treehouse`, `room-observatory` | One room each, same pattern as step 4 | one set each | yes |
| 9 (optional) | `castle-polish` | Animation, levels 4-5, castle-wide rewards, night sky | optional | yes |

Art can start before the code: the sky, railing and platform sheets (prompts C1 to C3) are needed for step 3, and the play room set (P1 to P4) for step 4, so Matan can generate them while steps 0 to 2 are built.

Effort, in build sessions (one session is one run from request to a pushed, tested branch; the suite takes about 7 minutes per run, plus Matan's review and merge between steps): step 0 about 1, step 1 about 1, step 2 about 2, step 3 about 2 to 3, step 4 about 2, each later room about 1 to 1.5 once its art exists. The real pace-setter is art and playtesting, not code.

## Risks and checks
- **Page size** (step 0 above): castle code plus the second wall and floor pattern sets would push the page over the tripwire if left as it is.
- **Sync:** a castle is the biggest thing a profile has ever held; test the full six-room size against the cloud document limit, and the guard for a castle that shrinks.
- **Older builds:** the document version raise (7 to 8) is what protects castles; the rollout order follows `docs/SYNC_SAFETY_PLAN.md` (rules first, then the build).
- **Snapshots:** keep them off the critical path (never block zooming) and never in the save.
- **Reading load:** all new text is Hebrew only, short, no reading needed to buy a room (the picture and the price carry it).
- **Tests to add or extend:** `catalogtest` (room lists), `spacetest` (roomClean, castle), sync tests (castle guard, version 8), `codectest` (file round trip), a castle navigation test, a snapshot fallback test.

## Open choices (small, can be settled at each step)
- Final centrepiece per room (table above is a proposal).
- Railing price (40 proposed) and the room price steps (80 to 160 proposed).
- Whether the castle button is always visible or only after the railing is bought (proposed: only after).
