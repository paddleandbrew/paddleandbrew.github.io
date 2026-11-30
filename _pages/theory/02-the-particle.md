---
title: "Chapter 2 — The particle"
permalink: /theory/02-the-particle/
excerpt: "A Physical Theory of Pour-Over Extraction and Brewer Geometry, chapter 2."
toc: true
toc_sticky: true
author_profile: false
sidebar:
  nav: theory
---
{% raw %}
Everything that ends up in the cup was once inside a cell. This chapter builds the particle-scale model: what a ground coffee particle actually is, which of its contents can leave and by what route, how fast each route runs, and why stirring helps one route and not another. It ends with the fracture ceiling — the reason the grinder, not the pour, sets the maximum extraction available to you.

---

## 2.1 What a coffee particle is made of

Coffee is not a homogeneous solid with dissolved sugar in it. It is a cellular tissue whose walls are unusually thick and whose contents were cooked in place.

**Green bean structure.** The coffee endosperm is built of cells with exceptionally thick walls — thick enough that the bean's hardness is attributed directly to them. The wall polysaccharides are principally galactomannans (linear mannans with galactose side groups) and type-II arabinogalactans, with the highly linear galactomannans responsible for endosperm hardening; arabinogalactans make up roughly a third of total polysaccharide in the mature bean [68]. Cell diameters are on the order of 20–40 µm, and the walls are crossed by plasmodesmata — narrow channels connecting adjacent cells.

**What roasting does.** Between about 100 and 160 °C the wall polysaccharides soften from a glassy to a rubbery state, and internal pressure — cellular vapour pressures are estimated to reach up to about 20 atm — inflates the structure [70]. Porosity rises dramatically: green beans are around 7–10% porous, roasted beans 34–40%, with micro-CT studies reporting increases of up to 60% during roasting [69][71]. Critically, **the walls largely survive**: even at 200–250 °C, wall integrity is broadly maintained, and the rigid walls act like an autoclave holding the high-pressure environment that drives the expansion [68].

**Two distinct pore systems.** This is the structural fact that governs extraction. Roasted beans have (i) *macropores* of roughly 20–40 µm diameter — essentially the emptied cell lumina, the spaces where cell contents used to be — and (ii) *micropores* in the cell walls themselves, in a narrow range around 20–50 nm, with some studies distinguishing populations near 100 nm and 10 nm [67][68]. Mercury porosimetry shows the macropore system is accessible only through these very narrow micropores.

So a coffee particle is a foam of ~30 µm gas-and-solute-filled chambers, separated by thick walls perforated only by ~30 nm holes. That geometry is the whole story: **a molecule inside an unbroken cell must pass through a 30 nm wall pore to escape, while a molecule in a cell the burr cut open is already in the bulk water.**

**The wall is a reservoir, not a fence.** This is the point an earlier draft of this chapter missed, and it changes the model. The wall polysaccharides are not inert scaffolding around interesting contents; a large part of the interesting slow material *is* the wall. Nunes & Coimbra's characterization of the high-molecular-weight fraction of coffee brews shows that the galactomannans and arabinogalactans extracted into a cup come from the cell walls, that roasting depolymerizes and debranches them, that polysaccharides which are water-insoluble in the green bean become extractable after roasting, and that the galactomannan backbone acts as a "high molecular weight support" to which the brown melanoidin material is covalently attached — the molecular weight of that attached material rising with roast degree [75][76][77]. Mouthfeel, body, and a substantial share of the "roasty" bitterness therefore live in the wall matrix and enter the cup by **slow solubilization of the wall itself**, not by diffusion of dissolved contents out through it. That is a third release mechanism, distinct from washing and from diffusion, and it is governed by roast chemistry first and fracture second.

---

![Figure 2.1 — the anatomy of a ground coffee particle](/theory/fig/ch2_fig1_particle.png)

**How to read Figure 2.1.** The brown is cell-wall material; the cream circles are cell lumina still sealed behind it; the blue circles are lumina the burr cut open, now in direct contact with water. The dashed circle is the fracture depth δ. Zoom 1 shows why a sealed cell is sealed: its only exit is a wall micropore two to three orders of magnitude smaller than the cell itself. Zoom 2 shows the fracture surface, where that barrier is simply absent.

## 2.2 The pool model

From that structure, the soluble mass of a particle divides into populations with genuinely different release physics — six once the wall is treated as a reservoir rather than a fence.

