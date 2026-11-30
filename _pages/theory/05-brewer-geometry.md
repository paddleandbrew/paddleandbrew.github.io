---
title: "Chapter 5 — Brewer geometry: where the sinks are"
permalink: /theory/05-brewer-geometry/
excerpt: "A Physical Theory of Pour-Over Extraction and Brewer Geometry, chapter 5."
toc: true
toc_sticky: true
author_profile: false
sidebar:
  nav: theory
---
{% raw %}
This is the chapter that translates the industry's vocabulary into physics. Ribs, grooves, pleats, waves, smooth walls, hole counts, negotiators, "paper vacuum," "bypass" — all of them are statements about one thing: **where water is allowed to leave the coffee.** Once that is formalized, the flat-versus-cone debate, the Neo-versus-Alpha debate, the Kalita stall, the Sibarist grind paradox and Gagné's bypass arithmetic all fall out of the same three equations.

---

## 5.1 Sources, sinks, and the three paths

A drip brewer is a porous bed with:

- a **source**: the free water surface on top, at atmospheric pressure;
- one or more **sinks**: surfaces through which water can leave into air at atmospheric pressure.

Water flows from source to sink along whatever paths exist, dividing itself in inverse proportion to resistance. In a drip brewer there are exactly three possible paths:

**Path 1 — the base path.** Down through the full depth of the bed, through the paper at the bottom, out. This path always exists and is the only path in a sealed-wall brewer.

**Path 2 — the edge path.** Through the *thin* part of the bed near the wall, through the wall paper, into an air channel behind it, and down the outside of the paper to the outlet. This path requires two conditions: (a) the wall must be a sink — there must be an air gap behind the paper — and (b) the bed must be thinner at the wall than at the centre, which is true of every cone and wedge and false of every flat bed.

**Path 3 — true bypass.** Through the wetted paper *above the bed line*, into the same air channel, and out. This water never touches coffee. It requires (a) the wall is a sink, and (b) there is standing water above the bed.

Note the structure of the conditions. **A sealed wall eliminates paths 2 and 3 together.** A flat bed eliminates path 2 but not path 3. Only the combination of a leaky wall and a standing head gives you all three.

### Two numbers that locate any brewer

**Wall leakiness λ_w** — the conductance of the wall as a sink, relative to the base. λ_w = 0 when wet paper adheres to a smooth impermeable wall (Chemex, Mugen, April, Orea with flat paper, any zero-bypass cylinder). λ_w → 1 when there is a free, continuous air channel behind the paper everywhere (Origami's twenty pleats, the Neo's 72 ribs, any wave paper).

**Base openness β_b** — the open area of the base relative to the bed's cross-section. β_b ≈ 0 for a Melitta single hole or a Kalita's three holes under sagging paper; β_b ≈ 1 for April's open bottom, the Timemore B75's ten support ribs, Orea's "Open" bottom, or a Tricolate/Pulsar screen.

These are independent axes, and the interesting claim of this chapter is that **they explain most of what people attribute to brand, material and technique.** Figure 8 (`fig/fig8_taxonomy.png`) places the common brewers on them.

![Brewer taxonomy: wall leakiness versus base openness](../fig/fig8_taxonomy.png)

---

## 5.2 The cone with a leaky wall

### The model

Treat the bed as a bundle of vertical columns and compute each one's flow independently. This is an approximation — it neglects lateral redistribution within the bed and the convergence of streamlines near the apex — but it gets the quantity that matters right: the flux per unit bed surface at each radius, which determines *which coffee gets washed*.

In a 60° cone (half-angle α = 30°) of top radius R with centre depth L₀, the bed depth at radius r is

  L(r) = L₀ (1 − r/R)

**Leaky wall.** The column at radius r exits sideways into the air channel where it meets the wall. The driving pressure is ρg(h + L(r)) — head plus the column's own depth — and the path length is L(r), plus the paper in series, which is equivalent to an extra length of bed L_p = k t_p / k_p. So

  **u(r) = (k/μ) · ρg · [h + L(r)] / [L(r) + L_p]**

**Sealed wall.** Every column must reach the base. Its path is down to the wall and then along the wall through coffee to the apex, so the path length is s(r) = L(r) + r/sin α, while the driving pressure is the same for all columns, ρg(h + L₀). So

  **u(r) ∝ (h + L₀) / s(r)**,  with  s(r)/L₀ = (1 − r/R) + (r/R)/cos α

