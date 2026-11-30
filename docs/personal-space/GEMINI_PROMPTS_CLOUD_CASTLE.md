# Gemini prompts: the Cloud Castle (טירת הענן) set

Companion to `GEMINI_PROMPTS.md` (same camera, method and rules) and to the plan in `docs/CLOUD_CASTLE_PLAN.md`. Each prompt below can be pasted as it is. These prompts cover **the art that the first two castle steps need**: the sky, the railing, the platforms and the empty-slot glow (step 3), and the **play room** (step 4). The other four rooms get their prompts when their turn comes.

## What is required and what is optional
**Required (in this order of need)**
1. Save your castle concept picture in this folder as `style-refs/cloud-castle-concept.png` (the Gemini picture you showed me); it is the style anchor for everything below. I do not have the file here, so please add it to the branch or attach it to each request yourself.
2. Sheet C1 (sky backdrop), C2 (railing and cloud base for room 1), C3 (platforms and bridges), C4 (empty-slot glow): needed for step 3, the unlock and castle view.
3. Play room: P1 (items), P2 (piano, 3 levels), P3 (carousel, 3 levels), P4 (wall and floor swatches and the window backdrop): needed for step 4.
4. Back pictures for the P1 items that need them, with the same flow as the unicorn set (`GEMINI_PROMPTS_UNICORN.md`, the back prompt; single items: `GEMINI_PROMPTS_BATCH3.md`).

**Optional**
- A night version of C1.
- Levels 4 and 5 of the piano and the carousel (prompts P2b and P3b), later.
- Redo prompts for any single item that comes out wrong.

