---
title: "Chapter 3 — The bed"
permalink: /theory/03-the-bed/
excerpt: "A Physical Theory of Pour-Over Extraction and Brewer Geometry, chapter 3."
toc: true
toc_sticky: true
author_profile: false
sidebar:
  nav: theory
---
{% raw %}
Chapter 2 treated one particle. A brew is twenty grams of them, packed into a shape, with water moving through. This chapter builds the bed-scale physics: how flow through a packed bed works, why a small mass of fines controls it, how well-mixed the bed is, and what reactor the bed most resembles. These tools are what Chapter 5 then applies to brewer shapes.

---

## 3.1 Darcy's law, and what its terms mean

### The law

For slow flow through a porous medium, the superficial velocity u (volumetric flow per unit *total* cross-sectional area, including solid) is proportional to the pressure gradient:

  u = −(k/μ) ∇p

k is the **permeability**, a property of the geometry of the pore space alone, with units of area (m²). μ is the dynamic viscosity of the fluid. The law holds while inertia is negligible, i.e. particle Reynolds number Re_p = ρ u d_p / μ ≲ 10; in a pour-over Re_p ≈ 2–5, comfortably inside the Darcy regime.

For a gravity-driven brewer with a standing head h above a bed of depth L, the driving pressure at the base is ρg(h + L) and the path length is L, giving

  **u = (k/μ) · ρg · (h + L)/L**

This single expression carries most of Chapter 5. Notice its structure: the head h appears in the numerator but not the denominator, so **head raises flow more than depth raises resistance**. Two beds of different depth under the same head do not flow at the same rate — which is why a cone, whose depth varies with radius, is a fundamentally different object from a flat bed.

The interstitial velocity — the speed a water parcel actually moves — is v = u/ε, with ε the bed porosity (≈ 0.45 for wet coffee grounds).

