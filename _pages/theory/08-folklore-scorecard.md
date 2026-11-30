---
title: "Chapter 8 — The folklore audit"
permalink: /theory/08-folklore-scorecard/
excerpt: "A Physical Theory of Pour-Over Extraction and Brewer Geometry, chapter 8."
toc: true
toc_sticky: true
author_profile: false
sidebar:
  nav: theory
---
{% raw %}
Forty claims that circulate in specialty coffee, each assigned a mechanism and a verdict. The point is not to be contrarian: most of the folklore encodes a real observation. What it usually gets wrong is the *mechanism*, and a wrong mechanism generalizes badly — it tells you to do the right thing in the wrong situation.

Verdicts: **Supported** (mechanism and claim both hold), **Right effect, wrong mechanism**, **Regime-dependent** (true in some conditions, false in others, and the folklore does not name the condition), **Bounded** (real but much smaller than claimed), **Backwards**, **Unsupported**.

---

## 8.1 Bloom and gas

| Claim | Verdict | Mechanism |
|---|---|---|
| "Bloom to let the CO₂ out" | **Supported** | A 20 g light-roast dose holds ~70 mL of gas after grinding losses [14][15] — more than the bloom water. Gas blocks pores, resists flow, and lifts fines (Ch. 4 §4.4) |
| "Longer bloom extracts more" | **Bounded** | Interstitial water at a local ratio of ~2.5 saturates within ~30 s (Ch. 2 §2.5). Beyond that you are degassing and losing heat |
| "Stir or swirl the bloom" | **Supported** (revised) | The fast pool is film- and saturation-limited; an unstirred bloom is a saturated layer. This is genuine mass transfer, not just wetting (Ch. 2 §2.4) |
| "Fresh coffee is harder to brew evenly" | **Supported** | Dark roasts hold twice the CO₂ of light [14]; gas blocks wetting, and staggered wetting is the same defect as a wide PSD |
| "Bloom with 2–3× the dose in water" | **Supported** | Retention is ~2.5 g/g [1]. The wetting front reaches the paper at roughly 1–2× (Ch. 4 §4.1b), so 2× already wets the bed through; 3× passes a few grams and leaves the bed holding about what it will hold at the end; much more starts the brew proper |

## 8.2 Agitation and pouring

| Claim | Verdict | Mechanism |
|---|---|---|
| "Pour from a height to agitate and extract more" | **Right effect, wrong mechanism** | ~7 mW delivered to one spot (Ch. 4 §4.3). It craters and seeds a channel; Bi ≫ 1 means no kinetic-pool gain |
| "Swirl / Rao spin at the end of the bloom" | **Supported** | Levels the bed (uniform L → uniform flux), declumps, degasses, before any flow exists to move fines |
| "Never stir after the bloom" | **Supported** | Resuspended fines advect to the base paper and stall it (Ch. 4 §4.2) |
| "A stalled brew means you over-agitated" | **Regime-dependent** | Agitation is one cause; fines coating the paper, a restricted base, and cooling-driven viscosity rise (+15–20%) are others. The flow curve distinguishes them |
| "Gooseneck kettles matter" | **Supported, for the reason nobody gives** | Not precision for its own sake: a low-velocity distributed stream avoids the local cratering that a jet causes |
| "Spray/shower heads brew better" | **Supported** | Same total energy, ~100× lower local intensity, even wetting |
| "Pour rate doesn't matter, only total water" | **Wrong, and it is the biggest omission in recipes** | Head accumulates only while pour rate exceeds drain rate. The same 135 mL builds 3 mm at 2 g/s and 23 mm at 10 g/s — a thirtyfold change in bypass exposure in a leaky cone (Ch. 4 §4.3b). "Add 135 g" is a family of brews indexed by Π |
| "A standing column protects the bed from the pour" | **Only for a broken stream** | A smooth laminar jet decays as ~6d/z under water and still delivers ~380 Pa through 2 cm, 60 Pa through 5 cm — orders of magnitude above the Shields threshold (Ch. 4 §4.3b.3). Bubble-entraining rough streams and sprays are braked; smooth ones dig a hollow under water, as Gagné observed [94] |
| "The Melodrip makes a cleaner cup" | **Supported, with a cost** | ~2 Pa distributed vs ~800 Pa for a jet: no cratering, no resuspension. But used *throughout* it removes the bloom-phase agitation that wets and relieves the fast pool — Gagné's "awful sour cup" [95]. Agitated bloom, then Melodrip |
| "Pour just below the splattering height" (Gagné) | **Supported** | The stream is rough on entry, entrains air, and the bubbles brake the jet within a few diameters — turbulent mixing in the upper slurry without a crater [94]. Above breakup: droplets only. Below it, smooth: a hollow |
| "Pour in the centre" (Kasuya) vs "pour in spirals" (Hoffmann) | **Both defensible; opposite corners of one trade** | Centre is furthest from the paper (least direct wall wetting) but over the deepest bed (longest channel if it craters); a spiral cuts dwell per point ~400× — a manual spray. Placement only decides where water *goes* when there is no standing column; above Π ≈ 1 it decides only where the jet lands (Ch. 4 §4.3b.5) |
| "Wet all the grounds during the bloom" | **Supported, and the phase where placement matters most** | Bloom water barely exceeds retention and does not pool; it stays where it lands. Bloom placement is the wetting map, and staggered wetting is the same defect as a wide PSD |
| "Don't pour on the edges" | **Supported, for one specific reason** | A stream near the wall wets the paper band above the bed directly — bypass by delivery, at any Π. That is the only placement effect independent of head |
| "Agitation increases extraction" | **Regime-dependent** | Yes for the fast pool and stagnant liquid; no for the kinetic pool; never moves the ceiling (Ch. 2 §2.4) |

