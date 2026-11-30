---
title: "Chapter 12 — Model history and weaknesses"
permalink: /theory/12-model-history/
excerpt: "A Physical Theory of Pour-Over Extraction and Brewer Geometry, chapter 12."
toc: true
toc_sticky: true
author_profile: false
sidebar:
  nav: theory
---
{% raw %}
A theory's history of being wrong is part of its documentation. This chapter records what previous versions of this model claimed, what killed each claim, and what is still fragile enough to be next.

---

## 12.1 Superseded: the partition tail (v1 → v2)

### What was claimed

Version 1 proposed that some class of coffee compounds was governed not by diffusion kinetics but by **equilibrium partitioning** between the coffee matrix and water, with a partition ratio K such that the extracted fraction for a compound depended on the water contacted per gram, r, and on the number of fresh-water refresh stages N:

  Single immersion (1 stage): E = Kr/(1 + Kr)
  N drain-and-refresh stages: E = 1 − (1 + Kr/N)^(−N)
  Ideal percolation (N → ∞): E = 1 − e^(−Kr)

The story was attractive. It made **stage count N the hidden variable** behind the settled-versus-churned distinction; it explained the immersion extraction ceiling as a partition equilibrium; it gave percolation a compound-*selectivity* advantage over immersion for compounds with Kr ≈ 1; and it mapped cleanly onto the plug-flow-reactor versus stirred-tank framing that Moroney and Cameron both use.

### What killed it

Liang, Chan and Ristenpart's 99 equilibrium immersion brews [1], on three counts:

| Prediction of the partition model | Observed |
|---|---|
| E should rise with brew ratio (a Kr ≈ 1 class goes from 75% extracted at 1:3 to 96% at 1:25 — a 28% relative change) | **E flat at 20.7 ± 1.1% across 1:3 to 1:25** |
| A partition equilibrium should be temperature-dependent | **K flat from 80 to 99 °C** |
| A partition equilibrium should be grind-independent at equilibrium | **E rises 19% → 23% as grind goes 1311 → 579 µm** |

Three strikes. The third is the one that pointed to the replacement: the grind dependence at equilibrium is the signature of **fracture**, not of solubility.

### What the bound is now

The ratio-flatness sets a quantitative ceiling on any such compound class. A Kr ≈ 1 class would have moved total extraction by several points across that ratio range; the observed movement was under one point. So **any partition-limited class is ≤ ~4% of bean mass, i.e. ≤ ~1 EY point** — probably less.

That bound is itself a useful result, because it settles a live practitioner question. Gagné's dimensionless simulation of percolation-versus-immersion selectivity across thirty compounds [32] shows the *direction* of a selectivity effect correctly; the data say its magnitude is small. Gagné himself estimated the effect explains "much less than 50%" of the taste difference between the methods and suspected colloids and fines for the rest. The model in this document now agrees, and locates the remainder in retained-liquor displacement (Chapter 4 §4.1) and colloid transport.

### What replaced it

- **The fracture ceiling** (Chapter 2 §2.6) explains the grind dependence and the ceiling.
- **Retained-liquor displacement** (Chapter 4 §4.1) explains the percolation/immersion cup gap.

Both are more testable than the thing they replaced: E2 and E1 respectively, each an afternoon's work. The old model's key quantity, K, was not measurable at home at all.

---

## 12.2 Corrected: bed permeability (v2 → v3)

### The error

Version 2 stated that gravity pour-over beds have permeability k ≈ 10⁻¹⁴–10⁻¹³ m², and said this "matched Corrochano's measurements" [12].

Two things were wrong. The back-calculation contained an arithmetic slip of three orders of magnitude (ρg × L was evaluated as 5.76 × 10⁵ instead of 576). And the attribution was wrong in kind: Corrochano's 2.6 × 10⁻¹⁴ to 3.4 × 10⁻¹³ m² and Navarini's 0.7–4 × 10⁻¹³ m² are measured on **compressed** roast-and-ground beds, relevant to espresso. A tamped puck and a loose gravity bed are not the same porous medium.

### The correction

Correct value, back-calculated from a real pour-over (Chapter 3 §3.1): **k ≈ 1–2 × 10⁻¹¹ m²**, about 100× more permeable than an espresso puck. Which is precisely why one is brewed by gravity and the other needs nine bars.

### The knock-on

