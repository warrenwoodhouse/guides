# Minecraft: Vault-Tec Mash-Up — Design Blueprints (No Mods, No CC)

**For Warren — a self-contained vanilla build guide.**
Red Rocket Truck Stop hero blueprint, plus blueprints for every location featured in the Minecraft: Vault-Tec Mash-Up Pack (also released as the Fallout Mash-Up / Minecraft: Fallout Edition).

> **Rules used throughout:** vanilla Minecraft blocks and items only. No mods. No custom content (CC). No reliance on the pack's resource-pack textures — every colour choice below reads correctly in **default textures**, so the builds still look right in a plain world. Assumes current Bedrock/console-friendly vanilla; Java works too. Where a block is newer or edition-sensitive, a fallback is named.
>
> **Honesty note:** these are *buildable blueprints inspired by* the pack and the Fallout originals, sized for survival or showcase building. They are **not** a verified block-for-block copy of the pack world. The pack also rearranges geography: its map is roughly the shape of the continental United States, with Fallout 1 locations in a south-west desert, Fallout 2 in north-west mountains, Fallout 3 in a south-east swamp/DC zone, and Fallout 4 in a north-east forest/Commonwealth zone. The famous promo image is a composite — for example, the satellite dishes shown behind the Red Rocket in promo art are **not** behind the Red Rocket on the actual pack map (they belong to the Revere Satellite Array elsewhere). Build the dishes at Revere, not at Red Rocket, unless you simply like the promo look.

---

## Contents

1. How to use this guide
2. Vanilla palette — Fallout materials in default textures
3. **Red Rocket Truck Stop — hero blueprint**
4. Fallout 1 locations (south-west desert)
5. Fallout 2 locations (north-west mountains)
6. Fallout 3 locations (south-east / Capital Wasteland)
7. Fallout 4 locations (north-east / Commonwealth)
8. Minecraft structures in the pack
9. Whole-world plan — US-shaped map, regions, metro minecart network
10. The 12 hidden music discs (optional easter eggs)
11. Build-order roadmap, farming tips, master checklist
12. Sources and uncertainties

---

## 1. How to use this guide

### Scale choices — pick one and stay consistent

| Scale | What it means | Best for | Cost |
|---|---|---|---|
| **Survival 1:1-ish** (default in this guide) | 1 block ≈ 1 metre; doors 2 high, rooms 3–4 high | A real survival base/world you live in | Weeks for the full map; Red Rocket alone is a weekend |
| **Showcase / creative** | 1.5–2× the footprints below, ceilings 5–7 high | Screenshots, a display world, smoother curves (Prydwen, Diamond City, USS Constitution) | Creative or a big farm setup |
| **Mini / diorama** | Half footprints, keep only silhouette + sign colours | A shelf of landmarks around one base | Days |

Every footprint below is the **survival scale**. To go showcase, multiply width/depth by ~1.5 and add 2 blocks of height per storey. To go mini, halve width/depth and keep heights as written (tall things stay readable).

### Conventions

- Dimensions are written **W × D × H** (width × depth × height, in blocks), footprint first.
- “Plot” = the flattened ground you should reserve, including roads/yard.
- Difficulty: ★ easy · ★★ moderate · ★★★ hard · ★★★★ mega-project.
- Times are rough solo survival building times *after* materials are gathered.
- Tick boxes `- [ ]` are there so you can copy this file and tick locations off.

### Survival vs creative, honestly

Build **Red Rocket, Sanctuary Hills, Megaton, Diamond City market level, vault entrances, metro stations and the small landmarks** in survival — they are useful bases. Build the **Prydwen, USS Constitution in the air, Trinity/Tenpenny full towers, the Institute interior and the full US-shaped terrain** in creative, or accept them as long-term survival mega-projects with scaffolding, elytra and a concrete/iron farm. Each entry says which.

---

## 2. Vanilla palette — Fallout materials in default textures

The pack's textures turn ordinary blocks into rusted metal, Vault-Tec blue and so on. Without them, colour and texture contrast have to do the work:

| Fallout material | Vanilla block(s) | Notes |
|---|---|---|
| Red Rocket red paint | Red concrete, red terracotta | Concrete = clean sign/canopy; terracotta = faded/weathered |
| Rocket white | White concrete, quartz block | Quartz for trim/letters; white concrete for big areas |
| Vault-Tec blue | Blue concrete, blue terracotta | Blue concrete reads “vault” instantly in default textures |
| Vault yellow stripe | Yellow concrete | One-block stripe at door height |
| Rusted corrugated metal | Orange/brown terracotta, brown concrete, cut copper (weathered stages) | Mix 70/20/10 so it looks patched, not striped |
| Scrap walls (Megaton/Diamond City) | Iron bars, iron trapdoors, stone brick, cobblestone, deepslate tiles | Layer bars/trapdoors over a solid core wall |
| Pre-war suburb houses | White/light-grey concrete, coloured terracotta roofs, glass panes | Sanctuary Hills pastel: light blue, pink, yellow, mint (lime) terracotta |
| DC marble monuments | Quartz block/pillar, smooth quartz, white concrete | Quartz pillar = columns; smooth quartz = steps |
| Ruined DC stone | Stone brick, cracked stone brick, mossy stone brick, cobblestone | Cracked/mossy ≈ 15% scattered |
| Institute clean white | White concrete, smooth quartz, sea lanterns, light-blue glass | The only place that should look *new* |
| Brotherhood steel | Iron block, smooth stone, grey concrete, blackstone | Prydwen/Citadel/Vertibird |
| Wooden ship (USS Constitution) | Dark oak planks/logs, spruce, stripped oak | Hull dark oak, deck spruce |
| Glowing sea / radiation | Lime concrete powder, green glass, sea lanterns, glow lichen, froglights | Never use real lava for “rads” indoors |
| Metro tunnels | Deepslate brick/tiles, stone brick, iron bars, lanterns | Dark + sparse light = instant metro |
| Cave / mole rat den | Stone, cobblestone, gravel, dripstone, glow berries | Keep it rough; no straight walls |
| Roads | Grey/black concrete, stone, gravel, coarse dirt | Centre line: white/yellow concrete, broken with gaps |
| Wasteland ground | Sand, red sand, gravel, coarse dirt, dead bushes | Desert SW; swap in mud/mangrove roots for SE swamp |
| Neon signs | Coloured glass + sea lantern/shroomlight behind, or glowstone behind banners | No CC needed: light behind coloured glass reads as neon at night |
| Power armour / robots | Armour stands with dyed leather/iron/diamond armour; iron golems | Armour-stand “suits” in vaults/Citadel; golem = Liberty Prime joke at Citadel |
| Terminals / Pip-Boy | Item frames with maps, lecterns, grindstones, anvils, respawn anchors (off) | Green glass pane over a sea lantern = glowing screen |
| Nuka-Cola red/white | Red + white concrete checker, red banners | Vending machine: red concrete column, glass front, item frame bottle (potion) |