## 8.3 Grind

| Claim | Verdict | Mechanism |
|---|---|---|
| "Grind finer → more bitter/astringent" | **Supported — a main lever, shared with roast** | More fractured cells expose more wall-matrix material and release the size-excluded pool (Ch. 2 §2.2, §2.6); how much of it is *soluble* is set by roast [75][76]. Finer grind on a light roast buys less body than the same change on a dark one |
| "Grind uniformity matters" | **Supported, for a specific reason** | Not about hitting an average: it reduces the *variance* of contact completeness across particles, which is the hollow-cup defect (Ch. 2 §2.3) |
| "Fines cause astringency" | **Supported** | Fines have f_s = 1: no kinetic pool at all, so they dump their entire soluble content including the harsh fraction, instantly |
| "Fines clog the filter" | **Supported** | And the Sauter-mean argument shows 10% fines cost 8× permeability (Ch. 3 §3.2) |
| "Sift out the fines" | **Regime-dependent** | Removes astringency and clogging; also removes body and slows flow enough that you must grind finer, re-creating some fines. Worth testing per grinder (E8) |
| "Median grind size is the number that matters" | **Backwards** | Flow is governed by the *Sauter* mean d₃₂, which a small fines fraction dominates. Report the fines fraction, not d₅₀ |
| "You can't taste a 25% grind change" | **Measured, surprisingly** | 45 panelists could not discriminate 1065 vs 799 µm median in a drip brewer, while they easily discriminated basket shape [49] |
| "Dark roasts extract more easily" | **Supported, two mechanisms** | High-temperature roasting widens wall micropores [67] and depolymerizes the wall polysaccharides, converting insoluble material to extractable and raising the brew's galactomannan content with roast degree [75][76][77]. Faster kinetics *and* a higher ceiling |
| "Light roasts are thin no matter how fine you grind" | **Supported** | Body lives in the wall matrix and its solubility is set by roast; fracture exposes it but cannot make it dissolve (Ch. 2 §2.6). A grind-only account cannot produce this observation |
| "Bitterness comes out last because bitter compounds are less soluble" | **Wrong mechanism** | Caffeine and CGAs are among the *fastest* extractors [80][81]. The late bitterants are the hydrophobic 4-vinylcatechol oligomers, small and soluble but strongly retained by binding to the grounds [81][82]. Retardation, not solubility |

## 8.4 Time, temperature, ratio

