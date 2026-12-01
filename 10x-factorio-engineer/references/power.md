<!-- TOPICS: power, solar, solar panels, accumulators, nuclear power, nuclear reactor, heat exchangers, turbines, Kovarex, uranium, U-235, U-238, enrichment, steam power, boilers, steam engines, fusion power, fusion reactor, fusion generator, fluoroketone, lightning rods, lightning collectors, Fulgora power, lightning, power ratio -->

This file covers all power generation methods in Factorio: solar, nuclear, Kovarex enrichment, steam, fusion, and Fulgora lightning.

---

## Power

### Solar + Accumulators
**Wiki:** https://wiki.factorio.com/Solar_panel
**See also:** https://forums.factorio.com/viewtopic.php?t=119040 for the
definitive community deep-dive including quality combinations.

**⚠️ Cheat sheet solar ratio is Nauvis-only — always note this when Space Age
is involved. The ratio changes dramatically per planet.**

**Accumulators per solar panel (normal quality, Factorio 2.0):**

| Planet | Solar output | Day/night cycle | Acc/panel ratio | Practical ratio |
|---|---|---|---|---|
| Nauvis | 60 kW (100%) | 420s | **0.84672** | 25 panels : 21 acc |
| Vulcanus | 240 kW (400%) | 90s | **0.72576** | 25 panels : 18 acc |
| Gleba | 30 kW (50%) | 600s | **0.6048** | 25 panels : 15 acc |
| Fulgora | 12 kW (20%) | 180s | **0.072576** | solar barely viable — use lightning |
| Aquilo | 0.6 kW (1%) | 1200s | **0.024192** | solar not viable here |
| Space platform | varies by location | — | depends on star proximity | — |

**Key points Claude should always cover:**
- Nauvis blueprint reused on Vulcanus slightly over-builds accumulators — fine
  but wasteful. Vulcanus nights are so short accumulators may hit throughput
  limits before fully discharging — factor in accumulator output (300 kW normal)
- Gleba solar is usable but space-inefficient; pollution still attracts
  pentapods so a large solar field does increase attack frequency
- Fulgora: solar output is weak — lightning collectors are the intended power
  source. Solar is a minor supplement at best
- Aquilo: solar is essentially useless (1% output). Use fusion power or
  import fuel for heating towers
- Quality affects both output and storage — higher quality accumulators store
  more but the ratio still shifts; always upgrade accumulators before panels
- **Why accumulators first, quantified:** quality gives panels **+30% output per
  tier-level** but accumulators **+100% (+5 MJ) capacity per tier-level**. At legendary
  (5 levels) that's ×2.5 output versus ×6 storage, so the acc/panel ratio falls sharply
  as quality rises — upgrading storage is over twice as effective per item.
- **Steam chain scales too, but not efficiently:** boilers, steam engines, steam turbines
  and nuclear reactors all gain **+30% output rate per tier-level** — and their fuel
  consumption *and* pollution rise at exactly the same rate. Quality steam is denser per
  tile, never cheaper per joule. Accumulators are the exception: quality raises both their
  output and their input rate.
- Universal layout tip: a 2.117 acc/panel ratio works on all planets at all
  quality combinations but is very wasteful — only use if you want one
  blueprint for everything

### Nuclear Power
**Wiki:** https://wiki.factorio.com/Tutorial:Nuclear_power
**Core units:**
- 1 reactor = **40 MW** base output
- 1 heat exchanger = **10 MW** consumption → produces **103.09 steam/sec**
- 1 steam turbine = **5.82 MW** max output, consumes **60 steam/sec**
- 1 offshore pump = **1200 water/sec** → supplies **116.4 heat exchangers**

**⚠️ The cheat sheet "1 reactor → 4 exchangers → 7 turbines" is for a
single isolated reactor only. Ratios change significantly with neighbor bonuses.**

**Neighbor bonus:** Every reactor gains +100% heating power per adjacent
active reactor (sides only, not diagonals). A 2×2 block gives each reactor
2 neighbors = 3× base output = **120 MW per reactor**.

**Heat exchanger count formula:**
```
Total MW = sum of (40 MW × (1 + neighbor_count)) per reactor
Heat exchangers = Total MW / 10
```