**Weathering recipe (use everywhere):** build clean first, then replace ~10–15% of wall blocks at random with the cracked/mossy/darker variant, knock out a few window panes, add vines/glow lichen in corners, and scatter gravel/coarse dirt at wall bases. Random beats patterned.

**Lighting recipe:** lanterns and torches for settlements, sea lanterns/shroomlights hidden under carpets or behind glass for “electric” light, froglights for Institute/vault ceilings, soul lanterns for metro/sewers (cold, dim, spooky). Always light roofs/canopies from underneath so builds glow at night like the pack screenshots.

---

## 3. Red Rocket Truck Stop — hero blueprint

The one from your picture: white-and-red service station, big canopy on pillars, garage bay, shop, fuel pumps, and the giant red rocket sign. In Fallout 4 it sits south of Sanctuary Hills with a mole rat cave underneath; the pack keeps the cave and hides a music disc at the end of it.

### 3.1 Plot, orientation, scale

- **Plot:** 41 × 31 blocks flattened (survival scale). Building footprint ≈ 23 × 15; canopy forecourt ≈ 19 × 13 in front.
- **Orientation:** shop/garage at the back (north), canopy + pumps in front (south), rocket sign rising from the canopy roof at the front-left corner, road running east–west along the south edge. Mirror it freely — just keep sign, canopy and pumps on the same face.
- **Ground:** cracked forecourt = grey concrete 70%, stone 20%, gravel 10%; painted bays in white concrete, worn with gaps. Surround with coarse dirt/gravel wasteland, dead bushes, a few ruined car shells (see §3.7).

### 3.2 Top-down plan (survival scale, north at top)

```text
N
┌─────────────────────────────────────────┐
│  back yard: crates, kennel, generator   │
│ ┌──────────────┬──────────────────────┐ │
│ │  SHOP        │  GARAGE BAY          │ │
│ │  counter     │  roller door (S)     │ │
│ │  shelves     │  workbench, lift     │ │
│ │  office/store│  power-armour stand  │ │
│ └──────┬───────┴───────┬──────────────┘ │
│   door │  windows      │ roller door    │
│ ═══════╧═══════════════╧═══════════════ │  ← building front (S face)
│        CANOPY (roof at H=7, on pillars) │
│   (R)    [pump]  [pump]     [pump]      │  (R)=rocket sign base
│          [pump]  [pump]                 │
│        forecourt / parking bays         │
└─────────────────────────────────────────┘
   road ════════════════════════════════   (E–W, 5 wide, broken centre line)
        cave mouth in rocks to the east →
```

- Shop ≈ 11 × 9, garage ≈ 12 × 9, shared back wall; ceiling height 5 inside (room for shelves + hanging lanterns).
- Canopy ≈ 19 × 13 at height 7 on 4–6 pillars; pumps in two islands of 2–3 under it.
- Rocket: total height ≈ 16–18 above ground, so it clears the canopy by ~9–11 blocks. That height is the whole silhouette — do not shrink it.

### 3.3 Elevations (what each face should look like)

- **South (front):** white walls, horizontal red stripe at H=4–5 running the full width, big shop windows (glass panes) left, red roller door right, flat roof with red parapet trim. Canopy in front: white slab, red edge band, “RED ROCKET” suggested by red/white block letters on the canopy fascia if you have width (letters 3 high), otherwise a red banner row.
- **Rocket sign:** white body with red nose cone and red fins, mounted nose-up at a slight forward tilt illusion (step the top 1 block south every 4 blocks of height — Minecraft cannot tilt, stepping sells it). Three fins at the base, red, triangular by stair/slab steps. A red ring band near the base. Light it: sea lanterns hidden in the fins + lanterns under the canopy so it glows at night.
- **East/west sides:** mostly blank white/red-stripe walls, one small window, vents (iron trapdoors), pipes (iron bars / lightning rods), rust streaks (orange terracotta) under the roof edge.
- **North (back):** plain, service door, generator (furnace + iron block + lightning rod), crates (barrels), Dogmeat kennel, fenced yard.

### 3.4 Rocket sign build (step by step)

1. Pillar/core: 3 × 3 white concrete column from canopy roof (H=7) to H=15, corners shaved with stairs/slabs from H=12 up to taper.
2. Nose cone: H=16: 3 × 3 red concrete; H=17: plus-shape (5 blocks); H=18: single red block; optional lightning rod tip.
3. Bands: red concrete ring at H=9 and H=14 (replace the outer layer of the 3 × 3).
4. Fins (×3: south, east, west — leave north open against the building): at H=7–11, build a triangle stepping out 1 block per level down: widest 4 out at H=7, 1 out at H=11. Red concrete with white edge (stairs). Fins are what make it read as *the* rocket — spend the blocks here.
5. Porthole: one light-blue glass block with sea lantern behind it at H=13, south face.
6. Weathering: swap ~8 white blocks for light-grey concrete/terracotta, 4 red for red terracotta. No more — the sign should stay bright.

### 3.5 Interior

- **Shop:** counter (spruce stairs + slabs), shelves (barrels, chests, item frames with food/potions as stock), Nuka-Cola machine (red concrete column, glass front, potion in item frame), terminal corner (lectern + green glass + sea lantern), back office with bed, chest, crafting table — your survival bedroom.
- **Garage:** roller door = iron trapdoors stacked or grey concrete with horizontal lines of stone buttons/iron bars; inside: armour stand in iron/diamond armour (power armour), grindstone, anvil, smithing table, furnace, “car lift” = 2 pistons + iron blocks, tool wall (item frames), tyre stack (black concrete / coal blocks in a ring).
- **Pumps (×4–6):** 1 × 1 × 2: red concrete base, white concrete top, lever/button nozzle, item frame with potion or bucket; small canopy island kerb in stone slabs.
- **Lighting:** lanterns hanging from canopy (chains), sea lanterns under shop ceiling hidden by white carpet, torches only in the cave.