| Pool | Physical location | Release mechanism | Timescale | Agitation-sensitive? |
|---|---|---|---|---|
| **Fast** | *Lumen contents* of cells opened by the burr — the fractured outer shell | Direct dissolution and washing into bulk water | seconds | **Yes** (film and local saturation) |
| **Kinetic** | Intact cells; species small enough to pass wall micropores (acids, caffeine, sugars, CGAs, small phenolics) | Diffusion through wall pores, then out through the particle's pore network; species-specific binding retards some (§2.5b) | tens of seconds to minutes, ∝ R² | **No** (interior-limited) |
| **Wall-matrix** | The cell walls themselves: galactomannans, arabinogalactans and the melanoidins bound to them, in *both* fractured and intact cells | Slow solubilization of exposed wall surface; the solubilized fraction is set by **roast** (depolymerization), the exposed surface by **fracture** | minutes to never, roast-dependent | No |
| **Locked (size-excluded)** | Intact cells; soluble species too large for the wall pores | Nothing until the cell is broken — released by **fracture** only | never at fixed grind | No |
| **Locked (insoluble)** | Wall material not depolymerized enough to dissolve at brew conditions | Nothing at any grind — released by **roast** only | never | No |
| **Retained liquor** | Dissolved material sitting in water held in the wet grounds | Displacement by later water | depends on flow path | Chapter 4 |

Three notes on this table, each a correction to v3.2 (documented in Chapter 12 §12.3d):

- The fast pool is the **lumen contents** of opened cells — the small, already-dissolved material — not "everything in bean proportion." Wall-bound polymers in a fractured cell are exposed, not released; they still have to solubilize.
- The single "locked" pool of v3.2 is really two pools with **different keys**. The size-excluded part is soluble and is what fracture releases — it is the part that produces Liang's grind-dependence at equilibrium (§2.6). The insoluble part is untouched by grinding and moves only with roast.
- Roasting moves material *between* pools — insoluble → wall-matrix → kinetic — by cutting polymers into smaller pieces [75][76]. The pool boundaries are therefore roast-dependent, and the single φ fitted in §2.6 is a property of one roast, not of coffee.

For the kinetics of small polar solutes — acids, caffeine, sugars — the simpler three-pool picture of v3.2 is exactly right and everything in §2.3–2.5 stands unchanged. The revision matters for **body, bitterness, and the roast axis**, which is where the wall-matrix pool does its work.

### The fractured shell, quantified

If grinding damages a shell of depth δ on a spherical particle of radius R, the fractured volume fraction is

  f_s = 1 − (1 − δ/R)³

This is pure geometry, and it has a strong consequence: because it is a *volume* ratio of a shell to a sphere, small particles are almost entirely shell. With δ ≈ 70 µm (justified in §2.6):

| Particle diameter | Radius | f_s | Interpretation |
|---|---|---|---|
| 1000 µm | 500 µm | 0.37 | A boulder: most of its mass is sealed cells |
| 600 µm | 300 µm | 0.55 | Typical pour-over: about half already open |
| 400 µm | 200 µm | 0.73 | |
| 300 µm | 150 µm | 0.85 | |
| ≤ 140 µm | ≤ 70 µm | 1.00 | **A fine: entirely fractured, no intact interior at all** |

Two things follow immediately. First, at ordinary pour-over grinds roughly half of the *lumen* material is already accessible before any diffusion happens — the brew starts with a large, fast dump of the small dissolved species in opened cells. Second, **fines are not just "small particles that extract quickly"; they are particles with no kinetic pool at all.** They deliver their entire lumen content within seconds and present their entire wall surface for solubilization. That is the mechanism behind "fines cause astringency," and it is a structural claim, not a kinetic one.

---

![Figure 2.2 — how the three solid pools divide with particle size](/theory/fig/ch2_fig2_pools.png)

Figure 2.2 is the fracture geometry above, plotted for a single roast with the wall-matrix and the two locked sub-pools lumped into the red band. Read it vertically at any diameter: the green band is available immediately, the orange band is available if you give it time, and the red band is not available at that grind size — part of it would be released by grinding finer, part only by roasting further. Note the left edge — below about 140 µm the particle is *entirely* green, which is the whole of the fines problem in one picture.

## 2.3 How fast the kinetic pool empties

### The diffusion equation for a sphere

For a sphere with initially uniform internal concentration c₀, held at c = 0 at its surface, Fick's second law in spherical coordinates has the classical series solution (Crank, *The Mathematics of Diffusion*):

  M(t)/M_∞ = 1 − (6/π²) Σ_{n=1}^∞ (1/n²) exp(−n²π²D_eff t / R²)

For fractional extractions above about 40% the first term dominates, so the process is effectively first-order with rate constant k₁ = π²D_eff/R². **This is where the 1/R² of fact 1 comes from.** Working to 90% depletion gives the convenient form

  t₉₀ ≈ 0.18 R² / D_eff

### What value of D_eff?

Free-water diffusivity of small solutes (caffeine, organic acids, monosaccharides) at 90 °C is about 2 × 10⁻⁹ m²/s. Inside a porous solid this is reduced by the accessible porosity ε_p and increased path length (tortuosity τ):

  D_eff ≈ D · ε_p / τ²

