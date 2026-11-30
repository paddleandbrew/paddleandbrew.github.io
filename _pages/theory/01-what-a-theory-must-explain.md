---
title: "Chapter 1 — What a theory of pour-over must explain"
permalink: /theory/01-what-a-theory-must-explain/
excerpt: "A Physical Theory of Pour-Over Extraction and Brewer Geometry, chapter 1."
toc: true
toc_sticky: true
author_profile: false
sidebar:
  nav: theory
---
{% raw %}
A model of coffee brewing is worth having only if it is constrained. This chapter sets out the fourteen observations that any candidate theory has to reproduce, states where each comes from, and grades the evidence. Everything later in this document is judged against this list.

---

## 1.1 Why start with a constraint list

Coffee is unusually rich in confident, mutually contradictory explanations. The reason is that almost every brewing variable moves two or three things at once: grinding finer changes surface area, flow resistance, fines load and particle-scale uniformity simultaneously, so nearly any story can be told about a fine-grind result and none can be tested by that result alone.

The escape from this is to insist that a theory predict a *set* of observations it was not built to explain. The list below is deliberately mixed: some facts come from controlled sensory panels with dozens of trained tasters, some from instrumented physics experiments, some from a single careful hobbyist with a refractometer, and some from a manufacturer's marketing copy that happens to describe a mechanism. Each is tagged, and the tags matter — a theory that contradicts [measured] fact 3 is in trouble, whereas one that contradicts [practitioner] fact 13 may simply be exposing a folk belief.

---

## 1.2 The fourteen facts

### Facts about the particle and extraction chemistry

**1. Extraction is diffusion-limited inside the particle; the first-order rate constant scales as the inverse square of particle radius; and the film outside the particle does not matter.** **[measured]** Spiro & Selwood's caffeine infusion studies established the 1/R² scaling and that transport of solubles out of a grain is controlled by diffusion through its internal pore space [13]. Spiro & Page then tested the external film directly by coating rotating discs with sieved coffee and varying rotation speed: the rate constant was independent of speed, confirming the rate-determining step is inside the particle [78]. Jaganyi & Madlala measured the hindrance — intra-bean diffusivity roughly ten times below free water — and found the same factor of ~10 for caffeine and for ions as small as K⁺ [79], so the hindrance is geometric, not molecular sieving. *What a theory must do: reproduce the scaling, the interior control, and the common hindrance factor — and then say what they imply for a real particle-size distribution rather than a single size.*

**1b. Roasting increases the extractability of the cell-wall polysaccharides, and darker roasts put more of them in the cup.** **[measured]** Nunes & Coimbra's characterization of the high-molecular-weight fraction of coffee brews shows roasting depolymerizes and debranches galactomannans and arabinogalactans, converts wall polysaccharides that are water-insoluble in the green bean into extractable material, and that the amount of galactomannan in the brew rises with roast degree for both arabica and robusta [75][76][77]. The melanoidins are covalently bound to those polysaccharides. *What a theory must do: treat the wall as a reservoir of body-giving material whose solubility is set by roast, not as an inert barrier.*

**1c. Chlorogenic acids extract as fast as caffeine; the bitter 4-vinylcatechol oligomers are strongly retained by the grounds.** **[measured]** Fuller & Rao measured first-order kinetics for 3-CGA and caffeine with comparable timescales [80]; Blumberg, Frank & Hofmann found CGAs extract quickly while the vinylcatechol oligomers — Hofmann's identified harsh bitterants [82] — show strong retention to the grounds [81]. *What a theory must do: produce a "late bitter" fraction without invoking sequential release or solubility, since the retained molecules are small and soluble.*

**2. About half the measured components leave in the first quarter of the drawdown, and the composition of the output changes monotonically through the brew.** **[measured]** Batali and colleagues at UC Davis fractionated drip brews by switching collection vessels every 30 seconds and had a trained panel score each fraction [3]. Early fractions were more bitter, sour, astringent and smoky, and correlated positively with TDS; late fractions were sweeter, more floral and more tea-like. Crucially, they also measured fourteen monosaccharides and found free sugar concentrations roughly an order of magnitude below taste threshold in every fraction, with fructose and glucose extracting *consistently* across the brew rather than front-loading. *What a theory must do: produce a changing output composition without invoking a sequential "acids then sugars then bitters" switch, which the sugar data rule out.*

**3. Immersion extraction yield at equilibrium is flat with brew ratio and flat with temperature, but rises with finer grind.** **[measured]** This is the single most constraining result in the literature. Liang, Chan and Ristenpart ran 99 equilibrium full-immersion brews and found E ≈ 20.7 ± 1.1% across brew ratios from 1:3 to 1:25, unchanged from 80 °C to 99 °C, but climbing from about 19% to 23% as median grind went from 1311 µm to 579 µm [1]. Temperature changed only the *time* to reach the plateau — 60 minutes at 80 °C, 20 minutes at 99 °C. *What a theory must do: explain why more water does not extract more, why hotter water does not extract more at equilibrium, and why smaller particles do.*

