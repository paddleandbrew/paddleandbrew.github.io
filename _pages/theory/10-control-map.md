---
title: "Chapter 10 — The control map: getting the cup you want"
permalink: /theory/10-control-map/
excerpt: "A Physical Theory of Pour-Over Extraction and Brewer Geometry, chapter 10."
toc: true
toc_sticky: true
author_profile: false
sidebar:
  nav: theory
---
{% raw %}
This chapter is the practical inverse of the theory. Chapters 2–7 ran forwards: here is a variable, here is what it does. This one runs backwards: here is a cup attribute, here is the channel that owns it, here is what to change.

Paddle & Brew's target is fruit-forward, sweet and clean, so that case is worked through in most detail; the levers for other targets are given so the map is usable in both directions.

---

## 10.1 Cup attributes and the channels that own them

### Acidity — full and ringing, rather than sour or muted

**Owner: Channel B (contact completeness), with water chemistry as a modifier.**

The distinction between *bright* and *sour* is not a difference in acid content; it is a difference in what accompanies the acids. A sour cup is one in which the kinetic pool has not completed: the small polar acids are out (they are fastest), but the mid-rate material that rounds them is not. This is the low-EY, high-TDS corner of the control chart, which Frost's panels associate with sourness and citrus [4].

So the instruction is not "extract less to keep the acidity." It is **complete the kinetic pool**:

- Keep the **coarse tail** below about 600 µm, so t₉₀ ≤ brew time (Chapter 2 §2.3). The coarse tail, not the median, is what determines whether the slowest particles finish.
- Give ≥3 minutes of wet time at 93–96 °C, or grind finer in a sealed brewer where you can do so without triggering bypass.
- **Water: alkalinity ≤ 30 mg/L** so bicarbonate does not buffer the perceived acidity away; hardness 50–70 mg/L, Mg-forward [16][30]. Alkalinity is the larger and better-established lever here; the Mg-versus-Ca flavour claim is plausible but not demonstrated in-cup.

### Sweetness

**Owner: Channels A and B together.**

There is no sweetness dial, because there is essentially no dissolved sugar: free monosaccharides sit an order of magnitude below taste threshold in every drip fraction [3]. Perceived sweetness is a **balance and aroma** phenomenon — it appears when acidity is complete but not dominant and when the harsh polymeric fraction has not built.

- Complete the kinetic pool (as above).
- **Do not chase 24% EY.** Target 20–22%, which on the current control chart is the region associated with sweetness and floral character at moderate TDS [6].
- Keep the per-particle contact-time distribution **narrow** — the same cup can read as sweet at 21% with a narrow distribution and as simultaneously sour and bitter at 21% with a wide one.

### Clarity

**Owner: Channels E and C.**

Clarity is the absence of colloid-borne turbidity and of over-washed fractions:

- **Settled bed after the bloom.** No late agitation (Chapter 4 §4.2).
- **Bed depth L₀ ≥ 3 cm**, so the bed depth-filters its own fines (Chapter 3 §3.4) rather than passing them.
- **Thick paper** — reserve capacity against blinding [35].
- **Sealed wall, or low head in a leaky one**, so the outer ring is not being scrubbed at 2× the mean flux (Chapter 5 §5.2).
- Consider sieving out the smallest fraction if your grinder produces a lot of it — test it, since it also costs body (E8).

### Restrained bitterness and astringency

**Owner: Channels A and C.**

- **A coarser-but-narrower grind beats a finer-and-wider one.** Bitterness and astringency ride on the wall-matrix material that fracture exposes, on the binding-retarded phenolic oligomers that long contact releases, and on fines, which have no kinetic pool at all.
- **Uniform flux**: sealed wall or flat bed, so no region is over-washed.
- **No bypass**, so you are never *forced* to grind finer to compensate for dilution — which is the trap in Gagné's arithmetic [33].
- Ratio 1:15–1:16.

### Body

**Owner: Channels A, D and E — the reverse settings.**

If a coffee needs more body:

- **Roast darker, or choose a coffee roasted more developed.** Body is wall-matrix material and roast sets how much of it is soluble (Chapter 2 §2.6) — this is the first lever, and for a light roast the only one that works.
- **Grind finer** (exposes more wall surface and releases the size-excluded pool). This is the second lever and the one most people reach for last.
- 1:17, to push the displacement channel.
- One late gentle swirl, accepting the fines cost.
- A thinner paper.

### Repeatability

**Owner: Channels C and F — and this is the attribute a shop should optimize first.**