With ε_p ≈ 0.4–0.5 and τ ≈ 3–5 — reasonable for a structure where transport must thread 30 nm wall pores between 30 µm chambers — D_eff lands near 10⁻¹⁰ m²/s. Published fits span an order of magnitude either side: Cameron and Hendon fitted an intra-grain soluble diffusivity of about 6.25 × 10⁻¹⁰ m²/s for espresso [10]; Spiro and Selwood's caffeine work gave about 3.2 × 10⁻¹⁰ m²/s at 90 °C [13]; Moroney's multiscale model uses a comparable intra-granular coefficient with a separate fast surface-dissolution term [7].

**[derived]** Using D_eff = 10⁻¹⁰ m²/s:

| Particle diameter | t₉₀ for the kinetic pool | What this means in a 3-minute brew |
|---|---|---|
| 1000 µm | ~7.5 min | Never finishes. A permanent under-extracted core |
| 800 µm | ~4.8 min | Barely starts |
| 600 µm | ~2.8 min | Just finishes, if wetted from t = 0 |
| 400 µm | ~1.2 min | Finishes early |
| 300 µm | ~40 s | Finished during the second pour |
| 100 µm | ~5 s | Finished during the bloom |
| 50 µm | ~1 s | Instant |

![Figure 2.3 — t90 versus particle diameter](/theory/fig/ch2_fig3_t90.png)

### The consequence: the hollow cup

A real grinder produces a distribution, not a size. Feed that distribution through the table above and you get, at any instant, a bed in which the fine tail is fully spent, the middle is finishing, and the coarse tail has barely begun. **The cup is therefore always a mixture of over-extracted and under-extracted material**, and the width of the distribution sets how severe that mixture is.

This reframes what "grind uniformity" buys you. It is not primarily about hitting an average — the average is set by the median. It is about *reducing the variance of contact completeness across particles*, which is what removes the simultaneous harsh-and-hollow character that people describe as a "thin but bitter" cup. Barista Hustle reached the same conclusion from the other direction by sieving and brewing fractions separately, estimating that extraction penetrates only about 100 µm into a particle, so anything with a radius above that keeps an untouched core [41].

This also explains fact 10's surprise. The UC Davis panel could not discriminate a 25% change in median grind size [49] — because the median moves the *mean* extraction, which they compensated elsewhere — while they could easily discriminate basket geometry, which changes the *distribution of contact* across the bed. Distribution beats average.

---

## 2.4 What agitation can and cannot do

This is the argument an earlier version of this document got wrong by overstating. It needs care, because the correct answer is "it depends which pool you mean," and the two pools give opposite answers.

### 2.4.1 The question

When you stir a cup of sugar water, the sugar dissolves faster. That is uncontroversial, it is mass transfer, and it invites an obvious inference: stir the coffee, extract more. The inference is right for part of the coffee and wrong for the rest, and the tool that separates them is the Biot number.

### 2.4.2 Two resistances in series

For a solute to get from inside a particle to the bulk liquid, it must cross two barriers in series:

1. **The internal barrier** — diffusion through the particle's pore network to its surface.
2. **The external barrier** — transport across the thin, nearly stagnant film of liquid clinging to the particle's surface.

Series resistances add, and the larger one controls. So the useful question is not "how big is each" but "what is their ratio."

**Writing them as conductances.** A conductance is flux per unit driving force, with units of velocity (m/s) for both barriers here, which is what makes them directly comparable.

- **Internal conductance ≈ D_eff / R.** This comes from the diffusion equation: flux ≈ D_eff × (concentration difference) / (characteristic distance), and for a sphere the characteristic distance is its radius. Units: (m²/s) / m = m/s. ✔
- **External conductance = k_c**, the mass-transfer coefficient, *defined* as flux per unit concentration difference across the film. Units: m/s by definition. ✔

**The Biot number is their ratio:**

> **Bi = (external conductance) / (internal conductance) = k_c R / D_eff**

Read it as a comparison of how *easily* solute crosses each barrier:

- **Bi ≫ 1** — the film is easy to cross, the interior is hard. **The interior controls.** Improving the film (stirring) changes nothing.
- **Bi ≪ 1** — the interior is easy, the film is hard. **The film controls.** Stirring is the whole game.
- **Bi ≈ 1** — both matter.

Figure 2.4 makes this concrete by showing where the concentration actually falls. The fraction of the total drop that occurs inside the particle is approximately Bi/(1+Bi), and across the film approximately 1/(1+Bi).

![Figure 2.4 — where the concentration drop happens, as a function of Biot number](/theory/fig/ch2_fig4_biot.png)

