---
title: "Chapter 4 — Transport: displacement, fines, agitation, gas — and the four regimes"
permalink: /theory/04-transport/
excerpt: "A Physical Theory of Pour-Over Extraction and Brewer Geometry, chapter 4."
toc: true
toc_sticky: true
author_profile: false
sidebar:
  nav: theory
---
{% raw %}
Chapters 2 and 3 explain how solutes leave particles and how water moves through a bed. This chapter is about everything that happens *to the dissolved material and the fine particles once they are in the liquid*: how much of it reaches the cup, how much stays behind, what carries it, what blocks it, and how these change with temperature and with the way the brew is driven — gravity, valve, plunger or pump.

Every number here is derived from a stated input with a stated source. Where the input is a measurement, the reference is given; where it is an estimate, it says so.

---

## 4.1 Retained liquor: the reservoir everyone forgets

### 4.1.1 The measurement

At the end of any brew the spent grounds are wet, and that wetness is not water — it is brew, at whatever concentration the liquid around the grounds had reached. Liang, Chan & Ristenpart measured how much: a retention ratio of **2.48 ± 0.19 g of liquid per gram of dry coffee** [1]. That is the total held by a drained bed, and it divides (Chapter 2 §2.4.5) into roughly 1.3 mL/g inside the particles — measured at 1.3–1.7 mL/g on vacuum-filtered, blotted grounds [97] — and about 1.2 mL/g held between particles by capillarity, a figure obtained by difference because nobody has measured it.

They measured it for a specific reason, which is worth following because it is the cleanest demonstration that the reservoir is real. There are two ways to measure extraction yield: read the dissolved solids in the liquid with a refractometer, or dry the spent grounds in an oven and weigh what is missing. The two should agree. They do not, and Liang showed algebraically why:

  E_oven = K·E_max·(1 − R_ret / R_brew)

where R_ret is the retention ratio and R_brew the brew ratio. The oven counts the dissolved solids sitting in the retained liquor as *unextracted coffee*, because they are still in the grounds when the grounds go in the oven. The discrepancy is largest at low ratios (R_ret/R_brew large) and shrinks as ratio rises — exactly the pattern their data show (Figure 4.1, right).

### 4.1.2 What it costs the cup

**[derived from [1]]** Take a 20 g dose at 1:15, brewed to 1.3% TDS in an immersion. The grounds retain 2.48 × 20 ≈ 50 g of liquid at 1.3%, holding 0.65 g of dissolved solids. Against the 20 g dose:

  0.65 / 20 = **3.3 extraction-yield points sitting in the grounds.**

In a percolation, later water pushes that liquor out ahead of it, and by the end the retained liquid is at the concentration of the final drips — 0.3 to 0.5% TDS — so the loss falls to about **1 point** (Figure 4.1, left).

> **This is the percolation/immersion gap.** Two to three extraction-yield points, arising from *where the dissolved material ends up*, not from how much was dissolved. It requires no exotic chemistry, it is the right magnitude to explain the observed difference between methods, and it means a percolation and an immersion at the same grind can have identical *true* extraction while differing by 2–3 points in the cup.

![Figure 4.1 — retained liquor accounting](/theory/fig/ch4_fig1_retained.png)

### 4.1.3 Displacement washing, derived

How efficiently later water recovers the liquor depends on the flow regime. This is the derivation behind the numbers.