Version 2 used the erroneous value to claim Kozeny–Carman "misses by a factor of 1000," and built an argument that coffee beds are radically non-KC objects gated by fines in pore throats. **That claim is withdrawn.** With the fines-corrected Sauter mean, KC over-predicts by about 5× (Chapter 3 §3.2) — an entirely ordinary discrepancy for a spherical-particle correlation applied to angular, swelling plant tissue with a paper in series.

The throat-gating idea survives on different evidence: the *time dependence* of clogging, which a static KC calculation cannot produce at all, and which deep-bed filtration theory handles properly (Chapter 3 §3.4). But it is a factor-of-5 effect, not a factor-of-1000 one, and the rhetoric in v2 was accordingly overheated.

### What did not change

Every conclusion that depended on ratios rather than on the absolute value of k: transit times (10–60 s), the Péclet number, the flux ratios in the cone model, and the bed-versus-paper resistance comparison. This is worth noting as a structural point — a model built on dimensionless groups is robust to exactly this kind of error, which is an argument for building models that way.

---

## 12.3 Corrected: agitation (v2 → v3)

### The overstatement

Version 2 said flatly: "agitation is not a mass-transfer lever."

### The objection

Take two cups with the same sugar, add water gently to one and stir the other. The stirred one dissolves faster. This is uncontroversial, and it is mass transfer.

### The resolution

The Biot argument (Chapter 2 §2.4) is correct but has a limited domain. Bi ≈ 20–100 applies to solutes that must diffuse out of an **intact cell** — the kinetic pool. For those, external film resistance is one to two orders of magnitude smaller than internal resistance, and stirring genuinely does nothing.

But roughly **half the solubles at a 600 µm grind are in fractured cells** and are already at the surface (Chapter 2 §2.2). For that fast pool there is no internal resistance, only the film and local saturation — which is exactly the sugar cup. And the conditions where local saturation bites are precisely the bloom (interstitial water at ~0.7 mL/g, first drips at 8–10% TDS, dense liquid sinking rather than mixing) and the unstirred immersion (grounds sitting in the most concentrated liquid, which is why unstirred immersions take 20–45 minutes to plateau [1]).

### The corrected statement

**Agitation is a mass-transfer lever for the fast pool and for stagnant liquid; not for the kinetic pool; and never for the ceiling.** In a percolating bed, flow already provides Sh ≈ 9 against Sh = 2 stagnant, so a spoon adds little; in a stagnant bloom it adds a lot. Combined with the fines cost of late agitation, the practical rule sharpens rather than reverses: **stir the bloom, never a flowing bed.**

This correction also changed a folklore verdict (Chapter 8: "stir the bloom" moved from *wetting benefit* to *supported mass transfer*) and added a sub-experiment to E9 — stirred versus unstirred immersion sampled over time, which should show a faster approach to the **same** plateau.

---

## 12.3b Corrected: the bloom water inventory (v3.1 → v3.2)

### The error

Chapter 2 §2.4 stated that "a settled bed holds only about 0.7 mL of interstitial water per gram of coffee," and in the same breath referred to "first drips from a bloom" running 8–10% TDS.

Two problems. First, **0.7 mL/g is the intra-particle share only** — the water absorbed into the particles' own pore space. The measured total holdup is **2.5 g/g** [1], of which roughly 1.8 mL/g sits in the inter-particle voids. Quoting the smaller number as the whole inventory understated the bed's water content by more than threefold and sat inconsistently beside §2.5's own statement that a bloom is "an immersion at ratio ~2.5."

Second, at a conventional 2.5× bloom **nothing drips at all**, because the bloom water exactly matches retention. The 8–10% figure applies to a bloom that exceeds retention (3× or more) or to the first liquid displaced out at the start of the second pour.

### The correction

Chapter 2 §2.4.5 now gives the full inventory as a table and a figure, and states explicitly that the subsection describes **a percolation brewer during its no-flow phase**, with immersion treated separately in §2.4.6.

### The knock-on, which improved the argument

Getting the inventory right strengthened rather than weakened the case for stirring the bloom. Because *all* of the bloom water is immobilised — no free liquid, no advection, and a packed bed that suppresses the density-driven convection an open cup would have — the only transport available is molecular diffusion over centimetre distances, a ~125-hour timescale. **The bloom is therefore a worse case for stagnation than the unstirred sugar cup it is being compared to, not a comparable one.** The v3.1 text asserted the conclusion; it now has a mechanism.

---

## 12.3c Expanded: the Biot derivation (v3.1 → v3.2)