**4. At matched TDS and extraction yield, brew temperature has no perceptible sensory effect.** **[measured]** Batali, Ristenpart and Guinard drip-brewed to specified TDS and percent-extraction targets at 87, 90 and 93 °C, adjusting grind and brew time to hit the targets, and had trained panels assess the results. TDS and PE both significantly affected the sensory profile; temperature did not [2]. *What a theory must do: make temperature a rate variable, not a selectivity variable, at least across this range.*

**5. At matched TDS, higher extraction yield means less sour and more bitter/astringent; the TDS × EY plane organizes the sensory space.** **[measured]** Frost, Ristenpart and Guinard mapped sensory attributes across the brewing control chart for three roast levels [4]; the follow-on work rebuilt the control chart around TDS, EY and brew ratio with consumer liking data [6]. Higher TDS is associated with bitterness, smokiness and roast character; higher TDS with low EY with sourness and citrus; lower TDS with sweetness and tea/floral notes. *What a theory must do: let two brews at the same EY but different paths be compared on this plane, and predict when they will differ.*

### Facts about the bed

**6. Fines control bed permeability far out of proportion to their mass.** **[measured]** Smrke, Eiermann and Yeretzian added sieved fines (<100 µm) to espresso doses and found that the share of fines had stronger predictive power over extraction time than the overall average particle size, concluding that fines act principally by modifying bed permeability [11]. *What a theory must do: produce this from a flow model, not assert it.*

**7. Bypass makes cone brews weak *and* astringent once you grind finer to compensate.** **[practitioner, quantitative]** Gagné's arithmetic: if a coarse grind lets 5 g/s pass through the bed, a bypass leak of 1 g/s is 17% of the output; if a fine grind lets only 0.5 g/s through the bed, the same leak is more than 66% [33]. The cup is then simultaneously dilute (water that touched no coffee) and harsh (the coffee that did get flow was over-washed). *What a theory must do: predict the size of the leak and the conditions under which it dominates.*

**8. Disturbing the bed late in the brew produces a stall.** **[practitioner, universal]** Stirring or hard-pouring into a flowing bed reliably slows or stops drawdown. *What a theory must do: explain why the same action early is harmless or beneficial.*

**9. Spent grounds retain about 2.5 g of liquid per gram of coffee.** **[measured]** Liang et al. measured a retention ratio of 2.48 ± 0.19 as part of reconciling refractometry-derived extraction with oven-drying extraction, and showed that the oven method systematically underestimates true equilibrium yield because of this retained, solute-bearing liquid [1]. *What a theory must do: treat the retained liquor as a real reservoir with its own accounting, not a rounding error.*

### Facts about brewer geometry

**10. Flat-bottom and semi-conical baskets are sensorially discriminable at the same recipe, with the conical basket giving higher TDS.** **[measured]** In the SCA/Breville-funded UC Davis study, 45 non-expert panelists ran triangle tests on coffees brewed with swappable flat and semi-conical baskets in the same machine, with roast, water, temperature and flow rate held constant. Basket shape was discriminated (25/45 correct, p = 0.004 at medium grind; 23/45, p = 0.024 at medium-fine), while a 25% difference in median grind size — 1065 µm vs 799 µm — was *not* discriminated at all [48][49]. Descriptive analysis showed the flat basket giving more dried fruit, sweet and floral intensity, the cone more citrus, berry and sour in light roasts and much more bitterness in dark. The conical basket gave significantly higher %TDS, and the authors estimated a sensory difference threshold of about 0.24 %TDS [48]. *What a theory must do: explain why shape moves TDS at fixed dose, water and flow, and why that is a bigger perceptual lever than a 25% grind change.*

**11. Water-only flow through a rinsed paper in a cone is 6–15 mL/s; flow through a coffee bed is 0.5–3 mL/s.** **[measured]** Gagné measured water-only flow through rinsed filters mounted in a Hario Switch: Cafec 5.79, Hario tabless 6.89, Hario tabbed 11.03, Hario unbleached 15.3, cloth 18.1 and an Osaka metal filter 67.8 mL/s, each from six timed replicates [35]. Bed flow rates in normal brewing are an order of magnitude lower. *What a theory must do: use this ratio, because it is what makes "does the water have a way around the bed?" the decisive geometric question.*

**12. With a very permeable filter, grinding finer barely changes brew time.** **[practitioner, instrumented]** Prima Coffee's test of Sibarist FAST filters: "we kept grinding finer and finer without significant difference in that final brew time," reaching an extraction ceiling before reaching the grinder's finest setting [52]. The manufacturer's own literature says the flow is 15–40% faster and that "the pouring speed and turbulence have a direct effect on the filter's flow" [64] — the same fact stated approvingly. *What a theory must do: explain how a change to the paper can decouple brew time from grind.*

