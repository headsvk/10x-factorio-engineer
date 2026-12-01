<!-- TOPICS: combat, defense, turrets, gun turret, laser turret, flamethrower turret, rocket turret, tesla turret, railgun turret, artillery, artillery turret, turret creep, biters, biter, spitters, worms, demolishers, pentapods, wrigglers, strafers, stompers, damage types, resistances, walls, nest clearing, perimeter defense, land mines, land mine, minefield, evolution factor -->

This file covers combat and defense in Factorio, including turret types, enemy mechanics, and turret creep strategies.

---

## Combat & Defense

### New Space Age Turrets Overview
**Wiki:** https://wiki.factorio.com/Turret for the full list.
| Turret | Unlocked | Power | Ammo | Best use |
|---|---|---|---|---|
| Gun turret | Nauvis early | No | Bullets | Cheap early coverage |
| Laser turret | Nauvis mid | Yes (high idle drain) | None | Reliable mid-game |
| Flamethrower turret | Nauvis mid | No | Fluid (light oil) | Mass biter crowds |
| Rocket turret | Space Age | No | Rockets | Behemoths, demolishers, stompers |
| Tesla turret | Fulgora | Yes (very high) | None | Crowd control + synergy |
| Railgun turret | Aquilo | No | Railgun shells | Massive single targets, line damage |
| Artillery turret | Nauvis late | No | Shells | Nest clearing, range push |

**Rocket turret:**
- Space Age exclusive, resembles a Spidertron head
- Best used to target only Behemoth biters/spitters — let laser turrets handle smaller enemies to conserve ammo
- Essential for dealing with Demolishers on Vulcanus and Stompers on Gleba
- Can be connected to circuit network for target filtering

**Tesla turret:**
- Primary role is crowd control, not raw damage — arcs stun targets, push them back, and slow them after the stun wears off. Keeps enemies clustered for flamethrower/rocket area damage
- Uses only electricity, no ammo — a common misconception from Factoriopedia's "ammo category" tag
- Must be manufactured on Fulgora, so unavailable everywhere until mid-Space Age. A few Tesla turrets placed at artillery forts or chokepoints make a big difference
- Very high power draw — ensure stable power before deploying at scale

**Railgun turret:**
- Limited 72° firing arc but can be placed in 8 directions. Does massive damage to everything in its line of fire — including your own buildings, so aim carefully
- Extremely effective against Demolishers, especially when fired down their bodies — shells can hit multiple segments at once
- Primary use: space platforms (asteroid defense); can be shipped to any planet for ground defense
- **No firing-speed cap since 2.1.7.** Before 2.1.7 the turret's animation locked it at 0.845 shots/second (once per 71 ticks), reached at Railgun shooting speed level 10, so further levels did nothing for turrets. 2.1.7 fixed turret shooting speed being limited by animations — every level of Railgun shooting speed research now raises turret fire rate. Older guides advising "stop at level 10" are out of date.
- 2.1.7 also fixed railgun turrets strongly preferring higher-health asteroids over closer ones, so on platforms they now engage the nearest threat first.

---

### Damage Types and Resistances
**Wiki:** https://wiki.factorio.com/Damage

**Damage types in Factorio:**
| Type | Sources |
|------|---------|
| Physical | Bullets, shotgun shells, railgun ammo, biters (melee), wriggler pentapods |
| Physical + explosion | Cannon shells, artillery shells |
| Impact | Train/car/tank collision |
| Fire | Flamethrower ammo, flamethrower turret |
| Acid | Spitters, worms, stomper pentapods |
| Poison | Poison capsule, wriggler pentapods |
| Explosion | Rockets, grenades, landmines, strafer pentapods |
| Laser | Laser turret, personal laser defense |
| Electric | Tesla turret, destroyer capsule |

**Flat resistance vs % resistance:** Flat resistance subtracts fixed damage per hit (very effective vs weak projectiles, useless vs high damage). % resistance reduces after flat. Behemoths have high flat physical resistance — firearm magazine bullets do almost nothing; use piercing or uranium rounds which deal much higher raw damage that exceeds the flat resistance.

**Cannon shell piercing:** Tank cannon shells have a piercing power value — one shell can kill multiple enemies in a line. Piercing power decreases with each enemy killed. Uranium cannon shells have very high piercing, effective in dense crowds.

**Stomper acid:** Stompers deal acid damage in an area around them. Energy shields absorb this; physical armor does not. Tesla turrets' slow effect reduces the duration of stomper contact.

### Quality on Turrets and Ammo
**Wiki:** https://wiki.factorio.com/Quality