### 2.4.3 Computing k_c properly

k_c is not something to guess; it comes from a standard correlation, and the steps are worth doing explicitly.

**Step 1 — the Sherwood number.** Sh is the dimensionless mass-transfer coefficient, defined as

  Sh = k_c d_p / D_water

It compares total transport across the film to what pure molecular diffusion would give. Sh = 2 is the exact result for a sphere in perfectly stagnant fluid — the floor, below which you cannot go.

**Step 2 — the Ranz–Marshall correlation**, the standard empirical result for a sphere in a moving fluid:

  Sh = 2 + 0.6 · Re_p^0.5 · Sc^0.333

**Step 3 — the two dimensionless inputs.**

*Particle Reynolds number*, Re_p = v d_p / ν, comparing inertial to viscous forces in the flow past the particle.

| Quantity | Value | Source |
|---|---|---|
| Interstitial velocity v | 1–3 mm/s | Chapter 3 §3.1, from Darcy |
| Particle diameter d_p | 600 µm | typical pour-over |
| Kinematic viscosity ν at 90 °C | 3.3 × 10⁻⁷ m²/s | water property |

  Re_p = (2 × 10⁻³)(6 × 10⁻⁴) / (3.3 × 10⁻⁷) ≈ **3.6**

*Schmidt number*, Sc = ν / D_water, comparing momentum diffusion to mass diffusion. With D_water ≈ 2 × 10⁻⁹ m²/s for small solutes at 90 °C:

  Sc = (3.3 × 10⁻⁷) / (2 × 10⁻⁹) ≈ **165**

**Step 4 — evaluate.**

  Sh = 2 + 0.6 × (3.6)^0.5 × (165)^0.333 = 2 + 0.6 × 1.90 × 5.48 ≈ **8.2**

**Step 5 — back out k_c.**

  k_c = Sh · D_water / d_p = 8.2 × (2 × 10⁻⁹) / (6 × 10⁻⁴) ≈ **2.7 × 10⁻⁵ m/s**

For the stagnant case (Sh = 2): k_c ≈ 6.7 × 10⁻⁶ m/s. **So flow through a bed already improves the film by a factor of about four over stagnant liquid** — which will matter in §2.4.5.

### 2.4.4 Evaluating Bi for the kinetic pool

Internal conductance, for a 600 µm particle with D_eff = 10⁻¹⁰ m²/s (§2.3):

  D_eff / R = 10⁻¹⁰ / (3 × 10⁻⁴) = **3.3 × 10⁻⁷ m/s**

| Case | k_c | Bi = k_c R / D_eff | Fraction of the drop inside the particle |
|---|---|---|---|
| Stagnant liquid (Sh = 2) | 6.7 × 10⁻⁶ | **20** | 95% |
| Percolating bed (Sh ≈ 8) | 2.7 × 10⁻⁵ | **82** | 99% |
| Vigorously stirred (Sh ≈ 20) | 6.7 × 10⁻⁵ | **200** | 99.5% |

**[derived]** Even in perfectly still water, Bi ≈ 20: the interior is already twenty times harder to cross than the film. Stirring raises Bi further, which means it makes the *already irrelevant* barrier even more irrelevant.

> **Conclusion for the kinetic pool: you could abolish the film entirely and the extraction rate would change by about 5%.** The bottleneck is a molecule threading 20–50 nm wall pores (§2.1), and nothing you do in the bulk liquid reaches inside a 600 µm particle.

**This has been tested directly, and the test agrees.** Spiro & Page (1984) coated large horizontal discs with sieved coffee, rotated them in water at controlled speeds, and measured caffeine extraction rate. Faster rotation thins the film (raising k_c); if the film mattered, the rate would rise with speed. It did not: **at a given particle size the rate constant was independent of rotation speed**, while across sizes it went as 1/R² — and they concluded that the rate-determining step is diffusion through the bean particle, not through the Nernst film, for stirred suspensions as well as discs [78]. That is an experimental Biot number, and it says ≫ 1. The Sherwood estimate above is a way of understanding *why*; the discs are the evidence.

Independent support for the magnitude: Jaganyi & Madlala measured intra-bean diffusion coefficients at 80 °C for caffeine, K⁺, Mg²⁺, phosphate and Mn²⁺ against their free-water values and found hindrance factors D_water/D_bean **"all of the order of 10"** [79]. That is the D_eff ≈ D/10 used throughout this chapter, and — because K⁺ at 0.1 nm cannot be sieved by a 20 nm pore — it is the strongest evidence that the tenfold reduction is *geometric* (area and tortuosity of the pore network), not steric.

A useful sanity check on the physical picture: this is the sponge-and-ink intuition. Squeeze a sponge soaked in ink under a running tap and the surface ink leaves instantly; the ink deep inside leaves at its own pace no matter how hard the tap runs.