- **Sealed wall or flat bed**, so head height stops being a hidden variable.
- **Open base**, so the flow is bed-limited and therefore predictable rather than paper-limited and therefore variable.
- **Preheat**, so bloom temperature is not a function of how long the brewer sat.
- **Head as a buffer, not a pressure** — in a sealed brewer, a standing column absorbs pour variation instead of amplifying it.

---

## 10.2 A diagnostic table: cup defect → likely cause

| What you taste | Most likely channel | What to check first |
|---|---|---|
| Sour and thin | B — kinetic pool incomplete | Coarse tail too large; brew too short; slurry too cold |
| Harsh but weak ("hollow") | C — high contact variance | Head too high in a leaky cone; channeling; wide PSD; bypass |
| Bitter and heavy | A — too many cells opened | Grind too fine for the brewer; high fines fraction |
| Dry, dusty astringency | E — colloids in the cup | Late agitation; shallow bed; thin/blinded paper; too-coarse bed failing to depth-filter |
| Flat, dull, "muted" | Water, then B | Alkalinity too high; or slurry temperature low |
| Inconsistent between brews | C and F | Leaky wall + variable head; unpreheated brewer; paper-limited base |
| Stalls | E → base restriction, and C (cake) | Fines coating the paper; agitation during flow; small hole area; cooling-driven viscosity rise; compaction under excess head (Ch. 3 §3.5) — if more head does not speed it up, grind coarser |
| Astringent, slow drawdown, thick fines cap and wall deposits | E + C via column depth | The final phase left too deep a column: compaction, a settling tank above the bed, and stranding on the wall. Split the last pour, or move to a flat bed where head is harmless (Ch. 9 §9.8.4) |
| Muddy at high temperature | E via wetting erosion | Hot water generates fines on wetting [83]; drop 5 °C or sieve the bloomed bed to confirm |
| Weak despite long brew | D and bypass | Leaky cone under head: water is arriving without touching coffee, and liquor is not being displaced |

---

## 10.3 Brewer-specific protocols

The single most useful thing the geometry chapter provides is that different brewer classes need **different rules**, and applying one class's rule to another is where most bad advice comes from.

### Leaky cones — V60 classic, Neo, Alpha, Origami, Cafec Flower, Deep 27

**Governing fact: head is the enemy** (Chapter 5 §5.2, §5.3).

1. Pour so the surface **never rises more than ~1 cm** above the bed. This is the whole game. The way to guarantee it is to pour at or below the bed's drain rate — **Π ≤ 1.5, i.e. 2–3 g/s for a typical 15–20 g bed** (Chapter 4 §4.3b) — from just below the stream's breakup height so the entry is rough and the jet is braked. Pulse if you must pour faster.
2. Expect edge washing regardless; do not try to fix it with grind.
3. Grind **coarser** than a sealed brewer would need, because you cannot use fineness without triggering the bypass floor.
4. Choose within the class by what you value: **Neo** for repeatability and clarity (uniform leak, lower EY), **Alpha** for extraction and body (low leak), **classic** if you enjoy technique having an effect, **Deep 27** for small doses where depth is otherwise unavailable.
5. Bloom 2.5× dose, one gentle stir, 30–40 s.
6. Never disturb after flow starts.

### Restricted-base flat beds — Kalita Wave, Melitta, Chemex

**Governing fact: the base is the restriction, and it degrades during the brew** (§5.4).

1. Either **fix the base** — a Sibarist Booster or equivalent support that keeps the paper off the holes — or accept operating in the flooded regime and stop fighting it.
2. If accepting the flooded regime: grind is no longer your timing control; ratio and dose are your main levers.
3. Keep the head as low as the flooding permits, because a leaky wave paper turns head into bypass.
4. Expect stalls to be a paper-blinding phenomenon; a fresh paper or a coarser grind fixes them, agitation does not.

### Sealed-wall or open-base flat beds — April, Orea with flat paper, Timemore B75

**Governing fact: you have bought uniformity; use it.**

1. **Use head freely** on April and Orea — it is not driving bypass, and it buffers your pour. On B75 keep it lower, since wave papers leak.
2. Grind finer than you would in a cone; there is no bypass floor to fight, so fineness buys extraction rather than dilution.
3. Watch for the opposite failure: a fine grind sending all its fines to a sealed base can stall hard (documented ten-minute drawdowns in an Orea [54]). Orea's own bottoms are the dial for this [55].
4. Bloom, one stir, then leave it alone.

### Zero-bypass cylinders — Tricolate, Pulsar, LVL-10, PFB-1

**Governing fact: the bed is the only path, so grind is the only flow control unless you have a valve.**