### 3.6 Cave / mole rat den underneath

- Entrance: rocky mouth in a small hill/cliff east of the plot (stone, cobblestone, gravel, dripstone teeth), 3 wide × 3 high, sloping down.
- Tunnel: rough 3 × 3 bore, ~25–40 blocks, branching once; floor gravel/coarse dirt, glow berries + sparse torches, cobwebs, bones (bone blocks), a “nest” chamber 9 × 7 with hay bales and a chest at the far end — put a music disc in it, exactly like the pack.
- Safety: light the station side, leave the far chamber dim; fence/gate the mouth if you keep animals. In survival this doubles as your mine entrance.

### 3.7 Detailing, weathering, settlement add-ons

- Ruined cars: 3 × 2 body (coloured concrete), slab roof, black concrete wheels, glass panes, one flipped (roof on ground). Two on the forecourt edge, one rusting out back.
- Signage without CC: banners (red field, white border pattern) on the fascia; item-frame maps; block letters only on the canopy if width allows.
- Settlement layer (optional, Fallout 4 style): Dogmeat kennel (dog house: spruce planks, slab roof, carpet bed, water cauldron), crop rows behind (carrots/potatoes = tatos/mutfruit), water pump (cauldron + lever + iron bars), generator + “wires” (chains/iron bars between poles), turret (dispenser on fence post), defence wall of scrap (cobblestone + iron bars + trapdoors) with a gate, beds in the shop office, bell on the canopy pillar.
- Weathering pass last: rust streaks, cracked forecourt, vines on the back wall, dead bushes, scattered gravel, one broken pump tipped over.

### 3.8 Materials estimate (survival, station + canopy + rocket, excl. cave/road)

| Material | Approx. count | Material | Approx. count |
|---|---:|---|---:|
| White concrete | 420 | Red concrete | 260 |
| Grey concrete (forecourt) | 380 | Stone / stone slabs | 220 |
| Glass panes | 90 | Iron bars + trapdoors | 80 |
| Spruce planks/stairs/slabs | 160 | Lanterns + chains | 36 |
| Sea lanterns | 24 | Barrels/chests | 28 |
| Red terracotta (weathering) | 40 | Light-grey concrete | 60 |
| Black concrete (tyres/road) | 120 | Gravel/coarse dirt | 200 |

Round numbers on purpose — gather ~7 stacks white concrete, 5 stacks red, 6 stacks grey, and you will not run out mid-roof. Concrete powder + water trench at the plot edge saves trips.

### 3.9 Build order

1. Flatten plot, lay forecourt + road, mark building/canopy/pump positions with wool.
2. Building shell (walls, red stripe, windows, roller door), flat roof + parapet.
3. Canopy pillars, canopy slab + red fascia, hang lanterns.
4. Rocket sign (core → nose → bands → fins → porthole → lighting).
5. Pumps, parking bays, ruined cars.
6. Interior fit-out (shop, garage, office/bed).
7. Cave + nest chamber + disc chest.
8. Yard: kennel, generator, crates, crops, wall/gate.
9. Weathering + night-lighting check from the road. If the rocket does not glow, add hidden sea lanterns in fins/canopy.

**Difficulty ★★ · Survival: yes, ideal first base · Time: 3–6 hours solo after gathering.**

---

## 4. Fallout 1 locations — south-west desert

Terrain: sand/red sand, gravel, dead bushes, mesas and dry hills. Roads cracked grey concrete. Everything sun-bleached: add white/light-grey weathering.

### 1. Vault 13
- **Pack region / origin:** Fallout 1 · SW desert
- **Footprint (survival scale):** Entrance cave 15×12; vault interior 45×35×12 underground
- **Key features:** Cave mouth in rock, huge round vault door, entrance hall, living quarters, overseer area, water-chip storage at the bottom (disc chest there, as in the pack)
- **Palette:** Stone/cobblestone cave; blue+white concrete, yellow stripe, iron-block door ring
- **Layout & build steps:** Build entrance on a hillside, tunnel down to a 3-level vault: entrance/atrium, dorms + canteen, storage + overseer office. Round door: 7×7 iron/grey concrete disc in a blue ring, piston-look frame, number suggested with yellow banners
- **Difficulty / time:** ★★★ · 6–10 h · **Mode:** Survival base (underground)
- [ ] Built

### 2. The Cathedral / Los Angeles Vault
- **Pack region / origin:** Fallout 1 · SW desert
- **Footprint (survival scale):** Cathedral 31×21×24; vault beneath 35×25×12
- **Key features:** Gothic revival church front, twin towers, stained glass, nave; hidden vault levels below (the Los Angeles Vault under the Cathedral)
- **Palette:** Stone brick + deepslate, dark oak roof, coloured glass windows; vault blue/white below
- **Layout & build steps:** Facade first (towers + rose window of coloured glass), nave with pews (stairs), altar; secret stair behind altar down to vault corridors. Metro entrance here in the pack — add a station crypt
- **Difficulty / time:** ★★★ · 8–12 h · **Mode:** Survival/creative
- [ ] Built

### 3. Guardian of Forever
- **Pack region / origin:** Fallout 2 (Star Trek easter egg) · SW desert edge
- **Footprint (survival scale):** 9×7×7
- **Key features:** Ancient stone ring/portal standing alone in the desert
- **Palette:** Stone brick, mossy stone brick, cracked variants
- **Layout & build steps:** Torus of stone brick 7 wide, 7 high, 2 thick, on a cracked plinth; soul lanterns inside the ring. Small, iconic, build it early as a landmark
- **Difficulty / time:** ★ · 1 h · **Mode:** Survival
- [ ] Built

### 4. Scrapheap / Junktown
- **Pack region / origin:** Fallout 1 · SW desert
- **Footprint (survival scale):** Town plot 55×45; walls H=6
- **Key features:** Scrap-walled desert town, gate, main street, casino/hotel-style buildings, sheriff office
- **Palette:** Cobblestone, iron bars/trapdoors, orange/brown terracotta, spruce
- **Layout & build steps:** Ring wall of scrap with one gate, street down the middle, 6–8 boxy buildings with flat roofs, signs from banners. Villagers optional
- **Difficulty / time:** ★★ · 5–8 h · **Mode:** Survival town
- [ ] Built