Not a correction but a documented inadequacy. The v3.1 treatment compressed the Sherwood correlation, the Reynolds and Schmidt numbers and the conductance comparison into three lines, presenting Bi ≈ 20–100 as a result rather than as something a reader could check or dispute.

§2.4.2–2.4.4 now derive it in five explicit steps with every input tabulated and its source given, define the Biot number as a ratio of conductances with units carried through, and add Figure 2.4 showing where the concentration drop physically occurs at Bi = 0.05, 1 and 50. The numbers did not change (Bi ≈ 20 stagnant, ≈ 82 flowing); their status did.

---

## 12.3d Corrected: the particle is a dissolving sponge, not a fence around juice (v3.2 → v3.3)

### What was claimed

v3.2 modelled the coffee cell as *contents behind a passive barrier*: a fast pool (fractured cells, "everything in bean proportion"), a kinetic pool (small solutes diffusing out through wall pores), and a single locked pool (whatever could not pass), with the grinder alone setting the ceiling and body described as "a grinder phenomenon."

### What was wrong, and what showed it

Four things, each caught by checking against the polysaccharide and kinetics literature rather than by new reasoning:

1. **The wall is itself the reservoir of body-giving material.** Nunes & Coimbra's series on the high-molecular-weight fraction of brews [75][76][77] shows the galactomannans and arabinogalactans in a cup are the cell walls, that melanoidins are covalently bound to them, and that their extractability is set by roast-driven depolymerization. Treating the wall as inert geometry put the interesting slow material in the wrong place.

2. **The locked pool has two keys.** Size-excluded soluble material is released by fracture; insoluble wall material is released only by roast. A single φ conflates them and cannot describe two roasts of the same coffee.

3. **The fast pool is the lumen contents of opened cells**, not "everything the cell held in bean proportion" — the wall-bound polymers of a fractured cell are exposed, not released.

4. **Retardation was assigned to the wrong molecules.** In discussion I attributed the late-bitter fraction to binding of chlorogenic acids. Fuller & Rao's kinetics show CGAs extract as fast as caffeine [80]; Blumberg, Frank & Hofmann show it is the **4-vinylcatechol oligomers** that are strongly retained by the grounds [81], and those are Hofmann's characterized harsh bitterants [82]. The mechanism was right; the example was wrong, and the corrected example is better because it names the molecules people are actually tasting.

### What was over-read

Working from Liang's plateau times (60 min at 80 °C, 20 min at 99 °C) I inferred an apparent activation energy near 60 kJ/mol and called it a large anomaly beyond viscosity. Plateau time in an unstirred beaker is not a rate constant — natural convection scales with ΔT. The clean measurement is Spiro & Selwood's stirred sieved fractions: rate rising 8× from 25.8 to 84.1 °C, **Ea ≈ 32 kJ/mol** against ~17 for Stokes–Einstein [13]. A real excess, modest, consistent with gel-matrix diffusion plus temperature-weakened binding. The 60 kJ/mol figure that exists in the literature is for whole bean halves at 30–60 °C, a swelling-dominated system, and does not apply. That inference never reached the report and is recorded here so it does not.

### What was confirmed, and is now cited rather than estimated

- **Bi ≫ 1** — Spiro & Page's rotating-disc experiment: rate independent of rotation speed [78]. The Sherwood estimate in §2.4.3 now explains *why*; the discs are the evidence.
- **D_eff ≈ D/10, and the hindrance is geometric** — Jaganyi & Madlala's hindrance factors of ~10 for caffeine and for K⁺ alike [79]. A 0.1 nm ion cannot be sieved by a 20 nm pore.
- **Roasting is a dial**, through two documented mechanisms: pore widening at high roast temperature [67] and wall depolymerization [75][76].

### What changed in the report

Chapter 2: §2.1 gains the wall-as-reservoir paragraph; §2.2's table goes from four pools to six; §2.4.4 cites the direct tests; §2.5b (retardation) is new; §2.6 gains "Roasting is a dial" and rewrites the three consequences. Chapter 1: facts 1, 1b, 1c. Chapter 7: Channel A renamed from "Fracture" to "Access (roast × fracture)"; §7.1 folklore correction rewritten. Chapter 8: three new rows, two revised. Chapter 10: body lever reordered, roast first. Chapter 11: E2 now runs at two roasts; E18 added. Chapter 13: [75]–[82].

### What did not change

Everything about small polar solutes — acids, caffeine, sugars: sphere, shell, D/10, 1/R², Bi ≫ 1, the t₉₀ table, the hollow-cup argument, the bloom-as-immobilised-immersion argument. All of that is now experimentally anchored rather than estimated, and stands exactly as written.