**Turbine count formula:**
```
Turbines = Heat exchangers × 1.718  (exact ratio, round up)
Practical shortcut: 7 turbines per 4 heat exchangers (slight overcapacity, clean layout)
```

**Common build ratios (vanilla 2.0):**

| Layout | Reactors | MW total | Heat exchangers | Turbines | Offshore pumps |
|---|---|---|---|---|---|
| Single reactor | 1 | 40 MW | 4 | 7 | 1 |
| 1×2 (line of 2) | 2 | 160 MW | 16 | 28 | 1 |
| **2×2 (standard)** | **4** | **480 MW** | **48** | **83** | **1** |
| 1×4 (line of 4) | 4 | 480 MW | 48 | 83 | 1 |
| 2×4 | 8 | 1120 MW | 112 | 193 | 1 |
| 2×8 | 16 | 2400 MW | 240 | 413 | 2 |

**2×2 is the most common starter build** — 480 MW, tileable, fits a clean
blueprint. The cheat sheet commonly shows this layout.

**Water supply (2.0):**
- In Factorio 2.0, 1 water now produces 10 steam in heat exchangers — this
  dramatically reduced pump requirements compared to pre-2.0
- Having one pump is now enough for nuclear power in 2.0 where previously
  you might need many pumps
- A single offshore pump (1200 water/sec) is sufficient up to and including
  a 2×4 array. Only very large arrays (2×8+) need more than one pump

**⚠️ Pipe pressure loss is gone in 2.0:**
- Factorio 2.0 completely rewrote the fluid system — there is no longer
  realistic fluid flow through pipes; fluid pushed to a segment is immediately
  available at any point along it
- Pre-2.0 advice about pump placement, pipe length limits, and pressure drop
  workarounds is obsolete — pipes just work
- The cheat sheet and many forum posts predate this change — ignore any
  advice about needing pumps mid-pipeline to combat pressure loss

**Fuel efficiency:**
- Reactors consume one fuel cell every 200 seconds regardless of load —
  use circuit logic to only insert fuel when temperature drops below ~900°C
- Steam storage tanks between exchangers and turbines let you buffer output
  and run reactors at full efficiency during low demand
- Reactor stuck at 1000°C = heat going nowhere — add more exchangers or
  check pipe connections

**Heat pipe distance:**
- Heat pipes still have a thermal throughput limit — run parallel heat pipe
  runs for very large arrays (2×8+)
- Unlike water pipes, heat pipe distance still matters for heat transfer rate
- Rough throughput limits: 1 pipe handles ~21 exchangers one side / ~31 both sides.
  Two parallel pipes: ~29 one side / ~42 both sides. Beyond ~133 tiles from reactor,
  a single 40 MW path loses efficiency.

**Fuel supply:**
- Fuel cell recipe: 1× U-235 + 19× U-238 + 10× iron plate → 10 fuel cells. Each cell = 8 GJ.
- U-235 yield: ~7 U-235 per 10,000 ore processed (0.07%). Expect 1 U-235 per ~1,428 ore.
- Rule of thumb: ~1 uranium processing centrifuge per reactor for steady U-235 supply.
- In 2.0, reactors can be **wired directly to read their own heat level** — no steam tank workaround needed to trigger fuel insertion via circuit.

### Kovarex Enrichment Process
**Wiki:** https://wiki.factorio.com/Kovarex_enrichment_process

- **What it does:** Enriches U-238 into U-235 using existing U-235 as a catalyst. Run in a centrifuge.
- **Recipe (gross):** 40 U-235 + 5 U-238 → 41 U-235 + 2 U-238. **Net per cycle: +1 U-235, −3 U-238.**
- **Catalytic recipe:** The 40 U-235 and 2 U-238 are treated as catalysts, not consumed. Productivity bonuses apply only to the net +1 U-235 output — extra production from productivity generates +1 U-235 (not +41).
- **Bootstrapping is the hard part:** The centrifuge needs 40 U-235 loaded before it can run. Early uranium processing yields ~0.07% U-235, so expect ~570 ore to reach 40 U-235. Patience required before the loop starts.
- **Once running:** U-235 is no longer the bottleneck — each cycle nets at least 1 U-235 (more with productivity modules). A single centrifuge running Kovarex can supply multiple reactors.
- **Productivity modules stack very well here** — each productivity module increases the net U-235 yield per cycle. Fill the centrifuge with productivity-3 modules for best return.
- **Common setup:** Filter inserter configured to keep exactly 40 U-235 in the centrifuge input; a second inserter outputs excess U-235 and the U-238 byproduct to separate storage.