### 5. Crater House
- **Pack region / origin:** Fallout 3 name, pack places a crater ruin · desert/DC fringe
- **Footprint (survival scale):** Crater 25×25, depth 6; ruined house 11×9×7
- **Key features:** House shell on a glowing crater rim
- **Palette:** Stone brick ruin, lime glass/concrete glow, gravel crater
- **Layout & build steps:** Dig/bowl a crater, line centre with lime concrete + sea lanterns under green glass, ruined two-storey shell on rim, broken roof. Radiation = green glow only, no lava
- **Difficulty / time:** ★★ · 3–4 h · **Mode:** Survival
- [ ] Built

### 6. Crashed UFO / Flying Saucer
- **Pack region / origin:** Fallout 1 · SW desert
- **Footprint (survival scale):** Saucer Ø19×6, crater 27×27
- **Key features:** Classic flying saucer half-buried in desert, alien skeleton joke optional
- **Palette:** Iron block, grey/light-grey concrete, light-blue glass dome, sea lantern rim lights
- **Layout & build steps:** Disc in stepped rings, dome on top, tilted by stepping one side 2 blocks lower into a sand/gravel crater, scattered debris + chest (alien blaster = crossbow in item frame)
- **Difficulty / time:** ★★ · 3–5 h · **Mode:** Survival
- [ ] Built

### 7. Oasis
- **Pack region / origin:** Fallout 3 · green pocket (pack: isolated green zone)
- **Footprint (survival scale):** Plot 45×45; great tree H=22
- **Key features:** Lush hidden grove, pond, huge Harold tree, stone shrine/cave
- **Palette:** Oak/jungle leaves, moss blocks, water, stone; Harold = big custom oak with face suggested by carved pumpkin + vines
- **Layout & build steps:** Terraform a bowl, pond, dense trees, one giant tree centrepiece, small huts, cave shrine beneath. The only lush place in the wasteland — contrast is the point
- **Difficulty / time:** ★★ · 4–6 h · **Mode:** Survival
- [ ] Built

## 5. Fallout 2 locations — north-west mountains

Terrain: stone peaks, spruce/pine, snow caps optional. Builds sit in valleys and cliff faces; vault/military interiors do the heavy lifting.

### 8. Temple of Trials
- **Pack region / origin:** Fallout 2 · NW mountains
- **Footprint (survival scale):** Temple 35×25×14 + trial chambers below/beyond
- **Key features:** Stone temple entrance, trap corridors, final chamber (disc at the end, as in the pack)
- **Palette:** Stone brick, mossy/cracked, deepslate, torches
- **Layout & build steps:** Facade with stepped pyramid top, corridor gauntlet: pit, dart traps (dispensers, optional), scorpion room (spider spawner optional), final chamber with chest. Adventure-map build
- **Difficulty / time:** ★★★ · 6–9 h · **Mode:** Survival/creative
- [ ] Built

### 9. Vault City / Vault 8
- **Pack region / origin:** Fallout 2 · NW mountains
- **Footprint (survival scale):** City plot 65×55; vault interior 40×30×12
- **Key features:** Clean walled city, courtyard, council building, Vault 8 entrance in the cliff/courtyard, hidden vault section (disc)
- **Palette:** White/light-grey concrete (clean!), blue accents, quartz trim; vault blue/white
- **Layout & build steps:** The cleanest surface town: smooth walls, paved courtyard, gardens, admin building; vault door in rock face behind, 2-level vault with hidden room. Metro entrance here in the pack
- **Difficulty / time:** ★★★ · 10–15 h · **Mode:** Survival city
- [ ] Built

### 10. Mariposa Military Base
- **Pack region / origin:** Fallout 2 · NW mountains
- **Footprint (survival scale):** Surface 35×25; base interior 50×40×14 underground
- **Key features:** Military surface ruins, lift shaft down to FEV vats, labs, mutant pens
- **Palette:** Grey concrete, iron block, deepslate; vats = green glass + lime concrete + sea lanterns
- **Layout & build steps:** Ruined surface blockhouse + shaft; below: vat hall (rows of glass tanks), labs, cells, overseer-style command room. Dark, industrial, soul-lantern light
- **Difficulty / time:** ★★★ · 8–12 h · **Mode:** Creative-leaning survival
- [ ] Built

## 6. Fallout 3 locations — south-east / Capital Wasteland

Terrain: swampy DC fringe in the pack — mud, mangrove/dark oak, murky water, ruined city blocks between monuments. Rubble everywhere: gravel + cobblestone scatter is your best friend.

### 11. Megaton
- **Pack region / origin:** Fallout 3 · SE
- **Footprint (survival scale):** Crater town Ø65, walls H=12–16, depth 10
- **Key features:** Scrap town in a crater around an undetonated bomb, gate, catwalks, saloon, clinic, water plant, player house
- **Palette:** Scrap palette: cobblestone, iron bars/trapdoors, terracotta rust, spruce catwalks; bomb = black/grey concrete + iron fins
- **Layout & build steps:** Bowl the crater, ring scrap wall + gate, bomb centrepiece in a shallow pool, buildings terraced up crater walls, catwalk ring, Moriarty's saloon + clinic + house as named builds. One of the pack highlights — give it time
- **Difficulty / time:** ★★★★ · 15–25 h · **Mode:** Survival city (mega)
- [ ] Built

### 12. Vault 101
- **Pack region / origin:** Fallout 3 · SE
- **Footprint (survival scale):** Entrance cave 13×11; vault 45×35×12
- **Key features:** Cave, round door, atrium, overseer's office with window (disc), classrooms, reactor level
- **Palette:** Cave stone; vault blue/white/yellow, glass overseer window
- **Layout & build steps:** Like Vault 13 but tidier: atrium with balcony, overseer office overlooking it, dorms, classroom, clinic, reactor (sea lanterns + iron). Good second base
- **Difficulty / time:** ★★★ · 7–11 h · **Mode:** Survival base
- [ ] Built

### 13. Tenpenny Tower
- **Pack region / origin:** Fallout 3 · SE
- **Footprint (survival scale):** Tower 25×25×55 (showcase 31×31×70)
- **Key features:** Luxury hotel tower, lobby, suites, penthouse balcony, walled forecourt
- **Palette:** White/cream concrete (smooth quartz trim), dark roof, glass bands; lobby red carpet (red wool)
- **Layout & build steps:** Square tower, window grid, stepped crown, balcony near top, lobby + 4–6 furnished floors (leave rest hollow/shell), forecourt wall + gate. Metro entrance here in the pack
- **Difficulty / time:** ★★★★ · 12–20 h · **Mode:** Creative-leaning
- [ ] Built

