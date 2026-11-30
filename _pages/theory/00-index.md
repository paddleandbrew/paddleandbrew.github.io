---
title: "A Physical Theory of Pour-Over Extraction and Brewer Geometry"
permalink: /theory/
excerpt: "A physical theory of pour-over extraction and brewer geometry — Paddle & Brew research note."
toc: true
toc_sticky: true
author_profile: false
sidebar:
  nav: theory
---
{% raw %}
## Chaptered edition — Paddle & Brew research note, v3.10, 30 November 2026

This is the chaptered expansion of the v3 consolidated report. Each chapter is now a standalone page that explains its concepts rather than gesturing at them: where v3 said "Biot number ≫ 1," this edition derives the Biot number, gives its numerical value for coffee, and explains what each limit physically means.

### Reading order

| No. | Chapter | What it establishes |
|---|---|---|
| [01](/theory/01-what-a-theory-must-explain/) | The evidence base | Fourteen facts any theory must reproduce, with their provenance and evidence quality |
| [02](/theory/02-the-particle/) | The particle | Cellular structure, the wall as reservoir, six pools, diffusion timescales, the Biot argument (with its direct test), retardation, the fracture ceiling and the roast dial |
| [03](/theory/03-the-bed/) | The bed | Darcy's law, Kozeny–Carman and the Sauter mean, dispersion and Péclet, deep-bed filtration, **compaction by flow**, **temperature at the bed scale**, **immersion vs percolation vs hybrid as bed mechanics** |
| [04](/theory/04-transport/) | Transport | Retained liquor and displacement (derived), **wetting — how water enters a dry bed, and why the first drip is not about absorption**, fines settling vs advection, agitation energetics, **water delivery — pour rate and stream character as two independent knobs**, CO₂ inventory, temperature at the transport scale, **the four regimes including pressure brewing** |
| [05](/theory/05-brewer-geometry/) | Brewer geometry | Sinks and paths, the λ_w/β_b taxonomy, the cone model, the bypass law, base restriction, texture, paper, thermal |
| [06](/theory/06-brewer-design/) | A derived brewer | PFB-1: objectives, sizing rules, proofs, prototype, falsification tests |
| [07](/theory/07-unified-theory/) | The theory | The master statement with every clause anchored; six channels with what to measure; channels × regimes; the bed-state hypothesis in final form; eight failure conditions |
| [08](/theory/08-folklore-scorecard/) | Folklore audit | Forty claims, each with a mechanism and a verdict |
| [09](/theory/09-case-study-46/) | Case studies | **A:** 4:6 — why a well-tested method works and what its explanation gets wrong. **B:** a phase-ratio acidity recipe — the model's prediction, a reader's trial that falsified it, the column-depth mechanism that replaced it, and why two cups at the same TDS are not the same brew |
| [10](/theory/10-control-map/) | Control map | Cup targets → channels → actions; protocols per brewer class |
| [11](/theory/11-experimental-program/) | Experiments | SOPs, statistics, E1–E17 in full, run order |
| [12](/theory/12-model-history/) | Model history & weaknesses | What was wrong in v1 and v2, what is still fragile |
| [13](/theory/13-bibliography/) | Bibliography | 102 sources, grouped, with what each one contributes |

### Conventions used throughout

**Evidence tags.** **[measured]** = peer-reviewed or instrumented result, with the source. **[fitted]** = a model of mine fitted to someone else's published data. **[derived]** = follows from stated physics and stated parameters; the parameters are given so you can re-run it. **[practitioner]** = uncontrolled, n=1, or manufacturer claim. **[conjecture]** = my hypothesis with no data yet.

**Symbols.**

| Symbol | Meaning | Typical value here |
|---|---|---|
| R, d_p | particle radius, diameter | 300 µm, 600 µm |
| δ | fracture depth (thickness of the damaged outer shell) | 60–70 µm |
| φ | fraction of intact-cell solubles that can still diffuse out; **roast-dependent** | ≈ 0.5 at medium roast |
| R_d | binding retardation factor (species-specific) | ~1 for caffeine/acids; large for vinylcatechol oligomers |
| f_s | fractured-cell volume fraction of a particle | 0.55 at 600 µm |
| D_eff | effective intra-particle diffusivity | ~10⁻¹⁰ m²/s |
| k | bed permeability | 1–2 × 10⁻¹¹ m² |
| k_p, t_p | paper permeability, thickness | ~10⁻¹² m², 200 µm |
| ε | bed porosity | ~0.45 |
| μ | water viscosity at 90 °C | 3.15 × 10⁻⁴ Pa·s |
| Bi | Biot number (external vs internal transfer) | 20–100 |
| Pe | Péclet number (advection vs dispersion) | 25–35 |
| λ_w | wall leakiness (0 sealed, 1 free channel) | design parameter |
| Π | pour number = pour rate / bed drain rate at zero head; sets head | < 1 no head; ≫ 3 a dump |
| β_b | base openness (open area / bed area) | design parameter |
| E, E_max | extraction yield, maximum soluble fraction | 0.20, 0.30 |
| EY | extraction yield in percent | 18–26% |

**A note on what this document is.** It is a model with a test plan, not a set of conclusions. The parts marked [measured] are as reliable as their sources; the parts marked [derived] are only as good as the parameters, which are stated everywhere so they can be checked; the parts marked [conjecture] are there to be knocked down. Chapter 12 lists what was already knocked down in two previous versions.


### The model that runs it

The [Brew Simulator](/brew-simulator/) implements the bed, transport and particle physics of chapters 2 to 5 as a column model you can run in the browser. Where the two disagree, chapter 12 says which was wrong.
{% endraw %}

---

[1 · What a theory of pour-over must explain →](/theory/01-what-a-theory-must-explain/)