| Claim | Verdict | Mechanism |
|---|---|---|
| "Brew hotter for light roasts" | **Right effect, wrong mechanism** | Temperature acts on *rate*, not endpoint: equilibrium E is flat 80–99 °C [1], no sensory difference at matched EY 87–93 °C [2]. The rate effect is real and larger than viscosity alone — caffeine kinetics rise 8× from 26 to 84 °C, Ea ≈ 32 kJ/mol [13] — because binding retardation weakens when hot (Ch. 2 §2.5b). Hot water lets you grind coarser; that is the benefit |
| "Longer contact → over-extracted" | **Bounded** | At fixed grind, extraction saturates at the fracture ceiling. Time alone cannot over-extract a coarse coffee |
| "Ratio sets strength, not extraction" | **Supported, exactly, for immersion** | TDS ∝ 1/R_brew and E independent of ratio, measured across 1:3 to 1:25 [1] |
| "Brew time is the key variable" | **Unsupported as stated** | Time conflates the extraction phase and the displacement phase, which do different jobs (Ch. 4 §4.5). Cameron and Hendon reached the analogous conclusion for espresso: navigate by mass in and out, not time [10] |
| "There's an ideal extraction yield" | **Unsupported** | Consumer preference spans a wide range of strengths and yields [5] |
| "Slow drawdown = over-extracted" | **Regime-dependent** | A decelerating flow curve has three independent causes: fines blinding the paper, drag compacting the bed (Ch. 3 §3.5), and a cooling slurry raising viscosity 16% per 15 °C (Ch. 3 §3.6.1). They have opposite fixes. Log the flow curve *and* the slurry temperature |

## 8.5 Method comparisons

| Claim | Verdict | Mechanism |
|---|---|---|
| "Immersion is heavier and sweeter; percolation is cleaner" | **Supported, re-explained** | Immersion's colloids are not depth-filtered by a bed, and it loses ~3 EY points to retained liquor [1]; percolation filters and displaces |
| "Pour more water on to speed up a slow brew" | **Backwards past a point** | Head raises flow but also raises compaction, σ ∝ (h+L) (Ch. 3 §3.5). Returns are sublinear and self-limiting. If more head doesn't speed the drawdown, the bed is compacting — grind coarser, don't pour harder |
| "Hot water makes the bed flow faster" | **Supported, and it is the main bed-scale temperature effect** | Purely viscosity: μ falls 16% from 80 to 95 °C. Temperature does *not* stir the bed — Ra_Darcy ≈ 1.1 against a critical 39.5 (Ch. 3 §3.6.3) |
| "Hybrid brewers clog when you open the valve" | **Supported, structural** | Every fine suspended through the steep arrives at the paper in one drawdown, and bed stress jumps 10 → 380 Pa at once (Ch. 3 §3.7.3). Not a technique fault |
| "Percolation extracts more than immersion" | **True of the cup, false of the grounds** | Displacement recovers 2–3 points that immersion leaves behind (Ch. 4 §4.1); true extraction at matched grind is similar |
| "Percolation over-represents fast-extracting compounds" | **Bounded** | ≤ ~1 EY point, bounded by the ratio-flatness of equilibrium immersion data [1] |
| "Pulse pouring extracts more than a continuous pour" | **Bounded** | More refresh stages help displacement by ≤ ~1 point; churning pulses cost more in fines than they gain |
| "Shifting water between pour phases dials acidity" | **Real effect, wrong axis** | The fractions all land in the same cup, so composition cannot be selected that way (Ch. 9 §9.8.3). But the phase split *is* a head schedule: a back-loaded recipe ends under a deep column, which compacts the bed, settles a fines cap onto it, and strands coffee on the wall — giving slower drawdown, more colloid, and higher EY on the participating dose. Observed outcome is **astringent and bitter**, the opposite end of the axis from sour (Ch. 9 §9.8.4) |
| "Cone drippers respond to pour schedules more than flat ones" | **Supported, wrong mechanism** | Not "different extraction phases": a pour schedule is a head profile, and a cone is head-sensitive in four ways — ring flow share 45 → 70 % (Ch. 5 §5.2), bypass ∝ h², compaction ∝ (h+L), and a settling path that doubles with column depth. A flat bed has none of the first two and much less of the last. Prediction: the same two recipes converge in a flat brewer (E20) |
| "Hybrid brewers give you the best of both" | **Untested** | The model predicts that opening a leaky-walled hybrid lets pooled liquor escape via the wall paper rather than the bed, giving poor displacement (E16) |