### 14. The Citadel
- **Pack region / origin:** Fallout 3 · SE
- **Footprint (survival scale):** Fortress plot 75×55, walls H=14
- **Key features:** Brotherhood Pentagon fortress: ring walls, courtyard, labs, Liberty Prime gantry, hidden section below (disc)
- **Palette:** Grey concrete, stone brick, iron block, blackstone; Prime = iron golem / armour-stand giant suggestion
- **Layout & build steps:** Pentagon-ish ring (5 angled walls approximated), courtyard, lab wing, gantry crane (iron bars + chains), training yard. Shell first, interiors second
- **Difficulty / time:** ★★★★ · 15–25 h · **Mode:** Creative-leaning
- [ ] Built

### 15. The Mall (incl. National Archives, Museum of History, Museum of Technology)
- **Pack region / origin:** Fallout 3 · SE / DC
- **Footprint (survival scale):** Mall axis 140×45; each museum 35×25×18
- **Key features:** Great ruined axis: Capitol one end, Washington Monument other, Reflecting Pool, museums + National Archives flanking, trenches/rubble, hidden area below Archives (disc)
- **Palette:** Quartz/white concrete monuments, ruined stone brick, rubble gravel/cobble
- **Layout & build steps:** Build as one composition: axis + pool first, then museum shells with columned fronts (quartz pillars), interiors optional (History = Underworld ghoul town suggestion, Technology = rocket/plane exhibits from blocks). Metro entrance here
- **Difficulty / time:** ★★★★ · 20–35 h · **Mode:** Creative (survival shell possible)
- [ ] Built

### 16. Capitol Building
- **Pack region / origin:** Fallout 3 · SE / DC
- **Footprint (survival scale):** 55×35×38 incl. dome
- **Key features:** Domed capitol at Mall east end, wings, steps, ruined interior
- **Palette:** Quartz, white concrete, stone brick ruin patches
- **Layout & build steps:** Long facade, central dome (stepped sphere in quartz/white concrete), wings, grand steps; interior = rotunda + rubble. Dome silhouette matters more than interior
- **Difficulty / time:** ★★★ · 10–16 h · **Mode:** Creative-leaning
- [ ] Built

### 17. Washington Monument
- **Pack region / origin:** Fallout 3 · SE / DC
- **Footprint (survival scale):** Base 11×11, H=55 (showcase H=75)
- **Key features:** Tall obelisk, elevator suggestion, viewing level
- **Palette:** Quartz/white concrete, stone brick base
- **Layout & build steps:** Taper by stepping in every 10 blocks, pyramid cap, small door + ladder/stair core, lantern tip. Cheap, tall, visible across the whole SE zone — build early
- **Difficulty / time:** ★★ · 3–5 h · **Mode:** Survival
- [ ] Built

### 18. Jefferson Memorial
- **Pack region / origin:** Fallout 3 · SE / DC
- **Footprint (survival scale):** Ø35 dome, H=24; basin edge
- **Key features:** Domed rotunda memorial by the water, columns, statue suggestion, Project Purity basement optional
- **Palette:** Quartz pillars, white concrete dome, stone steps
- **Layout & build steps:** Circular colonnade (pillars every 3 blocks), stepped dome, central statue (armour stand on plinth), steps to water; basement lab optional
- **Difficulty / time:** ★★★ · 7–11 h · **Mode:** Survival/creative
- [ ] Built

### 19. Lincoln Memorial
- **Pack region / origin:** Fallout 3 · SE / DC
- **Footprint (survival scale):** 41×25×20
- **Key features:** Columned temple memorial, grand steps, seated statue suggestion
- **Palette:** Quartz, white concrete, stone brick
- **Layout & build steps:** Rectangular colonnade, flat roof, wide steps, big seated figure from white concrete/quartz (blocky is fine). Faces the Reflecting Pool
- **Difficulty / time:** ★★ · 5–8 h · **Mode:** Survival
- [ ] Built

### 20. Reflecting Pool
- **Pack region / origin:** Fallout 3 · SE / DC
- **Footprint (survival scale):** 70×15×1 + broken edges
- **Key features:** Long still pool between Lincoln Memorial and Washington Monument
- **Palette:** Water, stone slab edges, gravel/rubble breaks
- **Layout & build steps:** Dig 1 deep, slab rim, a few rubble islands and broken sections, lily pads optional. Five-minute build, huge visual payoff on the Mall axis
- **Difficulty / time:** ★ · 1–2 h · **Mode:** Survival
- [ ] Built

### 21. Metro Stations (×7) + Metro Tunnels
- **Pack region / origin:** Fallout 3 · SE + network
- **Footprint (survival scale):** Station entrance 11×9×6; platform hall 31×13×8
- **Key features:** Street entrance kiosk/stairs, ticket hall, platform, tunnel bore with rails
- **Palette:** Deepslate brick, stone brick, iron bars, soul lanterns, grey concrete
- **Layout & build steps:** One template, seven skins: entrance sign (banner), stairs down, platform + track trench, tunnel to next station. These double as the minecart network stations (see §9)
- **Difficulty / time:** ★★ each · 2–4 h + tunnels · **Mode:** Survival (functional)
- [ ] Built

## 7. Fallout 4 locations — north-east / Commonwealth

Terrain: forest (oak/birch), rivers, ruined suburbs and city blocks. Sanctuary → Red Rocket → Diamond City is the natural survival progression route.

### 22. Sanctuary Hills
- **Pack region / origin:** Fallout 4 · NE forest
- **Footprint (survival scale):** Suburb plot 75×55; houses 11×9×7 each (×6–8)
- **Key features:** Pre-war cul-de-sac, pastel houses (some ruined), bridge, river, Sole Survivor house, Vault 111 hill behind
- **Palette:** Pastel terracotta/concrete houses, white trim, glass, oak trees, stone bridge
- **Layout & build steps:** Street loop, 6–8 houses (2 intact, rest ruined shells), gardens, workbenches, bridge to Red Rocket side. Metro entrance here in the pack. Best survival starter town
- **Difficulty / time:** ★★★ · 10–18 h · **Mode:** Survival town
- [ ] Built