---

## 12.3e Corrected and expanded: the bed chapter (v3.3 → v3.4)

### Corrected — "a packed bed suppresses convection"

Chapter 2 §2.4.5 asserted flatly that a bloom has no natural convection "because the pore network of a packed bed suppresses the density-driven circulation that would occur in an open cup." Running the Rayleigh–Darcy numbers shows that is not quite right. **Thermal** convection is firmly off: Ra_D ≈ 1.1 against a critical 4π² ≈ 39.5, a factor of 36 below onset. But **solutal** buoyancy — a 6% brew is ~20 kg/m³ denser than water, and solutal diffusivity is 75× smaller than thermal — gives Ra_D ≈ 142 in a saturated bed, comfortably *above* onset, and ≈ 28 in a gas-filled blooming bed, right at it.

So fingering is marginally possible. The conclusion survives on a better argument: the velocity available to buoyancy is v = kΔρg/μ ≈ **9.5 µm/s**, which carries liquor 0.4 mm in a 40-second bloom against the 1–3 mm/s of a pour — a factor of about 200. Buoyancy-driven transport in a coffee bed is real and negligible, which is a sharper claim than "suppressed" and happens to be defensible.

### Added — three sections the bed chapter was missing

v3.3's Chapter 3 had no diagrams, no treatment of temperature at the bed scale, and no account of what the three flow regimes do to the bed as a structure. All three are now present, and two produced results larger than expected:

- **§3.5, compaction.** Viscous drag transmits ρg(h+L) ≈ 380 Pa to the particle skeleton, against a submerged bed weight of ~10 Pa — a factor of 37. The bed is a cake built by flow. This gives permeability decay a second mechanism alongside fines deposition, makes head self-limiting, and supplies an independent reason not to stir a flowing bed. It had been absent from every version.
- **§3.6, temperature.** On the bed, temperature acts almost entirely through viscosity (16% per 15 °C). Le ≈ 1500 means a particle equilibrates thermally in 0.75 s against 162 s of mass transfer, so intra-particle temperature gradients never exist and Chapter 2's D_eff(T) needs no correction. Wall cooling opposes a leaky cone's edge bias by ~12%.
- **§3.7, flow regimes.** Immersion, percolation and hybrid described as three mechanical states rather than three chemistries. The hybrid discontinuity — all suspended fines reaching the paper at once, stress jumping 10 → 380 Pa, one displacement pass, maximum bypass for the whole drain — is new and is what E16 tests.

Six figures added (3.1–3.6). Chapter 3 went from ~2,600 to ~5,300 words.

---

## 12.3f Verified and corrected: the bed chapter against the literature (v3.4 → v3.5)

A check of every new proposition in Chapter 3 against published work.

