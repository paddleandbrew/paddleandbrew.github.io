---
title: "Chapter 6 — A brewer derived from the model: PFB-1"
permalink: /theory/06-brewer-design/
excerpt: "A Physical Theory of Pour-Over Extraction and Brewer Geometry, chapter 6."
toc: true
toc_sticky: true
author_profile: false
sidebar:
  nav: theory
---
{% raw %}
Chapter 5 gave two design parameters and three flow paths. This chapter asks what a brewer looks like if you pick the parameters from the physics rather than from tradition, and then honestly assesses what that exercise is worth — including the fact that it converges on brewers that already exist.

---

## 6.1 Design objectives, in priority order

1. **Uniform flux per unit bed area at any head.** From Chapter 5 §5.2: this is the difference between a cup that is evenly extracted and one that is simultaneously over-washed at the ring and under-flushed at the core.
2. **Zero bypass.** From §5.3: eliminate the h² term entirely rather than managing it.
3. **Flow rate settable independently of grind.** From §5.5: today, grind is forced to do double duty as the extraction-rate control and the contact-time control. Separating them removes the central confound in every brewing experiment.
4. **A settled bed under pour.** From Chapter 4: keep the deposition profile intact, no cratering, no fines resuspension.
5. **Efficient retained-liquor displacement.** From §4.1: plug flow at high Pe recovers 2–3 EY points that an immersion loses.
6. **Thermal stability.** From §5.9: the bloom temperature is what matters; evaporation exceeds wall loss.
7. **Every dimension chosen by a stated rule**, so the design is falsifiable rather than a matter of taste.

---

## 6.2 The geometry, with the reason for each choice

### Right cylinder, impermeable double wall

**Why a cylinder.** Uniform bed depth is the only shape for which flux is uniform without relying on a sealed wall (§5.2), and a sealed wall makes it uniform regardless. Taking both gives a design that is uniform under any operating condition rather than only at low head.

**Why double-walled.** An air gap or vacuum between an impermeable inner wall and an outer shell drops steady-state loss from ~7 W to ~1 W. Modest, but free.

**Why micro-texture the inner wall (0.3–0.5 mm scale).** Chapter 3 §3.6: against a perfectly smooth wall, particles cannot pack densely, creating an annulus ~2 particle diameters thick (≈1.2 mm for a 600 µm grind) of elevated porosity and faster flow. At 52 mm internal diameter this ring is 9% of the bed area. A shallow texture at a scale comparable to the particle disrupts the ordered near-wall layer. **This is the one physically justified role for wall texture on a sealed wall, and it is the opposite of a rib: it must not create a continuous axial channel.** **[derived]**, and the weakest of the geometry arguments — the wall effect is well established in packed-bed literature but has not been measured for coffee.

### Internal diameter 52 mm; bed depth 23–34 mm

**The sizing rule.** Dry bulk density ≈ 0.42 g/mL; grounds swell about 40% on wetting; so wet bed volume ≈ 3.3 mL/g. For a 52 mm bore (area 21.2 cm²):

| Dose | Wet bed volume | Bed depth L | L/D | Pe ≈ L/α |
|---|---|---|---|---|
| 15 g | 50 mL | 23 mm | 0.45 | 23 |
| 18 g | 59 mL | 28 mm | 0.54 | 28 |
| 22 g | 73 mL | 34 mm | 0.66 | 34 |
| 30 g | 99 mL | 47 mm | 0.90 | 47 |

**Why this range.** Pe in the mid-20s to mid-30s keeps the bed firmly in plug-flow behaviour (≈12–17 tanks in series, Chapter 3 §3.3), and bed depth of 25–35 mm gives enough path length for internal capture of fines (λL in the deep-bed filtration model, §3.4) that the base paper is protected. Going narrower (45 mm bore) buys more Pe but raises the wall-effect fraction to 11% and slows flow; going wider (65 mm) gives a shallow, fast, poorly self-filtering bed.

### Base: full-area support plate, ≥60% open, 1 mm holes, with an edge-clamped thick disc

**Why full-area and ≥60% open.** From §5.4, the bed is ~10× more resistive than clean paper of equal area, so a full-area base can never be the restriction; at 60% open it is still 6× less resistive than the bed, leaving headroom for the paper to coat with fines during the brew without becoming the controlling resistance.

**Why a rigid plate.** This is the Kalita's failure mode designed out: a flat paper over open holes sags into them, cutting the effective area and making it variable brew-to-brew. A rigid perforated plate holds the paper flat and fixes the open area at a known value.

