<!-- TOPICS: megabase, megabase planning, SPM, science per minute, UPS, UPS optimization, updates per second, lag, beacons, beacon, speed modules, productivity modules, direct insertion, rail grid, blueprint organization, smelting at mine -->

This file covers megabase planning, UPS optimization, and beacon design for high-SPM Factorio factories.

---

## Megabase Planning

### General Megabase Advice
**See also:** https://forums.factorio.com/viewtopic.php?t=117167 (Space Platform 101 / megabase thread)

**Step 1 — Pick your SPM target first.**
Use the CLI (`python 10x-factorio-engineer/assets/cli.py --item <science-pack> --rate <N>`) to calculate exact machine counts, raw resource rates, and power requirements for each target. Work backward from your end product — if your milestone is 1,000 SPM, calculate exactly how many blue belts of copper and iron you need, then design your train and smelting capacity to match. Common targets:
- **1,000 SPM**: manageable first megabase; can be done with a hybrid bus+train layout.
- **10,000 SPM**: full city block design essentially required; dedicated smelting, massive train network.

**Planning tools:**
- **CLI** (this tool): calculates exact machine counts, raw resource rates, power for any SPM target
- **Helmod** (in-game mod): interactive production planner with multi-product support
- **Factory Planner** (in-game mod): visual production planning inside the game
- **FactorioLab / Kirk McDonald**: web calculators for quick sanity checks
- **Xterminator's "Base Tours" series** (YouTube): real player megabases showing how throughput problems were actually solved — useful for layout inspiration before you commit to a design

**Infrastructure before production:**
Build rail backbone, power grid, and roboport coverage *before* placing production blocks. The cardinal mistake is building 200 assemblers and then realising there's no rail to feed them.

**Rail grid design:**
- Choose a consistent rail block size (100×100 or 128×128) and commit to it everywhere. Inconsistent block sizes create junction nightmares.
- 4-lane unidirectional rails (2 lanes each direction on dedicated tracks) scale better than 2-lane bidirectional for high-density megabases.
- Pre-place junctions at every block corner — even when you don't need them yet. They're cheap; re-routing rails through a dense base later is very expensive.
- **Leave at least 4 tiles** between rail track and production area for signals, roboports, and future expansion.

**Smelting at mine mouth (most impactful early step):**
Ore stacks to 50 per slot; plates stack to 100. A cargo wagon holds 2× more resource value in plates than ore. Moving smelting to the mine removes half your ore train traffic and frees up belt/train capacity in the main base. This is the single easiest decentralisation step with the biggest payoff.

**Power planning:**
- Nuclear is the megabase standard. A 2×4 reactor array (8 reactors, 1,120 MW) is a tileable unit; replicate as needed.
- Fusion reactors (Space Age) are more power-dense when Aquilo is unlocked — ideal for space-constrained city blocks.
- Solar requires enormous land area at megabase scale and has poor UPS/tile ratio due to large accumulator counts.

**Consistent train length:**
Pick one train length (1-4, 2-4, or 1-8 wagons) and use it everywhere for a given resource. All stations for the same resource must match. Mixing lengths leads to partially-filled wagons and circuit logic complexity.

**Blueprint book organisation:**
- Separate books for: Rail infrastructure, Power (nuclear/solar/fusion tiles), Production blocks, Mining outposts, Defences.
- Use the blueprint "favourite" bar for the 5–8 most-placed items.
- Grid-snap all blueprints before the megabase build — misalignment by even 1 tile propagates into every copy.

### UPS Optimization
**Wiki:** https://wiki.factorio.com/UPS
**See also:** https://reddit.com/r/technicalfactorio — dedicated subreddit for deep UPS analysis

**What UPS means:** Updates Per Second — the game targets 60 UPS (one update every 16.7ms). When a single update takes longer than 16.7ms, the game slows below real-time. UPS is the megabase endgame; most players hit issues somewhere between 1,000 and 5,000 SPM depending on PC specs and factory design.

