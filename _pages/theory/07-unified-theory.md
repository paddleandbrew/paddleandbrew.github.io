---
title: "Chapter 7 — The unified theory"
permalink: /theory/07-unified-theory/
excerpt: "A Physical Theory of Pour-Over Extraction and Brewer Geometry, chapter 7."
toc: true
toc_sticky: true
author_profile: false
sidebar:
  nav: theory
---
{% raw %}
Chapters 2 through 6 built the pieces. This chapter assembles them into one statement, defines the six channels through which every brewing variable acts, extends the framework to all four flow regimes including pressure, and says precisely what a recipe does and does not specify. It ends with the theory's own failure conditions.

---

## 7.1 The statement

> **The cup is a mass-weighted mixture, over all particles, of what each particle has released — lumen contents of opened cells, small solutes diffused out of intact cells, and wall material solubilized at a roast-set rate — minus whatever is left behind in the retained liquor; delivered through a bed whose sink geometry decides which coffee gets washed and how much water never touches coffee, whose flow compacts and filters it, and through a paper that stops most colloids under gravity and few under pressure.**

Every clause is a chapter, and every clause names a mechanism that has been checked against a measurement:

| Clause | Chapter | Mechanism | Anchor |
|---|---|---|---|
| "lumen contents of opened cells" | 2 | fracture shell δ ≈ 70 µm; fast pool | Liang grind-dependence [1]; Barista Hustle erosion depth [41] |
| "small solutes diffused out of intact cells" | 2 | 1/R² kinetics, Bi ≫ 1, D/10, retardation | Spiro & Selwood [13]; Spiro & Page [78]; Jaganyi [79]; Blumberg [81] |
| "wall material solubilized at a roast-set rate" | 2 | wall-matrix pool; φ(roast) | Nunes & Coimbra [75][76][77] |
| "mass-weighted over all particles" | 2 | contact variance from the PSD | Frost basket-shape discrimination [49] |
| "minus the retained liquor" | 4 | 2.48 g/g; displacement washing | Liang [1]; Ogata–Banks solution |
| "sink geometry decides which coffee gets washed" | 5 | λ_w, β_b; parallel-column cone model | Gagné bypass [33]; taped-waves null [53]; Neo/Alpha reports [43–47] |
| "how much water never touches coffee" | 5 | Q_bypass ∝ P h² k_p,eff | Gagné filter flows [35] |
| "flow compacts and filters it" | 3 | 380 Pa drag; deep-bed filtration | Corrochano consolidation [12]; Ellero–Navarini migration [103] |
| "a paper that stops most colloids under gravity and few under pressure" | 4, 5 | paper vs bed resistance; espresso emulsion | Gagné [35]; Illy & Navarini [92] |

---

## 7.2 The six channels

Every variable a brewer can change acts through one or more of exactly six channels. This is the practical core of the theory: if you can name the channel you are pulling, you can predict the direction of the result, and you can name the measurement that would show it.

![Figure 7.1 — levers, channels, and what you taste](/theory/fig/ch7_fig1_channels.png)

### Channel A — Access (roast × fracture)

**What it sets.** The ceiling: how much soluble material is accessible at all. Two conditions must both hold for material to be extractable — it must be *soluble* at brew conditions, which roast sets by depolymerizing the wall polysaccharides [75][76], and it must be *exposed* to water, which the grinder sets through fracture depth and particle size (Chapter 2 §2.2, §2.6).

**Levers, in order.** Roast first; then burr geometry, alignment, RPM and grind setting.

**Signature.** Moves the *maximum* attainable EY and the balance between clean acidity and heavy body. Cannot be compensated by time, temperature or technique. For a light roast the roast term dominates, which is why light roasts stay thin at any grind.

**What you would measure.** Equilibrium immersion E at several grinds (E2) — the ceiling itself, and its shift with roast.

### Channel B — Contact (time × temperature)

**What it sets.** How completely the kinetic pool empties, hence mean EY, hence the sour-to-complete axis (Chapter 2 §2.3). Temperature enters here through D_eff and through binding retardation weakening when hot (Chapter 2 §2.5b); it does *not* change the endpoint [1][2].

**Levers.** Grind size (R²), total wet time, water temperature, and — indirectly — base openness when it puts the brewer into the flooded regime (Chapter 5 §5.4).

**Signature.** Moves you along the EY axis of the brewing control chart. This is the channel recipes are actually about.

**What you would measure.** EY, TDS. This is the one channel you are already measuring.

### Channel C — Uniformity (variance of contact across particles)

**What it sets.** Whether the cup is a clean mixture or a blend of over- and under-extracted material — the hollow cup.

