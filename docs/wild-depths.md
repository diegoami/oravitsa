# Proposal: the wild depths — rarer beasts, folklore spirits and deeper caves

Status: **proposal only, nothing implemented.** Written 2026-12-05 at the
owner's request ("a world where if you explore enough you can find more
threatening animals and mythical monsters, on the surface and even more in
dungeons"). Every number below is a starting value for playtesting, not a
commitment. The decisions in [Decisions for the owner](#decisions-for-the-owner)
come before any code.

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
  company or her bearings, never her life. Every creature has a non-violent
  answer (Sling, Shoo, Slow, Cure, a gift, a ritual, terrain, a mount or a pet).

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
ever), how she answers, and which asset route builds it (see §6).

### 2.1 Bigger beasts (classed as wildlife: the normal wildlife contract applies)

| Creature | Tier | Threat | Answer | Asset |
|---|---|---|---|---|
| **Brown bear (karhu)** | 1+ | Slow, territorial. Long warning, then a heavy charge that stuns 2 s. Raids berry patches and empties a whole cluster | Sling stuns only 1 s; Shoo works but has a 12 s cooldown on bears. Better to give way: it stops provoking after she backs off 15 m | B (painted strips) or A |
| **Wolf pack leader** | 1+ | Larger, paler wolf. While it's awake, nearby wolves get +30% provocation range and hunt as a pack | Stunning or Shooing the leader scatters the pack (all scared 3 s) | A (tint and scale the existing wolf) |
| **Elk bull (hirvi)** | 1+ | Harmless unless she comes within 4 m during rut (seeded season window): pushes her 3 m, no stun | Keep distance; Slow works | A (Quaternius Stag, tinted) or B |
| **Otso, the sacred bear** | 3, legendary | Huge. Sling cannot stun it. Shoo only slows it for 3 s. Follows her scent for 60 s once noticed | Outrun on a mount, break line of sight in dense trees, or leave honey/berries at its shrine stone. Gifting there earns its favour (bears ignore her in its dominion) | F (generated 3D) or B |

### 2.2 Surface spirits (new class, see Decision 1)

Spirits are **neither wildlife nor monsters**: nobody can kill them, pets
included. They are appeased, tricked or banished for a while. They appear
mostly at night (§3) and only in tier 2+, except metsänpeitto patches, which
start at tier 1.