### Steam (Early Game)
**Wiki:** https://wiki.factorio.com/Power_production

**Core ratio:** 1 boiler : 2 steam engines. Each boiler produces 60 steam/s at 1.8 MW thermal; each steam engine consumes 30 steam/s and outputs **900 kW**. One boiler feeds exactly 2 engines = 1.8 MW output.

**Standard build block:** 1 offshore pump → 20 boilers → 40 steam engines → **36 MW** per block.
- Offshore pump: 1200 water/s. Each boiler consumes 6 water/s → 200 boilers max per pump. In practice build 20-boiler segments; one pump covers 10 such segments.
- Coal: each boiler burns coal at ~0.45 coal/s — one piece every ~2.2 s (4 MJ/coal ÷ 1.8 MW thermal). A full 20-boiler block needs ~9 coal/s.
- **Belt sizing:** one full yellow belt of coal (**15 coal/s**) supplies **60 MW**, feeding ~33 boilers — so a single yellow belt covers a 20-boiler block with room to spare, and 1.5 blocks at saturation.
- Fuel density scales consumption inversely: **wood burns twice as fast** as coal, **solid fuel 3× slower**. Swapping a coal line for solid fuel cuts belt pressure by two thirds.
- **Energy buffering:** a single stack of coal holds **200 MJ** versus **750 MJ** for a full steam storage tank — but per tile of build, chests of fuel are the highest-density energy buffer available. Store fuel, not steam, when the goal is reserve capacity.
- Inserters can *remove* fuel from boilers as well as insert it, so a chain of boilers can be fed by passing coal down the line rather than belting to each one.

**When to build it:**
- Place steam power at game start — it's available before any tech research.
- A single 20-boiler block (36 MW) sustains early automation (red + green science) comfortably.
- Build a second block before starting chemical science (blue) production.

**When to transition away:**
- Solar becomes cost-effective once you can mass-produce accumulators and solar panels (~mid-green-science).
- Nuclear is strictly better than steam at scale — plan the transition around the time you unlock blue science or shortly after.
- Common trigger: coal supply becoming a constraint (competing with smelting / plastic production).

**Common early-game mistakes:**
- Forgetting burner inserters on boilers: if coal stops and all inserters are electric, the whole power grid deadlocks — keep at least one burner inserter per boiler line.
- Underbuilding: 4–8 steam engines feels like enough until green circuits hit. Build 40 engines minimum before starting red science automation.
- Not expanding coal mining before it runs out — steam power competes directly with smelting for coal.

### Fusion Power (Space Age)
**Wiki:** https://wiki.factorio.com/Fusion_reactor and https://wiki.factorio.com/Fusion_generator
**Core units:**
- 1 fusion reactor = **100 MW** plasma output base, requires **10 MW** electricity to run
- 1 fusion generator = **50 MW** max electrical output
- Neighbor bonus: +100% plasma output per adjacent reactor (plasma connection only,
  not all 3 sides like nuclear — one shared fluid connection is enough)
- Fusion fuel cells scale with load — **no wasted fuel** unlike nuclear reactors

**Generator ratio formula:**
```
Generators per reactor = 2 × (1 + neighbor_count)
```

**Common build ratios:**

| Layout | Reactors | MW total | Generators needed |
|---|---|---|---|
| Single reactor | 1 | 100 MW | 2 |
| 1×2 (line, 1 neighbor each) | 2 | 400 MW | 8 |
| 1×3 (center gets 2 neighbors) | 3 | 800 MW | 16 |
| Large array (avg 2+ neighbors) | N | varies | 2 × (1 + avg_neighbors) × N |

**Key mechanics:**
- Fluoroketone is not permanently consumed — it circulates as coolant,
  converted to plasma by the reactor and returned as hot fluoroketone by
  generators. Only the initial fill is needed; top up as the system grows