1. Grind **fine enough that the bed depth-filters** its own fines. The counterintuitive user finding — that going finer *reduces* astringency in a Pulsar [50] — is this effect: a finer bed captures more fines internally rather than passing them.
2. Use a **2–3 cm standing column** as an energy buffer. This is free here and it is what several users converged on independently [50].
3. Set contact time with the valve if you have one; otherwise with grind.
4. Never touch the bed.
5. Expect mid-20s EY to be reachable without astringency [51][66] — that is the point of the class.

---

### Pressure brewers — AeroPress, espresso

**Governing fact: the pump or plunger sets the flow, so grind is now purely an Access and Uniformity decision, and Channel E is the product** (Chapter 4 §4.6).

*AeroPress.*
1. Treat it as a short immersion followed by one forced displacement. Stir the immersion (it is a stagnant bath; Chapter 2 §2.4), then plunge steadily.
2. Grind medium-fine: the plunger overcomes paper blinding, so the stall that limits a Clever does not limit you.
3. The plunge is your displacement pass — one pore volume, done fast. A slow, even plunge is a sharper sweep (higher effective Pe) than a hard one.
4. Expect more colloid than a pour-over and less than espresso; a second paper if you want it cleaner.

*Espresso.*
1. Grind for contact time, not for pressure: ~250 µm is where the kinetic pool empties in 30 s.
2. Distribution and tamp are Channel C: uniform initial porosity is the whole game at 2,400× the gravity drag.
3. Pre-infuse: saturate the bed and let swelling finish before the load arrives [83][90].
4. Navigate by mass out, not by time or pressure [10].
5. Crema is CO₂ and oil, not extraction; do not tune for it.

---

## 10.4 The model's own protocol, from first principles

If you were starting from nothing:

1. **Brewer:** sealed wall or flat with an open base. This removes head from the list of things you must control.
2. **Grind:** as narrow as the grinder allows. **Control the coarse tail, not the median.** Sieve once to learn your fines fraction (<200 µm mass %) and your coarse tail (>800 µm mass %); those two numbers are worth more than the setting number.
3. **Bloom:** 2.5× dose in water, poured **hard, high, and everywhere** — bloom water stays where it lands, so cover the whole surface — — this is the one moment cratering is nearly free, since there is no flow to carry fines — 30–40 s, **one gentle stir or swirl.** The only agitation in the brew, and it is doing genuine mass-transfer work on the fast pool (Chapter 2 §2.4).
4. **Main pours:** distributed, low-energy delivery, **at a stated rate.** A screen or Melodrip, or a gooseneck at Π ≈ 1–1.5 from just below breakup. Low head in a leaky cone; a 2–3 cm column in a sealed brewer — but only with a broken stream or a screen, since a smooth jet is not braked by a column (Chapter 4 §4.3b.3).
5. **Never disturb the bed once flow has begun.**
6. **Temperature:** 95 °C or above, with the brewer preheated *by mass*, not rinsed for show. Temperature is free — no sensory cost at matched EY [2] — and it lets you grind slightly coarser, which narrows the effective PSD tail.
7. **Cover the surface** if practical; evaporation loses more heat than the walls do.
8. **Log three things every brew:** the flow curve (a late drop means fines reached the paper), spent-bed flatness (a photo; flat means uniform flux), and EY.

Point 8 is the one that compounds. None of the rest of this document is worth much without a record.

---

## 10.5 What to change first, if you change one thing

For most people, in order of expected effect per unit effort:

0. **State your pour rate, and keep the final column shallow.** Log g/s. A pour at or below the drain rate builds no head at all (Chapter 4 §4.3b); In a cone, the last phase's volume is a head specification — and head drives compaction, fines settling and wall stranding all at once (Ch. 9 §9.8.4). If one pour has to be large, make it an early one.
1. **Preheat properly.** Worth up to 18 °C of bloom temperature (Chapter 5 §5.9), free, and instantly removes a large hidden variable.
2. **Control the head.** In a leaky cone this is the single largest uniformity lever you have.
3. **Stir the bloom, and only the bloom.**
4. **Learn your grinder's fines fraction by sieving once.** It tells you more than any number of grind-setting experiments.
5. **Start logging EY.** Without it, every A/B comparison you run is confounded.

Everything else in this document is a refinement on those five.
{% endraw %}

---

[← 9 · Case studies: 4:6, and phase-ratio acidity control](/theory/09-case-study-46/) · [Contents](/theory/) · [11 · The experimental program →](/theory/11-experimental-program/)
