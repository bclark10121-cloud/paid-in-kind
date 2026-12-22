# N17 Paid in Kind: backlog

Updated 2026-12-20 (G4.6). BC decides the order.

Feature numbers such as F16 point at the private feature pool. Piece numbers such as P4 are build pieces, one helper each.

## Done

- Research in two rounds by ten design helpers on Fable 5.2: references and rivals, studio overlap and BC's taste record, two views of the core, four worlds, gameplay, story and names, interface, tech and a pool of 55 features (2026-12-20).
- Plan v1, brief v1 draft and this backlog (2026-12-20).
- The look and sound page (2026-12-20): 18 sketches from 20 made with Gemini fast (about $0.67), three moving start screens and six play screen mockups drawn in code, six music clips from Patch.gg and three stand-in sound reels. Sketch sources and the spend log are in `art_src/look/`.

- 0.1.0 First steps released 2026-12-20: one wing of floor 1 under the onion well. Step, turn, side step, the one press queue and hold to walk. A round key, a door, a lever, a bar gate and a strongbox with the Salt Block. The square view upright and sideways with the step pad and Use. Save on every step, Step motion. The start screen at midday on the pass and the brass paid icon. Seven build pieces plus one review fix round.

## Now

- PAUSED by BC on 2026-12-21. The Game Shelf card is removed. Nothing for 0.2 is built.
- 0.1.0 is out. BC checked the step on his phone: "Step feels right" (2026-12-20).
- When it opens again: 0.2 The map. It needs 2 pictures and 10 models (Meshy in BC's Chrome), then pieces P8 to P13.

## Asked for by BC, not built yet

- A dungeon crawler to explore, collect and chill (2026-11-16).
- A plan for story, gameplay and interface from several agents, on Fable (2026-12-20).
- A backlog ranked over several releases, with the build on Opus and lower models (2026-12-20).

## Before 0.1, in order

| # | Step | Who | Needs |
|---|---|---|---|
| 1 | Done 2026-12-20. BC answers the chat picks: "Yes, recommended" | BC | Nothing |
| 2 | Done 2026-12-20, BC picked. The look and sound page (G0.16): the world, the picture of you, the people, the skin, the font, the start screen, the icon, the card, the music and the tagline | Fable 5.2 | Step 1. About 15 draft pictures, about $0.50 |
| 3 | Done 2026-12-20. The final brief and BC's yes (G4.14) | Fable 5.2, then BC | Step 2 |
| 4 | Done 2026-12-20. The game folder from `tools/new_game.py` with the `driving` starter, the page repo and the override rows | Fable 5.2 | Step 3. The name must be final first |
| 5 | Done 2026-12-20. Art for 0.1: 5 pictures and 8 models | Fable 5.2 with BC's Chrome for Meshy | Step 2 |
| 6 | Done 2026-12-20. Wing 1 as a grid and a thing table, then the seven build briefs | Fable 5.2 | Steps 4 and 5 |

## The releases, in order

One feature each. Built and shipped within a day, straight to the game page and the Shelf card. One area first (G4.13). "Must" ships or the release waits. "Can slip" moves to the next release without harm.

How the models are used:

- Opus 5.5: core rules, 3D maths and anything with tricky state.
- Sonnet 5.5: screens on kit parts, wiring and tests.
- Haiku 5.5: data entry from a design table and filing models.
- Fable 5.2: the briefs, the check of each piece, the art, the gate and the release.
- A piece that fails the design check twice on a lower model reruns on Opus 5.5. Each report names its model.
- The fresh reviewer (G7.14) runs on Opus 5.5 before every release.

### 0.1 First steps (released 2026-12-20)

The feature: stepping on the grid, in a painted wing with real toy models.

| Rank | Item |
|---|---|
| Must 1 | Step, turn, side step, the one press queue and hold to walk (F33) |
| Must 2 | Painted walls, warm light and the onion well as the first room (F52, F53) |
| Must 3 | The square view upright and sideways, with the pad and Use under one thumb (F34) |
| Must 4 | A key, a door, a lever, a bar gate and a strongbox behind bars (F9) |
| Must 5 | The find reveal: the Salt Block, a third of the view tall (F16) |
| Must 6 | Save on every step. Step motion: Slide, Quick or Cut (F35, F37) |
| Must 7 | The start screen scene and the icon from the look page (F54) |
| Can slip | Swipes on the view. The floor card with depth in feet (F42). Voices from the hall as a sound landmark (F40) |

| Piece | Builds | Size | Model | Why this model |
|---|---|---|---|---|
| P1 Rules and stepper | The grid, things, Use, the tick mover and the queue | L | Opus 5.5 | The core. The same result at any frame rate |
| P2 Floor in 3D | Merged walls, things with their motions, haze and light | L | Opus 5.5 | 3D maths and mesh building |
| P3 Models in | Slim 8 models, file the pictures, write credits | S | Haiku 5.5 | One script run per file and a table |
| P4 Play screen | The square window both ways up, the pad, swipes, wiring and save calls | L | Opus 5.5 | Everything meets here, on three input paths |
| P5 Solve bot | The state search and the proof that no state locks a floor | M | Opus 5.5 | A wrong proof gives false comfort |
| P6 Saves and browser tests | The save check, the first save file and two browser tests | M | Sonnet 5.5 | Tests on a settled API, modeled on the starter's |
| P7 Start screen | The painted scene, Midday at the top, with the mule string as its one slow motion | S | Sonnet 5.5 | One screen on a kit part |

- Order: P1, P2, P3 and P7 at once. Then P4, P5 and P6.
- Art: 5 pictures and 8 models.
- Pass marks: the step, solve and day one checks print ok. A new player takes the first find within 60 seconds with no text screen. A 200 press mash drops no step. Under 60,000 triangles and 80 draw calls.
- BC checks on his phone: Does one step feel right in speed? Do quick double taps land? Does the pad sit under his thumb upright? Does upright feel like a keyhole? Do the walls hold up at arm's length? Any queasy feel?

### 0.2 The map

The feature: a map that fills in, with walk by map.

| Rank | Item |
|---|---|
| Must 1 | Floor 1 whole: wings 1 to 3, the stairs alcove and about 120 squares |
| Must 2 | The small map on the play screen, north up (F1). Needs the G5.2 row |
| Must 3 | The big map: marks by shape, the open marks list and a line from each pulled lever to its gate (F2) |
| Must 4 | Tap a walked square to walk there (F3) |
| Must 5 | Latch doors, so each wing ends back at the stair hall (F10) |
| Must 6 | Each wing has its own wall picture, sign and one prop you can name (F4) |
| Can slip | The "Where was I" card on Continue (F35). A third chalk stroke at each crossing you have walked (F6) |

| Piece | Builds | Size | Model | Why this model |
|---|---|---|---|---|
| P8 Map rules | Squares seen, marks, lever lines, percent and the walk path | M | Sonnet 5.5 | Clear rules with a check for each |
| P9 Map panels | The small map and the big map with a marker | M | Sonnet 5.5 | A screen on kit parts |
| P10 Floor 1 whole | Three wings and their finds as data | S | Haiku 5.5 | Entry from a table. The floor and solve checks catch slips |
| P11 New thing kinds | Latch doors, barred windows and the pull ring in rules and view | M | Opus 5.5 | A one way door is where a locked state hides |
| P12 Wiring | The map on the play screen, the map tap, the Menu row, save fields and one browser test | M | Sonnet 5.5 | Wiring on a contract set in 0.1 |
| P13 Models in | Slim 10 models, credits | S | Haiku 5.5 | The same job as P3 |

- Order: P8, P9, P10, P11 and P13 at once. Then P12.
- Art: 2 pictures and 10 models.
- Pass marks: the solve check is ok for all of floor 1. The bot's longest walk with nothing new is under nine steps. Walk by map never enters an unseen square. A full walk reads 100 percent.
- BC checks: Did he ever lose his bearings? Can he read the small map upright? Is walk by map faster than the pad?

### 0.3 The hall

The feature: finds pay. Three in the window brings the first tool.

| Rank | Item |
|---|---|
| Must 1 | The hall on the same grid, with five windows. One press sets every new find (F22) |
| Must 2 | The pips, and Marit at the hatch. At three in the window she lends the onion hook (F23, F29) |
| Must 3 | The hook pulls floor 1's ring. The gate rises and the Copper Bar is behind it |
| Must 4 | The key ring at the edge of the view holds keys and tools (F27) |
| Must 5 | Go up to the hall from the map, free and instant (F3) |
| Must 6 | The Weighed door shows its count: "3 of 4 in the window" (F18) |
| Can slip | Receipt the goat on the table. The first change to the hall as it fills (F25) |

| Piece | Builds | Size | Model | Why this model |
|---|---|---|---|---|
| P14 Hall rules | Sets, windows, pips, set out with one Use, the tool at three, tool things, go home and flags across floors in the rules and the bot | L | Opus 5.5 | State across floors that the bot must follow |
| P15 Hall data | The hall floor, the sets, Marit, the hook and her lines | S | Haiku 5.5 | Entry from a table |
| P16 Hall view | Finds in the windows, the pips, Marit placed and the door's count plate | M | Sonnet 5.5 | Placement from data with a look check |
| P17 Wiring | Go home on the map, the talk box for Marit, the hook on the ring, save version 2 and one browser test | M | Sonnet 5.5 | Wiring plus a save step on the kit store |
| P18 Models in | Slim 7 models, credits | S | Haiku 5.5 | The same job as P3 |

- Order: P14, P15, P16 and P18 at once. Then P17.
- Art: 1 picture and 7 models, with Marit and Receipt among them. BC sees both on the look page first.
- Pass marks: from an empty slot the bot sets three finds, takes the hook and opens the ring's gate. A save from 0.2 loads with its finds and can set them. A player holds the hook within about 12 minutes.
- BC checks: Does setting a find feel like a reward? Does the hook send him straight to the ring he saw at 20 seconds? Does the hall feel like a place and not a museum? Does the talk box cover Marit's face?

### 0.4 False panels

The feature: fair secrets, hints that open after a wait and the journal.

| Rank | Item |
|---|---|
| Must 1 | Two false panels on floor 1, each with two tells. The room shaped hole in the map (F11) |
| Must 2 | Nudge on request. It pulses by itself after 90 seconds with no progress (F36) |
| Must 3 | The journal: Finds, Floors, People and Notes (F19) |
| Should 4 | Do it for me, after two minutes (F39) |
| Should 5 | Clear secrets: a plain crack and a buzz when you face one (F38) |
| Can slip | The third chalk stroke, if it slipped from 0.2 |

| Piece | Builds | Size | Model |
|---|---|---|---|
| P19 Secrets and the hint clock | False panels and tells in the rules. The bot's next step feeds Nudge and Do it for me | M | Opus 5.5 |
| P20 Hints on screen | The Nudge pulse, the Hint row, Do it for me and the Clear secrets setting | M | Sonnet 5.5 |
| P21 The journal | Four tabs on kit list parts, with an outline for a thing not found | M | Sonnet 5.5 |
| P22 Data | The two panels, the hidden room, the cache, the hints and two notes | S | Haiku 5.5 |
| P23 Models in | Slim 3 models | S | Haiku 5.5 |

- Pass marks: the floor check proves two tells per secret. The idle script finds no stretch over 20 seconds. Do it for me follows the bot's own route.
- BC checks: Did he find a secret without checking every wall? Did a hint come before he got annoyed?

### 0.5 The second floor

The feature: Later, with plates and weights. The first set fills and its door opens.

| Rank | Item |
|---|---|
| Must 1 | Floor 2 and its five set pieces. The stair glide, the floor swap and the floor card (F42) |
| Must 2 | The floor plate and the weight, one in hand at a time (F12) |
| Must 3 | The Nail Keg fills the Weighed. Its door opens on floor 1 and the Anvil waits behind it (F18) |
| Must 4 | The stairs offer every stair hall reached (F3) |
| Can slip | A steady sound in a fixed place on each floor (F40) |

| Piece | Builds | Size | Model |
|---|---|---|---|
| P24 Plates and weights | Both in the rules and the bot, with the carry slot | L | Opus 5.5 |
| P25 Stairs and sign doors | The floor swap, the floor pick and sign doors that open | M | Opus 5.5 |
| P26 Motions and view | The new things, the great balance and the floor card | M | Sonnet 5.5 |
| P27 Wiring | The carry slot, floor tabs on the map, save version 3 and one browser test | M | Sonnet 5.5 |
| P28 Floor 2 data | The floor from the design tables | S | Haiku 5.5 |
| P29 Models in | Slim 10 models | S | Haiku 5.5 |

- Pass marks: the solve check is ok with a weight left anywhere. The floor swap shows no dead screen over two seconds. Texture memory is measured and under 250 MB in the browser.
- BC checks: Is the plate and weight clear with no text? Does the door opening feel earned? Does going down feel like progress?

### 0.6 Visitors

The feature: rumors, Tovi and the jack handle.

| Rank | Item |
|---|---|
| Must 1 | Tovi at nine in the window, with the jack handle. Winch gates open (F23) |
| Must 2 | The map pulses every matching thing when a tool arrives |
| Should 3 | Rumors at 6 and 12. A rumor marks one hidden room on the map (F24) |
| Should 4 | The Table sits down at 12 |
| Can slip | The hall changes for good at set counts (F25) |

| Piece | Builds | Size | Model |
|---|---|---|---|
| P30 Payout rules | The counts, rumors that move, the second tool and winch gates in the rules and the bot | M | Opus 5.5 |
| P31 People in the hall | Tovi and the Table on the kit story and talk box. Rumor marks on the map | M | Sonnet 5.5 |
| P32 Wiring and tests | Toasts, the People tab and one browser test | M | Sonnet 5.5 |
| P33 Data | People, talk, rumors and the tool | S | Haiku 5.5 |
| P34 Models in | Slim 5 models | S | Haiku 5.5 |

- Pass marks: each payout comes at the right count. The solve check is ok with and without each tool. No talk blocks play.
- BC checks: Does a new face in the hall make him want to look? Does a tool send him back to a place he remembers, in under five seconds by map?

### 0.7 The bench

The feature: paids buy nine small steps.

| Rank | Item |
|---|---|
| Must 1 | Paids in jars and small strongboxes on floors 1 and 2 (F32) |
| Must 2 | Nenna's bench: Stride and Chart, three steps each, one press to buy |
| Should 3 | The Hearth line: each step fills one pip |
| Can slip | Dots for unopened jars, the last Chart step (F5) |

| Piece | Builds | Size | Model |
|---|---|---|---|
| P35 The bench panel | Three lines on the kit collect piece | M | Sonnet 5.5 |
| P36 Effects and wiring | Stride in the tuning, Chart on the map, Hearth pips, pickups, toasts and tests | M | Sonnet 5.5 |
| P37 Data | 22 spots of paids, the bench lines and Nenna | S | Haiku 5.5 |
| P38 Models in | Slim 5 models | S | Haiku 5.5 |

- Pass marks: a purchase saves at once. A save edited to a wrong count loads safely. The bench works with the controller alone.
- BC checks: Is there something he wants to buy? Does the hall still feel like no job at all?

### 0.8 The third floor

The feature: Quarter To, with seals, notes and the letter knife.

| Rank | Item |
|---|---|
| Must 1 | Floor 3 and its five set pieces. The Striker's room |
| Must 2 | The Worn fills and its door opens on floor 2 |
| Should 3 | Wax seals, and Bas with the letter knife at 15 in the window |
| Should 4 | The masons' carved notes. A note points to a place and never holds the only answer (F13) |
| Can slip | The chute, once, down from floor 3 (F14). Pim's rumor at 18 |

| Piece | Builds | Size | Model |
|---|---|---|---|
| P39 Seals and the chute | Both in the rules, with the third tool | L | Opus 5.5 |
| P40 The bot across floors | The chute wing entered from above and a pace run of the whole area so far | M | Opus 5.5 |
| P41 Motions and view | Seals, the chute glide and the Striker's room | M | Sonnet 5.5 |
| P42 Wiring and tests | Bas and Pim in the hall, the Notes tab and one browser test | M | Sonnet 5.5 |
| P43 Floor 3 data | The floor from the design tables | S | Haiku 5.5 |
| P44 Models in | Slim 12 models | S | Haiku 5.5 |

- Pass marks: the solve check is ok for the chute wing entered from above. No weight can be lost. Each tool's count is reachable without that tool.
- BC checks: Is the chute fun and safe? Are the notes enough of a clue?

### 0.9 The bottom room

The feature: Hers, the last door and the Desk.

| Rank | Item |
|---|---|
| Must 1 | Floor 4, its five set pieces and its two centre pieces. No new puzzle pieces |
| Must 2 | The last door takes the four Argued pieces. Behind it: her desk, the last page and the List |
| Must 3 | One new line for each person in the hall. The sealed stair behind the desk |
| Can slip | The Table's second rumor at 21 |

| Piece | Builds | Size | Model |
|---|---|---|---|
| P45 The last door | The ending state and a bot run of the whole area | M | Opus 5.5 |
| P46 The ending | The Desk, the last page and the new lines | M | Sonnet 5.5 |
| P47 Wiring and tests | A browser run of the whole area. Every old save loads | M | Sonnet 5.5 |
| P48 Floor 4 data | The floor from the design tables | S | Haiku 5.5 |
| P49 Models in | Slim 12 models | S | Haiku 5.5 |

- Pass marks: the bot plays from an empty slot to the last door in about 40 minutes of steps. Every save from 0.1 to 0.8 loads.
- BC checks: Does the last door feel earned? Does he want what is behind it?

### 0.10 The hook

The feature: reasons to come back.

| Rank | Item |
|---|---|
| Must 1 | Three stars a floor and percent on the Menu, Records and the slot list (F41, G4.18) |
| Must 2 | The ten final achievements and the stats page (G4.10, G4.11) |
| Must 3 | The full name check (G4.8) and fresh page pictures (G1.13) |
| Should 4 | Daily goals (F44, G4.19) |
| Should 5 | Player level with looks only (F43, G4.20) |

| Piece | Builds | Size | Model |
|---|---|---|---|
| P50 Goals and level | Both as save state, with the date as the seed | M | Opus 5.5 |
| P51 Stars and percent | On the Menu, Records and the slot list | M | Sonnet 5.5 |
| P52 Achievements and stats | Ten achievements on the kit | S | Sonnet 5.5 |
| P53 The page | Page pictures, How to play and the game page text | S | Sonnet 5.5 |
| P54 Data | Star goals and the ten daily goals | S | Haiku 5.5 |

- Pass marks: 100 percent is reachable, about 70 minutes by the bot's count. Stars never lock a floor.
- BC checks: Does the slot list make him want the last few finds? Is the Shelf card picture the best room?

## The count

| Model | Pieces | Share |
|---|---|---|
| Opus 5.5 | 14 | About a quarter |
| Sonnet 5.5 | 22 | About two in five |
| Haiku 5.5 | 18 | A third |
| Total | 54 | Plus ten reviewer runs on Opus 5.5 and about ten small fix pieces |

## If the first area runs long, cut in this order

1. The Hearth line at the bench. Pips then count finds only.
2. The chute. Floors then need not stack, and the bot proves one floor at a time.
3. The rumors. Those payouts give 10 paids each.
4. The letter knife and the seals. Their find moves into a locked room.
5. Floor 4. The last door moves to floor 3 and floor 4 returns as the first release after the area.

Do not cut the painted walls, the map on the play screen or Nudge. BC's record asks for all three.

## Ideas to choose from (BC picks by number)

1. His. A second area: the four floors of the treasurer before Twice. He trusted weights more than keys. Needs BC's yes on the first area (G4.13).
2. The Wet Wall. A second area where sluice gates open doors and the tolls sit wrapped in oilcloth.
3. The Gate. Up, not down: the gate tower where the paids were stamped, with wind and a view down both sides.
4. The treasurer's own set (F20). Five more pieces for hunters, behind secrets that need every tool.
5. The oil can. A fourth tool from Pim that frees seized levers.
6. Receipt downstairs (F26). The goat stands beside a false panel you have not found. Standing poses only.
7. Your own pins (F7). A flag you drop on any map square as a note to yourself.
8. Sounding. A bench line: a soft knock when a secret is near.
9. Far sight. A bench line: the view reaches two squares further.
10. Second walk (F49). The area again with every tool from the start and the finds in new fixed places.
11. Photo mode (F50). The kit's photo mode for the built rooms and the hall.
12. The Christmas toggle (F55, G4.5). Greenery on the hall beams and snow down the daylight wells.

## Later

- Delgado's storage building and the Colonial playhouse as worlds. The floor files and the rules would carry over.
- A grid step starter in `templates/starters/`, once a second game wants one. Needs BC's yes.

## Not planned (they break the pillars)

- Foes, traps, health and any loss (pillar 3, G4.1).
- A light that runs out, hunger or any clock (pillar 3). BC picked "the lamp never runs out" for Make Room.
- Random floors each trip. A map has no worth when the floor is gone tomorrow, and the bot cannot prove each floor.
- Drawing your own map by hand. The fun would rest on a twist, and a thumb cannot match a stylus.
- Push blocks, spinners, teleport squares and hidden wall buttons. They exist to confuse, and this view already costs bearings.
- Selling finds, copies and gear with stats. Nothing fights, so nothing needs gear.
- A hall you furnish and arrange, or a shop to run. BC cut the chore half from three games.
- A star or a record for the fewest steps. It punishes looking around.
- Tools whose use the game hides. BC's record says never unclear.
- A floor editor. The bot cannot prove a player's floor.
- Purchases, ads and wait timers (G6.13).

## Decisions from BC

- 2026-11-16, 11:17 PM: added N17, "dungeon crawler, but explore, collect, chill". Calm rules apply.
- 2026-12-20: "N17". Picked to plan.
- 2026-12-20: "Take time and devleop a plan by deploying multiple agent to define a story, gameplay, ui/ux.  Im using fable to do this part and with shift to opus for the work."
- 2026-12-20: "Build a backlog and prioritize over multiple releases, then we can shift to opus and other lower models to do the work based on your suggestions". Read as his call to name a model per build piece on N17. It still needs his yes as a G0.17 override row.
- 2026-12-20: "Yes, recommended", in answer to "Take the recommended picks for N17, or pick each one yourself?". The six picks: the first person step view with no monsters, the toll keep, finds that pay with doors, tools and the bench, the name Paid in Kind, the override rows G5.2, G5.3, E4.1 and G0.17 and one more game in motion.
- 2026-12-20, look and sound picks pasted from the decision page: APK icon one brass paid. The place the toll keep. The picture of you the hands and the ring. The people in soft clay. Start screen Midday at the top. Skin the counting cloth. Title font Germania One. Art clean toy render. Shelf picture Seen and not yet reached. Start screen music Midnight Tale. Gameplay music Teller of the Tales. Sounds stone and brass. Help waits for you. Phone controls the step pad and Use. Tagline "A stone keep full of locks. Nothing in it bites." Name Paid in Kind. Next area The Wet Wall.
- 2026-12-20: "Start N17 Paid in Kind." Steps 4 to 6 and the build and release of 0.1, on Opus 5.5.
- 2026-12-20: "Step feels right", in answer to "Does one step feel right on your phone?". This opens 0.2 The map.
- 2026-12-21: "lets pause this game and delete from the gameshelf". The card came off The Game Shelf. The game page stays up.