Quality effects are **per tier-level and additive**, with legendary counting as 5 levels:
- **Turret range +10% per level** → +50% at legendary. Range compounds with damage because
  a longer-reaching turret gets more shots off before anything closes.
- **Ammo damage +30% per level** → ×2.5 at legendary. This applies to the *ammo*, so
  upgrading magazines helps every turret firing them without touching the turrets.
- **Weapon range +10% per level** for handheld weapons; **+5% fork chance per level** on the
  tesla turret and tesla gun ammo.
- Everything also gains **+30% health per level**, which is what lets quality walls and
  turrets survive demolisher and stomper hits.

Priority when quality is scarce: **ammo first** (one recipe upgrades the whole defence line),
then turrets, then walls.

### Evolution Is Per-Planet (Space Age)
**Wiki:** https://wiki.factorio.com/Enemies

In Space Age the evolution factor is calculated **independently for each planet's
surface** — there is no single global evolution number. What counts as "pollution" in
that calculation also changes per planet:

| Planet | Pollution variable driving evolution |
|--------|--------------------------------------|
| Nauvis | Standard industrial pollution emissions |
| Gleba | **Spore production** |

The consequence that matters for planning: **industrial machinery brought from Nauvis
(assemblers, furnaces, etc.) emits neither pollution nor spores when operated on Gleba.**
Only agricultural tower spore output feeds Gleba's evolution. So on Gleba you can scale
manufacturing freely without accelerating enemy evolution — it is *farm size*, not
factory size, that arms the pentapods against you. Keep agricultural towers to the
minimum footprint that meets demand and evolution stays slow no matter how big the base
gets.

Type `/evolution` in the in-game console to see the exact per-surface breakdown of time,
pollution/spore and nest-destruction contributions.

**What each evolution milestone actually costs (Wiki: Enemies).** The wiki's appearance
table now quotes each threshold in *three* interchangeable currencies, which is what makes
it usable for planning — any one of them alone reaches the same evolution:

| Evolution | Pollution | Hours (time alone) | Nests destroyed | First appearance |
|---|---|---|---|---|
| 20% | 278k | 17.4 | 125 | Medium biter |
| 25% | 370k | 23.1 | 167 | Small spitter |
| 40% | 741k | 46.3 | 334 | Medium spitter |
| 50% | 1.111M | 69.4 | 500 | Big biter, big spitter |
| 70% | 2.592M | 162.0 | 1167 | — |
| 90% | 10M | 625.0 | 4500 | Behemoth biter, behemoth spitter |

Two planning consequences. **Evolution rises on its own** — roughly 17 hours of wall-clock
play reaches medium biters and ~69 hours reaches big biters even in a spotless factory, so
"keep pollution low" delays the ladder, it does not stop it. And **clearing nests is
expensive evolution-wise**: 500 destroyed nests alone reaches 50%. Aggressive early
expansion buys territory at the price of a harder enemy, which is the argument for
artillery-clearing *after* the defence line is built rather than before.

**How expansion picks a target (2.1 mechanics, Wiki: Enemies + 2.1.13 changelog).**
- Every 10–60 min (default settings; faster as evolution rises) one candidate chunk is
  picked at random, weighted by score, and a group from the nearest spawners walks there to
  found a nest or worm. 2.1.13 halved the **early-game max group size (20 → 10)** and raised
  the per-unit build cooldown from 5 s to 30 s, so expansions now settle more slowly.
- **Candidates only exist 3–5 chunks out from existing spawners** (Euclidean), must be ≥80%
  land on Nauvis (marsh on Gleba), and need a score ≥ 0.2 — anything lower is dropped from
  the pool. Score is 1.0 with no player structures within 3 chunks and no spawners within 6
  (taxi-cab), so the practical maximum is ~0.88.
- **One structure of any size marks a chunk as populated.** A single pipe or pole in a
  candidate chunk cuts its score as much as a building would — the cheapest way to deny
  expansion along a frontier.
- **Scores don't refresh when you build *near* a candidate**, only when you build *inside*
  one (or place/remove a tile there). After walling off a nest cluster, drop a structure or
  tile into the candidate chunks themselves so the denial actually registers.
- **A one-tile water gap blocks an expansion party's path** (the attempt fails and the chunk
  leaves the pool), even though the player can step across it.
- Since 2.1.13 an **alert fires when an expansion base is built inside radar coverage** —
  radar along the frontier now doubles as an expansion warning system.