### What each predicts

**[derived]** For α = 30°, s(r)/L₀ ranges only from 1.00 at the centre to 1.155 at the wall. So:

> **A sealed cone is nearly uniform at any head — edge-to-centre flux ratio ≈ 0.87. A leaky cone is uniform only at zero head, and becomes progressively more edge-biased as head rises.**

Figure 1 (`fig/fig1_cone_flux.png`) plots u(r)/u(0). Figure 2 (`fig/fig2_ring_share.png`) integrates it into the fraction of total flow carried by the outer 30% of radius — which is 51% of the bed's surface area, so a perfectly uniform brewer would score 0.51:

| Configuration | Share of flow through the outer 30% of radius |
|---|---|
| Leaky 60° cone, zero head | 0.45 |
| Leaky 60° cone, head = ⅓ of centre depth (≈ 2 cm on a 6 cm bed) | **0.70** |
| Leaky 60° cone, head = centre depth | 0.77 |
| Sealed 60° cone, any head | 0.50 |
| Flat bed, sealed | 0.51 (by definition) |

![Flux versus radius in a 60° cone](../fig/fig1_cone_flux.png)

![Share of flow through the outer 30% of radius](../fig/fig2_ring_share.png)

### The physical picture, and why it produces the classic defect

At zero head, every column in a leaky cone has driving pressure proportional to its own depth and path length equal to its own depth, so the two cancel and the flux is uniform — a small, elegant result that is the physics behind "keep the water level low."

Add head, and the cancellation breaks. The head is the *same* for every column but the path length is not, so short columns — the thin ring at the wall — get the same push over less resistance. At h = L₀/3 the outer ring is taking 70% of the flow through 51% of the area.

Now think about what that water experiences. It passes through a *thin* layer of coffee at *high* velocity. Short contact, high flux: it under-extracts the kinetic pool of the particles it meets (not enough time) while over-washing them (lots of fresh water per gram). Meanwhile the centre core, taking 30% of the flow through 49% of the area, is under-flushed — its retained liquor is never displaced (Chapter 4 §4.1).

**That is the "weak and astringent at the same time" signature.** It is not a contradiction; it is two different regions of one bed failing in opposite directions, and then being blended in the cup. The cup is dilute because ring water was rushed, and harsh because ring coffee was scrubbed while core coffee contributed disproportionately little.

### Where the model is approximate

The parallel-column treatment ignores transverse pressure gradients, which in reality push some ring water back toward the centre — so the true edge bias is somewhat less extreme than Figure 1 suggests, especially near the apex where streamlines converge. A two-dimensional Darcy solve on the cone with a Robin boundary condition at the wall (conductance proportional to λ_w) would refine the numbers. It would not change the qualitative conclusion, which rests on the h/L(r) asymmetry and is robust.

---

## 5.3 True bypass: the law and its constants

### Deriving the scaling

Water standing above the bed line contacts paper that backs onto an air channel. At depth z below the free surface the driving pressure is ρgz. The wetted strip has area P·h/sin θ, where P is the perimeter at the bed line, h the head, and θ the wall angle from horizontal. Integrating Darcy's law through a thin paper of permeability k_p and thickness t_p over that strip:

  **Q_bypass = [k_p / (μ t_p)] · ρg · P h² / (2 sin θ)**

Three things to notice. It is **quadratic in head** — doubling the standing water quadruples the leak. It is **linear in perimeter**, so a narrow brewer leaks less at equal dose. And wall angle enters only as 1/sin θ, which between 60° and 90° varies by 13%.

### Putting numbers in

**[derived]** The paper's permeability comes from Gagné's water-only measurements [35]: 6–15 mL/s through a rinsed V60 paper with a mean head of ~2.5 cm over ~60 cm² of wetted paper implies k_p ≈ 10⁻¹² m² for t_p = 200 µm. For a 20 g bed in a V60-02 the bed-line perimeter is about 0.24 m.

| Head above bed line | Clean rinsed paper | Paper coated with fines (5% of clean conductance) |
|---|---|---|
| 0.5 cm | 0.6 mL/s | 0.03 mL/s |
| 1 cm | 2.2 mL/s | 0.11 mL/s |
| 2 cm | 8.9 mL/s | 0.44 mL/s |
| 3 cm | 20 mL/s | 1.0 mL/s |