### 2.4.5 But the fast pool is a sugar cube — and the bloom is its worst case

Everything above applies **only to solute that must escape an intact cell.** The fast pool — roughly half the solubles at a 600 µm grind (§2.2) — is in cells the burr already opened. It has no internal barrier at all. Its Biot number is effectively zero, and it behaves exactly like a dissolving sugar crystal: **film-limited and transport-limited, which is precisely the regime where agitation is decisive.**

The two things stirring does for a sugar crystal are worth separating, because only one of them is about the film:

1. **It thins the film** (the Sherwood factor of ~4 computed in §2.4.3).
2. **It carries the concentrated liquid away.** Without this, the dense solution simply sits around the crystal, the local driving force collapses, and dissolution nearly stops.

The second effect is the larger one, and it is the one that matters in coffee.

**Now, which brewing situation is being described here?** This is the part the earlier draft left ambiguous, so let it be explicit:

> **This subsection is about a percolation brewer — a pour-over — during the bloom, which is the one phase of a pour-over when there is no flow. It is not about immersion brewing, which gets its own treatment immediately below.**

A bloom is a percolation brewer with the flow switched off. And with the flow off, the bed is hydrodynamically a very-low-ratio immersion — which is exactly why it belongs in the same argument as the sugar cup.

**The water inventory at bloom.** This inventory has now been wrong twice, so it is given with its sources. Wetted, drained coffee holds about **2.5 g of liquid per gram of dry coffee** [1] — the measured retention. That total divides roughly as:

| Where the liquid is | Approx. per gram of coffee | For a 20 g dose | Basis |
|---|---|---|---|
| Inside the particles (their own pore space, plus what replaces dissolved solids) | ~1.3 mL/g (measured 1.3–1.7) | ~26 g | **[measured]** vacuum-filtered, blotted grounds [97] |
| Between the particles (inter-particle voids, held by capillarity) | ~1.2 mL/g | ~24 g | by difference; no direct measurement exists |
| **Total held by a drained bed** | **~2.5 mL/g** | **~50 g** | **[measured]** [1] |

> **Correction (v3.10).** Version 3.1 quoted "0.7 mL of interstitial water per gram" as the whole inventory; v3.2 kept 0.7 as the intra-particle share and put the other 1.8 between the particles. Both had the split the wrong way round. A roasted particle is itself about half pore — total porosity 0.50–0.65, measured by pycnometry and porosimetry [97] — and grounds that have been vacuum-filtered and blotted still hold 1.3–1.7 mL/g. **Most of what a bed retains is inside the particles, not between them.** Chapter 12 §12.3k.

![Figure 2.5 — water inventory at bloom versus immersion](/theory/fig/ch2_fig5_water.png)

Figure 2.5 shows why this matters. A conventional 2.5× bloom on 20 g of coffee is 50 g of water onto a bed that ends the brew holding 50 g. It is tempting to conclude that every drop is absorbed and nothing leaves, and earlier versions of this chapter did. That is not what happens: **the first drops fall well before the pour reaches 2.5×**, because water crosses the bed as a wetting front and reaches the paper before the storage behind it is full (Chapter 4 §4.1b). A few grams pass. But the flow is brief. Within seconds of the pour ending the head is gone, the bed is shallower than its own capillary fringe, and what remains — about 2 g/g — is held. For most of a 30–45 s bloom there is:

- **no free liquid** above the bed;
- **no advection**, because the short pulse of flow has stopped;
- **no effective natural convection.** A packed bed does not suppress buoyancy entirely — the solutal Rayleigh–Darcy number of a blooming bed is marginally above the onset threshold — but the velocity buoyancy can drive is only ~9.5 µm/s, which carries liquor about 0.4 mm in a 40-second bloom, some 200× slower than a pour (Chapter 3 §3.6.3). Real, and negligible.

So the only transport mechanism available to carry dissolved material away from a particle's surface is **molecular diffusion over centimetre distances**. The timescale for that is L²/D ≈ (0.03 m)² / (2 × 10⁻⁹ m²/s) ≈ **125 hours**. **[derived]** Effectively zero.

> **The bloom is therefore a *worse* case than the unstirred sugar cup, not a comparable one.** A cup has free natural convection at millimetre-per-second speeds; a bed has buoyancy-driven flow at micrometres per second (Chapter 3 §3.6.3). The liquid immediately around each particle equilibrates with the fast pool it is dissolving and then stops receiving fresh water until you either stir or start the next pour.

That is the mass-transfer case for stirring the bloom, and it is distinct from the wetting and degassing case usually given.

