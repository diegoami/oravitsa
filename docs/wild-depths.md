# Proposal: the wild depths — rarer beasts, folklore spirits and deeper caves

Status: **proposal only, nothing implemented.** Written 2026-12-05 at the
owner's request ("a world where if you explore enough you can find more
threatening animals and mythical monsters, on the surface and even more in
dungeons"). Every number below is a starting value for playtesting, not a
commitment. The open decisions in [Decisions for the owner](#decisions-for-the-owner)
come before any code.

**Owner decisions, 2026-12-05:**

1. **Spirits are a third class.** Nobody kills them. Oravitsa either
   **banishes** them with her existing skills or **gives them what they want**:
   food, or new **offering items** she picks up in the world (§4).
2. **The threat ceiling rises, but still without health or death.** For now
   the new creatures bring **bigger stuns and bigger scares** (§2.0).
3. **Assets: free first.** Use free (CC0) assets wherever possible. Otherwise
   use the generation prompts in [Appendix A](#appendix-a-generation-prompts)
   with image and 3D APIs, and repeat the workflow used for Oravitsa's walk to
   get animations (§7.3).

## Goal

At the moment the endless woods feel about the same at 200 m and at 5 km. The
goal is for distance and depth to **mean something**:

- The further Oravitsa walks from her cottage, the wilder the woods: bigger
  beasts first, then signs of the uncanny, then rare creatures from Finnish,
  Swedish and Ukrainian folklore. The setting already uses those cultures for
  its place names (`place_names.gd`).
- Caves get deeper, and the deepest levels hold guardian creatures.
- Discoveries are kept: a bestiary, relics with lasting effects, and lairs
  marked on the world map. Exploring is its own reward.
- **The cosy contract stays intact.** There is still no health, no player
  death and no lethal combat by Oravitsa. A threat costs time, food, a pet's
  company or her bearings, and the new creatures stun and scare her for
  longer than today's animals (§2.0), but never take her life. Every creature
  has a non-violent answer (Sling, Shoo, Slow, Cure, a banishing, an
  offering, a ritual, terrain, a mount or a pet).

## 1. Wildness tiers

A **wildness tier** for each absolute 256 × 128 m landmark region, computed
from that region's centre:

```
d      = distance from the starting cottage (absolute metres)
base   = 0 if d < 1000; 1 if d < 3000; 2 if d < 6000; 3 otherwise
jitter = random_at(region, SALT_WILD) → −1 (12%), 0 (76%), +1 (12%)
tier   = clamp(base + jitter, 0, 3)  // except tier 0 never inside 600 m
```

The tier comes from absolute coordinates only, like hamlets, caves and names,
so it never changes with streaming, rebasing or loading and needs **no save
data**. The jitter creates occasional "wild pockets" near home and "quiet
valleys" far away, so the world doesn't read as concentric rings.

| Tier | Name | Surface | Caves |
|---|---|---|---|
| 0 | Home woods | Today's wildlife and density | Two levels, as today |
| 1 | Old forest | + brown bear, wolf pack leader, elk bull. Omens appear (§3) | Some caves reach level 3 |
| 2 | Deep wilds | + rare surface spirits (§2), seeded lairs, rune stones | Level 3 common, level 4 possible |
| 3 | Edge of the tales | + one legendary creature per 2 × 2 km "dominion" | Level 4 with a guardian creature |

**Make it readable before it's dangerous.** Each tier also changes the scenery
in `landscape.gd`: more moss and darker pines from tier 1; fewer hamlets
(tier 2 halves the crossing chance, tier 3 has none); carved rune stones and
offering shrines as new landmark kinds. A signpost to a tier-2+ place adds a
small mark ("Hiidenkirnu ✦ · 540 m"). The local and world maps tint the
ground a little colder per tier, after discovery only.

**Density.** Tier creatures come from the existing bounded wildlife slots
(208), with a per-species cap of 2 bears, 1 leader per pack, and 1 spirit
active at once. Today's prey/predator ratios stay unchanged in tier 0.

## 2. Creature catalogue

Columns: where the creature appears, how it threatens Oravitsa (no damage
ever), how she answers, and which asset route builds it (see §7).

### 2.0 Threat scale: bigger stuns and bigger scares

Today the longest setbacks are a 1.2 s bump, a cave bite of at most 1.5 s and
a 2 s panic. New creatures go further, in two kinds of effect:

- **Stun**, as today: she can't move; her skills still work.
- **Dread**, a new, bigger scare: a longer panic in which she runs by herself,
  away from the creature (in a cave, half the time toward the way out), with a
  new dread icon and time bar. As in panic, she cannot be stunned meanwhile,
  animals neither block nor bump her, and her skills still work.

| Source | Stun | Dread |
|---|---|---|
| Today's animals and level 1–2 monsters | unchanged (≤ 1.5 s) | panic 2 s (unchanged) |
| Big beasts (bear, pack leader, elk) | 2–2.5 s | — |
| Surface spirits | — | 3–4 s |
| Level 3–4 monsters | 2–2.5 s | 3 s (mare) |
| Legendaries (Otso, Leshy) and guardians | 3 s | 4–5 s |

Limits that keep it fair:

- Caps: **stun never over 3 s, dread never over 5 s**, before reductions.
- The existing reductions still apply: being well fed shrinks stuns down to
  half, and a donkey halves them.
- **Cure** ends dread as well as stun and panic.
- After any stun or dread of 2 s or more, that creature can't affect her again
  for 3 s, the same kind of grace the cave bites already give, so she can
  always get away.
- The relics in §5 reduce these effects further for players who explore.

This raises the 1.5 s cave-bite limit in AGENTS.md for the new creatures
only. Each slice updates the contract text for the creatures it adds.

### 2.1 Bigger beasts (classed as wildlife: the normal wildlife contract applies)

| Creature | Tier | Threat | Answer | Asset |
|---|---|---|---|---|
| **Brown bear (karhu)** | 1+ | Slow, territorial. Long warning, then a heavy charge that stuns 2.5 s. Raids berry patches and empties a whole cluster | Sling stuns only 1 s; Shoo works but has a 12 s cooldown on bears. Better to give way: it stops provoking after she backs off 15 m. Toss it a **honeycomb**: it sits down to eat and ignores her for 5 minutes | B (painted strips) or A |
| **Wolf pack leader** | 1+ | Larger, paler wolf. While it's awake, nearby wolves get +30% provocation range and hunt as a pack. Its charge stuns 2 s | Stunning or Shooing the leader scatters the pack (all scared 3 s) | A (tint and scale the existing wolf) |
| **Elk bull (hirvi, a moose)** | 1+ | Harmless unless she comes within 4 m during rut (seeded season window): pushes her 3 m and stuns 2 s | Keep distance; Slow works | A (a CC0 moose if one exists) or B |
| **Otso, the sacred bear** | 3, legendary | Huge. Sling cannot stun it. Shoo only slows it for 3 s. Follows her scent for 60 s once noticed. Its swipe stuns 3 s, and its roar brings a 4 s dread to her and her pets | Outrun on a mount, break line of sight in dense trees, or leave **3 honeycombs** at its shrine stone. That gift earns its favour (bears ignore her in its dominion) and the bear-tooth amulet | F (generated 3D) or B |

### 2.2 Surface spirits (new class, owner decision 1)

Spirits are **neither wildlife nor monsters** (owner decision 1): nobody can
kill them, pets included. Pets never attack them. They appear mostly at night
(§3) and only in tier 2+, except metsänpeitto patches, which start at tier 1.

Every spirit offers the same choice:

- **Banish it.** Shoo on a spirit is a banishing: it fades away for the rest
  of the night (3 minutes underground), on Shoo's normal cooldown. Sling and
  Slow work only where its entry says so. A banishing is quick and costs
  nothing, but earns nothing.
- **Give it what it wants.** Food, or the offering items of §4. An offering
  settles that spirit for good, gives **+2 aura**, and some spirits give
  lasting favour in return. The offering is used up.

| Spirit | Origin | Threat | Answer | Asset |
|---|---|---|---|---|
| **Metsänpeitto** ("the forest's cover") | Finnish | A seeded patch, about 40 m across. Inside it the map goes blank, signposts point at random, and paths loop: leaving one edge brings her in at the opposite one | The folk remedy: **turn her clothes inside out** (contextual prompt on A / G; 2 s; her sprite is tinted inside-out until she leaves). A following pet can also lead her out | C (fog shader, map effect) |
| **Virvatuli / aarnivalkea** (will-o'-wisps) | Finnish | Blue flames at night that drift away as she approaches. Following one ends either at **buried treasure** (a relic or food cache, 60%) or at a metsänpeitto patch (40%) | Choose whether to follow. A rowan-sprig relic shows which kind it is. Shoo banishes a wisp | C (particles and light) |
| **Näkki / Bäckahästen** | Finnish / Swedish | Beside lakes and rivers: a white horse that seems free to ride with no aura needed. Riding it carries her toward the water and she falls off in a 4 s dread at the bank | Banish it (Shoo). Or drop a **silver coin** into its water (an old Nordic custom): it never lures her at that water again. Or say its name, a prompt available once its bestiary page has been seen: named three times, it becomes a **legendary mount** (×2.0 speed, crosses shallow water) | A (the CC0 white horse considered in #67, with a wet shader and dripping particles) |
| **Huldra / Mavka** (forest maiden) | Swedish / Ukrainian | A woman at a clearing's edge who lures one following pet away (it walks to her and stays). Coming close brings a 3 s dread | Shoo banishes her for the night. Walking right around her shows her **hollow bark back** and she flees. A gift of **meadow flowers** returns the pet and blesses her pets (+20% pace until dawn) | A (CC0 woman_dress with a bark material on the back) |
| **Troll** (bridge) | Swedish | At night it blocks a bridge and asks for a toll. Without it: no crossing, and pushing past brings a 4 s dread | Pay **3 food or 1 amber** (amber: free passage at that bridge for good). Banish it with Shoo, find another bridge, or wait for dawn, when it turns to stone (it stays as a boulder by the bridge in daytime) | A (CC0 candidate) + C (stone form from the rock kit) |
| **Leshy / Metsänhaltija** (forest lord) | Ukrainian / Finnish | Legendary, tier 3. In its dominion all predators provoke her at double range and the ground slowly "turns" (signposts and paths shuffle each night) | Its roar brings a 5 s dread. Banishing works only for one night. Leave **rock salt and 3 food** (the old "bread and salt" welcome) at its offering shrine: it then grants its dominion's favour for the rest of the game (saved), and wildlife there never provokes her | F or A |

### 2.3 Deeper caves (monsters: the existing monster contract applies)

| Creature | Level | Threat | Answer | Asset |
|---|---|---|---|---|
| **Hiisi** (horned cave folk) | 3 | Shoves her 4 m back toward the way up and stuns 2 s, in pairs | Slow; walk through a scared one; pets (dogs) can finish a hindered one; an **amber** makes a pair step aside for good | A (Quaternius monster, tinted) |
| **Mare / draugr** | 3–4 | A cold touch brings "nightmare": a 3 s dread with drifting steering (a 25° bias, not reversed controls) | Cure ends it; the lantern relic (§5) keeps them away | A + C (ghost shader) |
| **Domovoi** | 3 | Like a kobold, alone: snatches an item and hides it in a nearby crevice, where she can get it back | Follow it; Shoo makes it drop the item; give it any food and it returns what it took | A (reuse the kobold, re-tinted, smaller) |
| **Cave lindworm** | 4 | A long serpent patrolling a loop. Touching it stuns 2.5 s; it cannot be stunned, only slowed | Time her passage; Slow doubles the gap | F, or C (a procedural chain of segments) |

### 2.4 Guardian creatures (deepest level, one per cave, seeded from a list)

Guardians are **puzzles, not fights.** Getting past one opens the guardian
hall's relic chest (§5) and gives aura +50. They are monsters, so pets may
only act while the guardian is hindered.

| Guardian | Origin | Puzzle |
|---|---|---|
| **Viy** | Ukrainian | A huge figure with closed eyelids sits in a hall with pillars. Every 12 s its servants lift the lids (a visible 3 s countdown) and a gaze cone sweeps the hall. Being seen stuns 3 s and sends her back to the hall entrance. She has to cross from pillar to pillar to the chest. Slow on a servant delays the next lifting |
| **Iku-Turso** | Finnish | A flooded hall. Tentacles rise from marked pools and hold her for 3 s on touch (a stun). Sling a tentacle's eye to make it sink for 8 s; Cure frees her at once |
| **Zmei Gorynych** (three heads) | Ukrainian | Sling all three heads within 4 s and it sleeps for 20 s. A following dog can then "chase it off" (it flees deeper; never killed). Without a pet she just walks past while it sleeps |

## 3. World systems that make surprises possible

- **Day/night cycle.** A 20-minute day (14 day, 6 night) on a game clock that
  is saved and stops while paused. Night: darker ambient light, a lantern
  glow around Oravitsa, spirits and draugr-like surface wanderers, predators
  +25% provocation range. Food doesn't change, so night is optional risk, not
  a penalty. The clock starts at morning in a new game. The surface clock
  stops while she is underground, like the rest of the surface.
- **Weather (later).** Seeded per region and hour: fog (Näkki +, visibility −)
  and thunderstorms (rune stones glow; wisps more likely).
- **Omens.** Within 120 m of a tier creature or lair: claw marks on trees,
  scattered bones, a carcass the wolves left, and the birdsong layer fading.
  Each is one cheap decal or prop, and the audio cue comes almost for free.
- **Hamlet rumours.** When a chieftain accepts a gift, 1 in 4 chance he names
  the nearest undiscovered lair or guardian cave: a notice ("Something drowns
  travellers at Kalliojärvi") and a "?" on the world map. Rumours are saved as
  absolute positions.
- **Bestiary (Kalevala book).** A new HUD panel (B on keyboard; on a
  controller from the Help panel). The first sighting within 12 m fills a
  page: a silhouette until it is seen, then the icon, threat, weakness and a
  two-line folklore note. Saved as a list of species keys. Completing tier
  groups gives aura (+10 a page, +25 per completed group).
- **Harmless wonders** (so not every surprise is a threat): a white reindeer
  (rare in tier 2+, leaves a silver hair that counts as a relic fragment), a
  Tonttu who returns the last item a kobold or domovoi stole, and a firebird
  feather that lights a cave level fully.

## 4. Offerings: new things to pick up

Owner decision 1 adds **offering items**. They are collected like food (walk
over them, or A on a controller), but they are **never eaten** by the feeding
system and never count as a food gift to a chieftain. They have their own row
in the bag, with a cap of 9 each, and are saved as counts.

| Item | Where she finds it | Wanted by | Asset |
|---|---|---|---|
| **Honeycomb** | Wild bee hives in hollow trees, tier 1+, seeded. Taking one brings a 2 s "bees" scare (a regular panic). The hive refills on the regrowth timer (8–12 minutes) | Bears (5 minutes of peace), Otso's shrine (3) | Pickup sprite (B/D); the hive is procedural (C) |
| **Meadow flowers** | Meadow biome, seeded clusters, regrow like berries | Huldra / Mavka | Pickup sprite (B/D) |
| **Amber** | Lake and river shores, rare, tier 1+ | Bridge troll (free passage at that bridge), hiisi pairs | Pickup sprite (B/D) |
| **Silver coin** | Wisp treasure, level-3 checkpoints, now and then a chieftain's thanks | Näkki (dropped into its water) | Pickup sprite (B/D) |
| **Rock salt** | A chieftain trades one for 3 food (a new choice at the gift prompt) | Leshy's shrine (with 3 food) | Pickup sprite (B/D) |

Ordinary food (berries, mushrooms, raw meat) still works where an entry says
"food" (troll toll, domovoi, Leshy's shrine).

Offerings must not crowd the bag or the HUD: the row shows only items she has.
Pickups follow the same streaming, regrowth and absolute-deadline rules as food
(AGENTS.md).

## 5. Rewards: relics

Relics are **passive** and saved as a list. That avoids new skill buttons: the
controller layout (LT/RT/LB/RB/Y/A) stays as it is.

| Relic | Found | Effect |
|---|---|---|
| Rowan sprig | Wisp treasure | Shows metsänpeitto patches on the local map and which wisps lead to treasure |
| Iron charm | Level-3 chest | Dread from spirits and draugr lasts half as long |
| Bear-tooth amulet | Otso's shrine gift | Bear stuns last half as long |
| Lantern of Ilmarinen | Viy's chest | Lights caves wider, and draugr won't come within 3 m |
| Salt-circle charm | Iku-Turso's chest | Every 60 s, monsters that come within 2 m are scared for 2 s |
| Firebird feather | Wonder | One use: lights a whole cave level |
| Silver reindeer hair ×3 | Wonder | Combine into a "white path": the world map shows the nearest guardian cave |

## 6. Technical requirements

- **Determinism.** Tiers, lairs, shrines, spirit patches and guardian choice all
  derive from absolute region/cave keys with `random_at(key, salt)`. Runtime
  randomness is limited to behaviour that already uses it.
- **Save data stays bounded.** New saved fields: game clock, bestiary keys,
  relics, rumours (absolute positions), the Näkki naming count, Leshy/Otso
  favours (dominion keys), offering counts and settled spirits (absolute
  keys), any active dread, guardian outcomes per cave, and level-3/4 kills and
  checkpoints, extending `killed`/`killed_deep` to a per-depth map. An older
  save loads with day 1 morning and nothing discovered, and older-format cave
  data maps to depths 1–2.
- **Cave depth generalises.** `cave_level.gd` currently has `depth` 1 or 2 and
  per-level salts. Generalise to `depth` 1–4 with a per-depth table (size,
  darkness, monster kinds, checkpoints, aura per checkpoint, whether there's a
  way down). Level 2 gets a way down only if the cave's seeded **max depth** is
  at least 3. That depends on the cave's tier: tier 0 → 2, tier 1 → 2–3,
  tier 2 → 3–4, tier 3 → 4.
- **Behaviour hysteresis.** Follow the existing rule: every new provoke, follow,
  lure or shove has separate start/stop values or timers. Guardians' cycles
  are timers, not distance thresholds.
- **Spirits contract.** Add to AGENTS.md: "Spirits cannot be killed by anyone
  and are no target for the pets' attacks. Shoo banishes a spirit for the
  night; an offering settles it for good (+2 aura). Sling and Slow affect a
  spirit only where its entry says so. Offerings are never eaten and are not
  food gifts." Add the dread status (§2.0) and its caps next to panic.
- **Performance.** Spirit effects use one shared fog/particle material each.
  At most one spirit and one legendary active. The local map effect is a
  shader parameter, not a redraw.
- **Bot demo.** The opening bot stays in tier 0 near home and never meets a
  spirit, so the demo stays deterministic. A guard asserts it.

### Verification for each slice

Each slice adds a smoke script registered in `tools/verify.py`. It must reject
error output, nonzero exit, timeout and a missing marker, as every other gate
does. At minimum:

- `wildness_smoke_test.gd`: tiers identical across rebasing/streaming/load and
  in negative coordinates, tier 0 within 600 m, scenery and density changes
  visible.
- Per creature: spawn only in its tier, the threat applies once and only
  stuns/dreads/pushes/steals within the §2.0 caps and grace, banishing and
  each accepted offering work (offerings never eaten, never a food gift), every answer works, hysteresis holds (no flip-flop at
  a limit), save/load round-trips its state, and the non-lethal contract holds
  (Oravitsa never kills it; no health anywhere).
- `cave_depth_smoke_test.gd`: levels 3–4 reachable only in deep caves, ways
  up/down rearm after 3 m, kills/checkpoints saved per depth, older saves load.
- Guardians: each puzzle can be solved by a scripted bot and **cannot be
  failed permanently** (worst case: back to the hall entrance).

For visible changes, inspect native renders as AGENTS.md requires.

## 7. Asset plan: how to get or make the art and sound

Owner decision 3: **free assets first.** Generation is the fallback, using the
prompts in [Appendix A](#appendix-a-generation-prompts) and the same workflow
that produced Oravitsa's walk (§7.3).

The game already uses two visual families, and new creatures should fit one
of them:

- **Low-poly CC0 3D** (Quaternius): deer, fox and wolf in
  `scenes/forest_25d/assets/`; the cave creatures, villagers, mounts and pets
  in `scenes/endless_woods/creatures/`. Spirits, monsters and guardians
  belong here.
- **Painted billboard sprites**: hare, boar and lynx strips in
  `scenes/forest_2d/art/`, and Oravitsa's own 8-direction walk, rendered from
  a generated and rigged 3D model. Pickups (berries) are painted sprites too.

### 7.1 Routes, in order of preference

| Order | Route | What | Cost | Provenance record |
|---|---|---|---|---|
| 1 | **A: new CC0 downloads** | Quaternius / KayKit / Kenney / poly.pizza models, downloaded from the creator or model page, kept unedited, sized and tinted in code | Free | `creatures/ATTRIBUTION.md`: page, download URL, SHA-256, licence check date |
| 1 | **G: reuse with tint/scale/material** | Already-imported CC0 models: wolf → pack leader; kobold → domovoi; goblin → hiisi (if no better candidate); woman_dress → huldra (bark back material); the CC0 white horse considered in #67 → Näkki (needs downloading again and recording) | Free | A line in the existing `ATTRIBUTION.md` stating the reuse |
| 1 | **C: procedural in Godot** | Shaders, particles, lights, primitive meshes and the existing rock/cottage kit: wisps, metsänpeitto fog, stone troll, Viy's eyes and gaze cone, shrines, rune stones, bee hives, omens, ghost tint, segmented lindworm and tentacles | Free | None needed (our code) |
| 1 | **D: hand-written SVG** | Status icons (dread, nightmare, held, lured, inside-out), relic and offering icons for the bag, bestiary silhouettes and frames, map marks (lair, rumour "?", shrine) | Free | `status_icons/PROVENANCE.md` / `hud_icons/PROVENANCE.md`, CC0 |
| 1 | **E: synthesized audio** | Bear growl, elk call, wisp chime, Näkki splash, troll rumble, hiisi grunt, bees, Viy's eyelid creak, gaze hum, night insect layer | Free | New functions in `tools/synth_audio.py`; `audio/PROVENANCE.md` |
| 2 | **B: generated images** | Painted pickup sprites (honeycomb, flowers, amber, coin, salt), painted walk strips for real beasts if no CC0 3D fits, and **reference images** for route F. Prompts in Appendix A.1–A.3 | Built-in image tool: no API spend. An image API: a few cents per image. Either way an art job **needing the owner's go-ahead** | `ART_ECOLOGY.md`-style record: exact prompt, references, accepted and rejected outputs |
| 3 | **F: generated 3D (fal: Tripo H3.1, then rigging)** | Only creatures with no CC0 fit after route A was searched: likely Otso, Leshy, Viy, the troll and the moose | About $0.30 per reconstruction + $0.20 per rig (prices in `tripo-experiment.md`, to check again at the time); **each job needs explicit owner authorization** | fal request IDs, review renders, an ATTRIBUTION entry naming the generator and the reference image |

### 7.2 Per-asset plan

The CC0 model names below are **candidates to check, not verified**. This
session's network could not reach poly.pizza or quaternius.com. Before any
download, open the model page, confirm it says CC0, then record the URL and
SHA-256 as was done on 29 October and 2 November. "Fallback" means the
generation route from Appendix A.

| Asset | First choice (free) | Fallback |
|---|---|---|
| Brown bear | A: CC0 animated bear (poly.pizza / Quaternius search) | F from prompt A.2 "bear", or B painted strips (A.3) |
| Wolf pack leader | G: existing `wolf.gltf`, ×1.25 scale, pale tint, a shoulder ruff decal | — |
| Elk bull (moose) | A: CC0 moose. A tinted Quaternius Stag is only a placeholder: a red deer doesn't read as a moose | F (A.2 "moose") or B (A.3) |
| White reindeer | G: our deer, white tint, soft glow; A: CC0 reindeer if found | B (A.3) |
| Otso | G: the bear asset at ×2.2, darker, with moss and lichen tint | F (A.2 "Otso") |
| Metsänpeitto | C: world-space fog shader with a seeded mask, a "turned" signpost variant, a map shader parameter | — |
| Wisps | C: GPUParticles3D + OmniLight3D, blue-white, bobbing | — |
| Näkki | G/A: the CC0 "White Horse" (poly.pizza `bEdE4rmZy9`), downloaded during #67 and set aside only to keep one horse look (not in the repo; download it again and record it), with a wet shader and dripping particles | Our horse, white tint |
| Huldra / Mavka | G: `woman_dress.glb` with a bark texture on the back and a cow tail built from primitives | F (A.2 "huldra") |
| Troll | A: a troll/ogre/yeti candidate from the Quaternius monster packs. Daytime form: rock-kit boulder with a face | F (A.2 "troll") |
| Leshy | A: a tree-creature or mushroom-king candidate with a moss tint and antlers from primitives | F (A.2 "leshy") |
| Hiisi | A: a horned monster from the Quaternius monster packs; else G (goblin + horns) | F (A.2 "hiisi") |
| Mare / draugr | A: a CC0 ghost candidate with a translucent cold shader; else G (a villager with that shader) | — |
| Domovoi | G: kobold ×0.7, brown, a beard primitive | F (A.2 "domovoi") |
| Cave lindworm | C: procedural chain of 12 segments; head from a CC0 dragon candidate | F head only (A.2 "lindworm head") |
| Viy | C + G: a scaled, unlit CC0 humanoid mostly in shadow; **eyelids and gaze are procedural** | F (A.2 "Viy") |
| Iku-Turso | C: tentacles as tapered segment chains rising from pools; emissive eyes | — |
| Zmei Gorynych | A: three heads from a CC0 dragon candidate on a procedural body | F (A.2 "Zmei head") |
| Offering pickups | D: simple SVG props if they read at 30 px | B (A.1), the same way `berries.png` was made |
| Bee hive, shrines, rune stones, omens, relic chest | C + D: rock/cottage/cairn kit, carved-rune and claw-mark decals | — |
| Icons, bestiary, map marks | D: hand-written SVG in the existing dark round badge style | — |
| Sounds | E: new synth functions with the same loop/attenuation rules as `forest_audio.gd` | — |

### 7.3 The generation workflow, as used for Oravitsa

Oravitsa's 8-direction walk was made this way (details and scripts in
`docs/tripo-experiment.md`). The plan repeats it for each creature that needs
route F, one candidate at a time:

1. **Reference image** (route B). Generate one full-body, single-figure image
   on a neutral background from the Appendix A.2 prompt. Check it against the
   prompt's acceptance list before spending anything on 3D. A bad reference
   wastes the 3D credit.
2. **Image to 3D.** One `tripo3d/h3.1/image-to-3d` request on fal with
   standard texture (`art/fal_tripo_trial.py` pattern: offline plan, then
   `--submit` once, `--resume` only polls). The endpoint takes **no text
   prompt**: the image is the whole input, and the Appendix A text is the
   acceptance checklist.
3. **Review the static model.** `art/review_3d_candidate.py` renders eight
   angles at normalized height. Reject fused limbs, missing horns/tails, or a
   silhouette that doesn't read at game scale. At most one targeted retry, with
   a corrected reference, and only with the owner's approval.
4. **Rig and animate.**
   - **Bipeds** (huldra, troll, leshy, hiisi, domovoi, Viy): reduce and align
     with `art/prepare_rig_input.py`, then one `fal-ai/meshy/rigging` request
     (`art/fal_walk_job.py`), which includes a basic walk clip.
   - **Quadrupeds** (bear, Otso, moose): Meshy's rigging is documented for
     humanoids. Before paying, check whether fal/Tripo/Meshy offer a
     quadruped rig at that time. Otherwise rig it by hand in Blender (Rigify
     quadruped meta-rig) with a simple walk cycle, as a local step with no
     provider spend.
   - **Serpents and tentacles** are not rigged: the generated mesh is only the
     head; the body is a procedural chain in Godot (route C).
   - Expected fixes, judging by Oravitsa: automatic weights will deform tails,
     horns and long hair. Plan local Blender corrections like the boot, skirt
     and arm repairs, each with a validation script, and never edit the raw
     provider download.
5. **Choose the output form** for the game:
   - **Monsters, spirits and guardians:** use the GLB directly in 3D, like the
     Quaternius creatures (sized and tinted in code; Idle/Walk clips plus an
     attack clip where needed).
   - **Beasts that stand next to painted wildlife:** render 8-direction
     sprite atlases with `art/render_imported_walk.py` and
     `art/package_imported_walk.gd`, as for Oravitsa, so they match the
     painted look.
6. **Install with provenance.** Record the reference image prompt, fal
   request IDs, hashes of the raw downloads, every local correction and its
   validator, as `art/install_approved_walk.py` does for Oravitsa.

The scripts above are currently written for Oravitsa. The first creature that
needs route F will generalize them (a `--name` / `--kind biped|quadruped`
argument, per-creature output folders under `build/`) in its own PR, with the
existing `art/test_*.py` tests extended. The API key setup stays as it is
(`art/Set-FalApiKey.ps1`); a key is never pasted into chat or committed.

### 7.4 Review gates for art

1. **Licence first.** Nothing enters the repo without a recorded CC0 page (or
   an owner-authorized generation record) and a SHA-256.
2. **Game-scale check.** Each creature is rendered natively at the game camera
   beside Oravitsa and a known animal, day and night, before it's used.
   Oravitsa is about 160 px tall, so bigger creatures must still read at
   their size.
3. **Tone check.** Threatening, never gory: no blood, no wounds shown, no
   death animation for spirits. Guardians are eerie, not horrific. That fits
   the cosy forest.
4. **No routine regeneration.** Approved assets are not regenerated during
   code fixes (AGENTS.md).

### 7.5 Rough budget

- Routes A, G, C, D, E: no money, only implementation time.
- Route B: no spend with the built-in image tool; with an image API, a few
  cents per reference or sprite.
- Route F, if all five likely creatures need it: 5 × ($0.30 + $0.20) ≈
  **$2.50**, plus a retry only with approval. Hand rigging the quadrupeds in
  Blender removes their rigging cost.

## 8. Phased roadmap (one PR each, each with its own smoke script)

| # | Slice | New art | Depends on |
|---|---|---|---|
| 1 | **Wildness tiers** + scenery changes + map tint + signpost mark | C | — |
| 2 | **Bear and wolf pack leader** (tier 1), bigger stuns, honeycomb + hives | A (or F/B), G, C, E | 1 |
| 3 | **Day/night cycle** (saved clock, light, lantern glow, night audio) | C, E | — |
| 4 | **Wisps and metsänpeitto** + dread status + banishing + rowan sprig + first relic system | C, D | 1, 3 |
| 5 | **Bestiary** + omens + hamlet rumours | D, C | 2 |
| 6 | **Cave depth 3** (hiisi, domovoi, mare) + per-depth save | A/G, E | 1 |
| 7 | **Viy** guardian + level 4 + Lantern relic | C, A | 6 |
| 8 | Näkki, huldra, troll (surface spirits) + flowers, amber, silver coin | G, A, C, B | 3, 5 |
| 9 | Elk, reindeer, Tonttu, firebird (wonders) | A/G, C | 5 |
| 10 | Legendaries (Otso, Leshy) + rock salt trade + other guardians (Iku-Turso, Zmei) | G, F, C | 7, 8 |

Slices 1–3 already deliver the core feeling (the world gets wilder) with only
free assets. Slices 4–7 deliver the first "mythical" surprise on the surface
and underground.

## Decisions for the owner

Settled on 2026-12-05 (see the top of this document): spirits are a third
class that is banished or given offerings; bigger stuns and scares, still no
health; free assets first, then the generation workflow.

Still open:

1. **Tier distances.** 1 / 3 / 6 km as proposed, or shorter (for example
   0.6 / 1.5 / 3 km) so a normal session reaches tier 2?
2. **Day/night.** 20-minute day with 6 minutes of night? Should night also
   exist in the finite scenes (recommended: no, endless world only)?
3. **Bestiary key.** B on keyboard, and from Help on a controller, or a new
   controller binding?
4. **Folklore choices.** Any creature to drop or add (for example Ajatar, the
   Finnish forest dragon, or Baba Yaga's walking hut as a wonder)?
5. **Threat numbers.** Are the caps (stun 3 s, dread 5 s) right, and is a
   return to the hall entrance acceptable as the guardians' hardest setback?
6. **Generation runs.** Which image tool or API should make the references
   and sprites? Each route F job is still approved one at a time.
7. **First slice.** Start with slice 1 (wildness tiers), as recommended?

## Appendix A: generation prompts

Use these only after the free search in §7.2 found nothing suitable, and only
for jobs the owner has approved. Record each prompt exactly as sent, with the
tool, date and outcome. Rejected outputs are recorded too, as in
`scenes/forest_2d/ART_ECOLOGY.md`.

### A.1 Pickup sprites (painted, like `berries.png`)

Template, adapted from the recorded berry prompt:

> Use case: stylized-concept. A single top-down 2D game collectible prop for a
> cozy painted Nordic forest: {item}, unmistakably something to pick up and
> fully traversable, centered with generous transparent margins. Painterly
> soft detailed fantasy game asset, warm natural colors, readable at 30
> pixels, no ground tile, no shadow, no character, no text, genuine
> transparent PNG alpha.

| Item | `{item}` |
|---|---|
| Honeycomb | a small broken piece of golden wild honeycomb dripping a little honey, with two tiny bees |
| Meadow flowers | a small loose bunch of wild meadow flowers (harebells, ox-eye daisies, red clover) tied with a grass stem |
| Amber | two small rounded pieces of translucent honey-orange Baltic amber with a soft inner glow, on a tuft of beach grass |
| Silver coin | one old worn silver coin with a simple stamped sun pattern, catching the light, half on a moss tuft |
| Rock salt | a tiny linen pouch tied with string, open at the top, showing pale grey-white rock salt crystals |

### A.2 Reference images for image-to-3D (route F)

The image is the only input to `tripo3d/h3.1/image-to-3d`, so the image has
to carry everything. Shared rules for every reference, to put at the start of
each prompt:

> Single full-body creature concept for a 3D game model, one figure only,
> three-quarter front view from slightly above, the whole body in frame with a
> wide margin, plain light grey seamless background, soft even studio light,
> no cast shadow, no ground, no scenery, no text. Stylized low-poly-friendly
> design with chunky readable shapes, matte flat colors and a clean
> silhouette, in the style of cozy Nordic storybook game art. {pose}.
> Threatening but not gory: no blood, no wounds.

`{pose}` for **bipeds**: "Standing in a relaxed A-pose, arms held away from
the body, legs apart, fingers separated, nothing in the hands". For
**quadrupeds**: "Standing square on all four legs, legs clearly separated
from each other and from the belly, tail held away from the legs, head level".
For a **head only**: "Only the head and the start of the neck, seen in
three-quarter view, mouth slightly open".

Then the creature description. The **Check** list is the acceptance checklist
for both the image and the 3D result.

| Name | Pose | Description | Check |
|---|---|---|---|
| bear | quadruped | A Eurasian brown bear, heavy shoulder hump, thick dark-brown shaggy coat lighter at the tips, small rounded ears, broad head, long pale claws | Hump, four separate legs, ears, claws visible |
| Otso | quadruped | Otso, the ancient sacred forest bear of Finnish legend: an enormous old brown bear with moss and lichen growing in its fur, a few small ferns on its back, a wise calm face, deep amber eyes, a birch-bark ribbon braided into the fur of its neck | Reads as a bear first; moss on back; ribbon separate from fur |
| moose | quadruped | A Eurasian elk bull (a moose): tall dark-brown body, long pale legs, a high shoulder hump, a long drooping muzzle, a dewlap under the throat, wide palmate antlers | Palmate antlers separate from each other; long legs separate |
| reindeer | quadruped | A pure white forest reindeer with a thick winter coat, a pale grey muzzle, and tall branching antlers with a faint silvery shine | Antlers separate; white reads in grey background (give the background a slightly darker grey) |
| huldra | biped | A Scandinavian huldra, a forest maiden: long straw-blonde hair with small flowers, a simple green linen dress, bare feet, and a long cow tail with a tuft hanging behind her | Tail separate from the dress; hands and hair separate from the body |
| troll | biped | A Swedish forest troll: a huge hunched grey-green figure, mossy stony skin, a big bulbous nose, small eyes, long arms reaching to the knees, a short ragged tunic of bark, tufts of lichen hair | Arms clear of the body; reads as stone-and-moss, not a goblin |
| leshy | biped | A Slavic leshy, the forest lord: a tall thin humanoid of twisted bark and roots, a beard of hanging moss, small branching antlers, glowing pale green eyes, a mantle of leaves, long twig fingers | Antlers and fingers separate; eyes visible |
| hiisi | biped | A Finnish hiisi, a horned cave goblin: small and stocky, dark blue-grey skin, two curved ram-like horns, pointed ears, a ragged hide loincloth, oversized hands and feet | Horns separate from the head and ears |
| domovoi | biped | A Ukrainian domovoi, a tiny house spirit: an old little man, knee-high, with a huge bushy grey beard to the ground, a red woollen cap, a patched brown coat, bright curious eyes | Beard doesn't fuse with the legs (feet visible) |
| Viy | biped | Viy from Ukrainian legend: a giant, heavy, earth-coloured figure made of clay and roots, very long eyelids hanging down over its eyes to its chest, long arms, standing hunched | Eyelids clearly a separate shape (the game animates them procedurally) |
| lindworm head | head only | The head of a Nordic lindworm, a wingless serpent dragon: a long snout, swept-back horns, green-bronze scales, a frilled crest, small fangs | Horns and crest separate; mouth slightly open |
| Zmei head | head only | One head of Zmei Gorynych from Ukrainian tales: a dragon head with a short snout, three small horns, dark green scales, a fiery orange throat, smoke at the nostrils | Horns separate; a single head only (the game assembles three) |

### A.3 Painted walk strips (route B, real beasts only)

For a beast drawn as a painted sprite, like the hare, boar and lynx, reuse the
exact template recorded in `scenes/forest_2d/ART_ECOLOGY.md` ("Use case:
stylized-concept. Asset type: transparent four-frame horizontal walk-cycle
strip…"), with the boar strip as the style reference and these values:

| `{name}` | `{detail}` |
|---|---|
| bear | heavy Eurasian brown bear, shoulder hump, shaggy dark-brown coat with lighter tips, small round ears, pale claws |
| moose | tall Eurasian elk bull (moose), dark-brown body, long pale legs, shoulder hump, drooping muzzle, wide palmate antlers |
| reindeer | white forest reindeer, thick winter coat, pale grey muzzle, tall branching antlers with a faint silver shine |

`{orientation}` runs over the same four views as before; the remaining
directions are mirrored. Expect the same failure as before (the fourth pose
touching the sheet edge) and play the first three poses in a 0-1-2-1 cycle.
For a strip that keeps failing, prefer the 3D route (§7.3) and render the 8
directions instead, as for Oravitsa.