**Confirmed and now cited.** Compaction by flow is observed in coffee (Corrochano's beds consolidated on application of flow [12]) and is the basis of a 2025 poroelastic espresso model [85]; the stress balance is standard cake-filtration theory. Fines migration in the flow direction is an input to Ellero & Navarini's model [53] and post-extraction micro-CT shows the inlet end of a bed ends up denser [84]. Hybrid brewers stalling 30–45 s into the drain, attributed to suspended fines reaching the paper, is a repeated practitioner observation across grinders [87][88]. Measured roasted-coffee thermal properties [89] confirm the Lewis-number conclusion.

**Corrected — swelling and temperature.** §3.6.5 claimed a hotter brew swells faster. Hargarten et al. measured swelling at 25 and 80 °C and found the rate essentially temperature-independent (60–80% of final diameter in 30 s at both) and the degree (~15% diameter) independent of roast and size [83]. Withdrawn.

**Added — wetting erosion.** What Hargarten found to be temperature-dependent is erosion: wetting increases the fine fraction, and more so when hot. Hot water does not swell the bed faster; it *generates fines during the bloom*. A fines source the model had not contained, now in §3.6.5 with a test attached to E4.

**Added — falling head.** The decelerating flow curve has four causes, not three; the trivial one (u ∝ h + L, and h falls as the column drains) had been left off. Diagnostics should normalize by instantaneous head before attributing decay to the bed.

**Caveated — compaction at drip pressures.** The measured pressure-dependence of permeability in espresso is partly inertial (Forchheimer), which does not apply at drip Reynolds numbers, and no one has measured consolidation at 380 Pa. The 37× stress ratio stands as a derivation; its practical consequences are demoted to "predicted" pending E19, which was added.

---

## 12.3g Expanded: transport, the four regimes, and the consolidated theory (v3.5 → v3.6)

Chapter 4 was rewritten to the standard of Chapters 2 and 3: every number now has a stated input and source; the displacement result is derived from the Ogata–Banks solution rather than quoted; settling velocities carry the Schiller–Naumann correction; the CO₂ inventory is computed from Wang & Lim's figures through the ideal-gas law and Henry's law; and seven figures were added. Two things are genuinely new rather than expanded:

**Pressure brewing as a fourth regime.** Espresso and AeroPress had been absent. They are now placed by driving pressure and contact time (Ch. 4 §4.6), with the claim that they are *the same particle under different transport*: Bi ≫ 1, D/R², the fracture ceiling and retardation are unchanged, while compaction dominates (k → 10⁻¹⁴–10⁻¹³ m² [12], Forchheimer inertia [84], poroelastic regulation [85]), oil emulsifies and fines pass (0.2–0.3% oil, ~5 g/L fragments [92]), and contact collapses to ~30 s, which is why the grind must be ~250 µm. The AeroPress is a forced-drain hybrid at 0.25–0.5 bar [91]. Ten pressure-brewing folklore rows were added to Chapter 8, and a pressure protocol to Chapter 10.

**Temperature at the transport scale** (Ch. 4 §4.5): the settling/advection split, displacement per pore volume and the fines' fate are all temperature-independent; only wetting erosion [83] is hot-specific. Temperature sets how fast things move, not what moves where.

**The theory consolidated** (Ch. 7): one master statement with each clause anchored to a measurement; six channels each with a "what you would measure" line; a channels × regimes table covering immersion, gravity percolation, hybrid and pressure; the bed-state hypothesis restated with five mechanisms (cake integrity from Ch. 3 §3.5 added); and eight explicit failure conditions.

---

## 12.3h Added: a negative case study (v3.6 → v3.7)

Chapter 9 gained Part B: a phase-ratio acidity recipe assessed and **rejected**. It is recorded here because a framework that only ever confirms popular practice is not doing work.

The recipe claims that redistributing water between bloom, middle and last phases dials acidity, because cone drippers "have different extraction phases." The phases are real [3], but every fraction lands in the same cup, so the fraction structure cancels in the sum; the claim requires a selectivity mechanism that operates at fixed EY, and that is exactly what Liang's ratio-flat equilibrium data bounds at ≤ 1 EY point [1]. Working through the five mechanisms that *can* act — concentration dwell, displacement volume, bypass timing, thermal, contact time — nets to about +0.5 EY points for the back-loaded schedule, which by Frost's map [4] reads as *less* sour, the opposite of the claim.

Two incidental findings from the check are worth keeping: the recipe's 40 mL bloom is a true bloom at 15 g (2.7:1, below the 2.48 g/g retention limit) but a pour at 10 g (4:1, a third of it drains), so the method does not scale as written; and its cone-versus-flat framing is right for the wrong reason — a pour schedule is a head profile, and only a leaky wall is head-sensitive (Ch. 5 §5.2).

Contrast with Part A: **4:6's dial survives** because its mechanism (time-limited regime, so wetting, temperature and contact time all move EY) is available; only its explanation is wrong. **The phase-ratio dial does not survive** because it is stated at fixed EY and claims an effect independent of it. The general test now stated at the end of Chapter 9: ask whether a technique changes *how much* is extracted or claims to change *what* is extracted. E20 added to Chapter 11; two rows to Chapter 8.

---

## 12.3i Falsified by a reader trial: the phase-ratio prediction (v3.7 → v3.8)

**The first prediction in this document to be tested and to fail.** Worth recording in full, because it is also the first time the framework was corrected by an experiment rather than by a literature check.

### What was predicted

v3.7 §9.8.4 analysed a phase-ratio acidity recipe (subtle 40–180–225 vs intense 40–90–225 at 15 g) through five mechanisms — concentration dwell, displacement volume, bypass timing, thermal, contact time — and netted **+0.5 EY points for the back-loaded recipe**, concluding it would be *less* sour, the opposite of the claim, and that the two cups would be hard to tell apart.

### What the trial found

A reader brewed both. The back-loaded recipe drew down **slower**, left visibly **more fines on the bed surface and stranded on the filter walls** (a thicker layer), and tasted **more astringent and bitter**; the front-loaded recipe was rounder. Both cups measured **1.51% TDS** — identical beverage mass, identical nominal EY of 18.9%.

### What was wrong

The analysis treated a pour schedule as a sequence of water *volumes*. It is also a sequence of **column depths**, and the final phase's volume is a head specification. For a 15 g bed in a V60-02 the final column is 12.5 mm for the front-loaded recipe and 28.6 mm for the back-loaded one, which means 622 vs 777 Pa of compaction, a 5.2× bypass driving force, a wetted wall band of 25 vs 57 mm, and a fines settling time through the column of ~50 vs ~114 s. Every one of the reader's observations follows from that table, and none of it was in the original five mechanisms. The bypass-timing term was also scored backwards: it favoured the front-loaded recipe on the grounds of clean paper early, missing that stranding happens at the *end*, when the level falls with nothing following to wash behind it.

### What the result does not mean

It is **not** failure condition 1, which requires discrimination at matched EY **and** matched turbidity. Turbidity was visibly unmatched. This is Channel E doing what Chapter 7 says it does.

### What it does mean — a result worth keeping

**TDS and EY are not a sufficient statistic for the cup.** Two brews identical in beverage mass and TDS were easily separated. Stranded coffee explains it arithmetically: 0.5–1.5 g out of the flow path raises EY on the *participating* dose by 0.7–2 points at fixed cup TDS. Added as fact 16 in Chapter 1, as a qualification on Channel E in Chapter 7 §7.2, and as a tightening of failure condition 1 (both conditions required, not either).

### What changed

Chapter 9 §9.8.4 rewritten with the column-depth mechanism, the participating-dose arithmetic and Figure 9.3; §9.8.5 gains the flat-bed convergence prediction; §9.8.7 rebuilt as an E20 that measures **filtered** TDS, **stranded dry mass** and turbidity; §9.8.8 gains a third lesson — pour schedules are geometry instructions wearing chemistry clothes. E20 promoted to third in the run order. Three rows corrected or added in Chapter 8, two entries in Chapter 10.

### One caveat carried forward

The trial's samples were **not syringe-filtered**. Colloids inflate a refractometer reading by up to 0.38% [36], and the back-loaded cup carried more of them. The equal-TDS finding is therefore provisional: the back-loaded cup's *dissolved* TDS may be lower, which would mean it extracted less and the astringency is almost entirely colloidal — a cleaner version of the same story. E20 settles it.

---

## 12.3j Added: water delivery as two knobs (v3.8 → v3.9)

A reader pointed out that every recipe — and every version of this document — treats a pour as a mass, when it is a mass *at a rate through a stream*. Both omitted variables turn out to be first-order in a leaky cone.

**Pour rate sets head.** The bucket equation A·dh/dt = Q_in − Q_out(h) says head accumulates only while the pour outruns the drain. Defining Π = Q_in/Q_drain: at Π < 1 no head forms; at Π ≫ 3 the pour is a dump. For Chapter 9's 135 mL final pour into a bed draining 1.8 mL/s, peak head is 0 mm at 1.5 g/s, 3 mm at 2, 11 mm at 3, 20 mm at 6, 23 mm at 10 — against the 28.6 mm the trial analysis assumed. Bypass exposure ∫h²dt changes thirtyfold between 2 and 6 g/s. **Chapter 9 §9.8's entire mechanism table is conditional on Π**, and at 2 g/s the back-loaded recipe builds *less* head than the front-loaded one. Recorded as §9.8.4a.

**Stream character sets disturbance.** A gooseneck stream from 8 cm arrives at ~1.3 m/s with ~800 Pa of stagnation pressure on a few mm², four orders of magnitude above the Shields threshold for any coffee particle; a spray delivers ~2 Pa distributed and, per Zhao et al.'s cratering work, does not crater a saturated bed [96]. A smooth stream decays as ~6d/z under water and is *not* braked by a standing column — Gagné's "dig a hollow with a laminar flow" [94] — while a rough, bubble-entraining stream is. So the column buffer that PFB-1 and Pulsar users rely on works only with a broken stream or a screen.

**What this does to the theory.** Nothing is added to the six channels; two levers are added and named — Π and impact pressure — acting on C, D and E. The main practical consequence: a recipe that does not state g/s does not specify its head, and head is the cone's whole vulnerability. In immersion neither knob reaches the bed; in a hybrid, the disturbance knob is waiting for the valve. Chapter 4 §4.3b (new, three figures); Chapter 7 levers; Chapter 8 four rows; Chapter 10 protocols now state rates; E21 added.

**Placement, added as the third knob (§4.3b.5).** It collapses to one statement: placement decides where water goes only while no column stands — during the bloom, where it is the wetting map — and otherwise only where the jet lands and whether it wets the paper directly. A spiral is a manual spray (~400× less dwell per point). Centre versus spiral is a trade between bypass and crater depth that stream character, not placement, resolves.

**Sources that were always available.** Gagné's *The Physics of Kettle Streams* [94] contains the breakup-length measurements, the plunging-jet literature (Qu 2011, Baylar 2016) and the laminar-hollow observation; this document had cited his other posts and missed it.

---

## 12.3k Corrected: the bloom is not a sponge filling up (v3.9 → v3.10)

### What was claimed

§12.3b above, Chapter 2 §2.4.5 and Chapter 4 §4.1 held that a drained bed's 2.5 g/g divides into 0.7 mL/g inside the particles and 1.8 mL/g between them, and that "at a conventional 2.5× bloom nothing drips at all, because the bloom water exactly matches retention." The brew simulator was built to match: it passed nothing until the poured water reached about 2.2 times the dose.

### What killed it

A reader's observation, again: on a real pour-over, liquid appears in the cup well before the pour reaches 2.5×. The first attempt at a repair gave the particles a finite soak time and let a dry bed conduct at a chosen saturation. That reproduced an early drip, and the same reader objected that absorption should not be a function of time at all, but of how fast water can get into the particles and across the bed. A literature review was commissioned to settle it, and it sided with the reader on every count that could be checked.

### What was wrong

1. **The split was backwards.** Roasted particles are 50–65% pore [97] and hold 1.3–1.7 mL/g after vacuum filtration and blotting [97]. Most of the retained liquor is *inside* the particles. The 0.7 figure has no source this document can now identify.
2. **Retention is not a threshold for flow.** The amount a bed holds after draining and the amount that must be poured before it drips are different quantities. The first is a capacity; the second is how much storage a wetting front fills on its way to the paper, which is less.
3. **The soak clock was unsupported.** Capillary filling of a filter-grind particle is sub-second [97]; the first drip is timed by supply, bed conductance and front-swept storage. A slow tail of uptake exists [97][98][99] but concerns a minority of the water and does not time the drip.
4. **The simulator's constants contradicted each other.** A bulk density of 400 kg/m³ with a porosity of 0.50 leaves 0.54 mL/g of pore space inside the particles, into which 0.9 g/g was said to be absorbed; and together they retained 1.46 g/g against 2.48 measured. 400 kg/m³ is a tamped-bed figure; loose grounds measure 266–300 [97].

### What changed

Chapter 4 §4.1b is new and states the wetting picture with its evidence. The inventory table in Chapter 2 §2.4.5 and Figure 2.5 are corrected. The "nothing drips" statements in Chapters 2, 4, 8 and 9 are revised. E22 is added and placed third in the run order. The simulator's wetting was rebuilt to the same picture (solver 0.3.0): Darcy-limited infiltration, a front, two-part particle uptake, and constants that agree with each other.

### What did not change

The argument for stirring the bloom. After the brief first drip the bed's ~2 g/g is immobilised exactly as §2.4.5 describes, and diffusion over bed scales is as hopeless as before. The retained-liquor accounting of §4.1 depends on the total, 2.48 g/g, which is measured and unchanged.

### One caveat carried forward

Almost nothing in §4.1b has been measured in a gravity-fed brewer. The capillary fringe, the trapped-gas fraction, the permeability of an unpressurised bed and the share of the cross-section a front sweeps are all estimates or analogies. This correction replaces a claim that was wrong with one that is consistent with what is known, which is not the same as confirmed.

---

## 12.4 Added in v3: sink geometry

Not a correction but an addition, recorded here because it changes the shape of the theory. Chapters 5 and 6 introduce:

- The **two-parameter taxonomy** (wall leakiness λ_w, base openness β_b).
- The **parallel-column cone model**, giving uniform flux for a sealed wall at any head versus strongly edge-biased flux for a leaky wall under head.
- The **bypass law** Q ∝ P h² k_p,eff / sin θ, which reconciles two published observations that appeared to contradict each other.
- The **base-restriction regime**, which explains the Kalita's consistency and its stalls with one mechanism.
- The **thermal mixing calculation**, which puts the material debate at 18 °C cold and 1 °C preheated.
- **PFB-1**, a design derived from the above, which converges on brewers that already exist.

The theory went from four channels to six as a result (Chapter 7).

---

## 12.5 What is still weakest

In rough order of how likely each is to be the next thing corrected.

**The wetting constants.** Chapter 4 §4.1b rests on a trapped-gas fraction borrowed from sand, a front suction estimated from grain size, a guessed share of the cross-section swept by the first front, and an empirical rate for the slow part of particle uptake. None has been measured in a pour-over bed, and the section it replaces was wrong twice. E22 would pin the first three in an afternoon.

**The fines-coating factor (5%).** Used in Chapter 5 §5.3 to reconcile Gagné's bypass arithmetic with the taped-waves null. It is chosen to bracket two observations, not measured. **[conjecture]** E15 measures it directly, and it is the single most valuable missing number in the geometry chapter.

**δ and φ.** A two-parameter fit to two endpoints of a supplementary figure with limited replication [1]. If δ is closer to 35 µm than 70, body is less grind-dominated than Chapter 2 claims. E2 is the test.

**D_eff.** Uncertain by an order of magnitude across published fits (10⁻¹¹ to 10⁻⁹ m²/s). The t₉₀ table could shift by 3× either way, which would change how coarse "too coarse" is. E7's fraction-TDS decay slope fits it directly.

**The parallel-column cone model.** It ignores lateral redistribution within the bed and streamline convergence near the apex. It gets flux per unit surface right, which is what matters for which coffee gets washed, but the velocity field is approximate. A 2-D Darcy solve with a Robin wall boundary would refine Figures 1 and 2 without changing their message. E5 tests the prediction directly.

**k_p ≈ 10⁻¹² m².** Inferred from one water-only dataset [35], and that dataset's own author notes his measured flows did not track his pore-based predictions — because wall adhesion dominates. So k_p is really a brewer-plus-paper quantity, which is awkward for a term meant to describe paper alone.

**The thermal participation fraction (f ≈ 0.6).** An estimate from thermal penetration depth. The *ranking* of brewer materials is robust; the absolute bloom temperatures in Chapter 5 §5.9 are ±5 °C.

**The split of the locked pool, and φ(roast).** The identity of the body-giving material is now cited rather than inferred [75][76][77], but the partition between the size-excluded (fracture-released) and insoluble (roast-released) sub-pools is not measured for any coffee; E2 at two roasts is the test. **The wall-matrix solubilization rate** — the third release mechanism — has no kinetic model here at all; it is asserted to be slow and roast-dependent, which is what the polysaccharide literature implies, but nobody has fitted it.

**Colloids treated as passengers.** If colloids actively carry adsorbed flavour compounds rather than merely contributing turbidity and mouthfeel, then Channels D and E couple more tightly than Chapter 7 implies, and E6's turbidity-matching becomes harder to interpret.

**The Frost basket reinterpretation.** Chapter 5 §5.11 explains the measured flat-versus-cone TDS difference [48] as a **wetting-coverage** effect — a spray head fully wets a funnel but incompletely wets a wide flat basket's perimeter. That is **[conjecture]**; the study did not report wetting data, and I have no access to it.

**Brewer placements in Figure 8.** Qualitative. The Neo and Alpha positions rest on manufacturer descriptions and early reviews [43][45][46][47], not on measurements. E13 would replace them with data.

**PFB-1 is a design argument, not a device.** P5 (settled bed under the screen) is engineering judgement supported by user reports [50], and the whole thing is untested.

---

## 12.6 What has survived three versions unchanged

Worth stating, because a change log that lists only errors gives a misleading impression of stability.

- Diffusion-limited extraction with 1/R² scaling, and its consequence that any real PSD produces simultaneous over- and under-extraction.
- The dominance of TDS and EY in the sensory outcome, and the consequent requirement that comparisons be matched on EY before any other claim can be made.
- Temperature as a rate variable rather than a selectivity variable.
- Fines controlling permeability through the surface-weighted mean.
- Fines being advected rather than settling, and the resulting timing asymmetry of agitation.
- The three-phase structure of a brew: bloom, extraction, displacement.
- The rule that the grinder, not the pour, sets the composition ceiling.

The parts that broke were, in both cases, the parts that tried to explain a *method* difference with a *chemical* mechanism. That is worth remembering as a heuristic: when this model is tempted to explain something with selectivity, it has usually gone wrong, and the answer is usually transport.
{% endraw %}

---

[← 11 · The experimental program](/theory/11-experimental-program/) · [Contents](/theory/) · [13 · Bibliography →](/theory/13-bibliography/)