### 23. Vault 111
- **Pack region / origin:** Fallout 4 · NE (hill above Sanctuary)
- **Footprint (survival scale):** Entrance platform Ø17; vault 40×30×12
- **Key features:** Hilltop vault door platform, lift shaft, cryo pod hall (disc in Sole Survivor pod), overseer area
- **Palette:** Blue/white/yellow vault palette; cryo = light-blue glass + sea lanterns + iron
- **Layout & build steps:** Surface gear-door platform on hill, shaft down, cryo hall with two rows of glass pods, control room, living area. Story build — furnish the cryo hall properly
- **Difficulty / time:** ★★★ · 7–11 h · **Mode:** Survival base
- [ ] Built

### 24. Diamond City
- **Pack region / origin:** Fallout 4 · NE
- **Footprint (survival scale):** Stadium Ø85, walls H=18; market inside
- **Key features:** Baseball stadium city: green wall, stands, shanty market, noodle stand, mayor's office lift, houses in stands
- **Palette:** Green concrete/terracotta wall, scrap market stalls, spruce, iron bars; sign letters white concrete
- **Layout & build steps:** Ring wall + stands as terraced housing, market plaza centre (stalls, noodle bar with cauldron), office tower on lift shaft, gate + security post. Pack highlight; market level first, stands second. Metro entrance here
- **Difficulty / time:** ★★★★ · 20–35 h · **Mode:** Survival city (mega) / creative
- [ ] Built

### 25. Trinity Tower
- **Pack region / origin:** Fallout 4 · NE
- **Footprint (survival scale):** Tower 23×23×65
- **Key features:** Skyscraper, cage lift up the outside, mutant-held top, iron-door room at top (disc behind it)
- **Palette:** Grey concrete, glass bands, iron bars cage, stone brick ruin
- **Layout & build steps:** Shaft tower with window grid, external cage lift (iron bars + chains + platform), ruined floors, top cage/prison room. Height is the point; interiors minimal
- **Difficulty / time:** ★★★ · 10–16 h · **Mode:** Creative-leaning
- [ ] Built

### 26. The Institute
- **Pack region / origin:** Fallout 4 · NE (underground)
- **Footprint (survival scale):** Interior 65×45×16 underground
- **Key features:** Clean white atrium, central lift/tree, labs, synth bays, Father's room (disc)
- **Palette:** White concrete, smooth quartz, sea lanterns, light-blue glass, froglights
- **Layout & build steps:** Entrance = relay room (teleport pad suggestion); atrium with balconies, lab wings, synth pods (glass + armour stands), Father's quarters. Only pristine build in the guide
- **Difficulty / time:** ★★★ · 10–16 h · **Mode:** Creative interior
- [ ] Built

### 27. Prydwen
- **Pack region / origin:** Fallout 4 · NE (airship)
- **Footprint (survival scale):** Hull 95×25×28, moored H≈35 above ground
- **Key features:** Brotherhood airship: balloon hull, gondola decks, bridge, vertibird docks, bow tip (disc at very front)
- **Palette:** Iron block, grey/black concrete, blackstone, glass bridge, red Brotherhood banners
- **Layout & build steps:** Build hull as stepped elongated balloon, gondola beneath with 2 decks (command, bunks, armoury), fins + propellers (iron bars/trapdoors), mooring mast to a tower. Creative strongly recommended
- **Difficulty / time:** ★★★★ · 18–30 h · **Mode:** Creative
- [ ] Built

### 28. USS Constitution
- **Pack region / origin:** Fallout 4 · NE
- **Footprint (survival scale):** Ship 65×17×35 incl. masts, lodged in a ruined building
- **Key features:** Age-of-sail frigate stuck in a bank building, rocket boosters, robot crew suggestion
- **Palette:** Dark oak/spruce hull, white wool sails, iron boosters, stone brick building shell
- **Layout & build steps:** Hull with gun decks (dispensers as cannon), masts + sails, sterncastle, boosters strapped to hull, building ruins around/below bow. Silhouette build
- **Difficulty / time:** ★★★★ · 15–25 h · **Mode:** Creative
- [ ] Built

### 29. Revere Satellite Array
- **Pack region / origin:** Fallout 4 · NE
- **Footprint (survival scale):** Plot 55×45; dishes Ø15, H=14 (×3)
- **Key features:** Three great satellite dishes on pedestals, super-mutant camp, NE dish top (disc)
- **Palette:** Light-grey/white concrete dishes, iron pedestals, scrap camp
- **Layout & build steps:** Dish = stepped bowl (rings of slabs/stairs), tilted by offsetting rings; three at varied angles, camp shacks + cages below. Dishes belong here, not behind Red Rocket
- **Difficulty / time:** ★★★ · 8–13 h · **Mode:** Survival/creative
- [ ] Built

### 30. Sewers
- **Pack region / origin:** Fallout 4 · NE underground
- **Footprint (survival scale):** Network 80×50, tunnels 5×4
- **Key features:** Brick sewer tunnels, junctions, flooded sections, rat/mutant dens
- **Palette:** Stone brick, mossy brick, water channels, iron bars grates, soul lanterns
- **Layout & build steps:** Grid of arched tunnels (stairs for arch), central channel, junction chambers, ladders to street grates. Doubles as mob farm / shortcut network
- **Difficulty / time:** ★★ · 5–9 h · **Mode:** Survival (functional)
- [ ] Built

### 31. Vertibirds (×4)
- **Pack region / origin:** Fallout 4 · NE (+ pads)
- **Footprint (survival scale):** Each 15×11×6 incl. rotors
- **Key features:** Twin-rotor VTOL aircraft on pads / crashed variants
- **Palette:** Iron block, grey concrete, glass cockpit, iron-bar rotors, blackstone skids
- **Layout & build steps:** Fuselage box tapered, cockpit glass, two rotor nacelles on wings, tail fin, open side doors; one crashed/broken variant. Build one, copy three (structure block / careful rebuild)
- **Difficulty / time:** ★★ each · 2–3 h · **Mode:** Survival/creative
- [ ] Built

## 8. Minecraft structures in the pack

The pack world also contains standard Minecraft structures. In your own world, finding and theming the real generated versions beats rebuilding them — except villages, which you should wasteland by hand.