Compare bed flow of 0.5–3 mL/s (Figure 3, `fig/fig3_bypass.png`).

![True bypass versus head](../fig/fig3_bypass.png)

### This reconciles facts 7 and 14

Chapter 1 flagged an apparent contradiction: Gagné computes bypass at up to 66% of output [33], while a careful hobbyist taped the corrugations of a wave paper flat and measured no change in flow or extraction yield [53].

Both are correct, at different points on the same curve:

- **Gagné's regime:** fine grind (bed flow 0.5 g/s), meaningful head, and — crucially — he is reasoning about the leak as a persistent feature. At 2 cm of head on clean paper the leak is 9 mL/s, vastly more than the bed; even at 5% conductance it is 0.44 mL/s against a 0.5 mL/s bed, i.e. **47% of output**.
- **The taping test's regime:** a flat brewer at low head, after the paper has been coated with fines by the brew itself. At 0.5–1 cm and 5% conductance the leak is 0.03–0.11 mL/s against a bed flowing 2 mL/s — **1.5–5% of output**, indistinguishable within measurement noise.

The reconciliation also yields a *prediction*: **the most bypass-prone moment of any brew is the first main pour, when the paper above the bed is clean and the head is at its highest.** Bypass should decline through a brew even at constant head. That is directly testable with the dye method (experiment E15) and is, to my knowledge, unmeasured.

### The 5% figure

The fines-coated conductance factor is the weakest constant in this chapter — it is chosen to bracket the two observations above rather than measured. It is plausible from deep-bed filtration (Chapter 3 §3.4): a paper is a surface filter, so retained material sits directly on the pores and β s grows rapidly. But it should be regarded as **[conjecture]** until E15 measures it.

---

## 5.4 Base restriction: when the paper, not the bed, sets the flow

### Comparing resistances

Per unit area, the flow resistance of a layer is (thickness / permeability):

- **Paper:** t_p/k_p = 2 × 10⁻⁴ / 10⁻¹² = 2 × 10⁸ m⁻¹
- **Bed:** L/k = 3 × 10⁻² / 1.5 × 10⁻¹¹ = 2 × 10⁹ m⁻¹

**[derived]** The bed is about **ten times more resistive than clean paper of equal area.** A full-area base is therefore never the restriction, and "the filter is slowing my brew" is usually wrong as stated.

### When it becomes the restriction

Paper dominates when its *effective open area* is a small fraction of the bed's, or when its conductance drops:

1. **Small hole count.** A Kalita Wave's three ~5 mm holes give ~0.6 cm² of drainage against a ~30 cm² bed — a 50× area reduction. Multiply the paper's per-area resistance by 50 and it becomes 10¹⁰ m⁻¹, five times the bed's. The paper is now the dominant restriction. Worse, a flat paper *sags* onto those holes, so the effective area is smaller still and variable.
2. **Fines coating.** A 5–20× conductance loss over a brew (§5.3) can move the paper from one-tenth of the bed's resistance to roughly equal.
3. **A narrow spout.** Chemex's single channel and a Melitta single hole work the same way as the Kalita's three.

### What that regime feels like

Once the base restricts:

- the bed floods and the head rises until the outlet passes the incoming flow;
- **contact time is set by the outlet, not by the grind** — grinding finer barely changes the brew time, it just changes how much water stands on top;
- the bed spends most of the brew as a flooded column, i.e. closer to an immersion with a slow drain than to a percolation;
- and, if the wall is also a sink, that standing head is now driving path 3 (§5.3) at h².

**This is the Kalita Wave's actual design.** Its famed consistency comes from operating in the flooded, outlet-limited regime, where technique matters less because the bed is not doing the flow control. Its famed stalls come from the same source: when fines coat those three small holes, the only restriction gets worse with no reserve capacity. And its "wave" paper is simultaneously the thing that keeps the sidewalls open (helping) and a head-driven bypass path (hurting).

Kono's design is the deliberate, elegant version of the same idea: smooth upper wall so the paper seals and the wall is not a sink, ribs only near the apex so the outlet stays open. The result is forced base-path flow with a flooded upper bed — "immersion-like," exactly as Kono says. Hario's Mugen ("one pour") is the same logic with no ribs at all.

---