## Rules that apply to every prompt here
- Same pastel sticker look as the room sprites: thick dark-brown outline, soft pastel fills, pearly highlights, plain white background where an item is meant to be cut out. Attach `style-refs/cloud-castle-concept.png` and one or two existing sprites (`style-refs/ref-cloud-sofa.png`, `style-refs/ref-rocking-horse.png`) to every request.
- Items (P1 to P3) follow the exact camera and footprint rules in `GEMINI_PROMPTS.md`: isometric 2:1, feet on the diamond corners, one item per cell, 20 px white margin, no ground shadow, one magenta (#FF00FF) recolourable part, facing front-right. Attach `room_template.png` to those.
- No text, no letters, no logos in any picture.

## Check before sending me a sheet
1. Nothing cropped, plain white background (C1 excepted), the same outline weight and pastel look as the attached sprites.
2. Items: feet on the diamond corners, one magenta part each, no ground shadow.
3. C2 and C3: the pieces sit on the same 1024 px frame as `room_template.png`, so the game can place them without guessing.

---

## Sheet C1: the sky (file `sheet-c1-sky`) (required)

One picture, landscape 3:2, no white background. The castle view is drawn on top of it, so it must stay **empty**: no castle, no buildings, no islands.

```
Draw ONE wide landscape picture (3:2) of a magical pastel sky for a children's game: a soft gradient from pale peach at the horizon through lilac to light sky blue at the top, many puffy white and pink clouds of different sizes spread out and layered, a few tiny sparkles and stars, a faint rainbow arc far in the back, a few very small far-away clouds near the horizon. Same dreamy cartoon style as the attached castle concept (soft pastel colours, pearly highlights, thick-free soft shapes, no dark outlines in the sky). The centre must stay calm and empty, because game pieces are placed on top: no castle, no islands, no buildings, no birds, no balloons, no ships, no text. Clouds should be kept mostly near the edges and the lower part so the middle is easy to read.
```
Optional night version: add "the same sky at night: deep violet to dark blue, a big soft moon, many glowing stars, clouds lit pink from below" and keep everything else.

## Sheet C2: railing and cloud base for room 1 (file `sheet-c2-railing`) (required)

Two pictures, each on the same 1024 x 1024 frame as `room_template.png` (attach it), so each picture lines up with the room's floor. The floor diamond is the template's 10 x 10 floor: left corner, front corner, right corner, back corner.

**C2a: railing (attach `room_template.png`)**
```
Using the attached grid only as a position and camera guide (do not draw the grid, the diamond or any floor), draw a decorative railing for a floating cloud balcony, on a plain white background. It runs along the TWO FRONT EDGES of the 10 x 10 floor diamond: one long straight run from the left corner of the diamond to the front corner, and one from the front corner to the right corner, meeting in a small ornate corner post at the front corner. Pearly white and gold balusters with curly top rail, small heart and star finials on the posts, pastel pink ribbon bows tied on a few posts, pretty and light, not heavy. Height of the railing: about 4 tiles-heights of the grid (so a child's figure would reach about half of it). Isometric 2:1 exactly as the grid; the posts stand exactly on the diamond edges; nothing drawn outside the frame; no ground shadow; thick dark-brown outline, same sticker style as the attached sprites. RECOLORABLE: the ribbon bows only, in pure magenta #FF00FF (with lighter and darker magenta for shading); nothing else magenta.
```

**C2b: cloud base (attach `room_template.png`)**
```
Using the attached grid only as a position and camera guide (do not draw the grid), draw a thick bank of white and pale pink puffy clouds that the 10 x 10 room floor diamond sits on, on a plain white background. The clouds are only BELOW and OUTSIDE the diamond: they bulge out under the left corner, the front corner and the right corner, with soft rounded lobes hanging down about 3 tiles below the front edges, a few smaller puffs drifting free beside them, and some pearly sparkles. The area INSIDE the diamond stays plain white (the room's floor is drawn there by the game). Isometric 2:1, same soft pastel sticker style with thick dark-brown outline as the attached sprites; no text, no ground shadow, nothing outside the 1024 x 1024 frame.
```

## Sheet C3: platforms and bridges (file `sheet-c3-platforms`) (required)

One sheet of 2 columns x 3 rows on a plain white background, one piece per cell, uncropped, centred, 20 px margin. Attach `room_template.png` (floor diamond as the scale for the platforms) and the castle concept.

```
Draw ONE sheet of 2 columns x 3 rows on a plain white background, one piece per cell, for a children's game about a magical castle floating in the sky. Isometric 2:1 exactly like the attached grid, same pastel sticker style with thick dark-brown outline as the attached sprites. Each piece is a part of the castle's outside; the rooms themselves are drawn by the game on top of the platforms, so every platform top must be flat and empty. The 6 pieces, in reading order:
- Row 1, column 1: CLOUD PLATFORM, large: a thick flat slab of white and pale pink clouds, its flat top a 10 x 10 diamond exactly the size of the attached floor diamond (leave the top plain pale lilac, no objects), with soft cloud lobes hanging down about 3 tiles under the front edges.
- Row 1, column 2: ISLAND PLATFORM, large: a floating grassy island, flat green top the same 10 x 10 diamond (plain, no trees, no objects), rocky pastel underside with a few glowing crystals hanging down and a trickle of water falling off one edge.
- Row 2, column 1: CLOUD BRIDGE, short: a curved little bridge of pearly white stones with a rainbow-coloured arch underneath, about 4 tiles long, ends flat so it can join two platforms.
- Row 2, column 2: ROPE BRIDGE, short: a wooden plank rope bridge with rope hand-rails and small lantern posts, about 4 tiles long.
- Row 3, column 1: SPIRAL STAIRCASE PIECE: a short glittering spiral stair of white and gold steps winding around a slim pearly pillar, about 2 tiles wide and 4 tiles high.
- Row 3, column 2: CASTLE TOWER BASE: a rounded pastel tower base (pink stone with a ribbon of small windows), about 3 x 3 tiles, flat top, so a room can sit on it.
No text, no ground shadow, nothing cropped.
```

## Sheet C4: empty-slot glow (file `sheet-c4-glow`) (required)

Shown where a room can still be bought. Soft and inviting, never scary.

```
Draw ONE sheet of 3 columns x 1 row on a plain white background, one picture per cell, the same 10 x 10 diamond footprint as the attached grid (isometric 2:1), same soft pastel style. Each picture is the same empty spot in the sky, in three states of a magical glow, drawn only as a soft outline: a ring of tiny cloud puffs and pearly sparkles around a floor diamond, the inside of the diamond left plain white.
- Column 1, QUIET: a faint outline of small pale clouds and 3 or 4 sparkles.
- Column 2, AVAILABLE: the same outline but brighter, a gentle warm golden glow around the puffs, 8 or 10 sparkles, and one tiny star floating in the middle.
- Column 3, TOO EXPENSIVE FOR NOW: the same outline, pale lilac, a little drowsy, with two small z-shaped sparkles (shapes only, not letters).
No text, no letters, no ground shadow.
```

---

## Play room set (חדר משחקים): music and rides (the first expansion)

Room theme for all play room art: a bright, cheerful toy-and-music room: pastel yellow, pink and turquoise, musical notes as shapes, balloons, star garlands, with a little circus-and-carnival feeling. Every item below belongs to this room (the room-specific group); the existing 205 items stay usable here too.

### Sheet P1: play room items (file `sheet-p1-playroom`) (required)

| Cell | Item | Footprint | Colour part | Back picture |
|---|---|---|---|---|
| 1,1 | drum set (small, three drums and a cymbal) | 2x2 | drum shells | yes |
| 1,2 | xylophone on stand | 2x1 | the bars | yes |
| 1,3 | guitar on a stand | 1x1 | the body | yes |
| 2,1 | art easel with a rainbow painting | 1x1 | the canvas frame | yes |
| 2,2 | trampoline (round, with a safety net) | 3x3 | the mat | no (round) |
| 2,3 | music stand with notes | 1x1 | the stand's top | yes |
| 3,1 | disco ball on a pole | 1x1 | the ball's band | no |
| 3,2 | beanbag circle (three beanbags) | 2x2 | the beanbags | no |
| 3,3 | puppet theatre (tiny curtained stage) | 2x1 | the curtains | yes |

Front prompt (attach `room_template.png`, `style-refs/ref-cloud-sofa.png`, `style-refs/ref-rocking-horse.png` and `style-refs/cloud-castle-concept.png`):

```
Draw ONE sheet of 3 columns x 3 rows on a plain white background. Each cell holds ONE item for a cute children's play room in a game, centered, in isometric 2:1 view exactly like the attached grid, each item facing front-right, feet on the corners of its footprint diamond. All nine belong to one cheerful toy-and-music room (see the attached castle picture for the mood). The 9 items, in reading order:
- Row 1, column 1: DRUM SET, footprint 2x2. A small child's drum set: one big bass drum, two small drums and a cymbal on a stand, with pastel pearly shells and gold rims. RECOLORABLE: the drum shells (magenta).
- Row 1, column 2: XYLOPHONE, footprint 2x1. A colourful xylophone with rainbow bars on a low wooden stand, two small mallets lying on top. RECOLORABLE: the stand (magenta); the bars keep their rainbow colours.
- Row 1, column 3: GUITAR ON A STAND, footprint 1x1. A small acoustic guitar standing on a little stand, with a ribbon on the neck. RECOLORABLE: the guitar's body (magenta).
- Row 2, column 1: ART EASEL, footprint 1x1. A wooden easel with a canvas showing a simple rainbow and a sun, a little paint palette hanging on it. RECOLORABLE: the frame around the canvas (magenta).
- Row 2, column 2: TRAMPOLINE, footprint 3x3. A round pastel trampoline with a net fence and padded posts, seen from the same camera. RECOLORABLE: the jumping mat (magenta).
- Row 2, column 3: MUSIC STAND, footprint 1x1. A slim stand holding an open sheet with a few simple musical notes drawn as shapes (no letters). RECOLORABLE: the sheet's border (magenta).
- Row 3, column 1: DISCO BALL ON A POLE, footprint 1x1. A sparkly mirror ball on a short pole with a round base, soft pastel reflections. RECOLORABLE: the band around the ball (magenta).
- Row 3, column 2: BEANBAG CIRCLE, footprint 2x2. Three round fluffy beanbags placed close together, each a different pastel colour. RECOLORABLE: all three beanbags in magenta shades (one magenta part).
- Row 3, column 3: PUPPET THEATRE, footprint 2x1. A tiny wooden puppet stage with a curtain and a star on top, two hand puppets peeking out. RECOLORABLE: the curtains (magenta).
Thick dark-brown outline, soft pastel fills, glossy highlights, light from top-left, right side slightly darker. Nothing cropped, 20 px white margin, no ground shadow, no text.
```

### Sheet P2: the piano, 3 levels (file `sheet-p2-piano`) (required)

Centrepiece 1 of the play room. Same footprint and the same four foot positions in every level, so levels can be switched without the piano moving. Footprint 2x4 (the same as the desk). Level 4 and 5 are optional (P2b).

```
Draw ONE piano in 3 levels side by side on one row (3 cells), same camera, same footprint (2 x 4 tiles) and the same position of the base in each cell: the feet stand on the same pixels in every level. Isometric 2:1 exactly like the attached grid, facing front-right, plain white background, thick dark-brown outline, soft pastel sticker style.
- Level 1: a small toy electric keyboard on a plain stand, white keys, a few pastel buttons.
- Level 2: an upright piano in cream with gold trim, a music-sheet holder, a little stool beside it.
- Level 3: a baby grand piano in pearly white with an open lid, gold pedals, a velvet stool, small musical sparkles floating above the keys.
RECOLORABLE: the stool cushion in every level (pure magenta #FF00FF); nothing else magenta. No text, no ground shadow, 20 px white margin, nothing cropped.
```
P2b (optional): "Same, levels 4 and 5 (attach the three finished levels): level 4 a rainbow-painted grand piano with ribbon bows; level 5 a glowing crystal grand piano with a floating halo of notes and sparkles."

### Sheet P3: the carousel, 3 levels (file `sheet-p3-carousel`) (required)

Centrepiece 2 of the play room: a small indoor ride. Footprint 3x3 in every level.

```
Draw ONE carousel in 3 levels side by side on one row (3 cells), same camera, same footprint (3 x 3 tiles) and the same position of the base in each cell. Isometric 2:1 exactly like the attached grid, facing front-right, plain white background, thick dark-brown outline, soft pastel sticker style.
- Level 1: a tiny round platform with a central pole and two small painted horses, no roof.
- Level 2: the platform with a little striped canopy, four painted horses (one is a unicorn), a few star lights.
- Level 3: a grand carousel with a tall tent-shaped roof, flags, string lights, six mounts (a unicorn, a horse, a swan, a dragon, a seahorse, a pony), mirrors and pearly gold poles, sparkles.
RECOLORABLE: the canopy stripes (pure magenta #FF00FF) in every level; nothing else magenta. No text, no ground shadow, 20 px white margin, nothing cropped.
```
P3b (optional): "levels 4 and 5 (attach the three finished levels): level 4 floats a little above the platform on a cloud, with a rainbow ribbon around the roof; level 5 is made of glass and gold with glowing animals and a ring of fireworks-like sparkles."

### Sheet P4: wall and floor looks and the window view (file `sheet-p4-looks`) (required)

The play room's own wall and floor patterns (the game uses them like the first room's patterns) and the backdrop seen through its window.