**13. The V60 Neo drains faster and is described as cleaner, less bitter and more consistent; the Alpha is designed in the opposite direction.** **[practitioner + manufacturer]** The Neo replaces the classic's twelve spiral ribs with 72 ultra-fine ribs converging into nine at the base; Hario's own copy says it "maximizes bypass" and "maximizes drainage, reducing the risk of over-extraction" [46], and reviewers report faster drawdown, cleaner cups, reduced bitterness and greater session-to-session predictability [43][44][45]. The Alpha, developed by Hario Taiwan, uses 24 concave grooves of varying length and a larger outlet, explicitly designed so the paper sits close against the wall [47]. *What a theory must do: predict both directions from one mechanism, and say what would distinguish "the ribs changed the flavour" from "the ribs changed the extraction yield."*

**14. The Kalita Wave stalls when its paper sags onto the three holes; but taping a wave paper's corrugations flat in an Orea changed neither flow nor extraction yield measurably.** **[practitioner, instrumented]** The stall is near-universal user experience and the reason the Sibarist "Booster" insert exists. The taping test was run deliberately by a hobbyist who concluded that "bypass does not account for a high proportion of the overall water flow," and separately observed that wave papers trap fines on the upper corrugations so they never reach and block the base [53]. Meanwhile flat papers in an Orea at fine grind have produced ten-minute stalls [54]. *What a theory must do: reconcile a claim that bypass is huge (fact 7) with a careful measurement that it is negligible (fact 14) — without dismissing either.*

---

**15. Espresso is an oil-in-water emulsion carrying suspended cell-wall fragments; drip coffee is not.** **[measured]** Illy & Navarini characterize the espresso liquid as an O/W emulsion of 0.2–0.3% volume fraction, 90% of droplets below 10 µm, with ~5 g/L of suspended 2–5 µm cell-wall fragments in a ~52 g/L solution [92]; the crema is CO₂ stabilized by that emulsion. A paper-filtered gravity brew retains nearly all of both. *What a theory must do: treat colloid transport as a channel whose gain is set by driving pressure and filter, so that the same particle physics gives espresso and pour-over as two outputs of one model.*

**16. Two brews at identical beverage mass and TDS — hence identical nominal extraction yield — can be easily separated by a taster.** **[practitioner, n=1, one measurement]** In the trial described in Chapter 9 §9.8, a front-loaded and a back-loaded pour schedule of the same coffee, dose, ratio, grind and total water both finished at 1.51% TDS, yet differed clearly in astringency and bitterness, with visibly different fines on the bed surface and filter walls. *What a theory must do: provide at least one axis on which cups can differ at fixed TDS and EY — here, colloid load and participating dose. TDS and EY organize the sensory space **within** a fixed brewing method [4][6]; they are not a sufficient statistic across bed states.* (Provisional: the samples were not syringe-filtered, so the equal-TDS finding needs confirmation — E20.)

## 1.3 What is conspicuously absent from this list

Three things a reader might expect are not here, because the evidence does not support promoting them to constraints.

**A sequential extraction order.** The idea that acids come out first, then sugars, then bitter compounds, is repeated everywhere but is not what the fraction data show (fact 2). Caffeine — bitter — is highly soluble and extracts early; free sugars extract flat across the brew and are sub-threshold anyway. What changes through the brew is the *ratio* of fast to slow extractors, which is a different claim with different consequences.

**Water chemistry as a first-order lever.** Cation effects on extraction are real and computationally well-characterized [16], and alkalinity demonstrably buffers perceived acidity. But there is no in-cup study isolating a specific flavour compound's response to Mg versus Ca at matched EY, so water enters this document as a control variable to be fixed, not as an explanatory mechanism.

**A "correct" extraction yield.** Cotter and colleagues found consumer preference spread across a wide range of strengths and yields [5]. The control chart is a map, not a target. Any theory that concludes "therefore brew at 20.5%" has overreached.

---

## 1.4 The shape of the answer

Facts 1 through 9 turn out to need five pieces of physics — intra-particle diffusion, species-specific binding retardation, cell fracture and wall solubilization, Darcy flow, and particle settling — plus one piece of bookkeeping, the retained liquor. That is Part I (Chapters 2–4).

Facts 10 through 14 need one additional idea that Part I does not contain: **where the sinks are**. A bed is a porous medium with a source (the free water surface) and one or more surfaces through which water can leave. Everything the industry argues about — ribs, grooves, pleats, wave papers, smooth walls, hole counts, negotiators, "bypass" — is a statement about where those sinks are and how conductive they are. That is Part II (Chapters 5–6).

The reconciliation of facts 7 and 14 is a good preview of the method. Both observers are right, because bypass flow scales as the square of the standing head and linearly with the paper's conductance, and the paper's conductance drops by an order of magnitude once fines coat it. Gagné was describing a fine grind with a deep head on paper that had not yet clogged; the taping test was run at low head on paper that had. The apparent contradiction is two points on one curve, which Chapter 5 derives.
{% endraw %}

---

[← Overview](/theory/) · [Contents](/theory/) · [2 · The particle →](/theory/02-the-particle/)