**Biggest UPS costs (rough order of impact):**

| Entity type | Why it costs UPS | Mitigation |
|-------------|-----------------|------------|
| Belts (items on them) | Every item on every belt is simulated individually | Direct insertion, fewer belt runs |
| Inserters (active swings) | Each swing is calculated per tick | Use bulk inserters at full stack size; reduce inserter count via direct insertion |
| Electric network | Updates per entity per tick | Merge substations; use big electric poles for fewer entities |
| Robots in flight | Each bot is an individual pathfinding entity | Avoid bots for continuous high-volume flows |
| Pollution cloud | Per-chunk simulation with pollution | Biters off / artillery to clear nests far out |
| Fluid simulation | Per-segment per tick | Fewer pipe segments via pumps and storage tanks |

**Direct insertion (highest-impact optimization):**
Machine output → inserter → machine input directly, bypassing belts and chests. This eliminates belt entity updates and chest access calculations. Standard pattern: assembler-3 → inserter → next assembler-3 in the production chain. Every step removed from belt-and-chest saves simulation time.

**Beacons + productivity modules (second-highest-impact):**
Assembler-3 with 4 productivity-3 modules + 8 speed-3 beacons produces 2–3× the output of an unmodulated assembler-3 while occupying the same tile footprint. Fewer machines for the same SPM = better UPS. The `--modules` and `--beacon` flags in the CLI calculate exact machine count reductions.

**Robots vs belts for UPS:**
At megabase scale, bots hurt UPS more than express belts for continuous high-volume flows — each bot is an individual entity with pathfinding. Belts with direct insertion are more UPS-efficient for ore → plate → circuit pipelines. Bots excel for irregular, low-volume deliveries (modules, science packs, ammo) where the alternative would be complex belt routing.

**Sleeping/idle entities:**
Inserters with nothing to do enter a sleep state (zero UPS cost). An inserter oscillating between awake and asleep (half-fed machine) costs more than one that is permanently awake (fully fed) or permanently asleep (input empty). Design for steady-state: machines should either be fully saturated or completely idle, not flickering.

**Electric network merging:**
Large substations (18×18 supply area) cover 4× the area of medium poles. Fewer power entities = fewer network update calculations. Prefer one substation per production cluster over many medium poles.

**Map chunk management:**
Every explored chunk is stored and partially updated even when empty. Radar scans expand the map. For UPS-critical play, disable radars in areas already fully charted and avoid over-exploring the map edges.

**Common UPS misconception — concrete floors:**
Placing concrete on the ground has **zero impact on UPS**. It increases player walking speed and changes map aesthetics, but the game engine does not run any different calculations for biters pathfinding on concrete vs. dirt. Paving the entire world only slightly bloats save file size. Do not spend time or resources on concrete for UPS reasons.

**Community benchmarkers (r/technicalfactorio):**
- **Flame_Sla** — publishes rigorous UPS benchmark saves; definitive source for per-entity costs
- **mulark** — detailed analysis of belt, inserter, and circuit network overhead at scale
These benchmark results are the basis for most UPS advice in the community.

### Beacons
**Wiki:** https://wiki.factorio.com/Beacon