**Levers.** PSD width; wetting completeness at the bloom (staggered wetting is the same defect as a wide PSD, Chapter 4 §4.4); **wall leakiness × head** (Chapter 5 §5.2), where head is set by the **pour number Π = pour rate / drain rate** (Chapter 4 §4.3b) — a variable no recipe states; bed shape; channeling seeded by **jet impact** (a gooseneck stream is ~800 Pa on a few mm² against a milli-pascal Shields threshold); bypass; wall cooling (Chapter 3 §3.6.4).

**An amplifier this theory does not model.** Every lever above *seeds* non-uniform flow. Lee, Smith & Arshad show that a seed can grow by itself: in a model with two parallel paths through the bed, the path that starts slightly more porous carries more water, loses soluble solid faster, and so becomes more porous still, until it is completely extracted while the other is not [105]. Their model gives "a decreasing extraction with decreasing grind size" below a critical grind — the turnover Cameron et al. measured in espresso [10] — from dissolution and flow alone, with no fines moving and no clogging. This document's account of what goes wrong at fine grinds runs through fines captured in the bed (Chapter 3 §3.4). The two explanations compete, and nothing here separates them. **[conjecture]** In a gravity bed the feedback may be weaker, since the driving pressure is some three orders of magnitude lower (Chapter 4 §4.6.2) and the bed is looser to begin with. But it has not been worked out for one, and it predicts something the levers above do not: the ring-versus-core difference in a sectioned spent bed (E5) should *widen* through the brew rather than hold steady.

**Signature.** Two brews at identical EY can differ here, and this is where the brewer's geometry does most of its work. High variance reads as "thin but bitter," "harsh but weak."

**What you would measure.** Ring-versus-core extraction from a sectioned spent bed (E5); spent-bed flatness; brew-to-brew EY variance.

### Channel D — Displacement (retained liquor)

**What it sets.** How much of the 2.48 g/g of retained liquor reaches the cup — up to 3.3 EY points (Chapter 4 §4.1).

**Levers.** Volume of late fresh water; settled versus churned pours (Pe); bypass fraction (bypassing water does no washing); brew ratio; hybrid-brewer drain geometry.

**Signature.** Moves cup EY without moving true extraction. The percolation/immersion difference, and why "percolation extracts more" is true of the cup and false of the grounds.

**What you would measure.** Retained-liquor recovery by a post-drain rinse (E1); oven-versus-refractometer discrepancy.

### Channel E — Colloids (fines, wall matter, oil)

**What it sets.** Clarity versus body, and the delivery of fines — with the wall-matrix material they carry — and, under pressure, emulsified oil, directly into the beverage.

**Levers.** Fines fraction, including fines *generated by wetting* [83]; agitation timing (Chapter 4 §4.2) and **stream character** — jet versus broken stream versus spray, which decides whether the pour resuspends fines at all (Chapter 4 §4.3b.2); bed depth via depth-filtration (Chapter 3 §3.4); column depth as a settling tank (Chapter 9 §9.8.4); paper thickness; driving pressure (Chapter 4 §4.6).

**Signature.** Turbidity. Perceived body and a particular dry astringency travel with this channel, and it is the one most likely to be confounded with EY in an uncontrolled comparison.

**This channel is why TDS and EY are not a sufficient statistic for the cup.** Two brews can match on beverage mass and TDS — hence on nominal EY — and still differ clearly, if one carries more colloid or stranded more of its dose out of the flow path (Chapter 9 §9.8.4b, and fact 16 in Chapter 1). Any comparison that matches only on EY is therefore incomplete; matching on **turbidity** as well is what makes a matched-EY result interpretable, and it is why the decisive experiments in Chapter 11 specify both.

**Passengers, or not.** This chapter treats colloidal and high-molecular-weight material as cargo: it adds turbidity, body and astringency, and otherwise travels with the liquor. The flavour chemistry literature says part of it is chemically active. Coffee melanoidins react with the odour-active thiols that carry much of the roasty aroma, and the reaction is a named cause of the aroma going stale in the cup [106]; later NMR work follows the binding of individual odorants to melanoidins directly [107]. Both are read here as titles and bibliographic records only, so the size of the effect in a filter brew is not something this chapter can state. If it is appreciable, a brew carrying more of this fraction differs in aroma and not only in texture, Channels D and E are coupled more tightly than §7.3 allows, and matching two brews on turbidity (E6) no longer isolates what it was meant to.

**What you would measure.** Turbidity; sieved fines by bed layer (E4); **stranded dry mass** scraped from the wall band and surface cap (E20) — the measurement that converts nominal EY into participating-dose EY.

### Channel F — Thermal (bloom and slurry temperature)

**What it sets.** The temperature at which Channels B and E operate. On the particle, D_eff; on the bed, viscosity and hence flow and contact time (Chapter 3 §3.6); at the transport scale, wetting erosion and degassing vigour (Chapter 4 §4.5).

**Levers.** Preheat mass, surface cover, pour volume per pulse, brewer heat capacity (Chapter 5 §5.9).