**Why a thick disc (≥300 µm, or two stacked).** Gagné found thickness predicts real-world clogging resistance better than pore statistics do [35]. A thick paper is a depth filter with reserve capacity; a thin one is a surface filter that blinds abruptly.

**The edge clamp is the single point of failure.** If the disc's edge is not sealed against the wall, you have re-created an edge path and undone objective 2. A compressed silicone gasket ring at the disc perimeter is the whole of the zero-bypass claim.

### Outlet: needle valve with a calibrated mL/s scale

Total flow is set by resistances in series:

  Q = ρg(h + L) · A / [ μ(L/k + t_p/k_p) + R_valve ]

**Why a valve.** The valve can only *reduce* flow below the bed-limited maximum, never raise it. So the workflow becomes: choose grind for the fastest brew you would ever want, then dial the valve to the contact time you actually want. **Grind is now free to be a uniformity and ceiling decision (Chapter 2) rather than a timing decision.** That is the single biggest experimental benefit of the design.

If you close the valve below the bed's natural flow, the bed floods and the brewer becomes a user-selectable hybrid — steep then drain — with the displacement advantage of a sealed plug-flow bed preserved for the drain phase.

**Why not add pressure?** A plunger would turn PFB-1 into an AeroPress; a pump into an espresso machine. Both move the design out of the gravity regime, where the bed is the restriction and drag is ~40× the bed's weight, into one where compaction dominates and Channel E is promoted (Chapter 4 §4.6). That is a different product with different goals. PFB-1 is deliberately a gravity brewer: its whole argument is that with the wall sealed and the base open, gravity plus a valve already gives you every control the theory identifies, without paying the compaction and colloid costs of pressure.

### Dispersion screen 1–2 cm above the maximum water level; column marks at 2 and 3 cm

**Why a screen.** From Chapter 4 §4.3: a pour delivers ~7 mW, but concentrated on one spot, where it craters. A screen converts a jet into rain, spreading the same energy over the full area and dropping local intensity by two orders of magnitude.

**Why a standing column.** In a sealed-wall flat-bed brewer head does not hurt uniformity (§5.2) and does not drive bypass (§5.3), so a 2–3 cm column is free — and it absorbs whatever momentum the screen did not. This is the deliberate version of what Pulsar users discovered empirically: astringency fell markedly when they kept the water level around an inch rather than the ~1 cm the published recipe suggested [50].

**Why marks.** Head is the variable that every other brewer's behaviour depends on and that nobody measures. Marking it makes it a recorded experimental parameter.

### Thermocouple port at bed level; screen doubles as a partial lid

Slurry temperature is the variable Chapter 5 §5.9 shows to be worth 18 °C and which almost nobody logs. The screen also halves evaporative loss, which exceeds wall loss.

---

![PFB-1 cross-section](../fig/fig9_pfb1.png)

## 6.3 What can be proved, and what cannot

Being explicit about the epistemic status of each claim is the point of the exercise.

**P1 — Uniformity. [derived, exact]** In a right cylinder with an impermeable wall, a uniform-potential free surface, and a base of uniform conductance, the Darcy potential satisfies Laplace's equation with boundary conditions that depend only on the axial coordinate. The unique solution is therefore one-dimensional, and the flux is uniform across the bed **at any head**. The only departures come from non-uniform permeability — the wall-effect annulus and fines heterogeneity — which the micro-texture and depth-filtration address.

**P2 — Zero bypass. [derived, conditional]** There is no path from the free surface to the outlet that does not traverse the bed. True by construction, conditional entirely on the edge clamp.

**P3 — Flow control. [derived, exact]** Series resistances add; the valve delivers any Q below the bed-limited maximum. Grind and contact time are decoupled.

**P4 — Displacement. [derived]** At Pe ≈ 30, passing the last two retained-liquor volumes (~100 g of a 300 g brew) leaves under 1% of the pore liquor behind, versus 13.5% for a churned bed (Chapter 4 §4.1). Worth roughly 1–2 EY points relative to a cone operated under head.

**P5 — Settled bed. [engineering judgement]** The screen-plus-column arrangement reduces impact energy at the bed to near zero. This is supported by user reports linking deeper columns to lower astringency in the Pulsar [50], not by a theorem or a measurement.

**P6 — Thermal. [derived]** Double wall: ~7 W → ~1 W. Screen: roughly halves evaporation. Real but second-order; the bloom preheat still dominates.

---

## 6.4 Where this converges, and what is actually new

**The design converges on the zero-bypass cylinder class that already exists**: Tricolate, Next Level Pulsar and LVL-10, with April and Orea-plus-flat-paper as the flat-bed cousins. It would be dishonest to present PFB-1 as an invention.

