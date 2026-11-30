---
title: "Chapter 11 — The experimental program"
permalink: /theory/11-experimental-program/
excerpt: "A Physical Theory of Pour-Over Extraction and Brewer Geometry, chapter 11."
toc: true
toc_sticky: true
author_profile: false
sidebar:
  nav: theory
---
{% raw %}
A model that cannot be run against a refractometer and a set of sieves is a story. This chapter is the run-book: the measurement discipline that makes results comparable, the statistics that make them interpretable, and seventeen experiments in enough detail to execute without further design work.

Available instrumentation is assumed to be: a refractometer (VST or DiFluid R2 class, ±0.02–0.03% TDS), a 0.01 g scale, a thermometer or thermocouple, sieves, and gravimetric flow logging (a scale under the vessel, recorded). No HPLC, no laser diffraction.

---

## 11.1 Measurement discipline

Each of these exists because skipping it produces errors comparable to the effects being measured.

**Filter every sample.** Syringe-filter at <0.5 µm before reading TDS. Unfiltered samples read high because suspended colloids scatter and refract; Gagné documented a +0.38% TDS bias from unfiltered espresso. Paper filters are roughly 20× too coarse for this job [39].

**Match temperatures.** The refractometer's reading depends on sample temperature relative to the instrument. A 5 °C mismatch is worth up to about 1% EY [39]. Let samples equilibrate to within 2 °C of the instrument.

**Re-zero often.** Zero with distilled water at the start of every session and roughly every 30 minutes. Gagné documented a month's drift producing a 0.10% TDS error [36].

**Triplicate every reading**, and record all three, not the mean. The spread is your instrument-noise estimate.

**Understand the leverage.** EY = TDS × beverage mass / dose. At 1:15 and above, a 0.5% relative TDS error becomes a >7.5% relative EY error. Filter brews are far noisier per unit TDS error than espresso.

**Know your noise floor.** Gagné's careful manual V60 replication (n = 5) gave TDS SD ≈ 0.07%, **EY SD ≈ 0.2%**, and brew-time SD ≈ 2.6 s; his Stagg [X] measurements were worse, with EY spread of 0.3–0.4% [36][38]. **Plan with σ = 0.3% EY** unless you have measured your own.

**Cross-check EY occasionally** against gravimetric mass loss (spent grounds dried to constant mass at 105 °C), and remember the oven method under-reads by the retained-liquor term — E_oven = K E_max (1 − R_ret/R_brew) [1]. The point is not to prefer one number but to know your offset.

---

## 11.2 Standard operating procedures

**Grinder.** One grinder for the whole program. Season with 20 g discarded at the start of each session; purge between samples. Verify stability by sieving a reference dose each session (mass retained on 1000/850/600/500/400/300/200 µm, 5-minute shake, record all fractions) and require <2% drift between sessions. Record the fines fraction (<200 µm) and coarse tail (>800 µm) for every experimental grind — these, not the setting number, are the independent variable.

**Water.** Build from RO or distilled to a fixed recipe: roughly 50–70 mg/L total hardness, 20–40 mg/L alkalinity, with the Mg:Ca ratio documented. One batch per session. Log the incoming TDS.

**Coffee.** A single roast batch for the whole program if possible. Vacuum or CO₂-flush stored, frozen in portions, defrosted overnight. Fixed days-off-roast window (10–18 days for a light roast, so degassing has stabilized — Chapter 4 §4.4). Never compare across the window boundary.

**Environment.** Log ambient temperature and humidity. Same kettle and same pour vessel throughout. Where possible use a metered or automatic pour; otherwise designate a single pourer for the whole experiment and note that operator variance is now inside your error bars.

**Blinding and randomization.** Randomize sample order. Blind all sensory. Use red lighting or opaque cups if colour could give away the condition — the UC Davis team found they had to normalize pour height because the resulting foam bubbles visually identified samples [49].

**Per-brew record.** Date, days off roast, grinder setting, sieve fractions, dose, water recipe, brewer, paper, slurry temperature at 30 s and at end, head history, pour schedule, flow curve, drawdown time, TDS ×3, EY, turbidity, spent-bed photo.

---

## 11.3 Statistics