## 5.5 Grind sensitivity: why a leaky cone stops responding

Now combine §5.2, §5.3 and §5.4 in one picture. Figure 4 (`fig/fig4_grind_sensitivity.png`) shows total flow out of a 20 g V60 under a 2 cm head as a function of bed permeability (i.e. of grind).

**[derived]**

| Bed permeability | Sealed wall (bed only) | Leaky wall (bed + edge path) | Leaky + fines-coated bypass |
|---|---|---|---|
| k = 3 × 10⁻¹² (fine) | 0.49 mL/s | 1.22 mL/s | 1.66 mL/s |
| k = 1 × 10⁻¹¹ (medium) | 1.64 mL/s | 3.09 mL/s | 3.53 mL/s |

Two effects: the edge path roughly doubles flow at any grind, and the bypass adds a **grind-independent floor** of ~0.44 mL/s. At the fine end, a third of the output of the leaky cone never touched coffee. Push finer still and the floor dominates entirely: **brew time stops responding to grind.**

![Grind sensitivity: sealed versus leaky wall](../fig/fig4_grind_sensitivity.png)

### The Sibarist paradox, explained

This is exactly what Prima Coffee reported: "we kept grinding finer and finer without significant difference in that final brew time," hitting an extraction ceiling before reaching their grinder's finest setting [52]. A more permeable paper raises k_p, which does two things at once: it shortens L_p (so the bed is less shielded) and, more importantly, it **raises the bypass floor proportionally**. Sibarist's own copy describes the same physics approvingly — "the pouring speed and turbulence have a direct effect on the filter's flow and drawdown" and "minimises liquid retention… even with fine grinds" [64]. Of course the pour controls the flow: the pour sets the head, and the leak goes as h².

The practical consequence is the opposite of the marketing promise for anyone chasing extraction: you can grind finer, but a growing share of the water is bypassing, so the extra fineness raises fines-in-cup faster than it raises bed contact. In a **sealed** brewer, a fast paper is pure gain — there is no floor for it to raise.

---

## 5.6 Cone angle, depth, and the Deep 27

For a fixed dose, bed volume is fixed, so in a cone of half-angle α, depth scales as L₀ ∝ (tan α)^(−2/3).

**[derived]** A 27° cone (Cafec Deep 27, half-angle 13.5°) versus a 60° cone at the same dose:

- **Depth ratio: 1.79×.** A dose that makes a 3 cm bed in a V60 makes a 5.4 cm bed in a Deep 27.
- **h/L₀ is 1.79× smaller** for the same standing head, so by Figure 2 the flux is markedly more uniform under head.
- **Péclet rises** with depth: 1.79× the plug-flow character and 1.79× the depth-filtration path length (λL in Chapter 3 §3.4), so fines are captured internally rather than reaching the paper.
- **Bed-line perimeter falls** by about 25% at equal dose, so true bypass per cm of head falls proportionally.
- **But wall area per unit bed volume rises**, so if the wall is a sink the edge path becomes a larger share. Cafec's response is visible in the product: they grade the rib height toward the base so drawdown does not collapse, and specify a dedicated paper [56].

Cafec's own framing — "by making this angle sharper, the layer of coffee grounds is made taller… pour into the centre and the ideal extraction speed is easily achieved" [56], with recipes targeting 1.40% TDS and 19–21% EY at 10 g doses [57] — is consistent with this. The model's gloss: **the Deep 27's virtue is depth, and depth is available to any brewer that keeps L₀ ≥ 3 cm at the dose you actually brew.** For single-cup doses a 60° cone gives a shallow bed, which is the real problem the 27° angle solves; at 30 g doses a V60 is already deep and the advantage shrinks.

---

## 5.7 Wall texture, translated

Wall texture sets λ_w and its **azimuthal uniformity**. It does nothing else. It does not touch the chemistry, the particle, or the ceiling.