- Starting a fusion setup requires external power to bootstrap — once
  plasma is flowing through generators the system can power itself
- Generators produce hot fluoroketone as a byproduct — must be piped
  to a cryogenic plant to cool back to fluoroketone (cold) and recirculate.
  If hot fluoroketone backs up, generators stop producing power
- Each reactor consumes at most **4 cold fluoroketone/second**. Rule of thumb: **1 cryogenic plant per reactor** is sufficient to keep the coolant loop flowing (no modules).
- The generator's hot-fluoroketone output is **exactly equal** to the plasma it consumes, so
  the loop is conserved end-to-end — sizing the cryogenic plants to reactor throughput is
  the whole problem; there is no leakage to compensate for.
- **The hot → cold recipe cannot take productivity modules.** Don't plan on prod modules
  shrinking the cryogenic-plant count in a fusion loop; speed and quality are the only
  levers. (Unrelated recipes that merely *use* fluoroketone as a coolant return only half
  as much hot fluoroketone as they consume — those do need make-up supply.)
- Do not build more generators than the ratio supports — excess generators
  deplete stored plasma and cause others to show "no fluid input"
- Higher quality reactors give more power per tile but worse fuel
  efficiency due to losing neighbor bonuses. Normal quality reactors with
  more neighbors out-perform legendary isolated reactors on fuel per MWh.
  Quality is worth it only when space is constrained (e.g. space platforms)
- **The neighbour bonus is free power — coolant draw does not scale with it.** Each linked
  operating reactor adds **+100%** to the energy potential of the plasma, but consumption stays
  at 4 cold fluoroketone/s (× quality) regardless. Two adjacent reactors consume exactly what
  two isolated ones do while producing far more, so adjacency costs nothing in coolant or
  cryogenic plants. This is *why* the point above holds: never build isolated reactors.
- Unlike every other generator, **plasma temperature is variable** and set by the neighbour
  bonus — 1,000,000 °C with no bonus, scaling up as links are added. Power output follows the
  plasma heat, not the fuel rate.
- **Part-load plants waste the bonus — pulse them.** Because the neighbour bonus scales with
  each neighbour's *current* output, a multi-reactor plant idling below max load extracts
  less energy per fuel cell than it could. The wiki's community fix ("pulsed coolant
  fusion"): share coolant between the reactors and meter it with a circuit-controlled pump,
  so the reactors run at full output in sync and then halt when their reserves run dry,
  while the generators keep running off their internal plasma buffers. Only worth building
  when a fusion plant spends long periods well below capacity.

**Fusion vs Nuclear:**
- Fusion is strictly more power-dense and fuel-efficient at scale
- Nuclear is simpler to bootstrap and doesn't require Aquilo fluoroketone
- For space platforms: fusion preferred due to space constraints once unlocked
- For Aquilo base power: fusion is the intended endgame solution

---

### Lightning Rods & Collectors (Fulgora only)
**Wiki:** https://wiki.factorio.com/Lightning_rod and https://wiki.factorio.com/Lightning_collector
**Two buildings:**

| Building | Unlock | Range (normal quality) | Energy efficiency | Recipe cost |
|---|---|---|---|---|
| Lightning rod | On arrival | 15 tiles | 20% normal → 50% legendary | Cheap (steel + copper + brick) |
| Lightning collector | After EM science | 25 tiles | 40% normal → 100% legendary | Expensive (holmium + batteries) |

**Quality raises reach as well as efficiency** — both by **+30% per tier-level**, so at
legendary (5 levels) each is ×2.5: the rod's radius goes 15 → **37.5 tiles** and the
collector's 25 → **62.5 tiles**. The efficiency column above is the same rule applied to
20% and 40%. Because coverage scales with the *square* of radius, a legendary rod protects
~6× the area of a normal one — quality reduces rod *count* far faster than it raises
per-rod output, so upgrade housings before adding more rods.

Both buildings cannot be crafted on any planet other than Fulgora (other planets lack the required magnetic field strength).

**How lightning power works:**
- Lightning rods protect an area from strikes — any lightning in their
  radius hits the rod instead of your buildings, generating a burst of power.
  Peak output is limited only by the connected grid's demand, with 150 MW
  internal drain