**A note on the "8–10% TDS first drips" claim.** The earlier draft cited this loosely. It applies to a bloom that *exceeds* retention (a 3× bloom, the middle bar of Figure 2.5), or to the first liquid to leave the bed at the start of the second pour, which is displaced bloom liquor. A 2.5× bloom does drip — a few grams, the front's leading edge, at about the same concentration — but far less than a 3× one. The concentration estimate itself is sound: a fast pool of ~0.15 g/g dissolving into 50 g of water gives roughly 6% w/w, so first-out liquid in the 5–10% range is the right order.

### 2.4.6 The immersion case, separately

Immersion is a different geometry with the same conclusion. Here there *is* abundant free liquid — 250 g of it in a 1:15 brew, the top bar of Figure 2.5 — but the grounds settle to the bottom and sit in the most concentrated layer, and the dense solution has nowhere to go without convection or stirring.

The empirical signature is unmissable: **unstirred immersions take 20–45 minutes to reach their plateau, while stirred ones get there far faster — and both reach the same plateau** [1]. That is the diagnostic form of the whole argument. Agitation changed the *approach*, not the *endpoint*, which is exactly what you expect if it acts on transport and not on the ceiling.

### 2.4.7 The corrected rule

> **Agitation is a mass-transfer lever for the fast pool and wherever the liquid is stagnant. It is not a lever for the kinetic pool. And it never moves the fracture ceiling.**

Applied to the three phases of a real brew:

| Phase | Liquid state | Does agitation help? | Cost |
|---|---|---|---|
| **Bloom** (percolation, no flow) | Fully immobilised; no advection, no convection | **Yes, substantially** — this is the sugar-cup regime | None: no flow exists to move fines |
| **Main pours** (percolation, flowing) | Advecting at 1–3 mm/s, Sh ≈ 8 already | Barely — the film is already thin | **High**: resuspends fines into the paper (Ch. 4 §4.2) |
| **Immersion, steeping** | Free liquid but stratified | **Yes** — speeds the approach to the same plateau | None if there is no bed to disturb |

Hence the practical rule, which the correction sharpens rather than reverses: **stir the bloom, never a flowing bed.**

## 2.5 What the local concentration does

The kinetic pool's driving force is (c_pore − c_local). How big a correction is c_local?

**[derived]** The pore liquid inside a particle starts at an enormous concentration: roughly 0.3 g of soluble material per gram of coffee dissolving into the ~1.3 mL/g of intra-particle water, i.e. tens of percent w/v — capped by individual solubility limits (caffeine ~40% at 90 °C; sucrose far higher; chlorogenic acids a few percent). Meanwhile the cup is at 1.3% and even early drips are 2–5%.

So (c_pore − c_local)/c_pore ≈ 0.9–0.95: **the surrounding liquid's concentration is a 5–10% correction on the kinetic pool's rate.** Two consequences:

- Immersion and percolation reach similar *true* extraction at the same grind (their cup yields differ for a different reason — Chapter 4).
- Temperature acts through rate (via D_eff and solubility) rather than through endpoint, which is fact 3 and fact 4 in one.

**The exception is very low local ratio.** In a bloom the whole bed is at an effective ratio of 2.5:1 (§2.4.5, Figure 2.5), and there the correction is no longer small — which is a driving-force statement, distinct from and additional to the transport argument of §2.4.5. Both point the same way: the bloom self-limits within about 30 seconds unless disturbed.

Liang et al. hit the same wall from the immersion side: they had to exclude their 1:2 data point from regression because the grounds "looked more like a moist sludge than a fully immersed brew," the retention ratio exceeding the brew ratio [1]. A 2.5× bloom sits just at that boundary by construction.

**Practical calibration.** A bloom long enough to degas (30–45 s for a rested light roast) with **one gentle stir or swirl**, and no longer. Extending it buys heat loss, not extraction.

## 2.5b Retardation: why some small molecules are slow anyway

The hindrance factor of ~10 (§2.4.4) is common to everything. On top of it, a molecule that *binds* to the matrix on its way out travels more slowly still. If it adsorbs and desorbs repeatedly, its effective diffusivity is divided by a retardation factor

  R_d = 1 + (ρ_s/ε_p)·K_d

where K_d is the local adsorption partition coefficient. Retardation is a **kinetic** phenomenon: given enough time everything desorbs, so it changes the approach to equilibrium and not the equilibrium itself. That property is going to matter.

**Which molecules are retarded is now known, and it is not the obvious ones.** Chlorogenic acids are freely soluble and extract with kinetics comparable to caffeine — Fuller & Rao measured both, hot and cold, and found the same first-order behaviour and similar timescales [80]. But Blumberg, Frank & Hofmann, tracking Hofmann's identified bitter compounds through roasting and percolation, found that while the chlorogenic acids "extracted quickly from coffee grinds," the **4-vinylcatechol oligomers showed strong retention to the coffee grinds** [81]. Those oligomers are the hydrophobic phenolic species Hofmann's group had already characterized as harsh, lingering bitterants [82]. Jaganyi & Madlala saw the same signature in a different family: Mn²⁺ was the most hindered of their ions, which they attributed to "association ... with other coffee solubles" [79]; and Spiro & Selwood measured a nonzero partition coefficient for caffeine itself between grounds and water [13].