### 1. Villages (pack: post-apocalyptic villages; sources differ 3–5)
- **Pack region / origin:** Minecraft · scattered
- **Footprint (survival scale):** Village plot 55×55
- **Key features:** Ruined vanilla village: houses, well, farms, paths, few villagers
- **Palette:** Spruce/oak, cobblestone, gravel paths; ruin with cobwebs, broken roofs
- **Layout & build steps:** Build or find a village, then wasteland it: break roofs, cobweb interiors, gravel paths, dead bushes, scrap wall. Count varies by pack version/source — build 3–5 to taste
- **Difficulty / time:** ★★ · 4–8 h each · **Mode:** Survival
- [ ] Built

### 2. Stronghold + End Portal / The End
- **Pack region / origin:** Minecraft · underground
- **Footprint (survival scale):** Stronghold 60×60 underground; portal room 11×11
- **Key features:** Stone-brick stronghold, library, portal room
- **Palette:** Stone brick, mossy/cracked, iron bars, lava (portal room only)
- **Layout & build steps:** In survival: find a real stronghold and theme it (vault-style signage). In creative: build library + portal room as a set piece
- **Difficulty / time:** ★★★ · **Mode:** Survival (find) / creative (build)
- [ ] Built

### 3. Ocean Monument
- **Pack region / origin:** Minecraft · ocean edge
- **Footprint (survival scale):** 58×58×23
- **Key features:** Prismarine monument, guardians
- **Palette:** Prismarine, sea lanterns
- **Layout & build steps:** Find and drain/theme in survival, or shell-build in creative. Keep as the pack does: a standard Minecraft structure in the wasteland sea
- **Difficulty / time:** ★★★ · **Mode:** Survival (find)
- [ ] Built

### 4. Nether Portal + Nether
- **Pack region / origin:** Minecraft
- **Footprint (survival scale):** Portal 5×6 frame + themed hub 15×15
- **Key features:** Obsidian portal in a ruined shrine; Nether hub
- **Palette:** Obsidian, blackstone, soul lanterns
- **Layout & build steps:** Portal in a crater/ruin with warning signs; hub room on Nether side with metro-style signage to region portals
- **Difficulty / time:** ★★ · 2–4 h · **Mode:** Survival (functional)
- [ ] Built

### 5. Dungeon
- **Pack region / origin:** Minecraft · underground
- **Footprint (survival scale):** 9×9×6 chamber
- **Key features:** Cobblestone/mossy dungeon, spawner, chests
- **Palette:** Cobblestone, mossy cobblestone, iron bars
- **Layout & build steps:** Small spawner room off metro/sewer tunnels as a raider den. Loot chest + cobwebs
- **Difficulty / time:** ★ · 1–2 h · **Mode:** Survival
- [ ] Built

### 6. Trial Chambers (partially cut off in current pack versions)
- **Pack region / origin:** Minecraft · underground
- **Footprint (survival scale):** As generated / set-piece 40×40
- **Key features:** Copper/tuff trial chambers intersecting the pack world in newer versions
- **Palette:** Tuff, copper, trial spawners
- **Layout & build steps:** Version-dependent: in a fresh vanilla world, find one near your DC zone and signpost it; do not rebuild from scratch unless creative
- **Difficulty / time:** ★★★ · **Mode:** Survival (find)
- [ ] Built

## 9. Whole-world plan — US-shaped map, regions, metro network

### 9.1 Layout (pack geography, survival-sized)

```text
        N
  NW mountains          NE forest / Commonwealth
  Fallout 2             Fallout 4
  Vault City            Sanctuary Hills · Vault 111
  Temple of Trials      Red Rocket · Diamond City
  Mariposa              Trinity Tower · Institute (below)
                        Prydwen · USS Constitution
                        Revere Satellite Array
        ───── central wasteland / roads ─────
  SW desert             SE swamp / Capital Wasteland
  Fallout 1             Fallout 3
  Vault 13 · Cathedral  Megaton · Vault 101
  Junktown · UFO        The Mall · Capitol · Monument
  Guardian · Oasis      Citadel · Tenpenny Tower
        S
```

- **World size:** a playable survival version fits in roughly **900 × 600 blocks** of themed terrain (locations spaced 120–200 apart with wasteland between). The pack world is far denser; spacing yours out makes survival travel, farms and future builds easier. Showcase/creative: 600 × 400, tighter and more pack-like.
- **Shape:** roughly continental-US outline is optional in survival (terraforming a coastline is a project in itself). Cheap version: mark the outline with roads/rivers and let biomes do the work — desert SW, mountains NW, swamp SE, forest NE. Creative: WorldEdit-free hand terraforming still works with patience; no mods assumed, so keep the outline loose.
- **Roads:** one east–west highway (5 wide, broken centre line) linking Junktown → Megaton → Diamond City, one north–south linking Sanctuary/Red Rocket down to the Mall. Ruined cars, billboards (banner/map art), and lamp posts (fence + lantern) every ~30 blocks.

### 9.2 Metro minecart network (the pack's signature system)

The pack has an extensive underground minecart network circling the map, inspired by Fallout 3's metro tunnels, with entrances at **Sanctuary Hills, Trinity Tower, Diamond City, The Mall, Tenpenny Tower, the Cathedral, and Vault City**.

Vanilla build spec:

- **Tunnel:** 5 wide × 4 high bore at a fixed Y (pick Y=40 or just above your vault floors), deepslate brick walls, stone brick arch ceiling (stairs), soul lanterns every 12 blocks, gravel ballast strip.
- **Track:** single loop line circling the four regions + short spurs to Red Rocket and Megaton. Powered rail every 24 blocks on the flat (every 8 on climbs), detector/activator not needed.
- **Stations (×7 entrances above + 7 Fallout 3 metro stations):** platform hall 31 × 13 × 8, ticket barriers (iron bars + pressure plates), signs (banners with region colours), map wall (item-frame maps), chest with spare minecarts, button-launched powered rail at platform end.
- **Build order:** dig the loop in creative or with a beacon/haste in survival; lay track last; test a full circuit before decorating stations. This network is what turns a set of builds into *the pack world* — do not skip it.
- **Safety:** light stations fully, tunnels dim-but-spawn-proof (soul lantern spacing above does it), fence platform edges where the track trench drops.

### 9.3 Region terrain recipes