| Wall type | Brewers | λ_w | Predicted behaviour at fixed recipe |
|---|---|---|---|
| Smooth, paper adheres when wet | Chemex, Hario Mugen, April, Orea + flat paper, Kono upper wall | ~0 | Base-only sink; uniform flux at any head; no bypass; flow set by base openness |
| Concave grooves, paper pressed in | **Hario Alpha** — 24 grooves of varying length, larger outlet, "close-fitting" [47] | low | Small, intermittent leak; open base; behaves closer to sealed than classic |
| 12 spiral ribs | **Hario V60 classic** | mid | Leak concentrated on 12 channels → azimuthally *uneven*; sensitive to where you pour and to head |
| 72 fine ribs → 9 at base | **Hario V60 Neo** [46] | high, uniform | Uniform circumferential leak; faster; more edge + bypass; **lower EY and TDS at the same grind**; more repeatable because no sector can seal |
| Ribs at the apex only | Kono | ~0 above, high at apex | Sealed upper wall forces base path; flooded; slow; "immersion-like" |
| 20 pleats | Origami (cone paper) | high | Large channels; fast; high edge share; bright and thin at the same grind |
| Petal grooves, graded height | Cafec Flower, Deep 27 | mid-high, tuned | Designed leak profile to hold a target drawdown |
| Faceted "crystal" panels | Timemore Crystal Eye, B75 sides | mid | Distributed shallow channels; with an open base, the wall leak is the only restriction beyond the bed |
| Wave paper on a smooth wall | Kalita Wave, B75, Orea + wave | mid-high above the bed | The paper's corrugations *are* the air channel; leak ∝ h²; but fines caught on upper waves keep the base cleaner [53] |
| Mesh / perforated | Able Kone, Stagg XF metal | — | Not a paper system; fines pass to cup |

### The Neo/Alpha/classic debate, resolved as far as the evidence allows

The model makes sharp, falsifiable predictions at a **fixed** recipe:

- **Neo** (high, uniform λ_w): fastest drawdown, **lowest EY and TDS**, more edge washing, more bypass, and the **lowest brew-to-brew variance** because a uniform leak has no sector that can randomly seal or clog.
- **Classic** (mid, 12-fold λ_w): intermediate speed, intermediate EY, and the **highest sensitivity to pour placement and head**, because the leak is concentrated on twelve channels whose engagement depends on where the paper is pressed and how deep the water is.
- **Alpha** (low λ_w, open base): slowest, **highest EY**, most body, least bypass.

Every one of these matches what is reported. Hario's own copy for the Neo says it "maximizes bypass" and "maximizes drainage, reducing the risk of over-extraction," producing "a faster flow that produces a clean cup" [46]; reviewers independently describe faster drawdown, "higher amount of bypass," cleaner cups, reduced bitterness and better consistency [43][45]; one review explicitly notes the walls "lift away from the filter slightly more, creating additional air channels around the sides… allow[ing] more water to move around the coffee bed" [45]. Hario Taiwan's Alpha copy emphasizes a close-fitting paper and a larger outlet [47] — the opposite design intent.

**The crucial point.** Lower EY at fixed recipe means, by Frost's sensory mapping [4], less bitterness and more perceived sweetness and clarity. So "the Neo's ribs make a cleaner, sweeter cup" and "the Neo's ribs lower the extraction yield" are, on the current evidence, *the same statement*. The model says the second is the mechanism and predicts that **at matched EY and matched turbidity the three drippers are indistinguishable.** Nobody has run that comparison. Experiment E13 is designed to.

---

## 5.8 Paper

### The only quantitative dataset

Gagné's microscope-and-caliper study [35] remains the only systematic measurement of coffee filter properties. Key results (Figure 7, `fig/fig7_filters.png`):

**Thickness** (over 700 caliper measurements): Chemex unbleached 167 ± 23 µm, Hario unbleached 203 ± 21, Hario tabbed 206 ± 21, Cafec 207 ± 21, Chemex bleached 210 ± 22, Hario tabless 242 ± 22, Aeropress 120 ± 22, cloth 690 ± 22 µm.

**Pore structure:** pores are irregular gaps between fibre piles, not punched holes. **Pores above ~20 µm carry most of the flow**, because flow per pore goes as the Sampson term r³ (thin-filter limit) plus a Poiseuille term r⁴/t (tube limit). Unbleached papers showed *more uniform* pore distributions than bleached ones.

**Water-only flow rate** (six replicates each, 150 g at 25 °C through a rinsed filter in a Hario Switch): Cafec 5.79 ± 0.03, Hario tabless 6.89 ± 0.05, Chemex bleached 7.23 ± 0.02, Chemex unbleached 9.82 ± 0.02, Hario tabbed 11.03 ± 0.02, Hario unbleached 15.3 ± 0.1, V60 cloth 18.1 ± 0.3, Osaka metal 67.8 ± 0.6 mL/s.