## 8.6 Brewer geometry

| Claim | Verdict | Mechanism |
|---|---|---|
| "Ribs create air channels for faster, more even flow" | **Half right** | Faster yes. Even only azimuthally — radially, a leaky wall is *less* even at any head (Ch. 5 §5.2) |
| "Smooth walls create a vacuum" | **Right effect, wrong name** | No vacuum. The wall simply stops being a sink, so the base becomes the only exit and base openness sets the flow |
| "Bypass dilutes and causes astringency" | **Supported, with a scale** | Q ∝ P h² k_p,eff (Ch. 5 §5.3). Dominant at fine grind, high head, clean paper; negligible at coarse grind, low head, coated paper |
| "Keep the water level low" | **Regime-dependent** | A leaky-cone rule. In a sealed-wall brewer head is harmless to uniformity and does not drive bypass — there it is a free energy buffer |
| "Centre-pour to avoid bypass" | **Bounded** | Reduces wall run-off during the pour, not the head-driven leak, which depends on water level not pour placement |
| "Flat beds are more forgiving" | **Supported** | Uniform depth → uniform flux at any head. Remaining failure modes are base restriction and wave-paper leak |
| "Cone vs flat changes the taste" | **Measured** [48][49] | 45 panelists discriminated it; cone gave higher TDS; sensory difference threshold ~0.24 %TDS |
| "The 60° angle gives even extraction" (Hario) | **Unsupported** | Angle sets depth-per-dose and perimeter-per-dose. Evenness comes from a sealed wall or a flat bed |
| "Kalita's three holes give consistency" | **Backwards** | The three holes are the restriction; consistency comes from the flooded regime they create, at the price of stalls (Ch. 5 §5.4) |
| "Wall contact surface changes flavour" | **Bounded / untested** | Acts through EY and uniformity; predicted null at matched EY and turbidity (E13) |
| "A deeper column reduced astringency in my Pulsar" | **Supported, and generalizable** | In a sealed brewer head is free and buffers pour energy; astringency there comes from too coarse a bed to depth-filter [50] |
| "Deep 27's angle is the magic" | **Bounded** | The virtue is depth (1.79× at equal dose), available to any brewer with L₀ ≥ 3 cm at your dose (Ch. 5 §5.6) |

## 8.7 Paper and material

| Claim | Verdict | Mechanism |
|---|---|---|
| "Filter X flows faster than filter Y" | **Regime-dependent** | Published flow rankings are brewer-plus-paper measurements dominated by wall fit, not pore structure [35]. They will not transfer to a sealed brewer |
| "Sibarist lets you grind finer for more extraction" | **Half right** | It raises the bypass floor, decoupling brew time from grind [52]. In a *sealed* brewer the claim is fully true |
| "Rinse the paper to remove papery taste" | **Supported, quantified** | Bleached papers leach 0 ppm; unbleached 5 ppm; 150 g of hot rinse removes all detectable leachables [35] |
| "Unbleached papers taste papery" | **Supported if unrinsed** | And they have *more uniform* pores than bleached ones, which is a point in their favour [35] |
| "Thicker paper clogs less" | **Supported** | Gagné's own clogging index failed to predict behaviour; thickness did [35]. A thick paper is a depth filter with reserve capacity |
| "Wave papers cause bypass" | **Regime-dependent** | The corrugations are an air channel (so yes, ∝ h²), but they also catch fines on their extra area and keep the base clear [53] |
| "Plastic V60 brews hotter and better" | **Regime-dependent** | 18 °C difference cold; ~1 °C preheated [58][59]. Preheat, and the argument evaporates |
| "Preheat your brewer" | **Supported, and it is the whole material argument** | See above (Ch. 5 §5.9) |
| "Metal filters give more body" | **Supported** | Large pores pass fines and lipids; no depth filtration; Osaka metal flows 67.8 mL/s against ~7 for paper [35] |

## 8.8 Pressure brewing (espresso, AeroPress)

The theory was built for gravity; these rows are where it is extended to pressure (Chapter 4 §4.6), and the evidence quality is tagged because espresso lore is its own ecosystem.