**Set-up.** Treat the bed as a one-dimensional column of pore liquid at concentration c₀. At time zero, fresh water (c = 0) begins entering at the top at interstitial velocity v. Let x be depth measured in units of bed length, and V the volume of fresh water passed, measured in *pore volumes* (V = 1 means one full bed's worth of pore liquid has been pushed in).

**Plug flow with dispersion.** The concentration profile obeys the advection–dispersion equation, ∂c/∂t + v ∂c/∂x = D_L ∂²c/∂x². Its solution for a step input, expressed in the dimensionless variables above and the Péclet number Pe = vL/D_L (Chapter 3 §3.3), is the standard result (Ogata & Banks, 1961):

  c(x, V) / c₀ = 1 − ½ erfc[ (x − V)√Pe / (2√V) ]

The fraction of the *original* liquor still in the bed after V pore volumes is that profile integrated over the bed's length. A front sweeps down; dispersion smears it; the higher Pe, the sharper the sweep.

**Stirred tank.** If instead fresh water instantly mixes with the whole pore volume, the concentration decays exponentially: c/c₀ = e^(−V).

**[derived]** Results (Figure 4.2):

| Fresh water passed (pore volumes) | Settled, Pe = 5 | Settled, Pe = 20 | Settled, Pe = 50 | Churned (stirred tank) |
|---|---|---|---|---|
| 0.5 | 0.54 | 0.50 | 0.50 | 0.61 |
| 1.0 | 0.21 | 0.13 | 0.08 | 0.37 |
| 1.5 | 0.10 | 0.02 | 0.006 | 0.22 |
| 2.0 | 0.055 | 0.002 | < 0.001 | 0.135 |
| 3.0 | 0.016 | < 0.001 | < 0.001 | 0.050 |

The settled bed wins, and the margin grows with both Pe and the number of volumes passed. After two pore volumes a Pe = 20 bed has given up 99.8% of its liquor while a churned one still holds 13.5%.

![Figure 4.2 — displacement washing](/theory/fig/ch4_fig2_displacement.png)

**Translating pore volumes into grams.** For a 20 g dose the retained volume is ~50 g, so V = 1 is the last 50 g of a 300 g brew and V = 2 the last 100 g. A normal 1:15 pour-over passes about six retained volumes in total, so both regimes end up nearly complete and the settled/churned difference is worth perhaps 0.5 EY points. At 1:12, or in a hybrid brewer that drains once, it can be worth 2.

### 4.1.4 Three consequences

1. **Late water is displacement water.** The final third of a pour-over is washing, not extracting; the kinetic pool is largely spent by then (Chapter 2 §2.3). Cutting a brew short leaves liquor in the grounds.
2. **The settled/churned distinction matters most when late water is scarce** — low ratios, short brews, and single-drain hybrids.
3. **Hybrid brewers are the exposed case.** When a Switch or Clever opens, the pooled liquid above the bed has to get out. If the brewer's wall is a sink (Chapter 5 §5.1), much of it leaves through the wall paper rather than through the bed, and the bed's own retained liquor is barely displaced. Experiment E16.

---

## 4.1b Wetting: how water enters a dry bed

Sections 4.1 and 4.4 describe a bed that is already wet. This one describes the few seconds in which it becomes so, because it is where a common belief meets a claim a kitchen scale can refute: that a 2.5× bloom is wholly absorbed and nothing drips. It does drip, and the reason is worth setting out, because it is not the reason usually given.

### 4.1b.1 The question is not "how long does coffee take to soak"

The natural picture is a sponge: the grounds absorb water until they are full, and only then does any pass. On that picture the first drip is an *absorption* event, timed by how fast particles soak. The evidence says otherwise.

**[measured]** Hot water wets roasted coffee spontaneously. A sessile drop at 75 °C wicks into a packed bed "in a matter of a few seconds"; the representative contact angle is about 50°, well under 90° [97]. **[derived from [97]]** With cell-wall throats of ~10 nm, a Lucas–Washburn estimate fills the open pores of a 400 µm particle in about half a second, and of a 1.25 mm particle in about 16 s. So for filter grinds the particle's open pore space fills as fast as water is brought to its surface. It has no clock of its own.

**[measured]** There is, however, a slow tail that capillarity does not explain: a 1.25 mm grind held 80% of its final water at 3 minutes and was still rising at 20 [97]; NMR shows the mobile-water signal growing for up to 10 minutes [99]; and at 1 g of water per gram, liquid sits only in the outer cells of a 1 mm particle [98]. The likeliest cause is gas that must leave closed cells through nanometre throats. **[conjecture]** Nobody has measured it.

So particle uptake comes in two parts: a fast share, limited by supply, and a slow remainder that for now can only be given an empirical rate. Neither one times the first drip.

### 4.1b.2 What does: a front, a supply, and a storage

**[derived]** Water enters a dry bed as a wetting front. How fast the front can advance is Darcy's law applied over the wetted depth (the Green–Ampt form): the head of any pond, plus the weight of the wetted column, plus the capillary suction at the front — about 5 cm of head for 400 µm grains — against the resistance of the bed the water has crossed. Early on, the wetted depth is millimetres and the bed can take water faster than any kettle delivers it; later, in a fine, cold or deep bed, it cannot, and water stands on top. For a 3 cm filter bed the crossing time comes out between half a second and about 18 s depending on a permeability that has never been measured for a gravity-fed bed (Chapter 3 §3.2). Either way it is short beside a bloom.

The first drip falls when the front reaches the paper. How much water that takes is *the storage the front fills on the way down*:

| What the front fills | Per gram of coffee | Basis |
|---|---|---|
| Inter-particle pores, less ~15% left as trapped gas | ~1.0–1.4 mL/g | porosity and bulk density [97]; the gas fraction is the range for sands, unmeasured in coffee |
| Open pores of the particles it reaches | ~0.85 mL/g | dry pore volume from measured porosity [97] |
| Whole cross-section, or only part of it | × 0.4–1.0 | **[conjecture]** — clumps, the paper wall and gas pockets leave some for later |

Multiply through and the first drip can fall anywhere from under 1 g/g to about 2.3 g/g poured. A bed that had to be *completely* full first would need 2.2–3.8 g/g. **A drip before 2.5× is therefore not an anomaly; it is the direct signature that the front outran the storage.**

### 4.1b.3 Why the bed then holds on to it

**[derived]** The capillary fringe of a bed of 400 µm grains — the height of water capillarity can hold up against gravity — is 5–15 cm for clean grains and tens of centimetres with real fines. A pour-over bed is 2–4 cm deep. **The bed is shallower than its own fringe**, so once the pond is gone gravity cannot empty the gaps between particles; drainage stops with them roughly half full. That, plus the 1.3 mL/g inside the particles, is the measured 2.5 g/g [1], and it is why a "residual saturation" borrowed from soils (~0.1) is far too low for coffee.

### 4.1b.4 What the simulator does with this

The brew simulator implements exactly this picture, and its default model contains no wetting time constant. Infiltration is Darcy-limited and capped by the pour; nothing drains from a column until its front reaches the paper; the particles' open pores fill as the front arrives and the remainder follows at an empirical rate; and the column is counted as wet through once it has passed one pore volume of liquor, after which the ordinary retention curve applies. On a 15 g dose with a 45 g bloom poured at 4.5 g/s it gives a first drip at 4 s with 18 g poured (1.2×), 2.1 g/g held at the end of the bloom, and 2.45 g/g after drawdown against the measured 2.48 [1]. Pour the bloom twice as fast and the drip comes in half the time after the same weight of water.

**[practitioner, n = 1]** One filmed bloom is the only check so far: 20 g of coffee, 60 g of water poured in about 7 s, read frame by frame. Nothing reached the server for 3.5 s — about 29 g poured, 1.45× the dose — a foamy pond stood on the bed from early in the pour, and liquor was still arriving at 30 s. The simulator, given the same dose, weight and rate, puts the first liquor at 2.5–3 s with 21–25 g poured and leaves 7 g standing on the bed when the pour ends: the right picture, about half a second early. The same film showed that water landing on the wall of a dry brewer does not run round the bed into the cup — the dry paper and dry grounds take it — so wall bypass (Chapter 5 §5.3) cannot begin until the front has reached the paper.

Three of its constants are guesses (the swept share of the cross-section, which that one film puts near 1; the front suction; the slow uptake rate) and one is borrowed from sand (trapped gas). **No published measurement exists of the time or poured weight at first drip in a pour-over**, nor of the liquor passed during a bloom; almost every published brewing model starts from a bed that is already saturated [100][101]. E22 is the measurement.

---

## 4.2 Fines move with the water, not under gravity

### 4.2.1 Settling velocity, derived

A particle denser than water falls until drag balances its submerged weight. In the creeping-flow (Stokes) regime, valid for particle Reynolds numbers below about 1, the terminal velocity is

  v_s = (ρ_p − ρ_w) g d² / (18 μ)

Inputs: wet particle density ρ_p ≈ 1.15 g/cm³ (Chapter 3 §3.5), so Δρ ≈ 150–180 kg/m³; μ = 3.15 × 10⁻⁴ Pa·s at 90 °C. For particles above ~150 µm the Reynolds number exceeds 1 and drag rises above Stokes; Figure 4.3 uses the Schiller–Naumann correction, C_D = (24/Re)(1 + 0.15 Re^0.687), solved iteratively.

**[derived]**

| Particle | Settling velocity at 90 °C | Time to fall 3 cm |
|---|---|---|
| 600 µm | ~3–5 cm/s | < 1 s |
| 300 µm | ~2.2 cm/s | ~1.4 s |
| 100 µm | ~2.5 mm/s | ~12 s |
| 30 µm | ~0.25 mm/s | ~2 min |
| 10 µm | ~0.03 mm/s | ~17 min |

### 4.2.2 Crossing with the flow velocity

Interstitial flow in a pour-over bed is 0.7–3 mm/s downward (Chapter 3 §3.1). Cross the two:

![Figure 4.3 — settling velocity versus flow](/theory/fig/ch4_fig3_settling.png)

- **Boulders re-settle instantly.** Above ~200 µm, settling outruns the flow by an order of magnitude. A "slurry" exists only while you are actively putting energy in; the moment you stop, the coarse fraction is a bed again — with its fines rearranged.
- **Fines are advected.** Below ~100 µm, flow outruns settling by an order of magnitude or more. Fines do not "sink"; they go where the water goes, and stop only when a constriction narrower than they are catches them — the deep-bed filtration of Chapter 3 §3.4.

This is not only a derivation. Ellero & Navarini's espresso model includes, as an observed phenomenon, "reversible migration of small coffee particles in the direction of water flow" [103], and Hargarten et al. found that wetting itself *generates* new fines — the fine fraction rises after wetting, more so at higher temperature [83] (Chapter 3 §3.6.5). So the fines population is neither fixed nor stationary: it is created by grinding and by wetting, and moved by every pass of water.

### 4.2.3 The stall, with its timing

Disturbing a flooded bed resuspends fines that had been captured in the upper bed. In a flooded, non-flowing bed they then stay suspended — 30 µm fines take two minutes to fall 3 cm, and nothing is carrying them anywhere — and when flow resumes they arrive at the base paper together.

**[derived]** So the flow-rate collapse arrives some tens of seconds *after* the disturbance, at the time it takes fines to advect from mid-bed to the paper (~15 mm at ~1 mm/s ≈ 15 s, plus the time for the paper's conductance to fall as they accumulate). That delay is the practitioner signature, and it is the same 30–45 s signature seen when a hybrid brewer is opened after a steep [87][88] (Chapter 3 §3.7.3).

### 4.2.4 The asymmetry of agitation timing

- **During the bloom**, there is no net flow. Fines suspended by a stir have nowhere to go; when flow starts they will be captured somewhere in the bed, which is where they were headed anyway. Cost ≈ 0.
- **During flow**, the bed has already built a deposition profile that sets its permeability, and has been consolidated into a cake by ~380 Pa of drag (Chapter 3 §3.5). Disturbing it moves fines toward the paper — a surface filter with no reserve — and breaks the cake. Cost is high, twice over.

---

## 4.3 What agitation actually does, energetically

### 4.3.1 The numbers

It is worth knowing how much energy different actions deliver, because the numbers are smaller than the vocabulary suggests.

**A pour.** 5 g/s from 15 cm through a 4 mm spout: exit velocity ≈ 0.4 m/s, free-fall gain to v ≈ √(2gh) ≈ 1.7 m/s, kinetic power = ½ ṁ v² = ½ × 0.005 × 1.7² ≈ **7 mW**. **[derived]**

**A spoon stir.** Moving 300 g of slurry at ~0.2 m/s against form and viscous drag: order **0.1–1 W**. **[estimate]** Two to three orders of magnitude more than the pour.

**A spray.** The same 7 mW as the pour, but spread over the whole bed surface rather than one spot.

![Figure 4.4 — agitation energy map](/theory/fig/ch4_fig4_agitation.png)

### 4.3.2 Reading the map

- **Pour height does not "agitate the bed."** Seven milliwatts distributed over 30 cm² could not mix it. What a jet does is deliver all of that energy to *one spot*, where it excavates a crater and locally fluidizes a small volume — the worst possible distribution: local fines mobilization plus a seeded preferential path.
- **A stir is a genuinely different intervention**, capable of homogenizing the slurry. Useful during the bloom (§2.4 of Chapter 2 explains why: the fast pool is film-limited and the bloom liquid is immobile); costly during flow (§4.2.4).
- **A spray** is the same energy at two orders of magnitude lower local intensity. The case for distributed delivery is this, and it stands independently of any claim about "even wetting."

### 4.3.3 Combined with the particle physics

Spiro & Page tested the film question directly: the extraction rate from coffee-coated rotating discs was independent of rotation speed [78]. Agitation does not accelerate the kinetic pool. Putting that together with the fast-pool argument of Chapter 2 §2.4 and the fines cost above:

| Action | Fast pool | Kinetic pool | Fines | Net |
|---|---|---|---|---|
| Stir/swirl during bloom | **Helps** (breaks local saturation, wets clumps) | No effect | No cost (no flow) | **Do it** |
| Swirl to level the bed before flow | Minor help | No effect | Minor | Useful |
| High pour during main pours | Minor, local | No effect | **Craters, seeds channels** | Avoid |
| Stir during flow | Minor | No effect | **Resuspends → stall; breaks the cake** | Avoid |
| Spray delivery | Even wetting | No effect | Low local intensity | Good |

---

## 4.3b Water delivery: pour rate, stream character, and head

A recipe says "add 135 g." It does not say over how many seconds, from what height, or through what. Those three omissions turn out to be two independent physical variables, and between them they decide most of what Chapter 9's trial observed. The physics is in the kettle-stream literature [94].

### 4.3b.1 The first knob: pour rate sets the head

Water arrives at rate Q_in. The bed drains at a rate Q_out(h) that rises with the standing head (Chapter 3 §3.1; in a leaky cone, faster than Darcy alone because of the edge path and bypass, Chapter 5 §5.2–5.3). The head obeys a bucket equation:

  A(h) · dh/dt = Q_in − Q_out(h)

Head accumulates only while Q_in exceeds Q_out. Define the **pour number**

  **Π = Q_in / Q_drain**

where Q_drain is the bed's flow at zero head. Three regimes:

- **Π < 1 — quasi-steady.** The bed drains as fast as you pour. No head accumulates; the pour is experienced as continuous flow at the bed's own rate. Compaction, bypass and radial bias all sit at their zero-head values.
- **Π ≈ 1–3 — head builds during the pour** and drains after it. Peak head depends on Π and on how long the pour lasts.
- **Π ≫ 3 — effectively a dump.** The pour finishes before the bed has drained much, and the head approaches V/A — the instantaneous assumption that Chapter 9's Figure 9.3 made without saying so.

**[derived]** Simulating the trial's 135 mL final pour into a 15 g V60 bed draining 1.8 mL/s at zero head (Figure 4.8):

| Pour rate | Π | Peak head | Time above 1 cm | ∫h² dt (bypass exposure) | Drains in |
|---|---|---|---|---|---|
| 1.5 g/s | 0.8 | **0 mm** | 0 s | 0 | 90 s |
| 2 g/s | 1.1 | 3 mm | 0 s | 2.7 cm²·s | 72 s |
| 3 g/s | 1.7 | 11.5 mm | 12 s | 34 | 65 s |
| 6 g/s | 3.3 | 20 mm | 32 s | 86 | 58 s |
| 10 g/s | 5.6 | 23 mm | 34 s | 109 | 55 s |
| 20 g/s | 11 | 26 mm | 35 s | 128 | 54 s |
| instantaneous | ∞ | 28.6 mm | — | — | — |

![Figure 4.8 — head dynamics versus pour rate](/theory/fig/ch4_fig8_pourrate.png)

Two things to take from the table. **Between 2 and 6 g/s, the bypass exposure changes thirty-fold** — from a recipe that never builds a column to one that spends half a minute under 2 cm. Every downstream consequence in Chapter 9 §9.8.4 (compaction, settling cap, wall stranding) scales with that. And **a slow pour is not a slow brew**: total drain time *falls* with pour rate, because head drives flow. The slow pour spends its time percolating; the fast pour spends it standing.

The Chapter 9 recipes, re-read: at 2 g/s the back-loaded 135 mL final pour builds 3 mm of head — *less* than the front-loaded recipe's 12.5 mm final column. **The phase split's entire effect on head is contingent on Π.** Poured slowly, the two recipes converge; poured at 10 g/s, they diverge by the full Figure 9.3 table. This is why "add 135 g" is not a recipe: it is one of a family of recipes indexed by Π, and the family spans the whole outcome space.

### 4.3b.2 The second knob: stream character sets the disturbance

Independently of how fast the water arrives in bulk, each parcel arrives with a velocity and a cross-section, and those decide what happens at the point of impact.

**A gooseneck stream.** From a 5 mm spout the exit velocity is small (0.1–0.5 m/s), and almost all the impact velocity comes from the fall: v ≈ √(2gH). From 8 cm, v ≈ 1.3 m/s regardless of pour rate; what the rate changes is the stream's cross-section and momentum flux. **[derived]**

| Pour | Impact velocity | Stream diameter at impact | Momentum flux | Stagnation pressure ½ρv² | on an area of |
|---|---|---|---|---|---|
| 2 g/s from 8 cm | 1.26 m/s | 1.4 mm | 2.5 mN | 770 Pa | ~2 mm² |
| 5 g/s from 8 cm | 1.28 m/s | 2.2 mm | 6.4 mN | 790 Pa | ~4 mm² |
| 10 g/s from 8 cm | 1.35 m/s | 3.1 mm | 13.5 mN | 890 Pa | ~7 mm² |
| 5 g/s from 3 cm | 0.81 m/s | 2.8 mm | 4.0 mN | 320 Pa | ~6 mm² |
| 5 g/s from 15 cm | 1.73 m/s | 1.9 mm | 1460 Pa | ~3 mm² |

The stagnation pressure of a kettle stream — several hundred to over a thousand pascals — is **comparable to the entire compaction load the bed carries** (Chapter 3 §3.5, ~600–800 Pa), delivered onto a few square millimetres. The threshold for moving a particle is far smaller: the Shields criterion for cohesionless grains, τ_c ≈ θ_c(ρ_p − ρ)g d with θ_c ≈ 0.04–0.05, gives **40 mPa for a 600 µm boulder and 2 mPa for a 30 µm fine**. A direct stream has three to four orders of magnitude of margin over both. It mobilizes everything under it, including boulders. That is the crater.

**A spray.** A Melodrip, a batch-brewer shower head, or PFB-1's dispersion screen deliver the same mass at the same fall velocity but as many small streams or drops over the whole bed. The mean momentum flux per unit area at 5 g/s over 29 cm² is about **2 Pa** — and it is impulsive and spatially averaged rather than a sustained stagnation point. A single 2 mm drop at 1.3 m/s carries ~3 µJ. Zhao et al.'s systematic study of drop-impact cratering found that on **saturated** granular beds the bed's yield stress suppresses crater formation entirely [96]; on a wet coffee bed under even a thin film of water, drops dissipate in the film. A spray does not crater, and does not move fines.

### 4.3b.3 Does a standing column protect the bed?

Only sometimes, and the distinction is one Gagné identified from the plunging-jet literature [94]: it depends on whether the stream is smooth or broken when it enters the water.

**A smooth, laminar stream** enters the column without entraining air and behaves as a submerged jet, whose centreline velocity decays only as ~6.2·d/z beyond six diameters. **[derived]** A 5 g/s stream from 8 cm entering a 2 cm column still delivers ~380 Pa of dynamic pressure at the bed; through 5 cm, ~60 Pa — still three orders of magnitude above Shields (Figure 4.9). This is exactly Gagné's observation that pouring fast from just above the slurry "will instead slowly dig a hollow in the coffee bed using a laminar flow" [94]. **A smooth stream is not stopped by a column.**

![Figure 4.9 — dynamic pressure reaching the bed versus column depth](/theory/fig/ch4_fig9_jet.png)

**A broken-up stream** — poured from just below its Plateau–Rayleigh breakup length so it is rough on entry — entrains air bubbles, and the bubbles' buoyancy brakes the underwater current within a few diameters (Qu et al. 2011; Baylar et al. 2016, via [94]). This produces turbulent mixing in the upper slurry and much shallower penetration. Pour from *above* the breakup length and only droplets arrive: no penetration at all.

So the column buffer that Pulsar users found effective [50] and that PFB-1 relies on (Chapter 6 §6.2) works **because those brewers also break the stream** — a dispersion screen, or a rough entry. A column plus a smooth stream is the worst of both: full head, and a jet that still reaches the bed.

### 4.3b.4 The map

The two knobs are independent, and Figure 4.10 places common practices on them.

![Figure 4.10 — pour number versus impact pressure](/theory/fig/ch4_fig10_regimes.png)

| Practice | Π | Impact | What it does |
|---|---|---|---|
| Melodrip at 2–3 g/s | ~1–1.5 | ~2 Pa, distributed | No crater; head barely builds. The water arrives, the bed stays as it was. Gagné's 2018 finding that the Melodrip alone gave "an awful sour cup" [95] is the cost: no bloom-phase agitation means poor wetting and no fast-pool relief (Chapter 2 §2.4) — the tool removes disturbance *everywhere*, including where it is wanted |
| Batch-brewer spray head | <1 | ~2 Pa | The industrial version of the same thing; the trade-off is that spray droplets cool in flight |
| Gagné's 5 g/s from just below splatter | ~3 | ~40 Pa, turbulent, shallow | Rough entry, bubble-braked: mixes the upper slurry without cratering. He tunes 3–4 g/s for clog-prone coffees, 6–7 for fast-draining ones [94] |
| Hoffmann's bloom pour, high and fast | ~4 | ~600 Pa | Deliberate cratering *during the bloom*, when there is no flow to carry fines (Chapter 4 §4.2.4) — the one moment it is nearly free |
| Chapter 9's trial: ~10 g/s gooseneck, late | ~6 | ~900 Pa | Dump plus jet on a thin column: crater, resuspension, then a 25 mm settling tank. The full Figure 9.3 outcome |
| PFB-1: screen + 2–3 cm column | ~4 | ~2 Pa | High Π made harmless by a sealed wall; disturbance removed by the screen |

The vertical axis is where the fines are decided; the horizontal axis is where the head is decided. **The only combination the geometry chapter forbids in a leaky cone is the top-right** — high Π *and* a smooth jet — and it is the one most gooseneck technique naturally produces after the bloom.

### 4.3b.5 The third knob: where the water lands

Placement — centre, spiral, edge — is the most-discussed pour variable and the one whose physics collapses to the smallest statement:

> **Placement decides where the water goes only while there is no standing water. Once a column exists, the free surface is level, water redistributes itself instantly, and placement decides only where the jet lands and whether it wets the paper directly.**

So placement and Π interact. At Π < 1 the pour is the flow-distribution map; at Π > 1 it is a crater address. Three consequences:

**Placement matters most during the bloom.** Bloom water at 2.5× dose is about what the bed ends up holding (2.48 g/g, [1]), and a bed of filter grind takes it in about as fast as it is poured (§4.1b), so it does not pool. Capillarity does pull water sideways — the suction is worth centimetres of head — but the front is moving down at the same time and trapped gas resists it, so over the few seconds of a bloom pour the water largely stays where it lands. **[derived; no imaging of a pour-over bed exists]** **Bloom placement is a wetting map**, and staggered wetting is the same defect as a wide PSD (Chapter 2 §2.3): a centre-only bloom on a 20 g bed leaves the outer ring dry until the first main pour, and that ring starts its R² clock late. Hoffmann's instruction to wet all the grounds and then swirl is the correct response.

**In a cone, crater location is a trade-off with bypass.** Centre is furthest from the paper (least direct wetting of the wall band) but sits over the deepest bed, so a centre crater seeds the longest possible channel. Near the wall is the reverse. Placement cannot resolve this; stream character can — a broken stream or spray at centre takes the bypass benefit without the crater. Kasuya's centre-only pour and Hoffmann's spirals occupy opposite corners of the same trade, and both are defensible; neither is right by itself.

**A spiral is a manual spray.** A jet moving across the surface at speed u with impact diameter d dwells d/u per point per pass. Integrated over a pour, dwell per point equals pour duration × (jet area / swept area). **[derived]** 135 mL at 5 g/s is 27 s of pouring: a stationary centre pour dwells all 27 s on ~4 mm²; a spiral sweeping ~15 cm² dwells ~0.07 s per point — a ~400× reduction. Impinging-jet scour grows sub-linearly with dwell (Rajaratnam & Beltaos), so the spiral trades one deep crater for many negligible ones. It does not reduce the stagnation pressure at any instant — that is still ~800 Pa — it reduces how long any one spot endures it.

**Edge pouring wets the paper directly.** A stream landing within a few millimetres of the wall puts water onto the paper band above the bed line without any head at all — bypass by delivery rather than by hydrostatics. This is the one placement effect that operates at any Π, and it is the only thing the "don't pour on the edges" rule is actually about.

**In a flat, sealed-wall brewer** the trade-off disappears: no edge path, no wall band, uniform depth. Placement matters only for wetting during the bloom and for crater location, and a screen removes the second. PFB-1's dispersion screen is a placement decision made once, in hardware.

### 4.3b.6 Regime by regime

**Gravity percolation.** Both knobs act, and they act on Chapter 5's two weaknesses. Π drives head, which in a leaky cone drives bypass (∝ h²), radial bias, compaction and the settling cap; impact pressure drives cratering and fines resuspension. In a sealed-wall flat brewer Π is harmless and only impact matters — which is why a screen is the whole of PFB-1's pour discipline.

**Immersion.** There is no drain, so Π is undefined and head is irrelevant: the water goes in and stays. Impact still matters, but in the opposite sense — a jet into a steep resuspends fines (harmless until the drain, if any) and *helps* the film-limited fast pool (Chapter 2 §2.4). The reader's intuition that pour rate should not matter for immersion is correct as far as the bed is concerned, with one exception: in a **hybrid**, every fine the pour suspended is waiting for the valve (Chapter 3 §3.7.3). Pour a Switch or Clever gently.

**Pressure.** The pump sets Q_in and the bed regulates; there is no free surface and no jet. Pour rate and stream character do not exist as variables. Their analogue is pre-infusion — the rate at which the puck is first wetted — which Chapter 4 §4.6.2 already treats.

### 4.3b.7 What follows for practice, and for the theory

**For a recipe to be a recipe it must state g/s.** "Add 135 g" specifies a mass; Π specifies a head; and head is the variable that Chapters 3 and 5 identify as the cone's whole vulnerability. Two brewers following the same recipe at 2 and 10 g/s are running different experiments.

**Three knobs, not two.** Placement joins rate and stream character, but it is subordinate: it decides distribution only at Π < 1 and during the bloom, and otherwise only crater location and direct wall wetting.

**Separate the knobs deliberately.** Disturbance is wanted once — during the bloom, for wetting and fast-pool relief — and nowhere else. Head is harmless in a sealed brewer and costly in a cone. So: rough, high-energy pour for the bloom; then either a low-Π gooseneck pour from just below breakup, or a distributed delivery, for everything after. A Melodrip *after* an agitated bloom is not the same tool as a Melodrip throughout, and that distinction is what Gagné's sour cup and the Melodrip's own "cleaner cup" testimonials are both reporting.

**A published result that points the other way.** Park, Young & Mathijssen filmed a water jet landing on a model bed of transparent grains under a layer of water, and report "an avalanche effect that leads to strong mixing at various pour heights, even with a gentle pour-over jet": the jet hollows the bed, grains pile at the rim, and the rim collapses back, over and over [104]. That is the crater of §4.3b.2 and §4.3b.3 seen from the side, and on the mechanics the two accounts agree. They part on what it is worth. With real grounds the same authors measured extraction and conclude that it "can be tuned by prolonging the mixing time with slower but more effective pours" — they treat the disturbance as useful mixing, where this chapter treats it, after the bloom, as a cost. **[conjecture]** The two may be one event with opposite signs attached: mixing that relieves local saturation raises TDS (Chapter 2 §2.4), and the same recirculation resuspends fines and seeds uneven flow, which TDS does not see. Three things in this chapter are therefore weaker than they read. The line in §4.3.2 that pour height "does not agitate the bed" is an argument from average power, and an avalanche needs only local fluidisation. The "forbidden" top-right corner of Figure 4.10 is forbidden on Channels C and E, not on yield. And "disturbance is wanted once" is this chapter's inference, with one published measurement now against it. Their paper is read here in abstract only; the press accounts add that the benefit grew with pour height while the jet stayed laminar, and that a thin stream breaking into drops mixed poorly, neither of which the abstract states. E21 should carry turbidity and a sectioned spent bed alongside TDS, because TDS alone cannot tell these two readings apart.

**The theory gains a lever, not a channel.** Pour rate and stream character act through Channels C, D and E as head and disturbance; nothing new is extracted. They enter Chapter 7's lever list explicitly as Π and impact pressure, and they are what the trial in Chapter 9 was actually varying without knowing it.

---

## 4.4 Carbon dioxide: the gas phase nobody accounts for

### 4.4.1 How much gas is in there

Roasting generates CO₂ inside the cells, and the thick walls hold much of it. Wang & Lim measured residual CO₂ at **6.29–11.51 mg/g for light-to-medium roasts and 15.36–15.62 mg/g for dark** [14]. Grinding releases a large fraction immediately: **26–30% (coarse), 33–38% (medium), 45–59% (fine)** [14], with other studies citing up to 40–73%. Smrke et al. measured total degassing losses on the order of 10 mg/g, about 1% of bean mass [15].

**[derived from [14]]** Net for a light roast at a medium grind: ~7 mg/g × (1 − 0.36) ≈ 4.5 mg/g, so ~90 mg in a 20 g dose. The ideal-gas volume at 90 °C and 1 atm is V = nRT/p = (0.090/44) × 8.314 × 363 / 10⁵ ≈ **62 mL**; a dark roast at the same grind gives ~110 mL (Figure 4.5, left). Both are comparable to or larger than the entire 50 g bloom water volume, and larger than the ~26 mL of intra-particle pore water it has to make way for.

### 4.4.2 Why it must leave as bubbles

Gas solubility in water falls steeply with temperature — roughly 1.7 g/L at 20 °C, 0.6 at 60 °C, 0.35 at 80 °C, ~0.2 at 100 °C (Henry's law; Figure 4.5, right). **[derived]** 50 g of 90 °C water can dissolve about 15 mg of CO₂. The dose holds 90–140 mg. So at least 85% of the gas has no route out except as bubbles, through the bed.

![Figure 4.5 — CO₂ inventory and solubility](/theory/fig/ch4_fig5_co2.png)

### 4.4.3 What the gas does

1. **It blocks pores.** Gas in the macropores and inter-particle voids prevents water from entering. Time-resolved micro-CT of liquid infiltrating an espresso bed shows the process is genuinely *unsaturated* — the liquid does not reach all areas of the bed at once [90]. Particles not yet wetted are not extracting; staggered wetting is the same defect as a wide PSD (Chapter 2 §2.3).
2. **It resists flow.** Two-phase (gas–liquid) regions have far lower relative permeability to water than saturated ones — the reason the first main pour after a bloom starts slowly is partly gas, not grind.
3. **It fluidizes locally.** Escaping bubbles lift and rearrange the bed, which is the visible "bloom," and that rearrangement moves fines.
4. **It varies with roast level and days off roast** [14][15], which makes it a hidden variable in any experiment that does not control both.

### 4.4.4 What follows for the bloom

The bloom does three jobs, and extraction is not one of them:

- **Degassing**, so the main pours meet a saturated bed rather than a partly gas-filled one.
- **Wetting**, so every particle starts its R² clock at the same moment.
- **Nothing much for extraction**, because at a local ratio of ~2.5 the liquid saturates within ~30 s (Chapter 2 §2.5) — unless you stir, which relieves the saturation (Chapter 2 §2.4).

Practical calibration: a bloom long enough to degas — 30–45 s for a rested light roast, longer for very fresh or dark coffee — with one gentle stir or swirl, and no longer. Extending past that buys heat loss.

---

## 4.5 Temperature at the transport scale

Chapter 2 treated temperature as a rate variable for the particle; Chapter 3 §3.6 as a viscosity variable for the bed. At the transport scale it enters in five further places, none of them large individually, all of them real.

| Process | Temperature effect | Direction | Size |
|---|---|---|---|
| **Fines settling** | v_s ∝ 1/μ, so hot water lets fines settle ~3× faster than at 20 °C — but flow also speeds up by the same factor, so the *ratio* of settling to advection is unchanged | fines still advected | nil on the split; matters for cold brew, where everything is slower |
| **Wetting erosion** | more new fines generated on wetting when hot [83] | more fines | moderate; unquantified at pour-over temperatures |
| **CO₂ solubility** | falls with T, so hotter water forces more gas out as bubbles (Figure 4.5) | more vigorous bloom, more bed disturbance | moderate, bloom only |
| **Retained liquor** | surface tension falls ~15% from 20 to 90 °C, slightly reducing capillary holdup; concentrated liquor is less dense when hot | marginally less retention | small; Liang's 2.48 g/g was measured hot [1] |
| **Displacement (Pe)** | Pe = L/α is geometric and does not depend on T; but the flow *rate* does, so the same displacement takes longer cold | no change in efficiency per pore volume | nil per volume |
| **Solutal buoyancy** | Δρ of concentrated liquor is slightly smaller hot; still ~9 µm/s (Chapter 3 §3.6.3) | negligible either way | nil |

**The reading.** At the transport scale, temperature's main job is the same as at the bed scale — it sets how fast everything moves — and it does not change *what* moves where. Fines are advected hot or cold; displacement is as efficient per pore volume hot or cold. The one genuinely new temperature effect at this scale is wetting erosion, and it is small enough that no one has measured it at brewing temperatures. Cold brew is the case where these effects compound: at 20 °C, flow, settling, degassing and diffusion are all several times slower, which is why it takes hours and why its fines behave differently.

---

## 4.6 The four regimes, as transport

Chapter 3 §3.7 described immersion, percolation and hybrid as mechanical states of the bed. Here the question is what each does to *transport* — what reaches the cup — and pressure brewing is added, because it is the regime the rest of this document has ignored.

![Figure 4.6 — the four regimes by driving pressure and contact time](/theory/fig/ch4_fig6_regimes.png)

### 4.6.1 What drives the water

| Regime | Driving pressure | Set by | Contact time |
|---|---|---|---|
| Immersion | none | — | minutes, chosen |
| Percolation (gravity) | ρg(h + L) ≈ 0.003–0.006 bar | head and bed depth | 2–4 min |
| Hybrid | none, then gravity | valve | steep + one drain |
| AeroPress | ~0.25–0.5 bar (Adler's estimate [91]) | the user's arm, self-limited by seal leakage | 1–2 min |
| Espresso | ~9 bar | pump | 25–30 s |

The important structural distinction is **who sets the flow rate**. Under gravity, the bed does: flow is bed-limited, and grind is therefore both the extraction-rate control and the contact-time control (Chapter 6 §6.2 on why that is a problem). Under a pump, the *pressure* is set externally and the bed responds — which inverts the relationship. In an AeroPress the plunger sets the pressure but the user cannot hold much of it, so it sits between.

### 4.6.2 Pressure brewing: what changes and what does not

Three things change qualitatively when the driving pressure goes from ~0.005 bar to 9 bar. Two things do not.

**Changes:**

1. **Compaction dominates.** The drag on the bed (Chapter 3 §3.5) goes from ~380 Pa to ~900,000 Pa. The bed deforms measurably — Corrochano observed consolidation on application of flow [12], and a 2025 poroelastic model treats the deformation as the primary regulator of espresso flow [85]. Permeability drops to ~10⁻¹⁴–10⁻¹³ m² [12], a hundred-fold below a gravity bed. Fines migration and swelling both compound it [53]. At these pressures the relationship between grind and flow is strongly nonlinear, and inertial (Forchheimer) losses add to the viscous ones [84] — which is why espresso puck behaviour is notoriously harder to predict than drip.

2. **Colloids and oil pass.** At 9 bar, oil is emulsified and cell-wall fragments are driven through the basket. Illy & Navarini characterize the espresso liquid as an oil-in-water emulsion of 0.2–0.3% volume fraction with 90% of droplets below 10 µm, carrying roughly 5 g/L of suspended cell-wall fragments of 2–5 µm, in a solution of ~52 g/L dissolved solids [92]. In a paper-filtered gravity brew the emulsion and most of the fragments are retained; in espresso they *are* the body and the crema. Channel E (Chapter 7) is not a side effect here — it is a defining output.

3. **Contact time collapses.** Twenty-five to thirty seconds. From Chapter 2 §2.3, that is comparable to the t₉₀ of a 250 µm particle. Espresso grinds sit around 200–300 µm precisely so that the kinetic pool has time to empty, and the fast pool (f_s ≈ 0.85–0.9 at that size, Chapter 2 §2.2) does most of the work. Any coarser and the interior never empties; that is the "sour, thin" under-extracted shot.

**Does not change:**

4. **The particle physics.** Bi ≫ 1, D_eff/R², the fracture ceiling, retardation of the vinylcatechol oligomers — all of Chapter 2 applies unchanged. Pressure does not push solute out of intact cells faster; it pushes *water* through the bed faster.

5. **The displacement accounting.** Espresso is a percolation with a very high Pe (a compressed 2 cm bed of 250 µm particles: Pe ≈ 80) and a small number of pore volumes (a 36 g shot through a bed holding perhaps 15 g of liquid: V ≈ 2.4). Figure 4.2 applies directly; the retained-liquor loss is small because the sweep is sharp.

**The AeroPress** sits in the gap: enough pressure to pass some fines and to compact the bed noticeably, not enough to emulsify oil or reach crema. Adler's own estimate is 0.25–0.5 bar [91]; a reviewer measuring the force needed to open a "pressure" cap found it could be done with one finger [93]. Physically it is a short, warm immersion followed by a single, fast, plunger-driven displacement — i.e. a hybrid brewer in which the drain is forced rather than gravitational. That is why it clogs less than a Clever (the plunger overcomes paper blinding) and why its cup is fuller than a pour-over's at the same grind (it passes more colloid).

### 4.6.3 The comparison, as transport

| | Immersion | Percolation | Hybrid | AeroPress | Espresso |
|---|---|---|---|---|---|
| Retained liquor displaced | no (~3 pts lost) | yes, ~6 volumes | one pass | one forced pass | ~2.4 volumes, sharp |
| Fines fate | suspension → cup | captured in bed | dumped on paper | partly pushed through | pushed through (5 g/L) |
| Oil | passes (no paper) / retained (paper) | retained | retained | mostly retained | **emulsified, passes** |
| Bed stress | ~10 Pa | ~380 Pa | 10 → 380 Pa | ~0.3–0.5 bar | ~9 bar |
| Who sets flow | — | the bed | the bed | the arm, then the bed | the pump; the bed regulates |
| Contact | minutes | 2–4 min | steep + drain | 1–2 min | 25–30 s |
| Grind that fits | coarse | medium | medium-coarse | medium-fine | fine (~250 µm) |

Each column is the same particle physics under different transport. The cups differ because of what reaches them, not because of what dissolved.

---

## 4.7 A pour-over as three transport phases

Putting §4.1–4.4 on one timeline (Figure 4.7):

![Figure 4.7 — the three transport phases of a pour-over](/theory/fig/ch4_fig7_phases.png)

**Phase 1 — bloom (0 to ~40 s).** A wetting front crosses the bed in the first few seconds and a few grams drip (§4.1b); then no net flow, and the ~2 g/g the bed holds is immobilised (Chapter 2 §2.4.5). Gas leaves (§4.4); water enters; the fast pool dissolves into a small, rapidly saturating volume. Stirring here is pure gain. The bed's fines are wherever the bubbling and the wetting erosion left them.

**Phase 2 — extraction (~40 s to ~2:30).** Steady percolation at Pe ≈ 30. The kinetic pool empties on its R² schedule. Fines advect and are captured, mostly in the upper bed; the bed compacts under drag; the slurry cools and its viscosity rises. All three lower the flow. The liquid leaving the bed falls from 5–8% TDS toward 1%.

**Phase 3 — displacement (~2:30 to end).** The kinetic pool is largely spent; what remains is washing ~50 g of retained liquor out of the grounds. A settled plug-flow bed recovers nearly all of it; a churned bed leaves 10%+ behind. The drips fall to 0.3–0.5% TDS.

Most brewing advice conflates phases 2 and 3, which is why "brew time" is a poor variable: two brews of the same total time can divide it very differently between extracting and washing, and Cameron & Hendon's advice for espresso — navigate by mass in and mass out, not by time [10] — is a statement of the same point from the other end of the pressure scale.

---

## 4.8 Summary of the transport chapter

- Spent grounds hold **2.48 g of brew per gram of coffee** [1], worth ~3.3 EY points at 1:15; percolation recovers 2–3 of them by displacement. **This is the percolation/immersion gap.** Oven-drying under-reads extraction for the same reason, by E_oven = KE_max(1 − R_ret/R_brew) [1].
- Displacement efficiency follows the advection–dispersion solution: at two pore volumes a settled bed (Pe = 20) retains 0.2% of its liquor, a churned one 13.5%. A normal pour-over passes ~6 volumes; hybrids get one.
- Fines settle at 0.03–2.5 mm/s while flow runs at 0.7–3 mm/s, so **fines are advected, not settled**; boulders re-settle in under a second. Fines are also *generated* by wetting, more so hot [83], and *moved* by every pass of water [53]. The stall arrives tens of seconds after a disturbance because that is how long the fines take to reach the paper.
- Pour-height agitation is ~7 mW on one spot; a stir is 0.1–1 W distributed; a spray is the pour's energy at ~100× lower intensity. Spiro & Page confirm none of it accelerates the kinetic pool [78]. **Stir the bloom; never a flowing bed.**
- **Pour rate, stream character and placement are three knobs no recipe specifies** (§4.3b); placement matters only while no column stands — i.e. during the bloom, where it is the wetting map — and otherwise sets crater location and direct wall wetting. A spiral is a manual spray: ~400× less dwell per point than a stationary pour. Π = pour rate / drain rate sets whether head accumulates at all — the same 135 mL builds 3 mm at 2 g/s and 23 mm at 10 g/s, a thirtyfold change in bypass exposure. Stream character sets disturbance: a gooseneck jet delivers ~800 Pa on a few mm², four orders of magnitude above the Shields threshold, and a smooth stream is *not* stopped by a standing column; a spray delivers ~2 Pa distributed and does not crater [94][96]. In immersion neither knob reaches the bed; in a hybrid, the second one is waiting for the valve.
- A 20 g light-roast dose holds ~60–110 mL of CO₂ after grinding losses [14][15], of which hot water can dissolve ~15 mg — the rest leaves as bubbles through an unsaturated bed [90]. The bloom's jobs are degassing and wetting, not extraction.
- **Temperature at this scale sets how fast things move, not what moves where**: the settling/advection split, displacement per pore volume and the fines' fate are all temperature-independent; only wetting erosion is new and hot-specific.
- **Pressure brewing** changes three things — compaction dominates (k → 10⁻¹⁴–10⁻¹³ m², inertia matters [12][84][85]), oil emulsifies and fines pass (0.2–0.3% oil, ~5 g/L fragments [92]), contact collapses to ~30 s so the grind must be ~250 µm — and leaves the particle physics and the displacement accounting untouched. The AeroPress is a forced-drain hybrid at 0.25–0.5 bar [91].
- A pour-over has three transport phases — bloom, extraction, displacement — that "brew time" lumps together.
{% endraw %}

---

[← 3 · The bed](/theory/03-the-bed/) · [Contents](/theory/) · [5 · Brewer geometry: where the sinks are →](/theory/05-brewer-geometry/)