**Leachables:** bleached Hario papers gave 0 ppm into distilled water after a 3-minute soak; Cafec 1 ppm; Hario unbleached 5 ppm. A 150 g hot rinse removed all detectable leachables even from unbleached paper.

![Measured filter flow and thickness](../fig/fig7_filters.png)

### The most important thing in that dataset

Gagné found that **measured flow did not track the idealized pore-based prediction**, and attributed the mismatch to how the paper adheres to the walls of the V60 and to water preferentially following crepe valleys [35].

In this chapter's language: **the dominant term in a filter's measured flow rate is λ_w, not the paper's pore structure.** A "fast paper" in a cone is largely a paper that holds itself off the wall. That reframes the whole filter-comparison genre: those numbers are brewer-plus-paper measurements, and they will not transfer to a sealed-wall brewer.

Independent support: the Coffee Compass found a non-tabbed Japanese Hario filter consistently 30 seconds *faster* than a Cafec Abaca in identical brews, attributing it to the Abaca's tighter crepe versus the looser, thicker Hario [65] — a fit-and-crepe explanation, not a porosity one.

### Wave versus flat, decided on mechanism

In a flat-bed brewer this is a λ_w choice with a clogging trade-off:

- **Wave papers** hold themselves off the wall: λ_w is mid-high, so head-driven bypass exists; but the corrugations present extra area above the bed that catches fines before they reach the base, keeping the base open. The hobbyist who taped the waves flat made exactly this observation: the wave's unfolded area exceeds the brewer's inner wall area, so it intercepts more fines and the outlet is less likely to clog [53].
- **Flat papers** seal: λ_w ≈ 0, no bypass, uniform flux at any head; but all fines go to the base, so a fine grind can stall spectacularly — ten-minute drawdowns in an Orea are documented [54].

Orea's own guidance embodies the trade: their recipes are timed for a flat paper with the Negotiator, and they instruct users to **grind finer** when switching to Wave or Sibarist FAST papers [55] — i.e. to compensate for a leakier, faster configuration.

### Paper rules that follow

1. **In a cone**, paper choice is mostly a λ_w choice. Expect "faster paper" to mean "leakier."
2. **In a sealed-wall or cylinder brewer**, the paper is a disc at the base, and only three properties matter: thickness (clogging capacity — a thick paper is a depth filter with reserve, a thin one is a surface filter that blinds), pore uniformity (no local fast spots), and full-area support. Gagné's suggestion of a thick lab-grade paper such as Whatman 113 for filter coffee is well-founded on that logic.
3. **Rinse with ≥150 g of hot water** if using unbleached; bleached papers need no rinse for taste, though rinsing still preheats and seats the paper [35].
4. **Thickness beats pore uniformity for clogging resistance** — Gagné's own follow-up observation was that his clogging index did not track real-world behaviour, and that thicker filters resist clogging better than the pore statistics suggest [35].

---

## 5.9 Material and thermal mass

### The bloom is a mixing problem

The temperature that matters is the slurry temperature during the first pour, because that is when the kinetic-pool clock starts and the fast pool dissolves. Energy balance on the bloom:

  T_slurry = [m_w c_w T_w + f C_b T_b + m_c c_c T_c + m_p c_p T_c] / [m_w c_w + f C_b + m_c c_c + m_p c_p]

with 60 g of water at 94 °C, 20 g of coffee and 1.4 g of paper at ambient, and f ≈ 0.6 the fraction of the brewer's heat capacity C_b that participates within the bloom's ~30 s (from thermal penetration depth √(κt) ≈ 2–4 mm for ceramic and plastic).

**[derived]** (Figure 5, `fig/fig5_thermal.png`)

| Brewer | Heat capacity | Not preheated (22 °C) | Rinse-preheated (~60 °C) | Preheated to 85 °C |
|---|---|---|---|---|
| Tritan Neo (~60 g) | 78 J/K | 77 °C | 82 °C | 85 °C |
| Plastic V60 (~80 g) | 104 J/K | 74 | 81 | 85 |
| Glass V60 (~300 g) | 225 J/K | 65 | 78 | 85 |
| Ceramic V60 (~330 g) | 330 J/K | 59 | 75 | 85 |
| Stainless (~200 g) | 100 J/K | 74 | 81 | 85 |