**Signature.** Worth ~18 °C cold and ~1 °C preheated. Its main importance is as a *confound*: it rides along silently with brewer material, pour size and pulse structure, and is almost never logged. Le ≈ 1500 means it never creates gradients inside a particle (Chapter 3 §3.6.2); Ra_D ≈ 1 means it never stirs the bed (§3.6.3).

**What you would measure.** Slurry temperature at 30 s and at end of brew — the two numbers most missing from the practitioner record.

---

## 7.3 The four regimes through the six channels

The channels are the same under every flow regime; what differs is which levers reach them and how hard.

| Channel | Immersion | Gravity percolation | Hybrid | Pressure (espresso) |
|---|---|---|---|---|
| **A Access** | roast × grind, as everywhere | same | same | same — but grind is forced fine (~250 µm) by contact time, so f_s ≈ 0.85–0.9 and the fast pool dominates |
| **B Contact** | chosen freely; stirring shortens the approach to the same plateau | set by grind (bed-limited flow) | steep chosen; drain set by grind | set by pump pressure and puck resistance; ~30 s |
| **C Uniformity** | best case: every particle sees the same liquid | set by λ_w × head, PSD, wetting | as immersion, then one gravity pass | set by puck prep (channeling under 9 bar is the dominant failure) |
| **D Displacement** | none: ~3.3 pts stay in the grounds | ~6 pore volumes; efficient | one pass; leaky walls at max head | ~2.4 volumes at Pe ≈ 80; sharp |
| **E Colloids** | fines to cup unless paper-drained; no depth filtration | bed filters itself; paper stops oil | fines dumped on paper at drain | oil emulsified, fines pass: 0.2–0.3% oil, ~5 g/L fragments [92] |
| **F Thermal** | vessel mass; long steeps cool | bloom preheat; cooling drives viscosity | vessel mass | machine-controlled; the one regime where it is actually held |

Three observations from the table:

- **Immersion is the cleanest test of Channels A and B**, because C, D and E are either absent or fixed. That is why the model's load-bearing experiments (E1–E3) are immersion experiments.
- **Gravity percolation is where brewer geometry lives.** C and D are set by λ_w, β_b and head; nothing in the other three regimes gives the vessel that much leverage.
- **Pressure brewing inverts B and amplifies E.** The pump, not the bed, sets the flow; and the output is defined by what passes the basket rather than by what the paper holds back. Espresso is not a different chemistry — it is the same particle under a different transport regime, with Channel E promoted from side effect to product.

---

## 7.4 What a recipe specifies

A recipe, conventionally, is a triplet — ratio, grind setting, total time — sometimes with a pour schedule.

| Channel | Does the recipe pin it? |
|---|---|
| A — Access | **Partly.** Grind *setting* is specified; roast is assumed; δ and PSD width depend on the grinder |
| B — Contact | **Yes.** This is what recipes are for |
| C — Uniformity | **No.** Head — which is set by pour rate relative to drain rate, not by grams — wall leakiness, wetting completeness and channeling are all unspecified |
| D — Displacement | **Partly.** Ratio is specified; the settled/churned character of late pours and the bypass fraction are not |
| E — Colloids | **No.** Fines fraction, wetting erosion and agitation timing are unspecified or loosely specified |
| F — Thermal | **No.** Water temperature is specified; preheat, mass and cover are not |

**A recipe pins one and a half channels out of six.** That is the precise content of "recipes under-specify a brew." The single most consequential omission is the pour rate: "add 135 g" is a family of brews indexed by Π, and in a leaky cone that family spans from no standing water to a 23 mm column (Chapter 4 §4.3b).

The refinement that keeps this honest: on the evidence in Chapter 1, Channel B dominates the sensory outcome — TDS and EY are what the UC Davis corpus repeatedly finds to organize the sensory space [4][6] — so a disciplined recipe executed consistently gets you most of the way. The unpinned channels matter because they are *why the same recipe gives different results in different hands and different brewers*, not because they are independently larger than EY.

---

## 7.5 The "sequential extraction" folklore, corrected

- **Early:** fast pool (lumen contents of opened cells) plus rapidly diffusing small polar solutes → sour *and* bitter (caffeine and CGAs are among the fastest extractors [80][81]), high TDS.
- **Middle:** kinetic pool completing → balance.
- **Late:** binding-retarded hydrophobic phenolic oligomers [81][82] and slowly solubilizing wall-matrix material → body, then harsh bitterness and astringency.

"Acids first" ✔. "Sugars second" ✘ — early, with the acids, and sub-threshold anyway [3]. "Bitters last" ½ — caffeine and CGAs are early; the *retarded* bitterants are late, and the mechanism is adsorption, not solubility.

---

## 7.6 The bed-state hypothesis, final form