So the picture is: a geometric factor of ~10 for everyone, plus a species-specific binding retardation that is small for acids and caffeine and **large for exactly the hydrophobic oligomers that make an over-extracted cup taste harsh.**

**Three things this explains at once.**

1. **Why the "late" fraction is bitter and astringent** even though the responsible molecules are small enough to pass the wall pores freely. It is not solubility and not sequential release; it is retardation.
2. **Why temperature accelerates extraction more than viscosity alone predicts.** Spiro & Selwood found caffeine rate constants rising **eightfold from 25.8 to 84.1 °C** [13], an apparent activation energy near 32 kJ/mol against about 17 kJ/mol for free-water diffusion (Stokes–Einstein, D ∝ T/μ). The excess is consistent with diffusion through a hydrated polymer network and with binding that weakens as temperature rises (adsorption is exothermic). It is a modest excess, not a dramatic one — an earlier estimate of ~60 kJ/mol drawn from Liang's time-to-plateau was an over-reading, since plateau time in an unstirred beaker is not a rate constant (Chapter 12 §12.3d).
3. **Why temperature has no effect on the equilibrium.** Retardation slows the approach and leaves the endpoint alone — which is what Liang measured [1], and which a solubility-based story struggles to reproduce.

**The prediction that follows** (experiment E18): extract at two temperatures and track *caffeine* against *total TDS* over time. Caffeine, weakly bound, should follow something close to Stokes–Einstein; the harsh-bitter fraction, strongly bound, should show a steeper temperature dependence. If the two track each other, retardation is not doing the work claimed here.

---

## 2.6 The fracture ceiling

### The puzzle

Fact 3 contains something that looks impossible for a purely kinetic model. At *equilibrium* — 30 to 60 minutes, long past any plateau — immersion extraction still depends on grind size: ~19% at 1311 µm, ~23% at 579 µm [1]. If every intact cell eventually gave up its contents, an hour at 99 °C would erase any grind dependence. It does not.

### The resolution

Some fraction of what is inside an intact cell **cannot leave at all** on brewing timescales. Given the structure in §2.1 this is unsurprising: the escape route is a 20–50 nm wall pore, and a substantial part of coffee's soluble mass is high-molecular-weight material — melanoidin complexes, partially depolymerized arabinogalactan-proteins and galactomannans released from the walls themselves [68] — whose hydrodynamic radius approaches or exceeds that pore scale, or which remains chemically bound to the wall matrix. For those species, **only mechanical fracture of the cell liberates them.**

### The model and its fit

Let φ be the fraction of intact-cell solubles that is still able to diffuse out. Then

  E_eq = E_max · [ f_s(R) + (1 − f_s(R)) · φ ]

**[fitted]** Taking E_max = 0.30 and fitting to Liang's two grind endpoints:

| δ (fracture depth) | φ | Predicted E at 1311 µm | Predicted E at 579 µm | Observed at 579 µm |
|---|---|---|---|---|
| 35 µm (≈1 cell) | 0.57 | 19.0% | 21.2% | 23% |
| 50 µm | 0.54 | 19.0% | 22.1% | 23% |
| **70 µm (≈2 cells)** | **0.49** | **19.0%** | **23.3%** | **23%** |

**δ ≈ 60–70 µm and φ ≈ 0.5.** The fracture depth of about two cell layers is consistent with Barista Hustle's independent ~100 µm erosion-depth estimate [41], and the implication is stark: **about half the soluble material inside an intact coffee cell never comes out, at any ratio or temperature, on brewing timescales.**

![Figure 2.6 — the fracture ceiling fitted to equilibrium immersion data](/theory/fig/ch2_fig6_ceiling.png)

### What the ceiling predicts

Extrapolating the same fit:

| Median grind | Predicted equilibrium E |
|---|---|
| 1300 µm (coarse immersion) | 19% |
| 800 µm | 21% |
| 580 µm (cupping) | 23% |
| 400 µm | 25% |
| 300 µm (espresso-adjacent) | 27–28% |
| Pure fines | 30% |

Those numbers match where practice actually lands: cupping at 548 µm gave 23.9% in Liang's own cupping series [1]; Turkish-fine and espresso-fine brews approach the high twenties; the zero-bypass brewers that let people grind finer report mid-twenties EY [50][51].