**Power.** With σ = 0.3% EY, detecting Δ = 0.5% EY at α = 0.05 and power 0.8 requires n ≈ 2(1.96 + 0.84)²σ²/Δ² ≈ 6 per group. **Run 8** to survive a bad brew.

**Triangle tests.** To detect a discriminator fraction of 0.5 at α = 0.05, power 0.8, use **30–40 assessments**. These can be accumulated by a smaller panel across sessions, provided order is randomized within session.

**Multiple comparisons.** Pre-register **one** primary endpoint per experiment. Everything else is secondary and exploratory, controlled with Benjamini–Hochberg FDR. With a dozen sensory attributes per comparison, uncorrected testing will manufacture significance reliably.

**Matching.** Several of these experiments turn on comparing conditions at *matched* EY. Matching is done by pre-calibration: run a grind sweep for each condition, fit EY versus grind setting, and choose settings that land both conditions within 0.2 EY points. Verify the match in the actual experimental runs and report it.

---

## 11.4 The experiments

### Tier 1 — validating the model's load-bearing assumptions

These need no sensory panel and take roughly an afternoon each.

---

**E1 — Retained-liquor recovery (displacement)** *Tests: Chapter 4 §4.1*

*H0:* Water passed through a drained bed recovers no more dissolved solids than the same water included in the original immersion.
*H1:* It recovers 1–2 EY points more, and a settled rinse recovers more than a stirred one.

*Protocol.* Clever or Switch. **Control:** 1:15 single immersion to plateau, drained. **Treatment A:** 1:13 immersion to plateau, drained, then 2 g/g of fresh 94 °C water poured gently through the drained bed (total water = 1:15). **Treatment B:** identical to A, but stirring the bed throughout the rinse. n = 6 each.

*Measure.* EY, TDS, mass of retained liquid (weigh the wet spent grounds), drawdown time.

*Predicts.* A > control by 1–2 EY points at identical true extraction; A > B.

*Why first.* It tests the single most load-bearing new claim in the model, needs no panel, and calibrates how much of any brewer's EY advantage is displacement rather than extraction.

---

**E2 — Fracture-depth map, at two roast levels** *Tests: Chapter 2 §2.6*

*H0:* Equilibrium immersion extraction is independent of grind size.
*H1:* E_eq = E_max[f_s(R) + (1 − f_s(R))φ] with δ ≈ 60–70 µm and φ ≈ 0.5 — and **φ rises with roast degree** while δ does not.

*Protocol.* Sieve one grind into three cuts: 300–400, 500–600, 800–1000 µm. Immerse each at 1:15, 94 °C, 30 minutes, stirred at the start to break saturation. n = 4 per cut. Repeat the whole thing at 99 °C. **Then repeat the whole set on the same green coffee at a second, darker roast.**

*Measure.* Equilibrium TDS → E via E = TDS/(1−TDS) × R_brew.

*Analysis.* Two-parameter fit of δ and φ per roast.

*Predicts.* Monotone rise in E with fineness; δ ≈ 60–70 µm at both roasts (it is a burr property); **φ higher at the darker roast** (roast depolymerizes the wall and moves material from insoluble to size-excluded to kinetic — Chapter 2 §2.6, [75][76]); both temperature-flat.

*Fails if.* E is grind-flat, in which case the fracture ceiling is wrong and Liang's supplementary result does not transfer to your coffee. Or if φ is roast-flat, in which case the wall-matrix pool is not doing what Chapter 2 claims.

*Why it matters.* Immersion removes every flow confound, so this gives you a **bean-, roast- and grinder-specific extractability map**. The difference in φ between roasts is a direct measurement of how much roasting opened the wall, and δ compared across burr sets is the cleanest grinder comparison available.

**E3 — Second-wash test (bounds the partition tail)** *Tests: the assumption that partition between grounds and liquor holds back little*

*Protocol.* Immerse at 1:15 to plateau, drain fully, **weigh the retained liquor**. Re-immerse the spent grounds in fresh 94 °C water at 1:5 for 30 minutes. Measure TDS.

*Predicts.* Second-wash solids ≈ (retained mass × first-brew TDS) plus **< 0.5 EY point** of genuinely new extraction.

*Fails if.* Several extra points appear, which resurrects the partition-tail model.

---

**E15 — Bypass measurement by dye** *Tests: Chapter 5 §5.3*