- Lightning rods convert threat into resource — the sky tries to kill
  you but you exploit it. Lightning collectors are the upgrade, protecting
  a much larger area and converting more of each bolt's energy to electricity
- Only one rod/collector benefits from each strike — if multiple overlap
  the same area, only one fires. Space them out to cover more area and
  capture more total strikes
- Placing multiple rods in the same small area does not generate more
  power — coverage area is what matters, not density
- **Storm budget (Wiki: Fulgora, Lightning rod):** storms last ~90 s of the 180 s cycle
  (sunset → night → sunrise, ramping like solar in reverse) and deliver **~6.5 strikes per
  chunk (32×32) per night**, each carrying **1 GJ**. An attractor banks `efficiency × 1 GJ`
  per hit (normal rod 200 MJ, normal collector 400 MJ) up to its capacity (rod 500 MJ,
  collector 1 GJ). Coverage radius is the attractor's reach; strikes whose source falls
  within reach + 10 tiles are pulled onto it. (The Power production page's "one strike every
  6.48 s" contradicts both pages and the wiki's own power tables — use per-night.)

**The 150 MW drain makes lightning "use it or lose it".** Every *charged* attractor bleeds
150 MW to ground on top of whatever the grid draws, so the fraction you actually keep is
`net efficiency = efficiency × P / (P + 150 MW × N_charged)`. A normal rod holding 200 MJ
with nothing pulling on it is empty in ~1.3 s. Consequences:
- **Lightning only pays when the grid can soak it.** Attach large loads (or accumulators to
  charge) to every attractor network; a rod island with little demand wastes most strikes.
- Bigger connected networks reach far better net efficiency — on the wiki's 30-chunk
  island estimate, going to ~150 chunks in range raises sustainable power ~10×, not 5×.
- Rough sustainable **night-time** power for a large (~30-chunk) island: normal rods
  ~200 MW (≈10% net), legendary rods ~640 MW (25%); normal collectors ~650 MW (30%),
  legendary collectors ~2.85 GW (82%). **Halve these for round-the-clock power**, since the
  day half runs off accumulators.

**Accumulator sizing:**
- Lightning storms only happen at night — accumulators must power the entire
  day cycle from stored charge
- Fulgora's cycle is 180 s. The wiki recommends storage for **~60% of the cycle** to be
  safe (storms ramp in and out): `storage = X MW × 108 s` → **~22 normal accumulators per
  MW** (5 MJ each), down to ~4 per MW at legendary.
- Example: 100 MW base needs ~2,200 normal accumulators just to ride out the day
- Accumulators charging at night add 0.3–0.75 MW of load *each* — size the night-time
  lightning budget for base load **plus** recharge
- Quality accumulators store more per tile — upgrade accumulators before
  worrying about rod quality. Even so, accumulators are the least space-dense part of a
  Fulgora grid; if land is the limit, cover the day with steam (solid fuel from scrap
  through heating tower + heat exchangers), which is bounded by ice-for-water instead

**Rod vs Collector choice:**
- Legendary lightning collectors have 100% efficiency vs 50% for
  legendary rods, and 3× the coverage area — making them far superior
  late game. But holmium is always a bottleneck, making rods much cheaper
  to mass produce early on
- Early Fulgora: use rods, they're cheap and effective enough
- Late Fulgora: transition to collectors for power-hungry EM plant arrays
- Very late: import a fusion reactor — at that point lightning becomes
  supplemental rather than primary power

**Island power isolation:**
- Islands cannot share power grids until Foundations are unlocked late
  in the game — even legendary electric poles can't bridge most island gaps
- Each island needs its own lightning rods + accumulator bank
- Small mining islands: a substation + handful of accumulators is enough
- Use efficiency modules everywhere until power is stable — EM plants are
  very power-hungry

**⚠️ First landing tip:**
- Lightning rods cannot act as electricity poles — they protect and
  generate but don't distribute power. You need substations or electric
  poles to connect them to your grid. Bring substation tech researched
  before landing — small and medium poles require iron sticks which can't
  be crafted without a powered recycler, creating a potential softlock