```
Draw ONE sheet of 4 columns x 2 rows on a plain white background; each cell is a SEAMLESS flat square tile, no perspective, no object on it, no border, for the wall or floor of a cheerful children's play room, soft pastel colours, a subtle pattern only (it will be coloured by the game, so keep a light base):
- Row 1 (WALLS): 1 yellow stripes with tiny stars; 2 pink with small musical notes (shapes, no letters); 3 turquoise with white balloons; 4 cream with a faint circus-tent triangle pattern.
- Row 2 (FLOORS): 1 black-and-white piano-key stripes; 2 pastel checkerboard; 3 soft wooden planks with a few confetti dots; 4 a lilac carpet with a gentle sunburst.
No text, no letters.
```
Window view (one picture, landscape 3:2, no white background, attach the finished C1 sky and the castle concept):
```
Draw ONE landscape picture (3:2) of the view out of a play-room window in a castle floating in the sky: the same pastel sky as the attached picture, with a distant carousel and a gazebo on small clouds far away, a few balloons drifting, and a tiny rainbow. The middle stays calm because the window frame is drawn on top. No text.
```

---

## What I do with the pictures
- Sheets are placed in `art/` and cut with new cutters (`tools/items8.py` for P1 to P3, `slice_sheet.py` where the items are plain), the same idempotent way as the dreamland sheets; pictures become hash-named assets through `externalize.py`.
- C1 and C4 and the window view are used as backdrops and overlays; C2 and C3 are placed by the template's coordinates.
- Back pictures for P1 follow the flow in `GEMINI_PROMPTS_UNICORN.md`.
- Names, prices and room lists for the items are in the plan step for the play room, not here.