| Region | Ground | Trees/plants | Water | Extras |
|---|---|---|---|---|
| SW desert (F1) | Sand, red sand, gravel, coarse dirt | Dead bushes, cactus (sparse) | Dry riverbeds (gravel) | Mesas, bones, ruined billboards |
| NW mountains (F2) | Stone, gravel, snow caps | Spruce | Waterfalls, cold lakes | Cliff vault doors, mine entrances |
| SE swamp/DC (F3) | Mud, coarse dirt, gravel rubble | Dark oak, mangrove, vines | Murky pools, river (Potomac) | Ruined blocks, trenches, metro entrances |
| NE forest (F4) | Grass (patchy: coarse dirt mix), gravel | Oak, birch, azalea | River, coast | Suburbs, city ruins, Red Rocket road |

---

## 10. The 12 hidden music discs (optional easter eggs)

The pack hides 12 music discs in chests. Replicate them in your world — one disc per location, chest exactly where the pack puts it:

- [ ] End of the cave under the **Red Rocket Truck Stop**
- [ ] Overseer's Office, **Vault 101**
- [ ] Bottom of **Vault 13**
- [ ] Sole Survivor's cryogenic pod, **Vault 111**
- [ ] End of the **Temple of Trials**
- [ ] Hidden area below the **National Archives** (The Mall)
- [ ] Hidden section of **Vault 8** (Vault City)
- [ ] Hidden section underneath **The Citadel**
- [ ] Atop the north-easternmost satellite, **Revere Satellite Array**
- [ ] Atop **Trinity Tower**, behind the iron door
- [ ] Father's room, **The Institute**
- [ ] Very front end of **The Prydwen**

Survival note: discs are farmable (skeleton + creeper) or findable in dungeons/ancient cities; in creative just place them. A jukebox at Red Rocket + a disc wall turns the hunt into a world goal.

---

## 11. Build-order roadmap, farming tips, master checklist

### 11.1 Recommended order (survival)

1. **Red Rocket** (base + cave mine + kennel) → 2. **Sanctuary Hills** houses + bridge → 3. **Vault 111** entrance/cryo hall → 4. **Guardian of Forever, Reflecting Pool, Washington Monument** (quick landmarks) → 5. **Metro loop** (tunnel + 7 entrances) → 6. **Megaton** and **Diamond City** market levels → 7. **Vault 13 / 101** interiors → 8. **Mall axis** shells → 9. Towers, Prydwen, USS Constitution, Institute (creative or endgame survival) → 10. Weathering, roads, discs, signage everywhere.

### 11.2 Material farming (vanilla, no CC)

- **Concrete:** sand + gravel farm or desert/river gathering; dye from flowers/bone meal (white), poppies/rose (red), lapis/cornflower (blue), dandelion (yellow). Cure powder in a water trench at each plot.
- **Quartz:** Nether mining with Fortune; monuments are quartz-hungry — budget 20+ stacks for the Mall axis, or substitute white concrete for large flat areas and keep quartz for columns/trim.
- **Iron (bars, trapdoors, blocks):** iron farm or cave mining; Prydwen/Citadel/Vertibirds need thousands — creative or farm first.
- **Glass:** desert sand + furnace array; panes stretch glass 2.7× further than blocks.
- **Terracotta:** mesa/badlands mining beats crafting; pastel Sanctuary roofs from dyed terracotta.
- **Sea lanterns:** ocean monument / guardian farm, or shroomlight/froglight substitutes.
- **Scaffolding + elytra** before any tower/airship; water bucket always. Deaths to falling are the wasteland's main predator.

### 11.3 Master checklist

- [ ] Red Rocket Truck Stop (hero build, §3)
- [ ] Fallout 1: Vault 13 · Cathedral/LA Vault · Guardian of Forever · Junktown · Crater House · UFO · Oasis
- [ ] Fallout 2: Temple of Trials · Vault City/Vault 8 · Mariposa
- [ ] Fallout 3: Megaton · Vault 101 · Tenpenny Tower · Citadel · Mall + Archives + Museums · Capitol · Monument · Jefferson · Lincoln · Reflecting Pool · Metro ×7 + tunnels
- [ ] Fallout 4: Sanctuary Hills · Vault 111 · Diamond City · Trinity Tower · Institute · Prydwen · USS Constitution · Revere Array · Sewers · Vertibirds ×4
- [ ] Minecraft: villages · stronghold/End · ocean monument · Nether hub · dungeon · trial chambers (version-dependent)
- [ ] Metro loop complete, full circuit tested
- [ ] Roads, billboards, ruined cars between regions
- [ ] 12 music discs hidden
- [ ] Night check: Red Rocket rocket, Diamond City sign, Prydwen lights, Mall monuments all glow

---

## 12. Sources and uncertainties

**Location list, world layout, metro entrances and disc locations verified against:**

- Minecraft Wiki — Vault-Tec Mash-up: https://minecraft.wiki/w/Vault-Tec_Mash-up
- The Fallout Wiki — Minecraft: Fallout Edition: https://fallout.wiki/wiki/Minecraft:_Fallout_Edition
- Fallout Wiki (Fandom) — Fallout Mash-Up (Minecraft): https://fallout.fandom.com/wiki/Fallout_Mash-Up_(Minecraft)

**Uncertainties, stated plainly:**

- Sources disagree on village count (3, 4 or 5) and on whether trial chambers intersect current pack versions; both are version-dependent. This guide builds 3–5 villages and treats trial chambers as find-and-signpost.
- The Los Angeles Vault is listed here with the Cathedral (its Fallout 1 position beneath it); some pack lists omit it as a separate entry.
- Museum of Technology and National Archives are separate pack locations within The Mall complex and are covered inside The Mall entry, with the Archives disc spot preserved.
- Crater House and Oasis are grouped by terrain fit; pack placement of smaller locations is compressed versus Fallout geography.
- All dimensions, material counts and times are this guide's survival-scale estimates, not measurements of the pack world. Adjust freely — silhouette, colours and the metro loop matter more than exact block counts.
- Block availability: everything named is vanilla Bedrock/Java. Froglights, mud/mangrove, deepslate and trial-chamber blocks need recent versions; fallbacks are sea lanterns/shroomlights, coarse dirt/dark oak, stone brick, and skipping trial chambers respectively.

*War never changes. Neither does a good Red Rocket silhouette at sunset. Build the rocket first, Warren — the wasteland can wait its turn.*