![Bloom slurry temperature by brewer and preheat](../fig/fig5_thermal.png)

### What this settles

The material argument is **entirely real for a cold brewer** — 18 °C between a Tritan Neo and a cold ceramic V60 on the first pour — and **almost entirely absent after a proper preheat**. That is exactly what careful shop measurements find: Andytown ran 18 brews across plastic, glass and ceramic and measured differences of only 2–4 °F in finished brew and bed temperature [58]; Vibrant Coffee Roasters ran blind tastings of copper versus plastic and found no discernible difference, noting the copper felt extremely hot to the touch, implying similar brew temperature [59].

Steady-state losses are secondary: a single-wall Tritan cone loses roughly 7 W to the room, about 1 °C over three minutes for 300 g of slurry, while **evaporation from the open surface runs 20–30 W** — several times more. A lid or a dispersion screen therefore does more for thermal stability than insulation does.

**Rule: preheat the mass, cover the surface, then stop arguing about material.** Hario's marketing for the Neo — "ultra-thin Tritan walls minimize heat loss" [46] — is true and is worth about the same as remembering to rinse a ceramic brewer with hot water.

---

## 5.10 Brewer-by-brewer predictions

| Brewer | Bed | λ_w | β_b | Model prediction at a fixed recipe | Consistent with reports? |
|---|---|---|---|---|---|
| Chemex | 60° cone | ~0 | low | Sealed + paper-limited: flooded, long contact, uniform, very clean (thick paper) | ✔ |
| Hario Mugen | 60° cone | ~0 | mid | Sealed; single-pour design; uniform; slower | ✔ (Hario's stated intent) |
| Kono | 60° cone | ~0 upper, high apex | mid | Forced base path; flooded upper bed; slow; "immersion-like" | ✔ (Kono's stated intent) |
| Melitta 1-hole | wedge | low | very low | Paper-limited flooded wedge | ✔ |
| V60 classic | 60° cone | mid, 12-fold | high | Uniform only at low head; edge share 45→70% with head; pour-sensitive | ✔ "rewards technique" |
| **V60 Neo** | 60° cone, wider | high, uniform | high | Faster; lower EY/TDS at same grind; cleaner, less bitter; more repeatable; more bypass | ✔ [43][45][46] |
| **Hario Alpha** | 60° cone | low | high (larger outlet) | Slower; higher EY; more body; closer to sealed | ✔ design intent [47] |
| Origami (cone paper) | cone | high | high | Fast, bright, high edge share | ✔ |
| Cafec Deep 27 | 27° cone | mid, graded | mid | 1.8× deeper bed; uniform under head; depth-filtered; slower | ✔ "sweet, rich, 1 cup" [56][57] |
| Kalita Wave | flat, 60° walls | mid-high | low (3 holes + sag) | Stall-prone base **and** head-driven bypass; forgiving only at low head | ✔ notorious |
| April | flat, smooth | ~0 | high | Sealed + open base: bed-limited uniform plug flow; near the optimum | ✔ [63] |
| Orea V3/V4 + flat paper | flat, smooth | ~0 | user-selected bottoms | Sealed; base openness is literally a dial; fine grinds stall on the base | ✔ [54][55] |
| Timemore B75 | flat, 75° walls | mid | very high (10 ribs) | Open base never limits; leak only via wave paper; 10% less bypass per cm than 60° walls | ✔ "forgiving" [60][61] |
| Fellow Stagg [X] | flat, ribbed, insulated | mid | low-mid | Insulation aids bloom; ribbed leak + small holes → variable; Gagné measured a wider EY spread than a V60 [38] | ✔ |
| Tricolate / Pulsar / LVL-10 | cylinder | 0 | ~1 | Uniform at any head; zero bypass; grind sets flow; EY 24–26% attainable; astringency if the bed is too coarse to depth-filter | ✔ [50][51][66] |
| AeroPress | cylinder | 0 | ~1 (cap) | Sealed wall, full-area disc, forced drain at 0.25–0.5 bar [91]: a hybrid whose displacement pass overcomes paper blinding; passes more colloid than gravity | ✔ |
| Espresso basket | cylinder, 2 cm bed | 0 | ~1 (perforated) | Sealed, full-area, pump-driven at 9 bar; the bed compresses 100× and regulates the flow [85]; oil and fines pass [92] | ✔ |
| Hario Switch (immersion mode) | V60 body | mid | high | On opening, pooled liquor leaves substantially via wall paper rather than the bed → poor displacement → EY closer to pure immersion | **untested — E16** |

---

## 5.11 Pressure test against industry claims

| Claim | Verdict | What the physics adds |
|---|---|---|
| "Ribs create air channels for faster, more even flow" (Hario) | Faster yes; even only azimuthally | Ribs make the wall a sink, which is *less* even radially at any head (§5.2). The Neo's 72 ribs fix the azimuthal unevenness of 12 at the cost of more leak |
| "Smooth walls create a vacuum that slows flow" | Right effect, wrong name | No vacuum: the wall stops being a sink, so the base becomes the only exit and the base's open area sets the flow (§5.4) |
| "Bypass dilutes and causes astringency" (Gagné) | Correct, with a scale | Q ∝ P h² k_p,eff; dominant at fine grind, high head, clean paper; negligible at coarse grind, low head, coated paper |
| "Taping the waves changed nothing" [53] | Correct in that regime | Low head + coated paper = the bottom curves of Figure 3 |
| "Sibarist lets you grind finer for more extraction" | Half true | It raises the bypass floor; brew time decouples from grind (§5.5). In a *sealed* brewer the claim is fully true |
| "Flat beds are more forgiving" | Correct | Uniform L → uniform flux at any head. Remaining failure modes are base restriction and wave-paper leak |
| "Conical baskets give higher TDS than flat" [48] | Measured | Same dose and flow, hence same mean residence — so the difference is in *wetting coverage*: a spray head fully wets a funnel, incompletely wets a wide flat basket's perimeter. **[conjecture]**, since the study did not report wetting data |
| "A deeper column cut astringency in the Pulsar" [50] | Correct, and generalizable | In a sealed brewer head is harmless to uniformity and buffers pour energy; astringency there comes from a bed too coarse to depth-filter, fixed by grinding finer — which is what users found |
| "Ceramic tastes different from plastic" | Only when cold | 18 °C bloom difference cold, ~1 °C preheated (§5.9) |
| "The 60° angle gives the most even extraction" (Hario) | No | Angle sets depth-per-dose and perimeter-per-dose. Evenness comes from a sealed wall or a flat bed |
| "Kalita's three holes give consistent flow" (Kalita) | Backwards | The three holes are the restriction; consistency comes from the flooded regime that restriction creates, at the price of stalls |
| "Wall contact surface changes flavour" (Winton, Timemore) | Through EY and uniformity; not directly | Predicted null at matched EY and turbidity (E13). Untested |

---

## 5.12 Summary of the geometry chapter

- Every brewer has one source and one or more sinks; water takes the base path, the edge path, or true bypass. **A sealed wall eliminates the latter two; a flat bed eliminates the edge path.**
- Two numbers — wall leakiness λ_w and base openness β_b — locate any brewer and predict most of its behaviour.
- **A sealed cone is uniform at any head; a leaky cone is uniform only at zero head**, with the outer 30% of radius taking 45% of the flow at zero head and 70% at a two-centimetre head.
- **Q_bypass = [k_p/(μ t_p)] ρg P h² / (2 sin θ)** — quadratic in head, linear in perimeter, nearly independent of wall angle. Clean paper leaks ~9 mL/s at 2 cm; fines-coated paper ~0.44 mL/s. This reconciles the two opposed measurements in the literature.
- The bed is ~10× more resistive than clean full-area paper; the paper becomes the restriction only through small hole area, sagging or fines — which is the Kalita's design and its failure mode in one.
- A leaky wall plus a permeable paper creates a grind-independent flow floor, which is why brew time stops tracking grind with fast filters.
- Wall texture sets λ_w and its azimuthal uniformity; it is the whole of the Neo/Alpha/classic difference, and the model predicts they converge at matched EY.
- Filter flow-rate rankings are brewer-plus-paper measurements dominated by wall fit, not by pore structure.
- Material matters ~18 °C cold and ~1 °C preheated; evaporation exceeds wall loss.
{% endraw %}

---

[← 4 · Transport: displacement, fines, agitation, gas — and the four regimes](/theory/04-transport/) · [Contents](/theory/) · [6 · A brewer derived from the model: PFB-1 →](/theory/06-brewer-design/)
