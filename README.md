# Lore Book

Home for V's party RPG: a campaign picker plus one folder per campaign. Separate from Crucible Legends and Toybox Worlds.

"Lore Book" is the repo name used as a working title.

## Links

- Campaign picker: https://vzesty7.github.io/Lore-Book-/
- Thornmarch demo: https://vzesty7.github.io/Lore-Book-/thornmarch/
- Test builds: https://vzesty7.github.io/Lore-Book-/test/
- Thornmarch Codex: https://vzesty7.github.io/Lore-Book-/codex/

The links work once GitHub Pages is turned on for this repo (Settings > Pages > Deploy from a branch > main).

## Layout

| Path | What it is |
| --- | --- |
| `index.html` | Campaign picker. A plain list for now; the roamable hub replaces it at the same address later |
| `thornmarch/index.html` | The Thornmarch demo, copied unchanged from the Claude artifact "Thornmarch Demo" |
| `test/` | Where new versions land first, using the same folder names (`test/thornmarch/`, and so on) |
| `test/thornmarch/index.html` | The Thornmarch test build (24 Dec 2026: behind the cave under the Thornspire, the Root Gate, a look test of the dungeon's first place (a place and a view only: no fights, no way further down); the Reed King's Rest moved north of Kell's Hunting Camp and is found by an event's skill checks or a map, not rolled; 23 Dec 2026: the Veil's new crest (Crimson Heart), 21 new pieces of gear and a travelling merchant who travels, rotates his stock and holds pieces, all of it in the playable build since the morning of 24 Dec; earlier, 20 Dec): set prices, the bigger map and the south land, the three random encounters, Jin's dadao and his fight animations, Jin's own wares (sash, plume, teas and ash, the Dadao prize), three more hidden chests a run in the south land and the bandits' bait chest, Old McGee's shack (the first edge dungeon: two rooms of bandits and a stash), the ruined monastery (the second: the gargoyle Grimlocke, who asks you to leave or fights), the mossy cavern (the third: a dryad den, then water spirits among pools), and the Reed King's Rest (the fourth: three rooms, bound spirits and grave posts, a boss who changes mask every round) |
| `test/thornmarch/?preview=jin` | The same test build opened as a move preview: straight into Jin's duel with a button per move. Looks only; it writes nothing to storage |
| `codex/index.html` | The Thornmarch Codex: art gallery, bestiary, armory, props and change notes. One self-contained page |
| `manifest.webmanifest`, `icons/` | Lets the picker be added to a phone Home Screen as an app |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## How an update works

1. The new version of a campaign is saved under `test/` (for example `test/thornmarch/index.html`).
2. V plays it from the Test builds link.
3. When V approves it, the same file replaces the playable one (for example `thornmarch/index.html`).

Adding a campaign means adding one folder and one entry on the picker.

## Saves

- Each game saves into the browser's storage on the device it is played on. GitHub Pages serves files only, so there are no accounts and no cross-device sync here.
- Everything under this repo shares one storage area in the browser. A test build therefore reads and writes the same saves as the playable build unless it is given its own save names.
- `test/thornmarch/` has its own save names: a small script at the top of the page stores its saves under `tm-test:` plus the game's name. Until it has written a save of its own it reads the playable build's, so a test can carry on from the current run, but it never writes over or deletes the playable build's saves. The script stays in the test copy only; it comes out when the file is promoted to `thornmarch/`.
- The Thornmarch demo also has account saves and a fight log that only work inside claude.ai. Here it falls back to device saves, and fights are not uploaded to that log.

## Codex

- `codex/index.html` started as the Claude artifact "Thornmarch Codex" (last full rebuild 13 Nov 2026, with change notes to 10 Dec).
- On 20 Dec 2026 the three wanderers (Jin Haoran, Ser Aldric, the verdant hare), the Wild Shrine props, Jin's bestiary entry and the new set prices were added by hand. Its place lists, screenshots and the fight simulator's rules are still from the last full rebuild.
- Later on 20 Dec Jin's card was rebuilt for his new figure (the dadao and jointed arms). His card shows the blade at rest and the two-handed stance; the phoenix and lotus fire show only in the game.
- Old McGee's shack was added the same day: its place entry, its three pieces of loot in the Armory and a change note.
- The ruined monastery and Grimlocke were added the same day: his Bestiary card, his four pieces in the Armory, the place entry and a change note.
- The mossy cavern was added the same day: the naiad and the Tidebound in the Bestiary, its three pieces in the Armory, the place entry and a change note.
- The Reed King's Rest was added the same day: the Reed King, the Mound Warden, the Mask Spirit, the three bound spirits and the Grave Post in the Bestiary, its four pieces in the Armory, the place entry and a change note.
- Later the same day: edge dungeons went back to two a run (of four); the Urn of the Ravenous Spirit joined the Reed King's pool (two of five drop); the naiad and the Tidebound were redrawn from V's Water Elementals concept sheets.
- Later still: the water elementals were named Naiada Evaw and Vada El'mar (one of each in the pools); defeating both within two rounds of each other also gives the Twin Flows; the Urn can only drop for a party that left an offering.
- 21 Dec: the Urn of the Ravenous Spirit is earned for certain by leaving an offering at all three places in the tomb and defeating the Reed King; Naiada Evaw's and Vada El'mar's HP now rises with party level.
- 21 Dec, later: the Urn comes as a third piece on top of the Reed King's two; Naiada Evaw's and Vada El'mar's damage rises with party level as well as their HP (no extra elementals join).
- 21 Dec, later still: the Reed King's full title is the Reed King Revenant (his card, fight and sheet carry it).
- 21 Dec, art: the Nemesis redrawn from a new concept sheet (it shared a hood-and-eyes drawing with the Harbinger); shoulder scales fixed to the body; an Ascended pulse on its halo, eyes and gems. Codex updated.
- 21 Dec, art: the Paragon redrawn from a new concept sheet; every Zealot's Ascended form reworked (larger realm forms that move, bits circling the hero, a ground wave, motes beside the figure, a pulse for the Paragon). Codex updated.
- 21 Dec, art: the Aether Ascended form is a storm (clouds, lightning, wind); it had shared its wings with Zenith. Its lightning strikes and flickers; it is not drawn still.
- 21 Dec, rules: the Verdict Longbow is a set piece only (a new Nemesis is no longer handed it); it deals 2, plus 2 against an enemy carrying its wielder's own debuff or mark. The Nemesis's ranged weapon attack and ranged weapon actions have a 30% chance to destroy 1 Tenacity pip. Codex updated.
- 21 Dec, later: a new Nemesis is handed a plain bow, the Oath Bow (the hammer goes to the bag). New rare bow, the Thorn Arc (3 physical, Might 4; Thorn Burst: 1 to the target and each enemy beside it, Retaliation 1 until your next turn), dropped by thorn dryads or found in hidden chests and other random loot. Codex updated.
- 21 Dec, evening: two new crossbows. Sparklock Crossbow (Wits 6; Flashpoint: a weapon attack that also detonates), sold by the Firebeard Machinist; Rangefinder Crossbow (Wits 5; each shot in a row at the same enemy deals +1 more, up to +2), sold at the market's guild stalls. Codex updated.
- 21 Dec, night: the Deadeye is reworked. An ammo belt replaces the Called Shot menu (Load, a secondary action, readies a special shot for the next ranged weapon attack; six kinds, one sold by the Firebeard Machinist), and Overwatch replaces Fade Away (once a round the Deadeye shoots the Marked enemy before it attacks). Codex updated.
- 21 Dec, late: on V's word the test build became the playable build (`thornmarch/`): everything above is in the game. The playable page keeps a one-time copy of the saves it finds before it first runs, since an older save is re-fitted to the larger map when loaded.
- 22 Dec, test build only: the class sets of the redrawn classes sit on the new art (Paragon's Aegis and The Verdict recoloured for the new Paragon and Nemesis in every realm). Codex updated.
- 22 Dec, codex only: the Armory has a Class sets view (each class set worn, beside the same hero without it; tap to open the look on the hero's page, in every realm for the Zealot and the Invoker). Every hero look was redrawn from the game (the Rogue's art and the Deadeye's crossbow had fallen behind). The World page shows the realm crests as a preview: they are placeholders and not in the game. Reloading the codex on the Armory tab or on a hero's page no longer leaves it blank. The game builds are unchanged.
- 23 Dec, 20:25, codex only (V): the Veil is shadow and also blood. V: it is the shadowy realm that covers the in-between, and blood in a way; vampires and such dwell and thrive there. The codex's Veil line says so. Four shadow-and-blood versions of the Veil mask (Crimson Heart, Blood Veil, The Sanguine Mask, Dusk & Blood, from V sheet) are drawn under Realm crests to choose from; at 20:35 and 21:31 V asked for them sleeker and closer to his sheet and they were redrawn by hand; at 21:37 he said they were straying further from his pictures, so the four are now traced from his own pictures (cut out, mirrored, outlines fitted with curves; the small second mark under each mask is left out). Nothing in the game has changed: its Veil crest is still the Silent Mask until V picks.
- 23 Dec, 22:07, test build (V: "Think mask one looks good let's make it official"): the Veil's crest is Crimson Heart, the first of his sheet's four masks, traced from his own picture: a violet mask with a red stone in the brow and a red sliver under each cheek. It replaces the Silent Mask (approved 22 Dec) on a Veil Paragon's shield and a Veil Nemesis's banner; at 22:26 V asked for it larger and more vivid, so on the shield it is larger and sits above the middle, on the banner it runs the width of the cloth, the small copy is drawn bolder, and its violet is the realm's bright lilac with a brighter crimson. Approved by V. The playable build keeps the Silent Mask until it is next updated. The codex keeps the Silent Mask and the three masks not chosen under Realm crests.
- 24 Dec, 07:34, test build (V, with screenshots of the large crest: "Are we able just attach this or nearly similar"): a Veil Paragon's shield and a Veil Nemesis's banner now carry the whole Crimson Heart crest, sheen and all, scaled down, in place of the simplified flat copy. The playable build is unchanged.
- 24 Dec, 08:40: on V's word ("Update") the test build became the playable build (`thornmarch/`): the Veil's Crimson Heart crest, the 21 new pieces of gear and the travelling merchant who travels are in the game. A run saved in the 22 Dec game loads in it (checked in a headless browser: same party, gold and place; a shop and a fight work).
- 24 Dec, 10:16, test build (V): the Reed King's Rest moves north of Kell's Hunting Camp and is no longer one of the rolled edge dungeons. It stands in every run, hidden, and is found by an event near it (the best hero tries Spirit at −30, with +15 for Invoker, Zealot and Shaman, or Lore at −40, or Wits at −40, each once a day) or by a map that a night's rest at the Abandoned Camp has a 40% chance to turn up. The rolled pool is three and a run still gets two. V gave the shape; every number is a placeholder. Also fixed: a refresh of enemy posts that was still running when the party changed map could raise an error; it now stops cleanly. Not in the playable build.
- 24 Dec, 12:37, test build (V: "Ok let's do one and entrance on north of map there"): the epic dungeon will be under the Thornspire. Only its way in is built: a spur off the Thornspire's approach trail runs north to a cave at the mountain's east foot ("A cave under the roots"), which says the way down is not built yet. Placeholder spot, look and words. Not in the playable build.
- 24 Dec, evening, test build (V: "I want a much more impressive environment than usual", "panoramic vista views and almost like a short cinematic look", with three concept sheets): a look test of the dungeon's first place, the Root Gate, behind the cave. A lamp-lit passage, a colossal split stone gate bound in thorn, a tongue of rock out over a great shaft, and the shaft with the four places below it (the Rootways, the Glass Caverns with the Lithari's ruined hold, the Quiet, the Heart with its great crystal and the two storms' lightning). Two camera moves, each skipped by a tap: an arrival shot at the gate, and a 26-second flight down the shaft that names the four places (it starts by itself the first time the party walks out along the tongue, and can be seen again at the tongue's end). New for the engine: a dungeon map with real depth, a far haze, 3D scenery, the Overlook's flying camera underground. No fights, puzzles, loot or way further down. All placeholders. Never tested on a phone. Not in the playable build.
- 23 Dec, 18:44, test build only (V): the merchant stays about a quarter of a day in each place: he moves on at every change of the time of day (morning, day, dusk, night), one stop along his round, and each new day starts one stop further along. His stock rotates: four of his own nine and three of the six new pieces are out at a time, and they change each time he sets out his wares. For 10 gold he holds one piece for you until you buy it. He still trades in the morning and by day only. Placeholders: one time of day per stop, the order, how the stock steps, the 10 gold, one held piece at a time, the board's words. Codex updated. The playable build is unchanged.
- 23 Dec, 12:19, test build only (V): the travelling merchant travels: he and his wagon move between his pitch on the east road, Brackenford, Wenna's Hut and the Abandoned Camp, and a board at his empty pitch says where he is. No relic tier, no second merchant. The Hexsteel Saber is cut (a test run holding one gets 130 gold back). Rapier & Buckler: the 1 less comes off the next physical attack before Guard, and an attack cut to nothing spends no Guard. Codex updated. The playable build is unchanged.
- 23 Dec, morning, test build only: new gear that fills gaps (22 pieces at first, 21 since the Hexsteel Saber was cut at midday: 10 weapons, 6 armours, 5 trinkets), all placeholders: the first Spirit wand, Finesse and Spirit shield weapons, a Wits melee weapon, a Finesse heavy weapon, a hammer that hits with physical and magic, mid-priced robes, armour against Bleeding, Burn and Weaken, Might and Lore check trinkets. Sold at Brackenford market and its guild stalls, found in hidden chests and on the road; the travelling merchant carries three of six of them a run. Codex updated. The playable build is unchanged.
- 22 Dec, 22:10: V approved The Verdict's look (ashen steel, the face plate), its eye flash and flicker on Ascending, and the Void and Veil crests. No change to the builds; the test page and codex say so. Still placeholders: the other six crests; the sets' rules and numbers.
- 22 Dec, 21:17, PLAYABLE build: on V's word the test build went into the game (thornmarch/). In it now: the realm crests on the Paragon's shield and the Nemesis's banner, Fathom's colder blue, the class set looks on the redrawn classes, The Verdict's new look and its eyes on Ascending, the Aether crest without its small star. Saves carry over (no change to the save's shape). Codex: its talent calculator and sim now run on today's rules (they ran on a 13 Nov copy), and an audit against the game added four quests, three hidden places, the events, the statuses, Torvik's card, the Cryomancer's second phase and three Molds.
- 22 Dec, 20:22, test build only: the Aether crest's small star (it read as a little rhombus) is removed.
- 22 Dec, 19:15, test build only: with The Verdict worn, the Nemesis's eyes flash white on Ascending and flicker while Ascended (a placeholder).
- 22 Dec, evening, test build only: The Verdict's new look (realm colours and crest kept, ashen steel plate, a new face plate from the hood study; the face plate is a placeholder). Fathom's colder blue now also on the Invoker, the Warlock's Fathom patron and the Shaman's Fathom totem. Codex updated.
- 22 Dec, afternoon, test build only: realm crests are in (placeholders): the Paragon's shield and the Nemesis's banner carry their realm's crest. Fathom is a colder blue on the Zealot, so it no longer looks like Pool (the Invoker, the Warlock's patron and the totem still use the old blue). Paragon's Aegis keeps its set colours; the crest keeps the realm's. The Verdict's new look is still being chosen and is not in the build. Codex updated.
- Also on 20 Dec Jin's wares (three items, five consumables) were added to the Armory, with a change note for them and for the south land's chests. The codex's chest counts and place lists still show the old map.

## Thornmarch build on file

- Source: Claude artifact "Thornmarch Demo", version `1797043478-3794` (last changed 12 Dec 2026)
- SHA-256: `3d223f63d2c7c506adc987cdc7246a125967727798a7c9832b018d5cf30f04d8`