| Spirit | Origin | Threat | Answer | Asset |
|---|---|---|---|---|
| **Metsänpeitto** ("the forest's cover") | Finnish | A seeded patch, about 40 m across. Inside it the map goes blank, signposts point at random, and paths loop: leaving one edge brings her in at the opposite one | The folk remedy: **turn her clothes inside out** (contextual prompt on A / G; 2 s; her sprite is tinted inside-out until she leaves). A following pet can also lead her out | C (fog shader, map effect) |
| **Virvatuli / aarnivalkea** (will-o'-wisps) | Finnish | Blue flames at night that drift away as she approaches. Following one ends either at **buried treasure** (a relic or food cache, 60%) or at a metsänpeitto patch (40%) | Choose whether to follow. A rowan-sprig relic shows which kind it is | C (particles and light) |
| **Näkki / Bäckahästen** | Finnish / Swedish | Beside lakes and rivers: a white horse that seems free to ride with no aura needed. Riding it carries her toward the water and she panics off at the bank | Say its name: a prompt available once its bestiary page has been seen. Named three times, it becomes a **legendary mount** (×2.0 speed, crosses shallow water) | A (the CC0 white horse considered in #67, with a wet shader and dripping particles) |
| **Huldra / Mavka** (forest maiden) | Swedish / Ukrainian | A woman at a clearing's edge who lures one following pet away (it walks to her and stays) | Shoo banishes her for the night; walking right around her shows her **hollow bark back** and she flees | A (CC0 woman_dress with a bark material on the back) |
| **Troll** (bridge) | Swedish | At night it blocks a bridge and asks for 3 food. Without food: no crossing | Pay, find another bridge, or wait for dawn, when it turns to stone (it stays as a boulder by the bridge in daytime) | A (CC0 candidate) + C (stone form from the rock kit) |
| **Leshy / Metsänhaltija** (forest lord) | Ukrainian / Finnish | Legendary, tier 3. In its dominion all predators provoke her at double range and the ground slowly "turns" (signposts and paths shuffle each night) | Leave a gift at its offering shrine (5 food items). It then grants its dominion's favour for the rest of the game (saved): wildlife there never provokes her | F or A |

### 2.3 Deeper caves (monsters: the existing monster contract applies)

| Creature | Level | Threat | Answer | Asset |
|---|---|---|---|---|
| **Hiisi** (horned cave folk) | 3 | No stun: shoves her 4 m back toward the way up, in pairs | Slow; walk through a scared one; pets (dogs) can finish a hindered one | A (Quaternius monster, tinted) |
| **Mare / draugr** | 3–4 | A cold touch brings "nightmare": 3 s of drifting steering (a 25° bias, not reversed controls) | Cure ends it; lanterns (§4) keep them away | A + C (ghost shader) |
| **Domovoi** | 3 | Like a kobold, alone: snatches an item and hides it in a nearby crevice, where she can get it back | Follow it; Shoo makes it drop the item | A (reuse the kobold, re-tinted, smaller) |
| **Cave lindworm** | 4 | A long serpent patrolling a loop. Touching it stuns 1.5 s; it cannot be stunned, only slowed | Time her passage; Slow doubles the gap | F, or C (a procedural chain of segments) |

### 2.4 Guardian creatures (deepest level, one per cave, seeded from a list)

Guardians are **puzzles, not fights.** Getting past one opens the guardian
hall's relic chest (§4) and gives aura +50. They are monsters, so pets may
only act while the guardian is hindered.

| Guardian | Origin | Puzzle |
|---|---|---|
| **Viy** | Ukrainian | A huge figure with closed eyelids sits in a hall with pillars. Every 12 s its servants lift the lids (a visible 3 s countdown) and a gaze cone sweeps the hall. Being seen stuns 2 s and sends her back to the hall entrance. She has to cross from pillar to pillar to the chest. Slow on a servant delays the next lifting |
| **Iku-Turso** | Finnish | A flooded hall. Tentacles rise from marked pools and hold her for 2 s on touch. Sling a tentacle's eye to make it sink for 8 s; Cure frees her at once |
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

## 4. Rewards: relics

Relics are **passive** and saved as a list. That avoids new skill buttons: the
controller layout (LT/RT/LB/RB/Y/A) stays as it is.

| Relic | Found | Effect |
|---|---|---|
| Rowan sprig | Wisp treasure | Shows metsänpeitto patches on the local map and which wisps lead to treasure |
| Iron charm | Level-3 chest | Spirit and draugr effects last half as long |
| Bear-tooth amulet | Otso's shrine gift | Bear charges stun only 1 s |
| Lantern of Ilmarinen | Viy's chest | Lights caves wider, and draugr won't come within 3 m |
| Salt pouch | Iku-Turso's chest | Every 60 s, monsters that come within 2 m are scared for 2 s |
| Firebird feather | Wonder | One use: lights a whole cave level |
| Silver reindeer hair ×3 | Wonder | Combine into a "white path": the world map shows the nearest guardian cave |

## 5. Technical requirements

- **Determinism.** Tiers, lairs, shrines, spirit patches and guardian choice all
  derive from absolute region/cave keys with `random_at(key, salt)`. Runtime
  randomness is limited to behaviour that already uses it.
- **Save data stays bounded.** New saved fields: game clock, bestiary keys,
  relics, rumours (absolute positions), the Näkki naming count, Leshy/Otso
  favours (dominion keys), guardian outcomes per cave, and level-3/4 kills and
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
- **Spirits contract.** Add to AGENTS.md: "Spirits cannot be killed by anyone,
  are no target for the pets' attacks, and may be Shooed and Slung only where
  their entry says so."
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
  stuns/pushes/steals, every answer works, hysteresis holds (no flip-flop at
  a limit), save/load round-trips its state, and the non-lethal contract holds
  (Oravitsa never kills it; no health anywhere).
- `cave_depth_smoke_test.gd`: levels 3–4 reachable only in deep caves, ways
  up/down rearm after 3 m, kills/checkpoints saved per depth, older saves load.
- Guardians: each puzzle can be solved by a scripted bot and **cannot be
  failed permanently** (worst case: back to the hall entrance).

For visible changes, inspect native renders as AGENTS.md requires.

## 6. Asset plan: how to get or make the art and sound

The game already uses two visual families, and the plan stays inside them:

- **Low-poly CC0 3D** (Quaternius): deer, fox and wolf in
  `scenes/forest_25d/assets/`; the cave creatures, villagers, mounts and pets
  in `scenes/endless_woods/creatures/`.
- **Painted billboard strips**: hare, boar and lynx in
  `scenes/forest_2d/art/`, generated with the built-in image tool, prompts
  recorded in `ART_ECOLOGY.md`.

Each asset follows the cheapest route that fits. Paid generation is the last
resort.

### Routes, cheapest first

| Route | What | Cost | Provenance record |
|---|---|---|---|
| **C: procedural in Godot** | Shaders, particles, lights, primitive meshes and the existing rock/cottage kit: wisps, metsänpeitto fog, stone troll, Viy's eyes and gaze cone, shrines, rune stones, omens, ghost tint, segmented lindworm | Free | None needed (our code) |
| **G: reuse with tint/scale/material** | Already-imported CC0 models: wolf → pack leader; kobold → domovoi; goblin → hiisi (if no better candidate); woman_dress → huldra (bark back material); the CC0 white horse considered in #67 → Näkki (needs downloading again and recording) | Free | A line in the existing `ATTRIBUTION.md` stating the reuse |
| **A: new CC0 downloads** | More Quaternius / KayKit / Kenney models, downloaded from the creator or poly.pizza page, kept unedited, sized and tinted in code | Free | `creatures/ATTRIBUTION.md` table: page, download URL, SHA-256, licence check date |
| **D: hand-written SVG** | Status icons (nightmare, held, lured, inside-out), relic icons, bestiary silhouettes and frames, map marks (lair, rumour "?", shrine) | Free | `status_icons/PROVENANCE.md` / `hud_icons/PROVENANCE.md`, CC0 |
| **E: synthesized audio** | Bear growl, elk call, wisp chime, Näkki splash, troll rumble, hiisi grunt, Viy's eyelid creak, gaze hum, night insect layer | Free | Add functions to `tools/synth_audio.py`; `audio/PROVENANCE.md` |
| **B: painted strips (built-in image tool)** | Real fauna next to the painted hare/boar/lynx: brown bear, elk bull, white reindeer. Four-frame, five-direction transparent strips | No API spend, but an art job: **needs the owner's go-ahead** | `ART_ECOLOGY.md`: exact prompt template, references, rejected attempts |
| **F: generated 3D (fal: Tripo H3.1 + Meshy rigging)** | Only hero creatures with no CC0 fit: Otso, Leshy, cave lindworm (if C doesn't read well) | About $0.30 per reconstruction + $0.20 per rig (prices in `tripo-experiment.md`); **each job needs explicit owner authorization** | The fal job record, the review renders from `art/review_3d_candidate.py`, and an ATTRIBUTION entry naming the generator |

### Per-asset plan

The CC0 model names in the table are **candidates to check, not verified**.
This session's network could not reach poly.pizza or quaternius.com. Before
any download, open the model page, confirm it says CC0, then record the URL
and SHA-256 as was done on 29 October and 2 November.

| Asset | Route | Plan | Fallback |
|---|---|---|---|
| Brown bear | A → B | Search poly.pizza / Quaternius for a CC0 animated bear. If none matches the low-poly look, paint strips (route B) as for the boar | — |
| Wolf pack leader | G | Existing `wolf.gltf`, ×1.25 scale, pale tint, a small shoulder ruff decal | — |
| Elk bull | A/G | Quaternius **Stag**, expected in the Ultimate Animated Animal Pack (same pack as our deer and wolf; candidate, check first), tinted dark brown, wider antler scale | B |
| White reindeer | G | Our deer/stag, white tint, soft glow | — |
| Otso | B or F | First try the bear asset at ×2.2 with a darker, mossy tint (G). Only if that doesn't read as legendary: one Tripo job from a painted reference | — |
| Metsänpeitto | C | A world-space fog shader with a seeded mask, a "turned" signpost variant, and a map shader parameter | — |
| Wisps | C | GPUParticles3D + OmniLight3D; blue-white; bob animation | — |
| Näkki | G | The CC0 "White Horse" (poly.pizza `bEdE4rmZy9`), downloaded during #67 and set aside only to keep one horse look (not in the repo; download it again and record it): wet shader (darker, glossier), dripping particles, reed tangles from the nature kit | Our horse, white tint |
| Huldra / Mavka | G | `woman_dress.glb` with a second material: bark texture for faces pointing away from the camera, plus a cow-tail mesh from primitives | A |
| Troll | A + C | A CC0 troll/ogre/yeti from the Quaternius monster packs (candidate). Daytime form is a rock-kit boulder with a face carved into the texture | Goblin ×2.5, grey-green |
| Leshy | A/F | A Quaternius tree-creature/mushroom-king candidate with a mossy tint and an antler mesh; else F | C: a moving tree from our birch/pine with eyes |
| Hiisi | A/G | A horned monster from the Quaternius monster packs (candidate), otherwise the goblin with horn primitives | — |
| Mare / draugr | A + C | A CC0 ghost candidate with a translucent cold shader, or a villager model with that shader | — |
| Domovoi | G | Kobold ×0.7, brown, a beard primitive | — |
| Cave lindworm | C → F | A procedural spline of 12 scaled segments (head from the dragon candidate if available). F only if C doesn't read at game scale | — |
| Viy | C + A | A seated giant from a scaled CC0 humanoid, unlit, mostly in shadow. The **eyelids and gaze are procedural** (the important part) | — |
| Iku-Turso | C | Tentacles as procedural tapered segment chains rising from pools; eyes as emissive spheres | — |
| Zmei Gorynych | A | Three dragon heads from a CC0 dragon candidate on one procedural body | C |
| Shrines, rune stones, omens, relic chest | C + D | The existing rock/cottage/cairn kit, carved-rune decals (SVG), claw-mark and bone decals | — |
| Icons, bestiary, map marks | D | Hand-written SVG in the existing dark round badge style | — |
| Sounds | E | New synth functions with the same loop/attenuation rules as `forest_audio.gd` | — |

### Review gates for art

1. **Licence first.** Nothing enters the repo without a recorded CC0 page (or
   an owner-authorized generation record) and a SHA-256.
2. **Game-scale check.** Each creature is rendered natively at the game camera
   beside Oravitsa and a known animal, day and night, before it's used.
   Silhouette must read at around 160 px for her, so bigger creatures must
   still read at their size.
3. **Tone check.** Threatening, never gory: no blood, no wounds shown, no
   death animation for spirits. Guardians are eerie, not horrific. That fits
   the cosy forest.
4. **No routine regeneration.** Approved assets are not regenerated during
   code fixes (AGENTS.md).

### Rough budget

- Routes C, D, E, G and A: no money, only implementation time.
- Route B (bear, elk, reindeer strips): no API spend, but an owner-approved art
  job.
- Route F, if every fallback is needed: Otso, Leshy and the lindworm, at
  1 reconstruction + 1 rig each ≈ 3 × $0.50 = **about $1.50**, plus retries
  only after owner approval. The plan is designed to need none of these.

## 7. Phased roadmap (one PR each, each with its own smoke script)

| # | Slice | New art | Depends on |
|---|---|---|---|
| 1 | **Wildness tiers** + scenery changes + map tint + signpost mark | C | — |
| 2 | **Bear and wolf pack leader** (tier 1) | A/B, G, E | 1 |
| 3 | **Day/night cycle** (saved clock, light, lantern glow, night audio) | C, E | — |
| 4 | **Wisps and metsänpeitto** + rowan sprig + first relic system | C, D | 1, 3 |
| 5 | **Bestiary** + omens + hamlet rumours | D, C | 2 |
| 6 | **Cave depth 3** (hiisi, domovoi, mare) + per-depth save | A/G, E | 1 |
| 7 | **Viy** guardian + level 4 + Lantern relic | C, A | 6 |
| 8 | Näkki, huldra, troll (surface spirits) | G, A, C | 3, 5 |
| 9 | Elk, reindeer, Tonttu, firebird (wonders) | A/G, C | 5 |
| 10 | Legendaries (Otso, Leshy) + other guardians (Iku-Turso, Zmei) | G/B/F, C | 7, 8 |

Slices 1–3 already deliver the core feeling (the world gets wilder) with no
art spending. Slices 4–7 deliver the first "mythical" surprise on the surface
and underground.

## Decisions for the owner

1. **Spirits as a third class?** Recommended: spirits cannot be killed by
   anyone, pets included. They're appeased, tricked or banished for a while.
   Alternative: treat them as monsters (pets may kill hindered ones).
2. **Threat ceiling.** Recommended: keep no health/death. The real costs are
   lost time, food, a lured pet and lost bearings. Is a 2 s guardian stun plus
   a return to the hall entrance acceptable as the hardest setback?
3. **Tier distances.** 1 / 3 / 6 km as proposed, or shorter (for example
   0.6 / 1.5 / 3 km) so a normal session reaches tier 2?
4. **Day/night.** 20-minute day with 6 minutes of night? Should night also
   exist in the finite scenes (recommended: no, endless world only)?
5. **Bestiary key.** B on keyboard, and from Help on a controller, or a new
   controller binding?
6. **Folklore choices.** Any creature to drop or add (for example Ajatar, the
   Finnish forest dragon, or Baba Yaga's walking hut as a wonder)?
7. **Art authorization.** May route B (painted strips) be used for the bear,
   elk and reindeer? Route F stays unused until a slice proves it's needed and
   you approve that specific job.
8. **First slice.** Start with slice 1 (wildness tiers), as recommended?