### Nauvis (Biters)
**Wiki:** https://wiki.factorio.com/Enemies
**Key points:**
- Wall + flamethrower + laser turret is the classic reliable setup
- Artillery for passive nest clearing once researched
- Circuit network target priorities help conserve ammo — set rocket turrets
  to Behemoth-only, lasers handle the rest
- Setting laser turrets to prioritize spitters reduces damage taken in large attacks
- **Boxing a spawner in no longer neutralises it (2.1.7).** A biter/spitter spawner blocked
  from spawning units now emits a cloud of damaging acid, so the old trick of walling or
  building around nests to stop them spawning just gets those structures eaten. Clear the
  nest (or leave it room) instead of entombing it

### Vulcanus (Demolishers)
**Wiki:** https://wiki.factorio.com/Enemies (Demolisher section)
**Key points:**
- Demolishers patrol fixed paths — scout before building
- Small Demolishers can be killed with tanks + cannon shells early on
- Railgun is very effective against Demolishers, especially fired along their body length
- Walls are useful here unlike Gleba — Demolishers don't ignore them
- Rocket turrets essential for medium and large Demolishers
- **Massed gun turrets loaded with piercing rounds are a common demolisher-killing
  method** — cheap and available long before railguns. Piercing rounds carry 8 base
  damage per shot against the firearm magazine's 5, and that margin is what lets a
  gun-turret wall stay relevant into big-biter and demolisher territory once damage
  upgrades are in. Budget the ammo feed, not the turret count.
- No biter expansion — only fixed patrol routes, so aggressive expansion
  is safer than Nauvis once paths are mapped
- Demolishers release a **smoke cloud** that slows the player AND **damages nearby construction/logistic bots** — avoid using bots during Demolisher fights
- ☠️ **That smoke also disables mech armor flight and forces you to land — even over lava.**
  Flying in over a lava lake to engage a demolisher is a death sentence, not a shortcut. Mech
  armor otherwise auto-flies whenever you walk into any obstacle (cliffs, trees, buildings,
  water, lava, ammonia, slowing terrain), which makes it easy to forget you are relying on it.
- **Spidertron is the safer approach vehicle here:** unlike the car and tank, its speed is
  unaffected by terrain, and its four rocket launchers fire in chain mode with auto-targeting
  that works **even with no passenger aboard** — you can send it in remotely. Note its
  ingredients span two planets in Space Age (raw fish + uranium-235 from Nauvis, carbon fiber
  from Gleba), so plan the build before you need it.

### Gleba (Pentapods)
**Wiki:** https://wiki.factorio.com/Enemies (Pentapod section — Stomper info is on the Enemies page, no separate Stomper article)
**Key points:**
- Three enemy types: Wrigglers (small), Strafers (ranged, updated ranges: small 25, medium 28, big 31), Stompers (massive)
- Stompers simply walk over walls — walls are not a viable containment strategy. Brute force firepower is required
- Rocket turrets for Stompers, Tesla to slow them so rockets can connect
- Artillery is effective for clearing nests within your spore cloud — fewer nests means fewer attack waves
- Landmines surprisingly effective as supplemental damage against Stompers
- Redundant roboport coverage essential — auto-repair keeps defenses up
  after Stomper attacks destroy turrets
- Egg hatching inside factory is a real threat — automate egg processing
  and don't let them sit in chests

### Aquilo (No Ground Enemies — Heating Is the Threat)
**Wiki:** https://wiki.factorio.com/Aquilo