*H0:* Bypass is negligible and independent of head.
*H1:* Q_bypass ∝ h², and drops 10–20× once the paper is coated with fines.

*Protocol.* Use a food colour the bed adsorbs weakly. Rinse the paper; dye the pouring water; collect drips in 15-second fractions; read colour by photographing against a fixed white reference under fixed lighting (or with a cheap colorimeter). Bypass water arrives **dyed and early**; bed water arrives **late and stripped**. Sweep head at 0.5, 1, 2, 3 cm in a V60. Then repeat the whole sweep on paper that has already been used for one brew.

*Predicts.* Dyed-fraction share rising as h²; a 10–20× drop after fines coating.

*Why this is the keystone geometry experiment.* Everything in Chapter 5 §5.3 and §5.5 depends on this scaling and on the fines-coating factor, which is currently **[conjecture]**.

---

### Tier 2 — the geometry experiments

---

**E5 — Head and radial uniformity** *Tests: Chapter 5 §5.2*

*Protocol.* Two brewers: a V60 classic (leaky) and a sealed-wall cone (a V60 with a flat-adhering paper, or a Mugen). Two constant heads: 0.5 cm and 3 cm, maintained by continuous pouring. After each brew, **section the spent bed**: extract a centre core with a 25 mm tube, keep the outer annulus separately, dry both to constant mass, and compute local extraction from mass loss.

*Predicts.* Leaky cone: ring:centre extraction ≈ 1 at low head, ≈ 2 at 3 cm. Sealed cone: ≈ 1 at both.

*Confounds.* The coring tube disturbs the boundary; take the core from the same radius each time and treat the ratio, not the absolute, as the result.

---

**E14 — Seal the wall** *Tests: Chapter 5 §5.2, §5.7*

*Protocol.* One V60, two papers: a standard ribbed-fit paper, and a flat-adhering paper smoothed against the wall (a Sibarist FLAT-type, or a thick paper hand-smoothed while wet). Fixed 2 cm head. Then repeat both at 0.5 cm head. n = 6 each.

*Measure.* Flow curve, EY, ring:centre extraction (as E5).

*Predicts.* At 2 cm: the sealed configuration is slower, higher EY, radially uniform. At 0.5 cm: the two converge.

*Why it is elegant.* It isolates λ_w in a single brewer, holding every other geometric variable fixed. If the model is right, you can turn a V60 into a different brewer with a piece of paper.

---

**E13 — Neo vs classic vs Alpha: the rib debate, settled** *Tests: Chapter 5 §5.7*

*Stage 1 — fixed recipe.* Same coffee, same grind, same pour schedule, same head target. n = 8 each.
*Measure.* Drawdown time, EY, TDS, turbidity, spent-bed flatness, and the **standard deviation** of each within brewer.
*Predicts.* Neo fastest, lowest EY/TDS, **lowest variance**; Alpha slowest, highest EY; classic intermediate with the **highest variance**.

*Stage 2 — matched EY and turbidity.* Adjust grind per brewer to land all three within 0.2 EY points; match turbidity as far as possible. Pairwise triangle tests, Bonferroni across three comparisons.
*Predicts.* **No discrimination.**

*Interpretation.* A positive Stage 2 result would mean wall texture acts on something other than EY, uniformity and colloids — which this model denies. It is one of the three tests that could falsify the whole framework.

---

**E12 — Spray versus pour** *Tests: Chapter 4 §4.3*

*Protocol.* A dispersion screen or shower head versus a low circular pour at matched flow rate. n = 6 each.
*Predicts.* Flatter spent bed, tighter EY SD, slightly lower slurry temperature (log it — droplets cool), slightly lower EY unless compensated.

---

**E16 — Switch versus Clever displacement** *Tests: Chapter 4 §4.1, Chapter 5 §5.10*

*Protocol.* Same coffee, same ratio, same steep time. Drain both. Then repeat each with a 2 g/g settled rinse through the drained bed.
*Measure.* EY, retained liquid mass, drawdown.
*Predicts.* The Switch (leaky cone wall) delivers **less** of its liquor to the cup than the Clever (sealed wedge), because on opening, pooled liquid escapes partly via the wall paper rather than through the bed. The rinse recovers more in the Clever.