- **What beacons do:** Transmit module effects to nearby machines (non-burner only). Each machine inside the beacon's area receives the module effects, scaled by the beacon's **distribution effectivity** (see below — it is 1.5 at normal quality, *not* a 50% reduction).
- **Only machines with module slots benefit** — a laser turret gets nothing. Beacons are also excluded from their own effects: modules in a beacon never reduce that beacon's power draw.
- **Coverage area:** 9×9 tiles centered on the beacon. Any machine with module slots whose footprint overlaps this area is affected.
- **Distribution effectivity:** normal quality = 1.5 (not 0.5 — the tooltip shows the effectivity, not the penalty). Two speed-3 modules in a beacon at normal quality apply +50% × 2 × 1.5 = +150% total speed (vs. +100% if placed in the machine directly). The CLAUDE.md formula: `beacon_speed = BEACON_EFFECTIVITY[quality] × sqrt(count) × 2 × SPEED_MODULE_BONUS[tier] × MODULE_QUALITY_MULT[module_quality]`.
- **Productivity and quality modules cannot go in beacons** — only speed and efficiency modules are permitted. This is a hard game rule.
- **Standard layout for assembler-3:** offset rows of assembler-3s and beacons so each machine is covered by **8 beacons** (each with 2 speed-3 modules). This gives maximum speed boost in the most common array layout.
- **Diminishing returns:** the transmission strength per beacon decreases as more beacons overlap the same machine. Surrounding machines around beacons (not beacons around machines) is more efficient. The wiki's multi-row array math gives optimum row count for large production blocks.
- **Don't over-beacon without productivity:** beacon speed increases machine rate, which increases raw material consumption proportionally. Only beacon machines that also run productivity modules (in the machine itself) — otherwise you're just spending more resources faster.
- **Space Age quality stacking:** beacon housing quality raises distribution effectivity (1.5→1.7→1.9→2.1→2.5 for normal→legendary). Machine quality raises crafting speed (+30%/+60%/+90%/+150%). Both stack multiplicatively with module bonuses.