**⚠️ Aquilo has NO ground enemies.** During development, floating jellyfish-like creatures were planned but cut before release because they made early Aquilo progression "much slower" (FFF #429). The Enemies wiki page lists no Aquilo entry. The real challenge on Aquilo is purely environmental: the cold.

**The heating constraint is the entire game on Aquilo:**
Every electric building freezes and stops working unless it is within 1 tile (orthogonally or diagonally) of a heat source above 30°C. See the Aquilo planet section (§ Space Age Strategies) for the full heat consumption table and building placement rules.

**What turrets are actually for (Aquilo context):**
- **Ground turrets on Aquilo serve no defensive purpose** — there are no enemies on the surface. You do not need to build a defensive perimeter on Aquilo.
- Railgun turrets are **unlocked by Aquilo research** but are deployed on your **space platform**, not on the Aquilo surface. The route to Aquilo has extremely high asteroid density (oxide chunks at 25% rate), so the platform needs heavy asteroid defense before making the trip.
- Railgun turrets can also be shipped back to Nauvis or other planets for ground defense there — they are not Aquilo-exclusive in use, only in unlock.

**Bots on Aquilo:**
- Robots consume **500% energy** compared to Nauvis (due to high gravity-to-atmospheric-pressure ratio, not the cold). Factor this into power planning — a roboport cluster that barely worked on Nauvis will drain significant power here.
- Construction bots are still essential for building on the ice — avoid manual placement wherever possible.
- Keep roboport networks small and power-stable; large bot swarms significantly stress the power grid.

### Space Platforms (Asteroids)
**Wiki:** https://wiki.factorio.com/Space_platform
**Key points:**
- Asteroids are the only threat — no enemy units
- Gun turrets handle small asteroids, rocket turrets for medium/large
- Railgun turrets are very effective against huge asteroids due to high physical damage bypassing flat resistance
- Aquilo-bound platforms must carry rocket turrets to survive large asteroid density on that route
- Ammo supply on platforms is a logistics puzzle — belt-fed turrets from
  onboard production is the reliable approach
- Ice-heavy asteroid zones (near Aquilo) can starve metal production — plan for mixed asteroid chunk collection

### Combat Research Breakpoints
**Wiki:** https://wiki.factorio.com/Technologies (§ Infinite research breakpoints)

Certain infinite research levels provide notable efficiency jumps — useful planning targets.

| Technology | Key breakpoints |
|---|---|
| Physical projectile damage | Level 1: Gun turrets loaded with firearm magazines kill basic biters in 3 shots instead of 4 — greatly conserves iron plates. |
| Stronger explosives | Level 2: Grenades destroy trees in one hit. Level 7 (Space Age): Rockets one-shot medium asteroids. Level 12 (Space Age): Rockets two-shot large asteroids. Level 16 (Space Age): Explosive rockets two-shot large asteroids with direct damage. |
| Laser weapons damage (Space Age) | Level 11: Laser turrets destroy small asteroids in one damage cycle. |
| Railgun damage (Space Age) | Level 2: Railgun turrets destroy all asteroid sizes in one shot — conserves ammo significantly. |
| Railgun shooting speed (Space Age) | No breakpoint since 2.1.7: the old level-10 turret cap (0.845 shots/sec, animation-locked) was removed, so every level keeps raising turret fire rate. |
| Artillery shell damage (Space Age) | Level 9: Artillery shells defeat Nauvis spawners and behemoth worms in one hit — greatly conserves shells. |
| Refined flammables | Level 9: Flamethrower turrets require 90% less crude oil to destroy Behemoth Biters — greatly conserves fuel. Level 16: 95% less crude oil required. |

### Land Mines (rewritten on the wiki, 2026-08)
**Wiki:** https://wiki.factorio.com/Land_mine

Land mines are the **only passive defense in Factorio**: enemies damaged by a mine do not
aggro. That makes a minefield a genuine attrition layer in front of a wall rather than
another thing that pulls a wave onto you — but the passivity is easy to lose, because
enemies *do* aggro on a mine they can still see (see arming, below).

**Placement is unusually permissive:**
- Placeable on both natural terrain and artificial tiles, **including concrete** — so a
  minefield can go under the paved approach to a wall, not just on bare ground.
- They **do not obstruct players, vehicles, or projectiles**. Mines can therefore be laid
  *inside* a turret line's field of fire without blocking it, and you can drive over your
  own field.
- Placement is free-form (no tile-grid snap), so hand-placed fields are ragged. Use a
  **blueprint** when you want a regular lattice.

**Arming window is the tactical catch:** a freshly placed mine is inert for **2 seconds**
while it buries itself, and during that window it counts as a military structure —
enemies attack it on sight. Mines must be laid *before* a wave arrives; laying them into
an incoming attack just feeds the biters free kills. Once armed, mines become untargetable
and are ignored entirely.

**Destruction and friendly fire:**
- Armed mines still die to **area-of-effect damage** — a spitter's acid, and equally your
  own grenades, flamethrower turrets, rocket turrets, and railgun turrets. **Do not overlap
  a minefield with flamethrower turret coverage**; the turret will clear your own field.
- Since **2.0.48**, an armed mine that is destroyed by damage detonates (unarmed ones do
  not) — so a field hit by splash damage chain-reacts rather than being silently wasted.
- Mines leave **ghosts**, so a construction-bot network rebuilds a spent field
  automatically. A minefield inside roboport coverage is effectively self-maintaining and
  is the main reason to keep one as permanent infrastructure rather than a one-off.

**Space platform caveat:** since 2.0.24, a mine detonating on a space platform **damages
the platform tiles** around it. Mines are not a free asteroid-defense layer up there.

**Circuit control:** mines can be wired to circuit and logistic networks with an
**"Enable if"** condition that triggers detonation on command. Note the trade-off —
using that control behavior **disables proximity triggering entirely**, so a wired mine
is a remote demolition charge, not a smarter tripwire. See `logistics-circuits.md`.

### Turret Creep
**Community reference:** **Michael Hendriks** (YouTube) — "Ultimate Deathworld" series is the definitive guide to optimised early-to-mid-game combat; the most thorough Factorio combat strategy content available. **Trupen** (YouTube) — concise, fast-paced turret pushing and combat mechanic tutorials.

Turret creep is a manual technique for expanding your safe perimeter on Nauvis by using turrets as a mobile frontline rather than a static wall.

**The core loop:**
1. Identify the nearest enemy nest cluster at the edge of your current safe zone.
2. Place gun turrets (or laser turrets) **20–25 tiles from the nearest nest** — close enough to shoot it, far enough to be outside the nest's immediate guard biter aggro radius (~7–10 tiles from the nest edge).
3. Manually supply ammo (gun turrets) or ensure power reaches the line (laser turrets).
4. Wait. Turrets will kill approaching biters and eventually wear down the nest.
5. Once the nest is cleared, advance the turret line 15–20 tiles toward the next nest cluster and repeat.

**Handling worms:**
Worms are stationary and fire acid at long range (small worm: 25 tiles, big worm: 38 tiles, behemoth worm: 48 tiles). Before advancing turrets into worm range:
- Use a tank or car to kite and snipe the worm from maximum personal weapon range.
- Cannon shells deal explosion damage — effective against worm fire resistance.
- Alternatively, use artillery once researched (see below).

**Turret type comparison for creep:**

| Turret | Best use in creep | Weakness |
|--------|------------------|----------|
| Gun turret | Cheapest; effective against all biter sizes with piercing/uranium ammo | Ammo logistics |
| Flamethrower | Devastates dense biter crowds; great for nest clearing | Needs light oil supply; large AoE can hit your own turrets |
| Laser | No ammo logistics; reliable unmanned outposts | High power draw; idle drain; needs power infrastructure extended to front |

**Personal combat against nests:**
The submachine gun (SMG) has increased range and high fire rate but struggles to kill nests quickly alone. Effective technique: use the SMG against approaching biters, then switch to a shotgun for close-range blasts against the nest itself. Toggling between the two weapons is much more ammo-efficient than trying to destroy a nest with the SMG alone.

**Ammo supply:**
Ammo depletion is the most common failure mode.
- **Early game trick:** Hold **Z** while dragging across a row of gun turrets — this rapidly inserts a half-stack of ammo into each turret from your inventory. Fastest way to arm a new frontline in seconds.
- Run a yellow belt from your main base to the creep line for continuous supply, or use construction bots with a personal roboport and a "trash everything" filter to auto-resupply.
- **Never leave a gun turret frontline without a live ammo feed.**

**Laser turret deployment shortcut:**
Create a **blueprint** of laser turrets grouped around a medium power pole or substation (e.g., 6 laser turrets around 1 substation). With a personal roboport equipped, your bots build the entire fortified cluster instantly from your inventory — far faster than placing each turret manually. Extend power poles back to your base and the cluster is self-sustaining.

**Tesla turrets in creep:**
Tesla turrets arc between enemies, slow them, and push them back — excellent for buying time while gun/laser turrets reload. Place 1–2 Tesla turrets at the frontline to stun counterattack waves so they can be finished off before they close to melee range.

**Artillery targeting remote (as of 2.0.7):**
The artillery targeting remote is now a **shortcut bar tool**, not a craftable inventory item. It is available for free in the shortcut bar at any time once artillery is researched. It can still be placed in the quickbar if desired. No need to craft or carry it.

**When Artillery replaces turret creep:**
Once **Artillery turrets** are researched (requires military 4, Vulcanus or late Nauvis), turret creep becomes mostly obsolete:
- Artillery has a 224-tile range (far outside biter retaliation range of ~35 tiles).
- "Shoot to decimate" mode automatically attacks nests within range.
- Artillery can clear a ~224-tile radius perimeter while you do something else.
- Turret creep is still useful for **targeted expansion** (clearing one specific nest to build an outpost) or when artillery ammunition is constrained.

**Tips:**
- Bring wall segments to build a small perimeter around your frontline turrets — walls buy time against concentrated attacks without requiring more turrets.
- Watch for biter nest respawn: nests do not respawn once killed, but biters from other nearby nests may rush the new line.
- Decrement your perimeter systematically: clear east, then south, then west — don't try to expand in all directions simultaneously.