*Status.* This is the one prediction in the brewer table that is entirely untested and would be genuinely new if confirmed.

---

**E17 — PFB-1 prototype versus Pulsar versus V60** *Tests: Chapter 6*

*Protocol.* AeroPress-body prototype per Chapter 6 §6.5. Fixed recipe across all three, n = 8. Then matched-EY triangle tests against the V60.
*Predicts.* PFB-1 vs V60: EY +1–3 points, longer drawdown, lower turbidity, flat bed, discriminable at fixed recipe, **not** discriminable at matched EY and turbidity. PFB-1 vs Pulsar: no difference except repeatability.

---

### Tier 3 — extraction mechanism

---

**E4 — Fines by layer, and wetting erosion** *Tests: Chapters 3 §3.4, §3.6.5, 4 §4.2*

*Protocol.* Two brews, settled versus deliberately disturbed at the midpoint. Freeze or carefully section the spent bed into top/middle/bottom thirds; sieve each; scrape and weigh what is on the paper. Log flow curves throughout.
*Predicts.* Settled: fines enriched in the upper-middle bed (exponential deposition profile, Chapter 3 §3.4). Disturbed: fines on the paper and in the cup (turbidity up), with a flow-rate drop in the final third, arriving tens of seconds after the disturbance.
*Add-on — wetting erosion.* Bloom a dose with 70 °C and with 95 °C water, stop at 40 s, dry and sieve the whole bed, compare the <200 µm fraction with the dry PSD. Hargarten et al. found wetting generates fines and more so when hot [83]; this measures how much, at pour-over temperatures, on your coffee.

---

**E6 — Churned versus settled at matched EY and turbidity** *Tests: Chapter 7 §7.4 — the decisive test*

*Protocol.* Sealed-wall flat brewer (removes the bypass confound entirely). Same dose, water, total contact time. **Condition A:** pulse pours each begun only after full drawdown, no stirring, low pour height. **Condition B:** bed kept flooded and grounds mobile throughout. Pre-calibrate grind so both hit the same EY; measure turbidity and match or covary on it. n = 8 per arm for chemistry, ~36 triangle assessments.

*Predicts.* **No perceptible difference** once EY and colloid load are matched.

*Also run.* A matched-*recipe* pair (rather than matched-EY) to separate the EY effect from the path effect.

*Interpretation.* A significant triangle at matched EY and turbidity falsifies the claim that bed state acts only through fines, displacement and heat.

---

**E7 — Fraction collection** *Tests: Chapter 2 §2.2, replicates [3]*

*Protocol.* Standard brew; swap collection vessel every 30 s. Per fraction: TDS, pH, titratable acidity (0.1 M NaOH to a fixed endpoint), turbidity and colour under fixed lighting. Blind sensory ranking. 5 replicate brews, fractions pooled by index for enough sensory volume.
*Predicts.* TDS falls monotonically; TA/TDS falls (acids are early); TDS-normalized turbidity and colour rise late (polymers and colloids); pH rises late.
*The discriminating observation.* The naive sequential model predicts a mid-brew sugar hump. If perceived sweetness peaks mid-brew **while TA/TDS is already falling**, that is balance, not a sugar wave — which is this model's prediction.
*Bonus.* The fraction-TDS decay slope at a known R gives a direct fit for D_eff, currently uncertain by an order of magnitude.

---

**E8 — Fines dose-response** *Tests: Chapter 3 §3.2*

*Protocol.* Sieve a base grind; recombine to 0, 5, 10 and 20% added fines (<200 µm) at a fixed boulder median. n = 6 per level.
*Measure.* Drawdown time, flow-curve shape, EY, astringency.
*Predicts.* Monotone drawdown increase consistent with the Sauter-mean calculation (10% fines → ~8× permeability loss); EY rises then flattens; astringency onset at high fines.
*Output.* Your grinder's fines tolerance, as a number.

---

**E9 — Agitation dose-response** *Tests: Chapters 2 §2.4, 4 §4.3*