The project began with: water added to a *settled* bed and passing through it is true percolation; water that *unsettles* the bed acts immersion-like; and *this*, not the recipe, is what matters.

The distinction is real. The mechanism is not the intuitive one, and it is now five mechanisms rather than three, in descending order of predicted size:

1. **Colloid transport (E).** Disturbance resuspends captured fines, which reach the paper and the cup — the stall, raised turbidity, colloid-borne astringency. Largest sensory effect; visible in the flow curve.
2. **Displacement (D).** Settled plug flow at Pe ≈ 30 washes pore liquor out efficiently; churning dilutes it. Up to ~2 EY points in low-ratio or short brews; ~0.5 in a normal 1:15 pour-over.
3. **Cake integrity (C, via Chapter 3 §3.5).** A flowing bed is a cake compacted by ~37× its own weight. Disturbing it breaks and re-forms the cake in a denser, less uniform configuration. Derived, with E19 as the test.
4. **Contact uniformity (C).** Channeling and bypass widen the per-particle contact-time distribution, compounding the width already present from the PSD.
5. **Thermal (F).** Churned columns lose heat faster.

And what bed state does **not** do: change which compounds are extracted. Chapter 2 §2.5 shows the bulk concentration is a 5–10% correction on the kinetic pool's driving force; the compound-selectivity version of this hypothesis is ruled out by Liang's ratio-flat equilibrium data and is bounded at **≤ ~1 EY point** [1].

> **Bed state and brewer geometry control what reaches the cup — fines, colloids, retained liquor — and how evenly the kinetic pool is emptied. They do not change which compounds are extracted. The largest lever on composition is roast, then the grinder; the largest lever on uniformity is the sink geometry; the largest lever on mean extraction is contact time and grind size.**

---

## 7.7 A worked example: the same recipe in four drippers

One coffee, one grind, 20 g, 1:15, 93 °C, three pulses, four brewers.

| | Neo (λ_w high) | Classic (λ_w mid) | Alpha (λ_w low) | April (λ_w ≈ 0, β_b high) |
|---|---|---|---|---|
| **C — uniformity** | Uniform azimuthally; edge-biased radially under head | Uneven azimuthally (12 channels); edge-biased under head | Near-uniform | Uniform at any head |
| **D — displacement** | Reduced (bypass water does no washing) | Reduced | Good | Best |
| **B — contact** | Shortest (edge path + bypass floor) | Short | Longer | Set by bed alone |
| **E — colloids** | Lower (short contact, fewer fines mobilized) | Mid | Mid | Lower (depth filtration) |
| **Predicted EY** | Lowest | Low-mid | Higher | Highest |
| **Predicted cup** | Clean, bright, less bitter, most repeatable | Variable; rewards technique | More body, higher extraction | Even, clean, high EY |
| **Reported** | ✔ [43][45][46] | ✔ | ✔ [47] | ✔ [63] |

All four differences run through EY, uniformity and colloid load. **None requires a chemical claim.** That is the theory's central testable commitment, and E13 is the test.

---

## 7.8 What would break this theory

1. **A significant triangle-test result at matched EY and matched turbidity** in E6 (settled vs churned), E13 (Neo vs classic vs Alpha), E17 (PFB-1 vs V60) or E20 (phase ratio). Any of these would show geometry or technique acting through something other than the six channels. **Both conditions are required**: the Chapter 9 §9.8 trial separated two cups at matched TDS and EY, but with turbidity and stranded dose visibly unmatched, which is Channel E behaving exactly as specified rather than a failure.
2. **Grind-independent equilibrium extraction in E2.** The fracture ceiling is the load-bearing explanation for Channel A; if immersion E does not rise with fineness at equilibrium on your beans, Chapter 2 §2.6 is wrong.
3. **φ independent of roast in E2.** The wall-matrix pool would then not be doing what Chapter 2 §2.2 claims.
4. **Several EY points of new material in the second wash (E3).** Would mean a large pool of material is held back by partition between grounds and liquor, which the model assumes is small.
5. **Bypass not scaling as h² in E15.** The whole of Chapter 5 §5.3 rests on that scaling.
6. **No radial extraction gradient in a leaky cone under head in E5.** Would falsify the parallel-column model and most of the geometry chapter.
7. **Caffeine and total-solubles rate constants with the same temperature dependence in E18.** Retardation would then not be doing the work claimed for the late-bitter fraction.
8. **Permeability independent of head in E19.** Compaction at drip pressures would be real but inconsequential, and §7.6's mechanism 3 would be demoted.

Items 1 and 6 are the ones I would bet against most confidently and would most want to be wrong about.
{% endraw %}

---

[← 6 · A brewer derived from the model: PFB-1](/theory/06-brewer-design/) · [Contents](/theory/) · [8 · The folklore audit →](/theory/08-folklore-scorecard/)