![Figure 3.1 — Darcy's law and the resistance network](/theory/fig/ch3_fig1_darcy.png)

### Numbers for a real pour-over

**[derived]** Take a 20 g bed in a flat brewer: cross-section A ≈ 30 cm², depth L ≈ 2.5 cm, head h ≈ 1 cm, flow 2 mL/s, μ = 3.15 × 10⁻⁴ Pa·s at 90 °C, ρg = 9600 N/m³.

  u = 2 × 10⁻⁶ / 3 × 10⁻³ = 6.7 × 10⁻⁴ m/s
  k = u μ L / [ρg(h+L)] = (6.7 × 10⁻⁴)(3.15 × 10⁻⁴)(0.025) / (9600 × 0.035) ≈ **1.6 × 10⁻¹¹ m²**

So **gravity pour-over beds sit at k ≈ 1–2 × 10⁻¹¹ m².** Interstitial velocity v = u/ε ≈ 1.5 mm/s, so **a water parcel crosses a 3 cm bed in about 20 seconds** (range 10–60 s across normal grinds and heads).

> **Correction notice.** Version 2 of this document stated k ≈ 10⁻¹⁴–10⁻¹³ m² for pour-over beds and attributed it to Corrochano et al. That was a back-calculation error of three orders of magnitude, and it also misapplied the source: Corrochano's 2.6 × 10⁻¹⁴ to 3.4 × 10⁻¹³ m² are measured on *compressed* roast-and-ground beds relevant to espresso [12], and Navarini's 0.7–4 × 10⁻¹³ m² likewise. A tamped espresso puck is roughly 100× less permeable than a loose gravity bed, which is exactly why one needs nine bars and the other needs gravity. See Chapter 12.

---

## 3.2 Kozeny–Carman: predicting k from the grind

### The relation

The standard semi-empirical bridge from particle geometry to permeability is the Kozeny–Carman equation:

  k = ε³ d₃₂² / [180 (1 − ε)²]

The critical subtlety is **which mean diameter d₃₂ is**. It is the *Sauter* mean — the surface-area-weighted mean — defined as

  d₃₂ = Σ n_i d_i³ / Σ n_i d_i²  , equivalently  1/d₃₂ = Σ (mass fraction_i / d_i)

This is the correct mean because flow resistance in a packed bed arises from viscous drag on particle *surfaces*, and specific surface scales as 1/d. It is emphatically **not** the median d₅₀ that grinder reviews and sieve charts report.

### Why 10% fines cost you 8× the permeability

**[derived]** Consider a grind that is 90% by mass at 600 µm and 10% by mass at 30 µm:

  1/d₃₂ = 0.90/600 + 0.10/30 = 0.0015 + 0.00333 = 0.00483 µm⁻¹
  d₃₂ = 207 µm

The fines are 10% of the mass and **69% of the surface area**. The Sauter mean is a third of the median. Since k ∝ d₃₂², permeability falls by (600/207)² ≈ **8.4×** relative to a monodisperse 600 µm bed.

That is Smrke's experimental result — fines predict extraction time better than mean particle size does, acting "from a practical standpoint only [by] modifying coffee bed permeability" [11] — recovered from a definition. It is also why two grinders set to the same median can behave completely differently, and why the number you want from sieving is not d₅₀ but the mass fraction below ~200 µm.

![Figure 3.2 — the Sauter mean and the fines effect](/theory/fig/ch3_fig2_fines.png)

### How well does it actually predict?

**[derived]** With d₃₂ = 207 µm and ε = 0.45: k = (0.45³ × (2.07×10⁻⁴)²) / (180 × 0.55²) = 7.1 × 10⁻¹¹ m². Measured (§3.1) is 1–2 × 10⁻¹¹ m². **Kozeny–Carman over-predicts by roughly a factor of 5.**

A factor of 5 for a correlation derived for smooth spheres, applied to angular, rough, swelling, fragmenting plant tissue, is a good result — and the residual is explainable:

1. **The paper is in series.** A filter is an additional resistance (Chapter 5, §5.4).
2. **Particles are not spheres.** Coffee fragments are angular with high specific surface at fixed nominal size; sphericity corrections of 0.6–0.8 enter KC as a squared factor.
3. **Fines lodge in pore throats.** KC assumes fines are distributed as an ordinary component of the packing. In reality they migrate under flow and accumulate at constrictions, where a single particle can close a whole throat — a disproportionate effect (§3.4, Chapter 4).
4. **Swelling.** Grounds absorb water and expand during the brew, reducing ε over the first minute.

> **Correction notice.** Version 2 claimed KC "misses by 1000×" and used that as evidence for throat-gating. That claim depended on the erroneous permeability value above and is withdrawn. The throat-gating argument survives on its own evidence — the time dependence of clogging, which a static KC calculation cannot produce at all — but it is a factor-of-5 effect, not a factor-of-1000 one.

### The honest status of k

Permeability is not a fixed property of a grind. It is a property of a grind *and its flow history*: where the fines have moved to. It falls during a brew, faster with agitation, and that evolution is the subject of Chapter 4.

---

## 3.3 How well-mixed is a bed? Dispersion and the Péclet number

### What dispersion is

Water moving through a packed bed does not travel as a perfect sheet. Individual parcels take different paths — some through wide channels, some through narrow ones, some nearly stagnant in dead zones — so a pulse of tracer injected at the top arrives at the bottom spread out in time. The spreading is called **hydrodynamic dispersion**, and at the velocities of interest it is dominated by this path-length variation (mechanical dispersion) rather than by molecular diffusion.

It is characterized by a longitudinal dispersion coefficient D_L = α v, where α is the **dispersivity**, an empirical length scale that in packed beds is on the order of 1–3 particle diameters.

### The Péclet number

The ratio of advective transport to dispersive spreading over the bed depth is

  **Pe = vL / D_L = L / α**

**[derived]** For a 3 cm bed of 600 µm grounds with α ≈ 1 mm: **Pe ≈ 30.** A 2.5 cm bed of coarser grounds might be Pe ≈ 15; a deep narrow bed (Cafec Deep 27, or a cylinder brewer) Pe ≈ 40–60.

### What Pe means physically

- **Pe → ∞** is perfect plug flow: every water parcel spends exactly the same time in the bed, and a sharp concentration front sweeps down like a chromatography band.
- **Pe → 0** is a perfectly mixed tank: a parcel's residence time is exponentially distributed and fresh water instantly mingles with loaded water.
- A standard equivalence maps an axially dispersed bed onto **N ≈ Pe/2 stirred tanks in series**. At Pe = 30, the bed behaves like **15 tanks in series** — much closer to plug flow than to a mixed tank.

This is the formal version of the intuition that a settled bed is "true percolation." It also quantifies how much a disturbance costs: churning the bed under a standing column collapses N from ~15 to ~1.

![Figure 3.3 — residence-time distributions at different Péclet numbers](/theory/fig/ch3_fig3_rtd.png)

### Evidence that it is not constant

A 2023 *Journal of Food Engineering* study extended the Moroney framework with an axial-dispersion term obtained from **tracer pulse experiments** in a coffee bed and found that dispersion *increases* as extraction proceeds [22]. That is what you would expect if fines migrate and the pore-size distribution widens during the brew: the bed becomes a less ideal reactor as it runs. **[measured]**

---

## 3.4 Where the fines go while all this happens: deep-bed filtration

The bed is not only a reactor; it is also a filter, and the thing it is filtering is itself.

### The standard theory

Particle capture in a granular filter has been modelled since Iwasaki's 1937 work on sand filters, which observed a gradual flux decline and attributed it to void filling [72]. The modern form couples three equations: a mass balance on suspended particles, a capture law, and a Darcy law with permeability that degrades as material is retained [73]:

  ε ∂c/∂t + U ∂c/∂x = −∂s/∂t
  ∂s/∂t = h(s) λ c U
  U = −[k₀ / μ(1 + β s)] ∂p/∂x

Here c is suspended fines concentration, s is retained concentration, **λ is the filtration coefficient** (fraction of particles captured per unit path length), β is the **formation damage coefficient** (how much permeability a unit of retained material destroys), and h(s) accounts for the filter sites filling up.

![Figure 3.4 — deep-bed filtration: capture with depth, and permeability decay](/theory/fig/ch3_fig4_filtration.png)

### Evidence that fines actually move this way in coffee

Ellero & Navarini's mesoscopic espresso model includes, as an observed input, "reversible migration of small coffee particles in the direction of water flow" alongside progressive swelling [53]. Post-extraction micro-CT of espresso beds finds a porosity profile that *decreases from the outlet toward the inlet* — the upper bed ends up denser [84] — which is the deposition signature the filtration model predicts (the authors reach it through a pressure-dependent erosion model; the two are not exclusive). And a practitioner regularity fits the same picture: the "high and dry" ring and the paper-blinding stall both involve fines that started somewhere else in the bed.

### What it predicts for coffee, qualitatively

Even without values for λ and β, the structure of the model gives several testable statements:

- **Capture is exponential with depth**: s(x) ∝ exp(−λx) near the top. Deposition is always heaviest in the *upper* part of the bed, and studies consistently observe extra clogging in the top segment of a filter [74]. In coffee this predicts fines enrichment in the upper-middle bed for a settled brew, and it is one of the testable claims of experiment E4.
- **Permeability decline is progressive and irreversible** within a brew — the β s term only grows. Hence the decelerating flow curve.
- **A slug of freshly suspended fines produces a delayed, sharp permeability drop** as it advects downward and deposits. This is the stall: disturb the bed, and the resulting flow-rate collapse arrives some seconds later, when the resuspended material reaches the constrictions or the paper.
- **The bed protects the paper.** A deeper bed captures more fines internally (higher λL), so less reaches the filter. This is the physical basis of the "no-bypass brewers let you grind finer without astringency" claim: Gagné's framing is that in a no-bypass brewer the coffee bed itself acts as the filter preventing astringent material from reaching the cup [50], and depth-filtration is the mechanism.

Fitting λ and β for coffee would be a genuinely novel contribution; the data required are a flow curve plus turbidity of the effluent, both of which are within reach of a home setup (Chapter 11).

---

## 3.5 The bed is a cake: flow compacts it

Something the chapter has so far left out entirely, and which turns out to be large.

### The force balance

Water flowing through a packed bed exerts viscous drag on every particle. Integrated over the bed depth, the total drag transmitted to the particle skeleton equals the pressure drop across the bed. For a gravity pour-over:

  σ_drag = ρg(h + L) = 970 × 9.81 × 0.040 ≈ **380 Pa**

Compare that with what holds the bed down on its own — the submerged weight of the grounds per unit area. With 20 g of wet grounds (particle density ≈ 1150 kg/m³) over 30 cm²:

  σ_weight = (ρ_p − ρ_w) g × (V_solid/A) = 180 × 9.81 × 0.0058 ≈ **10 Pa**

**[derived]**

> **In a percolating brew the bed is pressed down by viscous drag with about thirty-seven times its own submerged weight.** In an immersion it is held by 10 Pa and nothing else.

Raise the head from 1 cm to 3 cm and σ_drag goes to 570 Pa — fifty-six times. Espresso, at 9 bar, applies 900,000 Pa, which is why an espresso puck's permeability sits near 10⁻¹⁶ m² while a gravity bed sits near 10⁻¹¹.

### Four things this explains

1. **Permeability falls during a brew for a second reason.** §3.4 attributed the decay to fines deposition. Compaction is the other half: drag reduces porosity, and since k ∝ ε³/(1−ε)², a 5% porosity reduction costs about 20% of the permeability. Both mechanisms run at once and both are irreversible within a brew.
2. **Head has a self-limiting feedback.** More head → more flow, but also more compaction → lower k → less flow. You cannot pour your way to a fast brew, and the returns on head are sublinear. This is a genuinely useful practical consequence: **if raising the water level does not speed up your drawdown, the bed is compacting, not clogging**, and the fix is a coarser grind rather than a thinner paper.
3. **Depth compacts more than width.** σ_drag scales with (h + L), so a deep bed compacts its own base harder than a shallow one. That is a cost to set against the Péclet and depth-filtration benefits of a deep bed (§3.6), and it is why very deep, very fine beds stall.
4. **Stirring a flowing bed is worse than it looks.** You are not just moving fines (§3.4); you are destroying a cake that 380 Pa built, and it re-forms in a new, denser configuration. This is a second, independent reason for the "never agitate a flowing bed" rule in Chapter 4.

### What is measured, and what is not

The stress balance is standard compressible-cake filtration: in a cake under flow, the solids compressive stress at the medium equals the liquid pressure drop across the cake (Tiller & Shirato). That the coffee bed responds to it is measured — Corrochano observed that "upon application of flow, the beds consolidated," the bed height decreasing, and quantified the consolidation degree over time [12] — and a 2025 poroelastic model of espresso builds its flow regulation on exactly this deformation, remarking that the effect "has been noted by coffee industry experts but never systematically explored or quantified" [85].

Two caveats keep this honest. First, those are espresso-pressure observations; **the drip case (380 Pa, not 900,000) has not been measured, and the 37× figure is a derivation.** Second, the espresso literature's pressure-dependence of permeability is *partly inertial*: an SPH simulation with a rigid, non-deforming bed still reproduced a falling apparent permeability at rising pressure gradient, explained by Forchheimer inertia [84]. Inertia is negligible at drip Reynolds numbers (Re_p ≈ 3), so for a pour-over the effect is deformation alone — smaller than the espresso numbers would suggest, and unmeasured. E19 in Chapter 11 is the test.

### Why the bed does not fluidize

The reverse question is worth a line. Upward flow can lift a bed; downward flow cannot. Everything above is downward, so drag adds to gravity and the bed consolidates. The only way to fluidize a drip bed is mechanically — a pour jet, a stir — which is exactly why those two actions are singled out.

---

## 3.6 Temperature at the scale of the bed

Chapter 2 treated temperature as a particle variable: it sets D_eff, and through it the rate at which the kinetic pool empties. That is the largest effect, but it is not the only one, and the bed-scale effects are different in kind. Five of them, in order of size.

![Figure 3.5 — what temperature does at the scale of the bed](/theory/fig/ch3_fig5_temperature.png)

### 3.6.1 Viscosity, and the decelerating flow curve

Flow is inversely proportional to μ, and water's viscosity is strongly temperature-dependent:

| Temperature | μ (mPa·s) | Flow, relative to 95 °C |
|---|---|---|
| 95 °C | 0.294 | 1.00 |
| 90 °C | 0.311 | 0.95 |
| 80 °C | 0.351 | 0.84 |
| 70 °C | 0.400 | 0.74 |
| 20 °C | 1.002 | 0.29 |

**[derived]** A brew that cools from 95 °C to 80 °C during drawdown slows by **16% on viscosity alone**, before any fines deposition or compaction. This matters diagnostically: the characteristic decelerating flow curve of a pour-over has *four* independent causes — the falling head (u ∝ h + L, so flow drops as the column drains; the trivial one, and the largest late in a brew), fines (§3.4), compaction (§3.5) and cooling — and a poorly insulated brewer produces a curve that mimics clogging. To separate them, normalize the flow curve by the instantaneous head first; what remains is bed resistance, and if that is decaying while the slurry is also 15 °C down, suspect the kettle and the brewer before the grind.

### 3.6.2 Heat moves ~1500× faster than solute

The bed's thermal diffusivity is α ≈ 1.5 × 10⁻⁷ m²/s; the solute's effective diffusivity inside a particle is D_eff ≈ 10⁻¹⁰ m²/s. Their ratio is the **Lewis number**:

  Le = α / D_eff ≈ **1500**

**[derived]** Consequences, all useful:

| Process | Timescale |
|---|---|
| A 600 µm particle reaches thermal equilibrium with its surroundings | **0.75 s** |
| Water crosses a 3 cm bed | 22 s |
| The thermal front crosses a 3 cm bed | 40 s |
| The same particle gives up 90% of its kinetic pool | 162 s |

> **There is never a temperature gradient inside a coffee particle.** Thermal equilibration is 200× faster than the mass transfer it is driving, so Chapter 2's D_eff(T) can be evaluated at the local slurry temperature without any correction.

The thermal front lags the water front by a factor of about 1.8, because the solid soaks up heat: v_thermal = u·(ρc)_water/(ρc)_bed. So the first pour onto a cold bed arrives at the cup cooler than it left the kettle, and the bed reaches thermal steady state within roughly the first pour. After that, the slurry temperature is set by the kettle and the losses, not by the bed's heat capacity — which is the bed-scale reason why the *first* pour is where preheating matters (Chapter 5 §5.9).

### 3.6.3 Buoyancy cannot stir a bed — the Rayleigh–Darcy result

Does a temperature gradient drive convection inside the bed? The governing group is the Rayleigh–Darcy number, which compares buoyancy to viscous drag and diffusion in a porous medium:

  Ra_D = ρ g β ΔT k L / (μ α)

Convection in a porous layer sets in above a critical value of 4π² ≈ 39.5.

**[derived]** With ΔT = 20 °C, β = 6 × 10⁻⁴ K⁻¹, k = 1.5 × 10⁻¹¹ m², L = 3 cm:

  **Ra_D ≈ 1.1 — a factor of 36 below onset.**

> **Thermal convection inside a coffee bed does not happen.** The bed is too permeable-poor and too thin. Whatever temperature does, it does not stir the bed.

**The solutal case is more interesting, and corrects Chapter 2.** Replace thermal buoyancy with concentration-driven buoyancy (a 6% brew is ~20 kg/m³ denser than water) and thermal diffusivity with solutal diffusivity (2 × 10⁻⁹, i.e. 75× smaller), and Ra_D rises to **≈ 142 in a saturated bed** — above onset. In a gas-filled blooming bed, relative permeability is perhaps 0.2 of saturated, giving **≈ 28**, right at the threshold.

So solutal fingering is *marginally possible*, contrary to the flat claim in Chapter 2 §2.4.5 that "the pore network suppresses convection." But the conclusion survives, for a better reason. The velocity scale available to buoyancy is

  v_buoy = k Δρ g / μ ≈ **9.5 µm/s**

**[derived]** In a 40-second bloom that carries concentrated liquor **0.4 mm** — a fraction of a particle diameter — against the 1–3 mm/s of an actual pour, a factor of about 200. **Buoyancy-driven transport in a coffee bed is real and negligible.** Chapter 12 records the correction.

### 3.6.4 Temperature partially counteracts the cone's edge bias

A brewer's wall is colder than its centre, so the slurry near the wall is more viscous and flows more slowly. **[derived]** A 10 °C wall-to-centre difference gives the wall region about 12% lower flux. Set against the edge fast path of a leaky cone under head — which is a factor of 2 (Chapter 5 §5.2) — this is a small correction in the helpful direction, and it is larger in a cold ceramic brewer than in a preheated one. A curious implication: **preheating a leaky cone slightly worsens its radial uniformity** while improving everything else. Not a reason to skip preheating, but a reason not to expect temperature to fix a geometry problem.

### 3.6.5 Two secondary effects

**Swelling — corrected.** Grounds absorb water and expand, and the earlier draft said a hotter brew swells faster. Hargarten et al. measured this directly by single-particle microscopy at 25 and 80 °C and found **no material temperature dependence of the swelling rate**: 60–80% of the final diameter is reached within 30 s and swelling is complete by about 4 min at both temperatures, with a total diameter increase of ~15% independent of roast degree and initial size [83]. (Swelling itself is contested — Corrochano found none for fine particles [12], and a 2020 "critical examination" attributes the disagreement to initial particle size [86] — but for the medium-coarse particles of a pour-over the 15% figure is the best available.) So swelling contributes to early permeability loss, but temperature does not accelerate it.

**Wetting erosion — new.** What Hargarten *did* find to be temperature-dependent is erosion: "an increase of the fine particle fraction after wetting… more pronounced with a rise in temperature" [83]. Hot water does not swell the bed faster; it **generates new fines during wetting**. This is a fines source the model had not included — the PSD you sieved dry is not the PSD in the bed after the bloom, and the difference grows with slurry temperature. It links to the deep-bed filtration of §3.4 (more fines to capture), to the fast pool of Chapter 2 (eroded material is 100% fast pool), and to the practitioner observation that very hot brews of fragile light roasts can run muddier than expected. Whether wetting erosion is large enough to matter at pour-over temperatures is not established; it is measurable by sieving the bloomed bed (E4 already sections it) and comparing with the dry PSD at two water temperatures.

**CO₂ release.** Gas solubility falls with temperature, so hotter water drives more vigorous degassing (Chapter 4 §4.4) — more bed disturbance during the bloom, and a larger gas volume to displace before the bed is fully saturated.

### 3.6.6 Summary: what slurry temperature actually controls

| Effect | Scale | Size |
|---|---|---|
| D_eff, hence extraction rate | particle (Ch. 2) | **large** — the main effect |
| Viscosity, hence flow rate and contact time | bed | **large** — 16% for a 15 °C drop |
| Wetting erosion — new fines generated on wetting | bed | moderate, and temperature-dependent [83] |
| Swelling rate | bed | present, but **not** temperature-dependent [83] |
| CO₂ release vigour | bed | moderate, bloom only |
| Radial uniformity via wall cooling | bed | small (~12%) |
| Buoyancy-driven mixing | bed | **nil** (Ra_D ≈ 1) |
| Temperature gradients within a particle | particle | **nil** (Le ≈ 1500) |

The practical reading: slurry temperature is a bed variable as well as a particle variable, but on the bed it acts almost entirely through **viscosity**, and therefore through **contact time** — which is a variable you were already controlling with grind. That is another way of seeing why Batali's matched-EY result [2] came out null: once you hold EY fixed, you have absorbed both of temperature's main channels.

---

## 3.7 Immersion, percolation and hybrid — as bed physics

Chapter 4 treats these three as a question about *where the dissolved material ends up*. But they are also three different mechanical states of the bed, and the differences are larger than the extraction-chemistry differences.

![Figure 3.6 — the three flow regimes and what they do to the bed](/theory/fig/ch3_fig6_regimes.png)

### 3.7.1 Immersion: a bed that is barely a bed

With no flow there is no Darcy problem at all. What exists is a settled pile of boulders under a column of liquid, with fines distributed through the supernatant (Chapter 4 §4.2: 30 µm fines take two minutes to fall 3 cm, and there is no flow to move them).

| Property | Value |
|---|---|
| Péclet number | 0 — a stirred tank by definition |
| Effective stress on the bed | ~10 Pa, its own submerged weight |
| Permeability | irrelevant, and **unchanged throughout** |
| Fines | stay in suspension; never captured |
| Depth-filtration | none |
| Retained liquor | never displaced — ~3.3 EY points lost (Ch. 4 §4.1) |

Two consequences that get attributed to chemistry but are mechanical. **An immersion cannot clog**, because nothing is being filtered. And **an immersion passes its fines to the cup** (minus whatever the filter catches on the way out), which is a large part of why immersion brews are heavier and less clear — the bed never acted as a depth filter.

### 3.7.2 Percolation: a bed doing four jobs at once

Under steady flow the bed is simultaneously a reactor (Pe ≈ 30), a filter (§3.4), a structure under 380 Pa of compaction (§3.5), and a displacement column (Ch. 4 §4.1). All four evolve during the brew, which is why a pour-over's flow curve never plateaus.

The self-filtering property is the one most worth internalizing: **a percolation bed cleans its own output**, capturing fines internally at a rate ∝ exp(−λx) with depth. That is the mechanism behind the practitioner finding that grinding *finer* in a zero-bypass brewer reduces astringency [50] — a finer bed has a larger λ and captures more of its own fines before they reach the cup.

### 3.7.3 Hybrid: the regime with a discontinuity

A Hario Switch or Clever steeps and then drains. In model terms it runs the immersion regime, then switches to the percolation regime **instantaneously**, and that transition is where hybrid brewers get their characteristic behaviour.

At the moment of opening:

- **Every fine that has been suspended for the whole steep is still suspended**, and now has somewhere to go. They all arrive at the paper within one drawdown. This is the mechanism of the hybrid stall, and it is structural rather than a technique fault. The practitioner record shows exactly this signature: on the Clever, "the draw down flow is fine for 30–45 seconds, then it slows to the point that it is barely even a slow drip," attributed to "fines settling on the bottom and clogging the filter" across three different grinders [87]; on the Switch, "the more you agitate/flush particles into the paper, the slower your draw down will be" [88]. The 30–45 s of normal flow before the stall is the time it takes the suspended fines to reach the paper — the delayed-stall prediction of §3.4, in a different brewer.
- **The bed goes from 10 Pa to ~380 Pa of effective stress in seconds.** A bed that has been sitting loose is compacted in one step, which is a sharper consolidation than a percolation's gradual build.
- **The entire displacement happens in one pass.** There is no opportunity for the multi-stage washing that a pulsed pour-over gets (Ch. 4 §4.1, Figure 6), so displacement efficiency is set by a single sweep — which is exactly the case where the plug-flow-versus-mixed distinction matters most.
- **A leaky wall is at its most damaging here.** With a full column standing above the bed, Chapter 5's bypass term Q ∝ P h² is at its maximum for the entire drain. In a V60-bodied hybrid this predicts that a substantial share of the pooled liquor leaves via the wall paper rather than through the bed — poor displacement, and an EY closer to pure immersion than the hybrid's design intends. This is experiment E16, and it remains untested.

### 3.7.4 The comparison table

| | Immersion | Percolation | Hybrid |
|---|---|---|---|
| Péclet | 0 | ≈ 30 (≈15 tanks) | 0, then one pass |
| Effective stress | ~10 Pa | ~380 Pa | 10 → 380 Pa, abruptly |
| Permeability evolution | none | progressive decay | collapse at drain |
| Fines fate | suspension → cup | captured in upper bed | dumped on paper at once |
| Self-filtering | no | yes, ∝ exp(−λx) | only during the drain |
| Retained liquor displaced | no (~3.3 pts lost) | yes (~6 pore volumes) | one pass only |
| Can it stall? | no | yes, progressively | yes, abruptly |
| Clarity | lowest | highest | intermediate |

**The summary claim.** The immersion-versus-percolation difference that people taste is only partly the chemistry of Chapter 2 — which says the two reach similar true extraction at the same grind. The rest is mechanical: a percolation bed filters itself and displaces its own liquor; an immersion bed does neither. Both of those are bed properties, not particle properties.

---

## 3.8 The reactor analogy, stated carefully

It is tempting to say "percolation is a plug-flow reactor, immersion is a stirred tank." That is right as far as it goes, but the useful version is more specific, because coffee extraction is not a reaction — it is a solid-liquid mass transfer with a huge concentration reservoir inside the solid.

### What the analogy does buy

**Residence time distribution.** A settled flowing bed at Pe ≈ 30 has a narrow RTD; a churned column has a broad exponential one. This matters for anything whose extraction is sensitive to *contact time variance* — which the kinetic pool is, because of the 1/R² spread already present across particles (Chapter 2). Widening the RTD on top of an already wide particle-time distribution is how you make a hollow cup worse.

**Displacement efficiency.** A plug-flow bed sweeps its pore liquor out ahead of a front; a mixed tank dilutes it exponentially. This is the dominant practical difference between the two regimes and gets a full treatment in Chapter 4.

**Modelling precedent.** Moroney et al. modelled the packed bed as the advection-dominated case [7] and the well-mixed suspension as its own reduced case [8]; Cameron and Hendon's espresso model is an advection–diffusion equation in which diffusion in the liquid phase is negligible, i.e. the plug-flow limit, and they note explicitly that the liquid-phase effective diffusivity has never been experimentally characterized [10].

### What the analogy does *not* buy

It does **not** buy a large selectivity difference between percolation and immersion. In a reactor analogy, PFR beats CSTR because the reaction rate is concentration-dependent. Here the rate is dominated by the concentration *inside the particle*, which is 10–20× the bulk (Chapter 2 §2.5), so the bulk concentration is a 5–10% correction and the "PFR advantage" on rate is correspondingly small.

This is why the earlier version of this document was wrong to hang a compound-selectivity story on the reactor analogy, and why Liang's ratio-flat equilibrium data killed that story (Chapter 12). **Use the reactor analogy for residence-time and displacement arguments; do not use it for selectivity arguments.**

---

## 3.9 Bed geometry variables and what each controls

| Variable | Symbol | Controls | Typical range |
|---|---|---|---|
| Bed depth | L | Pe (uniformity of residence time), depth-filtration of fines, Darcy resistance | 20–50 mm |
| Bed diameter | D | Flow area, wall-effect fraction, perimeter for bypass | 40–75 mm |
| Aspect ratio | L/D | The single best summary: high = chromatographic and self-filtering, low = fast and forgiving | 0.3–1.0 |
| Porosity | ε | Permeability (as ε³), interstitial velocity, retained liquor | 0.40–0.50 |
| Wall-effect layer | ~2 d_p | The annulus near the wall where packing is looser and flow faster | ~1.2 mm |

**The wall effect** deserves a note because it is rarely mentioned in coffee and is a real design constraint. Against a smooth wall, spherical particles cannot pack as densely, so porosity is elevated in an annulus roughly two particle diameters thick, and flow there is correspondingly faster. For 600 µm grounds that annulus is about 1.2 mm. In a 52 mm diameter bed it is 9% of the area; in a narrow 30 mm cylinder it is 15%. **[derived]** This sets a lower bound on how narrow a brewer can sensibly be, and it argues for a lightly textured inner wall (0.3–0.5 mm scale) to break up the ordered near-wall layer — a design point taken up in Chapter 6.

---

## 3.10 Summary of the bed chapter

**Flow**
- Darcy's law, u = (k/μ)ρg(h+L)/L, governs pour-over flow; the asymmetry between h and L is what makes brewer shape matter (Chapter 5).
- Gravity beds run at k ≈ 1–2 × 10⁻¹¹ m², about 100× more permeable than espresso pucks; a water parcel crosses a 3 cm bed in 10–60 s.
- The bed is ~10× more resistive than clean full-area paper (Figure 3.1), so the paper only limits when its open area is small or it has blinded.

**Grind**
- Permeability follows the **Sauter** mean d₃₂, not the median: 10% of mass as 30 µm fines carries 69% of the surface area and costs 8× the permeability (Figure 3.2).
- Kozeny–Carman over-predicts k by ~5×, accounted for by paper in series, particle shape, throat-gating and swelling.

**Mixing and filtering**
- Pe ≈ 30 for a settled 3 cm bed — a good plug-flow reactor, ≈15 tanks in series (Figure 3.3); tracer work shows dispersion grows during a brew [22].
- Deep-bed filtration predicts fines capture strongest in the upper bed, progressive permeability loss, delayed stalls after disturbance, and a protective role for bed depth (Figure 3.4).

**Mechanics — new in v3.3**
- **Flow compacts the bed with ~380 Pa, about 37× its own submerged weight** — standard cake-filtration mechanics, observed directly in coffee at espresso pressures [12][85], derived but unmeasured at drip pressures (E19). Head raises compaction as well as flow, so the returns on head are sublinear; deep beds compact their own base harder; stirring a flowing bed destroys a cake that drag built.

**Temperature — new in v3.3**
- On the bed, temperature acts almost entirely through **viscosity**: a 15 °C drop slows flow 16%, one of four independent causes of a decelerating flow curve (falling head, fines, compaction, cooling).
- **Le ≈ 1500**: a particle equilibrates thermally in 0.75 s against 162 s of mass transfer, so there is never a temperature gradient inside a particle, and the thermal front crosses the bed in ~40 s.
- **Ra_D ≈ 1.1 against a critical 39.5: thermal convection inside a coffee bed does not occur.** Solutal buoyancy is marginally above onset but moves liquor at 9.5 µm/s — 0.4 mm in a bloom, about 200× slower than a pour. Buoyancy is real and negligible (correcting Chapter 2 §2.4.5).
- Wall cooling gives the wall region ~12% lower flux, slightly opposing a leaky cone's edge bias. Swelling is *not* temperature-dependent [83]; **wetting erosion is** — hot water generates new fines during the bloom, a fines source the model previously lacked.

**Flow regimes — new in v3.3**
- Immersion: Pe = 0, 10 Pa, no filtering, no displacement, fines to the cup — it cannot clog and it cannot clarify.
- Percolation: reactor, filter, compacted structure and displacement column at once, all evolving; it cleans its own output at a rate ∝ exp(−λx), which is why a finer bed in a zero-bypass brewer can be *less* astringent.
- Hybrid: the immersion regime then the percolation regime with a discontinuity — every suspended fine reaches the paper at once, stress jumps 10 → 380 Pa, displacement gets one pass, and a leaky wall does its maximum damage because the head is at its highest for the whole drain (E16, untested).
- Much of what is attributed to immersion-versus-percolation *chemistry* is this mechanics: at matched grind the two reach similar true extraction (Chapter 2), but only one of them filters itself and displaces its own liquor.
{% endraw %}

---

[← 2 · The particle](/theory/02-the-particle/) · [Contents](/theory/) · [4 · Transport: displacement, fines, agitation, gas — and the four regimes →](/theory/04-transport/)