It also resolves a puzzle Liang left explicitly open — why their cupping series (548 µm) gave a higher K and E than their beaker series (1160 µm). They considered degassing and slow post-roast chemistry as explanations [1]. On this model it is simply the grind.

### Roasting is a dial on the same ceiling

The fit above is for one roast. Across roasts, the pools move, through two documented mechanisms:

- **The door widens.** Schenker et al. found high-temperature roasts produce larger wall micropores than low-temperature roasts [67]. Larger pores raise D_eff and admit larger molecules.
- **The molecules shrink — the larger effect.** Nunes & Coimbra showed roasting depolymerizes and debranches galactomannans and arabinogalactans, that the degree of polymerization falls with roast degree, and that "the higher the degree of roast, the higher the amount of galactomannans present in the coffee brew" [75][76][77]. Polysaccharides insoluble in the green bean become extractable. Roasting does not only open the door; it cuts the furniture into pieces that fit through it.

So darker roasts should show both faster kinetics and a higher ceiling — which is what practice shows. But the dial also *destroys* material: chlorogenic-acid precursors degrade with roast temperature [81]. Roast moves mass between pools rather than simply adding to the extractable total, and φ should be read as φ(roast).

### Three consequences worth internalizing

1. **Body is a roast-and-grinder phenomenon, in that order.** Body-giving material is wall-matrix material [75]. Fracture exposes it; roast determines how much of it is soluble at brew conditions. For a light roast the roast term dominates — which is why light roasts stay thin no matter how fine you grind, an observation a grind-only account cannot produce. v3.2 said "body is a grinder phenomenon"; that was half the mechanism.
2. **Time alone cannot over-extract a coarse coffee.** At fixed grind and roast, extraction saturates at the ceiling. Pushing contact time past the point where the kinetic pool is exhausted does nothing further; it is grinding finer that exposes new wall surface and releases size-excluded material, and that new material is disproportionately the polymeric, astringent kind.
3. **"Over-extraction" needs re-defining.** It is not "too much time." It is "too many opened cells and too much retarded bitterant for the balance you want" — a grind, roast and uniformity statement.

## 2.7 Summary of the particle chapter

- A coffee particle is a foam of ~20–40 µm emptied cells behind thick walls perforated only by 20–50 nm pores [67][68] (Figure 2.1).
- Grinding fractures a shell about 60–70 µm deep, opening roughly half the cells of a 600 µm particle and *all* of a fine (Figure 2.2).
- The *lumen contents* of opened cells are free immediately (**fast pool**); small solutes in intact cells diffuse out through wall pores on a 1/R² timescale (**kinetic pool**); the **wall matrix** itself solubilizes slowly at a rate set by roast; and what remains is locked either by size (released by fracture) or by insolubility (released only by roast) [75][76].
- t₉₀ ranges from ~1 s for a 50 µm fine to ~7.5 min for a 1 mm boulder, so any real distribution brews many coffees at once (Figure 2.3). Narrowing the distribution matters more than moving its median.
- **Bi = k_c R / D_eff ≈ 20 stagnant and ≈ 82 in a flowing bed**, so 95–99% of the concentration drop is inside the particle: stirring cannot accelerate the kinetic pool (Figure 2.4).
- **But the fast pool has no internal barrier and is transport-limited.** In a pour-over bloom, once the brief first drip is over, the ~2 g/g of water the bed holds is immobilised — no advection, no convection, and diffusion over bed scales takes ~125 hours — so stirring the bloom is genuine mass transfer (Figure 2.5). The same logic, different geometry, applies to unstirred immersion, which reaches the *same* plateau far more slowly.
- The tenfold hindrance of intra-particle diffusion is geometric, not steric — measured at ~10 for K⁺ as well as caffeine [79] — and the Biot conclusion has been tested directly with rotating discs [78].
- Some small molecules are additionally **retarded by binding**: not the chlorogenic acids [80], but the hydrophobic 4-vinylcatechol oligomers that carry harsh bitterness [81][82]. Retardation explains the late-bitter fraction, the ~32 kJ/mol apparent activation energy [13], and the temperature-flat equilibrium [1] in one mechanism.
- Equilibrium extraction is capped by fracture at fixed roast (Figure 2.6), and roast moves the cap by widening pores [67] and depolymerizing the wall [75][76]. **The grinder sets the ceiling for a given roast; the roaster sets what the grinder can reach.**

What the particle model does *not* tell you is which particles the water actually visits, how evenly, or how much of the dissolved material makes it out of the brewer. Those are bed and geometry questions — Chapters 3, 4 and 5.
{% endraw %}

---

[← 1 · What a theory of pour-over must explain](/theory/01-what-a-theory-must-explain/) · [Contents](/theory/) · [3 · The bed →](/theory/03-the-bed/)