**Beacon array sizing (the numbers that decide a block's shape):**

> ⚠️ In 2026-11 the wiki **removed its "Beacon arrays" section as outdated for 2.0** (the
> source of the row/multi-row formulas below). The coverage geometry — how many beacons a
> layout needs and how many reach each machine — is still plain counting and holds. What
> changed in 2.0 is the *payoff*: total effect grows with **√(beacons per machine)**, so
> each extra beacon is worth less (normal quality: 4 beacons = 3.0× one module's effect,
> 8 = 4.24×, 12 = 5.2× — doubling 4→8 buys only ~41% more). Treat "maximise beacons per
> machine" layouts as a power/space trade-off to re-evaluate, not a default.

Theoretical maximum beacons around a *single isolated* building, by footprint:

| Building footprint | Max beacons | Combined effect vs 1 beacon |
|---|---|---|
| 2×2 – 4×4 | 12 | 3.46× |
| 5×5 – 7×7 | 16 | 4.00× |
| 8×8 – 10×10 | 20 | 4.47× |

But **isolated buildings are the wrong design.** In row arrays the per-building maximum
drops (3×3 rows reach 8 beacons = 2.83×, 5×5 rows reach 10 = 3.16×) while the beacons
*needed* collapse:
- A single row of 3×3 machines flanked by a double row of beacons needs `2n + 6` beacons
  for n machines — averaging `2 + 6/n`, tending to **2 beacons per machine** instead of 8.
  That's a ~75% reduction in beacon count for a ~30% reduction in effect.
- **Multi-row arrays** share beacons between adjacent machine rows: total is
  `B(r,c) = (r+1)(c+3)` for r rows × c columns of 3×3 machines, tending to **1 beacon per
  machine** as the array grows. Optimal row count for n machines:
  `r = -0.5 + sqrt(n/3 + 0.25)`; arrays satisfying `c = 3r` are optimal.

**Alignment is worth 25% for free.** Offsetting a row of 3×3 machines by one tile relative
to the beacon rows changes coverage from **6 beacons to 8 beacons per machine** — same
building count, same beacon count. The general rule, by machine width mod 3:
- **Divisible by 3** (e.g. 3×3): optimal when machine sides do *not* align with beacon sides.
- **mod 3 == 1** (e.g. 4 wide): any offset is optimal.
- **mod 3 == 2** (e.g. 5 wide): align machine centres with beacon centres — this requires
  leaving a one-tile gap between machines.

**Two constraints that bite in practice:**
- Beacon-to-machine gap can never exceed **2 tiles**, so dense arrays leave almost no room
  for belts. Large beaconed blocks usually have to be fed by bots or underground weaving.
- Beacons draw **480 kW each and never idle** — they consume full power even when every
  machine they cover is halted. On a block that gates on demand, wire a power switch to cut
  the beacon row, or the idle draw dominates.
- **Beacon quality cuts power by −16.67% (1/6) per tier-level**, and legendary is 5
  tier-levels: **480 kW → 400 → 320 → 240 → 80 kW** for normal → legendary. A legendary
  beacon costs **one sixth** the power of a normal one *and* transmits 2.5/1.5 = 1.67× the
  effect. In a beacon-heavy megabase this is usually the single largest power saving
  available — upgrade beacon housings before adding generation capacity.

### Infinite Research Breakpoints
**Wiki:** https://wiki.factorio.com/Technologies (§ Infinite research breakpoints)

While infinite research can be leveled forever, certain levels provide practical caps or notable efficiency gains — these are useful factory milestone targets.

**Productivity research breakpoints (Space Age):**

Foundry, biochamber, and electromagnetic plant each have a **built-in 50% productivity bonus** that counts toward the 300% recipe cap. This is why these machines hit the cap at lower research levels than a standard assembler would — they start 50% of the way there before any modules or research are applied.

| Technology | Key breakpoints |
|---|---|
| Processing unit productivity | Level 13: EM plants with legendary prod modules hit the 300% productivity cap. Level 25: EM plants hit 300% cap with no modules. |
| Low density structure productivity | Level 15: Foundries with legendary prod modules hit 300% cap. Level 25: Foundries hit 300% cap with no modules. Level 30: electric furnaces / assemblers hit 300% cap with no modules — the point where non-foundry builds stop needing modules for it. |
| Steel plate productivity | Level 15: Foundries with legendary prod modules hit 300% cap. Level 25: Foundries hit 300% cap with no modules. Level 30: electric furnaces / assemblers hit 300% cap with no modules — the point where non-foundry builds stop needing modules for it. |
| Plastic bar productivity | Level 10: Cryogenic plants with legendary prod modules hit 300% cap. Level 15: Biochambers with legendary prod modules hit 300% cap. Level 25: Biochambers hit 300% cap with no modules. Level 30: Cryogenic plants hit 300% cap with no modules. |
| Rocket fuel productivity | Level 10: Cryogenic plants with legendary prod modules hit 300% cap. Level 15: Biochambers with legendary prod modules hit 300% cap. Level 25: Biochambers hit 300% cap with no modules. Level 30: Cryogenic plants hit 300% cap with no modules. |
| Rocket part productivity | Level 20: Rocket silos with legendary prod modules hit 300% cap. Level 30: Rocket silos hit 300% cap with no modules. |
| Mining productivity | Level 50: Big mining drills mining scrap saturate **one side** of a turbo belt. Level 110: Big mining drills saturate an **entire** turbo belt. |

**Silo quality raises launch throughput (2.1).** Since 2.1 the rocket silo's launch animation runs faster at higher quality — not shown anywhere in the UI, and modules/beacons don't affect it (they only speed rocket-part crafting). Minimum launch interval (Space Age): normal ~27 s (≈2.2 launches/min) → legendary ~18.3 s (≈3.3/min, +47%). When a silo is launch-bound rather than part-bound, upgrade its quality before building another.

**Drill quality extends patch life, and it compounds.** Quality reduces resource drain on
miners and pumpjacks by **−16.67% (1/6) per tier-level** — ×5 at legendary — and that
reduction is **multiplicative with productivity**, not additive. So it doesn't get swamped by
high mining-prod research the way a flat bonus would; the two stack into a patch that lasts
dramatically longer at the same output rate. When a rich patch is the constraint rather than
throughput, upgrading drill quality beats adding drills.