| Claim | Verdict | Mechanism |
|---|---|---|
| "Espresso is a different extraction" | **Same particle, different transport** | Bi ≫ 1, D/R², fracture ceiling and retardation all apply unchanged. What differs: the pump sets flow, the bed compresses ~100× (k → 10⁻¹⁴–10⁻¹³ m² [12]), oil emulsifies and fines pass [92], contact collapses to ~30 s |
| "Grind fine for espresso because of pressure" | **Backwards** | Grind is fine because *contact time* is 30 s and only a ~250 µm particle empties its kinetic pool in that window (Ch. 2 §2.3). Pressure is a *consequence* — the pump must push through the resistance that fine grind creates |
| "Crema is a sign of quality" | **Sign of CO₂ and oil, not of extraction** | Crema is CO₂ from fresh roast stabilized by emulsified oil and cell-wall fragments [92]. Fresh dark roasts make the most; it says nothing about EY |
| "Channeling ruins a shot" | **Supported, and amplified** | At 9 bar the drag is ~2,400× the gravity case; any local weakness in the puck becomes a preferential path in seconds. Channel C's worst case |
| "Pre-infusion improves evenness" | **Supported, two mechanisms** | Low-pressure wetting lets the bed saturate before the load arrives (unsaturated infiltration is real [90]) and lets swelling — 60–80% complete in 30 s [83] — happen before compaction locks the geometry |
| "WDT / distribution matters" | **Supported** | Uniform initial porosity → uniform k → uniform flux. The espresso version of a flat bed |
| "Higher pressure extracts more" | **Bounded** | Faster flow, shorter contact — the two cancel to first order. Cameron & Hendon: navigate by mass in and out, not by pressure or time [10] |
| "AeroPress makes espresso" | **No** | 0.25–0.5 bar by the inventor's own estimate [91]; not enough to emulsify oil. It is a forced-drain hybrid: short immersion, one plunger-driven displacement (Ch. 4 §4.6.2) |
| "AeroPress is smoother than pour-over" | **Supported, re-explained** | Passes more colloid than paper-filtered gravity, less than espresso; and its forced drain overcomes the paper blinding that stalls a Clever |
| "Espresso is more sensitive to grind than pour-over" | **Supported** | k ∝ d₃₂² as everywhere, but under a pump the flow responds to k with inertial (Forchheimer) losses added [84], and compaction is nonlinear [85]. Small grind changes → large flow changes |

## 8.9 Diagnostics

| Claim | Verdict | Mechanism |
|---|---|---|
| "A flat spent bed means an even brew" | **Supported as a diagnostic** | A flat bed at the end means flux was uniform. A crater or a ring records what the flow field did |
| "Judge the brew by the grounds left on the walls" | **Supported, and under-used** | Wall and surface deposits are coffee removed from the flow path. A visible layer is plausibly 0.5–1.5 g of a 15 g dose, which raises EY on the *participating* dose by 0.7–2 points at fixed cup TDS (Ch. 9 §9.8.4b). Scrape, dry and weigh it — almost nobody does |
| "High and dry grounds on the wall mean poor technique" | **Partly** | They also mean a leaky wall carried water past them; in a Kalita this is structural, not technique |
| "Taste is the only measurement that matters" | **Unsupported** | Sensory discrimination is the endpoint, but it cannot separate EY effects from colloid effects from geometry effects. That separation requires matching, which requires measurement |

---

## 8.10 The pattern in the errors

Reading down the table, the folklore fails in four repeatable ways:

1. **Attributing a transport effect to chemistry.** "Ribs change the flavour" rather than "ribs change the extraction yield."
2. **Attributing a kinetic effect to agitation.** Confusing the fast pool (agitation-sensitive) with the kinetic pool (not).
3. **Stating a regime-specific rule universally.** "Keep the water level low" is correct in a leaky cone and irrelevant in a sealed one; "bypass is huge" and "bypass is negligible" are both true at different heads.
4. **Using the wrong average.** Median grind size instead of the Sauter mean; brew time instead of the extraction and displacement phases separately.

The corrective in each case is the same: name the mechanism, then name the regime in which it operates.
{% endraw %}

---

[← 7 · The unified theory](/theory/07-unified-theory/) · [Contents](/theory/) · [9 · Case studies: 4:6, and phase-ratio acidity control →](/theory/09-case-study-46/)