*Protocol.* Five levels: (0) none; (1) bloom swirl only; (2) bloom swirl + one spin before the first main pour; (3) + a stir at each pour; (4) continuous stirring. n = 6 each.
*Predicts.* An inverted U in EY: rising from 0 to 2 (fast-pool and wetting benefit), then plateauing or falling from 3 to 4 as clogging and channeling take over, with astringency and drawdown time rising.
*Refinement worth adding.* Split level 1 into "swirl" and "stir," and add a stirred-immersion control, to test the §2.4 claim that agitation helps the fast pool specifically. A stirred versus unstirred immersion measured at 10 s, 30 s, 1, 2, 5, 10 and 20 minutes should show the stirred curve leading early, the two converging by 2–5 minutes, and **the same plateau**. If stirring moves the plateau, the Biot argument is wrong.

---

**E10 — Percolation vs immersion vs hybrid at matched EY** *Tests: Chapter 7*

*Protocol.* Three modes; grind adjusted so all reach the same cup EY. Pairwise triangles with Bonferroni; plus TA and turbidity.
*Predicts.* Differences persist, driven by **turbidity** (colloids) rather than by TA. If TA differs materially at matched EY, compound selectivity is larger than the model allows.

---

**E11 — Temperature × grind** *Tests: replicates [2] on your beans*

*Protocol.* 2 × 3 factorial: 85/93/99 °C × coarse/medium/fine, n = 5 per cell. Measure **slurry** temperature, not kettle temperature.
*Predicts.* Both factors move EY; at matched EY, no sensory difference. A positive result at matched EY would be a notable contradiction of [2] and worth documenting carefully.

---

---

**E18 — Retardation test: caffeine versus total solubles at two temperatures** *Tests: Chapter 2 §2.5b*

*H0:* All solutes share one temperature dependence (Stokes–Einstein: D ∝ T/μ).
*H1:* Weakly bound solutes (caffeine) follow roughly Stokes–Einstein; the strongly bound harsh-bitter fraction shows a steeper temperature dependence, because adsorption weakens when hot.

*Protocol.* Stirred immersion at 1:15, 70 °C and 95 °C, sampling at 0.5, 1, 2, 4, 8, 15, 30 minutes. Per sample: TDS (refractometer), and caffeine by a home-accessible proxy — UV absorbance at 272 nm with a cheap spectrophotometer is workable after dilution; otherwise send a subset to a lab. Fit first-order rate constants for caffeine and for TDS at each temperature.