That convergence is the substantive result. **The optimum is already occupied, and the rest of the market consists of tunable compromises around λ_w and β_b.** That reframes the buying decision: a V60 is not "worse," it is a brewer whose wall is a designed leak and whose behaviour therefore depends on a variable (head) that its users mostly do not measure.

What the model adds beyond the existing class:

1. **A sizing rule** (L/D from Pe and depth-filtration) rather than a chosen form factor.
2. **The edge clamp named as the critical tolerance** — the one place where the zero-bypass claim is won or lost.
3. **A ≥60%-open rigid support plate with a thick disc**, sized from the paper-versus-bed resistance ratio.
4. **A calibrated valve as the contact-time control**, making grind a free variable.
5. **"Head is free" stated as a principle** in sealed brewers, with the column used deliberately as an energy buffer rather than tolerated.
6. **Wall micro-texture** to break the wall-effect annulus — which, note, is the *opposite* of a rib.
7. **Instrumentation as standard**: head marks and a thermocouple port, because the two variables the field most needs are the two nobody records.

---

## 6.5 Prototype in an afternoon

The design is testable without manufacturing:

- **Body:** an AeroPress tube with the plunger removed, standing on its cap. Sealed impermeable wall, a right cylinder, 62 mm bore — slightly wide, giving L/D ≈ 0.4 at 18 g; use 22–25 g to get into the target range.
- **Base:** the AeroPress cap is already a full-area rigid perforated plate. Two stacked AeroPress filters approximate the thick disc; the cap's thread provides the edge clamp.
- **Screen:** a 3D-printed or laser-cut perforated disc sitting on a shoulder 2 cm above the intended maximum water level, or a cheap stainless mesh disc supported on three tabs.
- **Valve:** a short silicone tube from the cap to an inline aquarium needle valve or a pinch clamp with a scale marked by water-only calibration.
- **Instrumentation:** a stick-on scale for head; a thermocouple through a small port or simply dipped between pours.

Calibrate the valve with water only (no coffee) at a standard head, recording mL/s per turn. That calibration curve is then the contact-time dial.

---

## 6.6 Predictions that would falsify the design argument

Against a V60 under a 2 cm head, with the same coffee and grind, PFB-1 should show:

| Prediction | Mechanism | Falsified if |
|---|---|---|
| EY higher by 1–3 points | No bypass + better displacement (§4.1, §5.3) | EY equal or lower |
| Drawdown **longer** | No edge path to short-circuit the bed | Drawdown shorter |
| Turbidity lower | Depth-filtration over a deeper, undisturbed bed | Turbidity equal or higher |
| Spent bed flat and uniform | P1 | Visible craters or a ring pattern |
| Triangle-discriminable from the V60 at the same recipe | The EY and turbidity differences above | Not discriminable — meaning the geometry changes nothing detectable |
| **Not** discriminable from the V60 once the V60 is ground finer to matched EY and its turbidity matched | The model's core claim that geometry acts through EY, uniformity and colloids rather than through chemistry | **Discriminable** — which would mean geometry has a selective effect the model denies, and Chapter 7's channel structure needs a sixth mechanism |

Against a Pulsar: **no difference beyond repeatability.** If PFB-1 beat a Pulsar substantially, something in the sizing rules is doing work the model does not credit, and that would be worth finding.

The last row of that table is the important one. It is the same test as E13 (Neo versus classic versus Alpha) and E6 (settled versus churned) — three different ways of asking whether brewer and technique differences survive matching on EY and colloid load. **If any of the three says yes, this document's central claim is wrong**, which is the property a theory should have.

---

## 6.7 Summary

- Objectives ordered from the physics: uniformity, zero bypass, decoupled flow control, settled bed, displacement, thermal stability, stated rules.
- Right sealed cylinder, 52 mm bore, 25–35 mm bed (L/D ≈ 0.5–0.7, Pe ≈ 25–35), full-area ≥60% open rigid plate, thick edge-clamped disc, needle valve, dispersion screen, 2–3 cm column, head marks, thermocouple port.
- Uniformity and flow control are exact results; zero bypass is conditional on the clamp; the settled-bed claim is engineering judgement.
- The design converges on Tricolate/Pulsar/LVL-10, and that convergence is the finding: the optimum is occupied and everything else is a compromise on two parameters.
- Prototype from an AeroPress, a mesh disc and a needle valve.
- The design's own falsification test is the same as the theory's: match EY and turbidity, and the differences should vanish.
{% endraw %}

---

[← 5 · Brewer geometry: where the sinks are](/theory/05-brewer-geometry/) · [Contents](/theory/) · [7 · The unified theory →](/theory/07-unified-theory/)
