---
title: "Chapter 12 — Where the model is weakest"
permalink: /theory/12-open-weaknesses/
excerpt: "A Physical Theory of Pour-Over Extraction and Brewer Geometry, chapter 12."
toc: false
author_profile: false
sidebar:
  nav: theory
---
{% raw %}
The assumptions this document leans on hardest, in rough order of how likely each is to be wrong, with the experiment that would test it.

**The wetting constants.** Chapter 4 §4.1b rests on a trapped-gas fraction borrowed from sand, a front suction estimated from grain size, a guessed share of the cross-section swept by the first front, and an empirical rate for the slow part of particle uptake. None has been measured in a pour-over bed. E22 would pin the first three in an afternoon.

**The fines-coating factor (5%).** Used in Chapter 5 §5.3 to reconcile Gagné's bypass arithmetic with the taped-waves null. It is chosen to bracket two observations, not measured. **[conjecture]** E15 measures it directly, and it is the single most valuable missing number in the geometry chapter.

**δ and φ.** A two-parameter fit to two endpoints of a supplementary figure with limited replication [1]. If δ is closer to 35 µm than 70, body is less grind-dominated than Chapter 2 claims. E2 is the test.

**D_eff.** Uncertain by an order of magnitude across published fits (10⁻¹¹ to 10⁻⁹ m²/s). The t₉₀ table could shift by 3× either way, which would change how coarse "too coarse" is. E7's fraction-TDS decay slope fits it directly.

**The parallel-column cone model.** It ignores lateral redistribution within the bed and streamline convergence near the apex. It gets flux per unit surface right, which is what matters for which coffee gets washed, but the velocity field is approximate. A 2-D Darcy solve with a Robin wall boundary would refine Figures 1 and 2 without changing their message. E5 tests the prediction directly.

**k_p ≈ 10⁻¹² m².** Inferred from one water-only dataset [35], and that dataset's own author notes his measured flows did not track his pore-based predictions — because wall adhesion dominates. So k_p is really a brewer-plus-paper quantity, which is awkward for a term meant to describe paper alone.

**The thermal participation fraction (f ≈ 0.6).** An estimate from thermal penetration depth. The *ranking* of brewer materials is robust; the absolute bloom temperatures in Chapter 5 §5.9 are ±5 °C.

**The split of the locked pool, and φ(roast).** The identity of the body-giving material is now cited rather than inferred [75][76][77], but the partition between the size-excluded (fracture-released) and insoluble (roast-released) sub-pools is not measured for any coffee; E2 at two roasts is the test. **The wall-matrix solubilization rate** — the third release mechanism — has no kinetic model here at all; it is asserted to be slow and roast-dependent, which is what the polysaccharide literature implies, but nobody has fitted it.

**Disturbance after the bloom counted only as a cost.** Chapter 4 §4.3b tells the reader to keep the bed still once the bloom is over. Park, Young & Mathijssen measured extraction rising with jet-driven mixing [104]. The mechanics agree; the valuation does not, and only one side has a published measurement. E21 with turbidity and a sectioned bed is the test.

**No feedback between flow and dissolution.** Chapter 7's Channel C lists what seeds uneven flow and nothing that amplifies it. Lee, Smith & Arshad's two-path model does, and explains the fine-grind fall in extraction without fines [105], in competition with the filtration account of Chapter 3 §3.4. Whether the feedback matters at gravity pressures is not known. E5 sectioned at two brew times would show it.

**Colloids treated as passengers.** Melanoidins are now known to bind aroma compounds [106][107], so this is no longer only a hypothetical. If colloids actively carry adsorbed flavour compounds rather than merely contributing turbidity and mouthfeel, then Channels D and E couple more tightly than Chapter 7 implies, and E6's turbidity-matching becomes harder to interpret.

**The Frost basket reinterpretation.** Chapter 5 §5.11 explains the measured flat-versus-cone TDS difference [48] as a **wetting-coverage** effect — a spray head fully wets a funnel but incompletely wets a wide flat basket's perimeter. That is **[conjecture]**; the study did not report wetting data, and I have no access to it.

**Brewer placements in Figure 8.** Qualitative. The Neo and Alpha positions rest on manufacturer descriptions and early reviews [43][45][46][47], not on measurements. E13 would replace them with data.

**PFB-1 is a design argument, not a device.** P5 (settled bed under the screen) is engineering judgement supported by user reports [50], and the whole thing is untested.
{% endraw %}

---

[← 11 · The experimental program](/theory/11-experimental-program/) · [Contents](/theory/) · [13 · Bibliography →](/theory/13-bibliography/)