*Predicts.* Caffeine rate ratio (95/70 °C) ≈ 1.6–2 (Stokes–Einstein plus modest matrix effect, consistent with Spiro's Ea ≈ 32 kJ/mol [13]); TDS rate ratio larger, and the late-extracting remainder (TDS minus caffeine-tracking fraction) larger still. Both plateaus temperature-flat [1].

*Fails if.* Caffeine and TDS rate ratios are the same — then retardation is not doing the work claimed in §2.5b and the "late bitter" fraction needs another mechanism.

*Cheap version.* Skip caffeine; run sensory on 2-minute and 15-minute fractions at both temperatures. Retardation predicts the 15-minute fraction is harsher at 95 °C than at 70 °C *relative to its own 2-minute fraction* — the hot brew releases more of the bound bitterants in the same interval.

**E19 — Compaction under drip pressures** *Tests: Chapter 3 §3.5*

*H0:* Bed permeability is independent of head at drip pressures (no compaction; the 37× figure has no consequence).
*H1:* Permeability falls as head rises, and the fall persists after the head is lowered again (irreversible consolidation), as Corrochano observed at espresso pressures [12].

*Protocol.* Sealed-wall cylinder (AeroPress body or PFB-1 prototype), constant-head siphon feed so h is held fixed. Measure steady flow at h = 0.5, 1, 2, 3, 5 cm in ascending order, then descending. Compute k from Darcy at each step. Mark the bed surface height against the wall at each step. Repeat with a coarse and a fine grind.

*Predicts.* k falls with rising head (sublinear flow-versus-head), the bed surface drops measurably, and on the descending sweep k does not recover — a hysteresis loop. Larger effect at the fine grind.

*Fails if.* Flow is linear in (h + L) and k is constant: compaction at drip pressures is real but too small to matter, and §3.5's practical consequences (head self-limiting, deep beds self-compacting) should be demoted.

*Why it matters.* This is the cleanest untested claim in Chapter 3, it costs one afternoon, and it distinguishes "the bed is a cake" from "the bed is a pile."

---

**E20 — Phase-ratio acidity control, rebuilt** *Tests: Chapter 9 §9.8; Chapter 7 §7.8 failure condition 1*

*Background.* A first trial (Chapter 9 §9.8.4) found the back-loaded recipe drew down slower, left more fines on the bed surface and filter walls, tasted more astringent and bitter, and matched the front-loaded recipe at 1.51% TDS. That falsified the model's original prediction of sign and identified column depth as the missing variable. This version measures the three things that trial could not.

*H0:* At matched **filtered** TDS, matched turbidity and matched participating dose, the two schedules are indistinguishable.
*H1:* They differ, and the difference is carried by colloid load and participating-dose EY rather than by acidity.

*Protocol.* 15 g, 1:15, one grind, one brewer, one water. **Arm A** 40–180–225; **Arm B** 40–90–225. Each pour begun after the previous drains; same pour height and rate. n = 6 per arm. **Then repeat the pair in a flat-bed sealed-wall brewer** (April, or Orea with flat paper).

*Measure, per brew.*
- **Syringe-filtered TDS, <0.5 µm, triplicate** [39]. Non-negotiable: colloids inflate an unfiltered reading by up to 0.38% [36], and the whole question is whether the cups differ in dissolved or in suspended material.
- **Stranded dry mass.** Photograph the bed surface and the wetted wall band; scrape both; dry to constant mass at 105 °C; weigh. → participating dose → participating-dose EY.
- Turbidity; titratable acidity; slurry temperature at 30 s and at end; flow curve; drawdown time.
- Sensory: triangle test (~36 assessments), **plus separate intensity ratings for sour, bitter and astringent.** The trial's central finding is that these move in different directions, and a triangle test alone cannot see that.

*Predicts (cone).* Filtered TDS equal or slightly lower for B; stranded mass higher for B by 0.3–1.5 g; participating-dose EY higher for B by 0.7–2 points; turbidity higher for B; astringent and bitter rated higher for B, **sour equal or lower**; drawdown longer for B.
*Predicts (flat bed).* All differences shrink substantially — the mechanism is head, and a flat bed is head-insensitive (Chapter 5 §5.2).

*Fails if.* (a) Differences persist undiminished in the flat brewer → the mechanism is not head. (b) Stranded mass and filtered TDS both equal, turbidity matched, and the cups still separate → **failure condition 1 has fired.** (c) Arm B rates more *sour* → the infographic's axis is right and the model has the sensory direction wrong.

*Why it earned promotion in the run order.* It is the only experiment in the program with a completed pilot, it has a falsified prediction attached, and the stranded-mass measurement it introduces is one nobody in coffee makes.

---

**E21 — Pour rate × stream character, crossed with the phase split** *Tests: Chapter 4 §4.3b; the unresolved variable in Chapter 9 §9.8*

*H0:* At fixed phase split, pour rate and stream character do not change the cup.
*H1:* The phase split's effect exists only at high pour number; at Π ≤ 1.5 the two recipes converge; and a spray removes the fines signature independently of Π.

*Design.* 2 × 2 × 2: phase split (40–180–225 vs 40–90–225) × pour rate (2 g/s vs 10 g/s, metered by scale in flow mode) × delivery (gooseneck from 8 cm vs Melodrip or screen). n = 4 per cell = 32 brews. 15 g, 1:15, one grind, one V60, one water. Bloom poured identically in all cells (hard, then one stir), so the manipulation is confined to the main pours.

*Measure.* Filtered TDS → EY; stranded dry mass; turbidity; **peak head** (a scale mark on the paper, read at the moment the pour ends — the number Chapter 4 §4.3b predicts directly); drawdown time; flow curve; spent-bed photo. Triangle tests on the two most-separated cells and the two least-separated.

*Predicts.* Peak head tracks Π, not the phase split: at 2 g/s both recipes sit at ≤ 5 mm; at 10 g/s the back-loaded one reaches 20+ mm. Stranded mass and turbidity track *delivery* more than rate: gooseneck cells high, spray cells low, at both rates. The phase-split effect on stranding and astringency is **large in the gooseneck-10 g/s cell, absent in the spray-2 g/s cell**, and the front-loaded-vs-back-loaded difference reverses sign between them — because at 2 g/s the front-loaded recipe's *final* column is the deeper one.

*Fails if.* The phase split separates the cups at 2 g/s through a spray — then something other than head and disturbance is at work.

*Why it earned a place.* It is the experiment the Chapter 9 trial turned out to need, it dissolves the infographic's claim into two measurable knobs, and the peak-head reading alone would be the first published test of the bucket equation on a coffee bed.

**E22 — First drip and bloom hold-up** *Tests: Chapter 4 §4.1b; the simulator's wetting model*

*H0:* The bed releases nothing until the poured water equals what it retains (~2.5 g/g).
*H1:* The first drip falls at 1–2 g/g poured; the poured weight at first drip is the same at any pour rate while the time halves when the rate doubles; and the bed holds ~2 g/g at the end of the bloom whatever the bloom ratio above 2.

*Design.* One coffee, one grind, 15 g, one V60, two scales: one under the whole stand, one under the cup alone, both logging. Bloom pours of 2, 2.5, 3 and 4 g/g at 3 g/s and at 6 g/s, held 60 s, n = 3 per cell = 24 blooms. Repeat the 3 g/g cell with the same coffee ground and aired for a day, and with spent grounds dried and re-wetted.

*Measure.* Time and poured weight at the first drop; weight in the cup every second; hold-up (poured minus cup) at 15, 30 and 60 s; bed height dry and at 60 s.

*Predicts.* Poured weight at first drip constant across rate, at 1–2 g/g. Hold-up plateauing near 2 g/g for blooms of 2.5× and above. Aired grounds drip later and hold slightly more (less trapped gas, so the front fills more on the way); re-wetted spent grounds, with no gas and no solubles, later still.

*Fails if.* Poured weight at first drip **rises** with pour rate while the time stays put — the bed's conductance, not its storage, is the limit, and the bed is far less permeable than Chapter 3 assumes. Or it **falls** with pour rate — a slow soak is doing the work after all, and §4.1b.1 is wrong. Or nothing drips below 2.5 g/g — and the sponge picture was right after all.

*Why it earned a place.* It costs an afternoon and two scales, it discriminates between three mechanisms with one plot, and as far as the literature search for §4.1b could find it would be the first published first-drip dataset for a gravity brewer.

---

## 11.5 Run order and rationale

**E1 → E2 → E22 → E20 → E21 → E3 → E15 → E19 → E5 → E14 → E4 → E13 → E6 → E7 → E8 → E9 → E18 → E16 → E17 → E10 → E12 → E11**

The logic:

- **E1, E2, E3** pin the extraction model's three load-bearing assumptions (displacement, fracture ceiling, no partition tail). Cheap, no panel, and if any fails the rest of the program changes.
- **E15, E5, E14** pin the geometry model's assumptions (bypass scaling, radial uniformity, wall leakiness as the controlling parameter). Also no panel.
- **E4** characterizes fines transport, which E8, E9 and E13 all depend on.
- **E13** settles the industry's loudest current argument and is one of the three falsification tests.
- **E22** needs no refractometer and no panel, and it tests the section of this document with the least measurement behind it.
- **E20** is promoted next: it has a completed pilot with a falsified prediction, and its stranded-mass measurement is new. **E21** follows it directly because it resolves the variable E20's pilot did not control.
- **E6** is the decisive test of the bed-state theory.
- Everything after is refinement and characterization.

**Nothing before E13 requires a sensory panel.** That is deliberate: the instrumented experiments are cheap, fast, and more likely to change the model, and they also establish the matching (EY, turbidity) that makes the sensory experiments interpretable.

---

## 11.6 A note on what would count as a real result

Three outcomes in this program would be publishable in the practitioner literature and are not currently known:

1. **A measured bypass-versus-head curve with the fines-coating factor** (E15). This is the number everyone argues about and nobody has measured.
2. **A fracture-depth map per grinder** (E2). It would give the field a way to compare burr sets on something more meaningful than a particle-size histogram.
3. **A confirmed null at matched EY and turbidity** across brewers (E13) or across bed states (E6). Nulls are unglamorous, but this one would reframe a decade of equipment discourse — and a positive result would be more interesting still.
{% endraw %}

---

[← 10 · The control map: getting the cup you want](/theory/10-control-map/) · [Contents](/theory/) · [12 · Where the model is weakest →](/theory/12-open-weaknesses/)
