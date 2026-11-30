---
title: "Chapter 9 — Case studies: 4:6, and phase-ratio acidity control"
permalink: /theory/09-case-study-46/
excerpt: "A Physical Theory of Pour-Over Extraction and Brewer Geometry, chapter 9."
toc: true
toc_sticky: true
author_profile: false
sidebar:
  nav: theory
---
{% raw %}
Two popular pour-schedule methods, run through the model. Both come with explicit causal stories attached, and the theory should be able to say which parts survive.

**Part A (§9.1–9.7)** is Tetsu Kasuya's 4:6 — the best-documented, most-replicated manual brewing technique in specialty coffee. **Part B (§9.8)** is a phase-ratio acidity recipe of the kind that circulates on social media, chosen because it makes a sharper and more falsifiable claim than 4:6 does, and because the model's verdict on it is *negative* — a useful demonstration that the framework can say no.

---

## 9.1 The method

Kasuya's 2016 World Brewers Cup-winning method, as published [40]:

- **Grind:** coarse (coarser than typical V60 practice).
- **Ratio:** 1:15, typically 20 g to 300 g.
- **Structure:** the water is divided 40% / 60%.
  - The first 40% (120 g) is delivered in **two pours**, and their relative size is the **flavour dial**: a larger first pour gives a brighter cup, a smaller first pour a sweeter one. Typical splits are 50/70 (brighter) through 60/60 to 70/50 (sweeter).
  - The remaining 60% (180 g) is delivered in **one to three pours**, and the *number* is the **strength dial**: more pours gives a stronger cup.
- **Timing:** each pour begins only after the previous has fully drained. Total time around 3:30.
- **Brewer:** a V60, poured centrally, low, without stirring.

---

## 9.2 What the method is, in the model's terms

Before evaluating the dials, note what the base method is: **a settled-bed, low-head, multi-stage percolation in a leaky cone.**

Every one of those descriptors is doing work:

- **Settled bed.** Each pour begins only after full drainage, so the bed is never churned and never flooded for long. Pe stays high; the deposition profile of fines is undisturbed (Chapter 4 §4.2).
- **Low head.** Because the water is divided into five small pours rather than poured in bulk, the standing head never rises much. In a leaky cone that is the difference between the outer ring taking 45% of the flow and taking 70% of it (Chapter 5 §5.2), and between a bypass leak of 0.03 mL/s and 0.44 mL/s (§5.3).
- **Multi-stage.** Five drain-and-refresh cycles is efficient displacement washing (Chapter 4 §4.1).
- **Coarse grind.** With t₉₀ ≈ 5–7 minutes for an 800–1000 µm particle against a 3:30 brew, the kinetic pool is *deliberately left incomplete* (Chapter 2 §2.3). This is the key structural fact: 4:6 operates in a **time-limited regime**, not at the ceiling.
- **No stirring.** Consistent with the model's rule, though it also forgoes the bloom-stirring benefit of §2.4.

**So 4:6 is, almost point for point, the protocol the model derives for a leaky cone in Chapter 10.** That is why it is robust across thousands of users with different grinders, kettles and water: the base configuration is the forgiving one, and the dials are small perturbations on top of it. A method that worked only at a specific head or a specific grind would not have propagated the way this one has.

---

![Figure 9.1 — 4:6 in model terms](/theory/fig/ch9_fig1_46.png)

Figure 9.1 shows the method as the model sees it: five drain-and-refresh stages, each a displacement pass (Chapter 4 §4.1), with the water inventory never far above the 50 g retention line. The first pour, at 60 g on 20 g, barely exceeds retention; at the 50 g "brighter" setting it does not exceed it at all, and nothing drains — which is the key to Dial 1 below.

## 9.3 Dial 2: more pours in the 60% gives a stronger cup

**Verdict: supported, mechanism straightforward.**

Because the grind is coarse, the kinetic pool has not finished when the brew ends. So anything that extends total contact time raises extraction. Splitting the last 180 g into three pours rather than one means three drain cycles rather than one, which lengthens total wet time by roughly 30–60 seconds. Channel B (Chapter 7).

There is a second, smaller contribution through Channel D: each drain-and-refresh is a displacement stage, and more stages recover slightly more retained liquor.

**A testable corollary the folklore does not make:** a *single* pour of the last 180 g, deliberately slowed so that total drawdown time matches the three-pour version, should give the same strength. If it does, the mechanism is time; if the three-pour version is still stronger, the displacement-stage contribution is larger than the model estimates.

---

## 9.4 Dial 1: a bigger first pour gives a sweeter cup

This is the interesting one, because the model finds three mechanisms that all push in the direction Kasuya reports, and none of them is the one usually given.

**The usual explanation** is that the first pours "control acidity" because acids extract first, so a smaller first pour extracts a higher proportion of acids. Chapter 2 §2.2 and the fraction data [3] say this cannot be the whole story: sugars extract early too, sub-threshold, and caffeine — bitter — is among the fastest.

**Mechanism 1 — the first pour is a bloom that may not drain.** A 20 g dose retains about 50 g of liquid [1]. A 50 g first pour is therefore almost entirely held: a few grams drip as the wetting front reaches the paper (Chapter 4 §4.1b), and then nothing moves. It is, for nearly all of its duration, an immersion at a local ratio of ~2.5, in which the fast pool saturates the interstitial water within about 30 seconds and then stalls (Chapter 2 §2.5). A 70 g first pour exceeds retention by 20 g, so some liquid actually moves through and out, relieving the saturation and carrying concentrated liquor away. **More of the fast pool gets dissolved and delivered.**

**Mechanism 2 — thermal.** 70 g of 93 °C water meets the same cold brewer and cold coffee as 50 g would. Running the energy balance of Chapter 5 §5.9 with 50 g versus 70 g of bloom water on a ceramic V60 gives a slurry several degrees warmer for the larger pour. In a **time-limited** regime (which 4:6 is, by §9.2) rate is everything, so a few degrees translates directly into extraction. Channel F feeding Channel B.

**Mechanism 3 — wetting completeness.** More water at the first pour wets more of the bed and displaces more CO₂ (Chapter 4 §4.4), reducing the number of particles that start their 1/R² clock late. Channel C.

**A note on the thermal mechanism's size.** Chapter 5 §5.9's energy balance for a 60 g bloom on a rinse-preheated ceramic V60 gives a slurry near 75 °C; a 50 g pour on the same brewer lands several degrees lower, a 70 g pour several degrees higher. From Chapter 2 §2.5b, caffeine kinetics run at Ea ≈ 32 kJ/mol [13], so 5 °C is worth about 15% in rate during the time-limited first minute. That alone is enough to move EY by a few tenths of a point — and it is entirely invisible unless slurry temperature is logged.

**All three raise EY by perhaps 0.5–1 point.** And higher EY at fixed TDS, by Frost's sensory mapping, means less sour and rounder — which tasters describe as sweeter [4].

**Verdict: the dial is real, and it is an extraction-yield dial, not a compound-selection dial.**

---

## 9.5 What is missing from most discussions of 4:6

1. **Nobody measures the EY or TDS of the variants.** The entire dial has, as far as I can find, never been separated from extraction yield. That is a single afternoon's work with a refractometer, and it would settle the mechanism question.

2. **Nobody measures slurry temperature.** A 50 g versus 70 g first pour on a ceramic cone is, in part, a temperature experiment wearing a ratio costume. Without logging slurry temperature you cannot tell Mechanism 2 from Mechanism 1.

3. **The retention fact is absent from every explanation I have read.** That a 50 g first pour on 20 g of coffee does not drain at all — that it is an immersion, not a pour — is the single most explanatory fact about the dial, and it follows from one published measurement [1].

4. **The dials are grind-conditional.** Because the mechanism is time-limited extraction, the model predicts the first-pour dial **weakens toward zero as grind gets finer** and the kinetic pool starts completing within the brew. Kasuya's specification of a coarse grind is therefore not incidental; it is what makes the dial exist. Nobody states this.

5. **The pour structure is doing more than the dials are.** §9.2's point: the reason 4:6 works is the settled, low-head, multi-stage base — which is never described as the active ingredient, because it is treated as background procedure rather than as the method.

6. **"Well tested" means something weaker than it sounds.** Thousands of users, unblinded, with no EY control and strong expectation effects, is good evidence for the *direction* of an effect and nearly no evidence for its *mechanism*. The direction is what the model agrees with.

---

## 9.6 The experiment that settles it

**Stage 1 — is it an EY dial?** Brew 50/70 and 70/50, n = 6 each, same grinder setting, same brewer, same total water and total time. Log: slurry temperature at 30 s, EY, TDS, titratable acidity, and run a triangle test (~36 assessments).

*Predicted:* 70/50 shows higher EY by 0.5–1 point and a warmer slurry; triangle discriminates.

**Stage 2 — is it *only* an EY dial?** Repeat with the grind adjusted so both variants land at the same EY, and match the pouring temperature so both reach the same 30 s slurry temperature. Triangle again.

*Predicted:* no discrimination.

**Interpretation.**

| Stage 1 | Stage 2 | Conclusion |
|---|---|---|
| Discriminates, EY differs | No discrimination | **Model confirmed.** The dial is EY, driven by retention, thermal and wetting mechanisms |
| Discriminates, EY differs | **Still discriminates** | A selective mechanism exists that the model denies. Chapter 7 §7.4 needs revision, and this would be a genuinely new result |
| No discrimination at Stage 1 | — | The dial is expectation effect, not physics. Worth knowing, and worth publishing |

**Stage 3 — the grind-conditionality prediction.** Repeat Stage 1 at a grind fine enough that the kinetic pool completes (say 500 µm median rather than 900). *Predicted:* the dial shrinks markedly. This is the prediction most specific to this model and least likely to have been stumbled on by accident.

---

## 9.7 What this case study demonstrates about the method of the whole document

4:6 is a useful example because it shows the two ways a folk method can be right.

It is right **procedurally** — the settled, low-head, multi-stage structure is genuinely near-optimal for a leaky cone, and it was arrived at by a competitor optimizing for taste under competition pressure, without any of this physics.

It is right **directionally** on its dials — bigger first pour does give a rounder cup, more pours does give a stronger one.

And its **explanation** is probably wrong, in a way that matters practically: if you believe the dial works by selecting acids, you will expect it to work at any grind size and in any brewer, and it will not. If you believe it works through extraction yield in a time-limited regime, you know exactly when to expect it to stop working.

**That is the value proposition of a mechanism: not that it changes what you do today, but that it tells you where today's rule stops applying.**


---

# Part B — Phase-ratio acidity control

## 9.8 A recipe that claims to dial acidity by redistributing water

### 9.8.1 The claim

A widely shared infographic proposes controlling acidity in **cone** drippers (explicitly contrasted with wave and flat-bottom) by changing the ratio of (bloom + middle) water to last-phase water, on the grounds that cone drippers "have different extraction phases":

- **Subtle acidity:** (bloom + middle) > last, suggested ratio **4:1**
- **Intense acidity:** (bloom + middle) ≤ last, suggested ratio **2:3 to 1:1**

Worked examples at 1:15 — 15 g: subtle 40–140–45, intense 40–50–135; 10 g: subtle 40–80–30, intense 40–35–75.

### 9.8.2 The arithmetic, checked

The volumes are internally consistent with the stated ratios: 15 g subtle (40+140):45 = 4.00, intense (40+50):135 = 0.67 (i.e. 2:3); 10 g subtle 120:30 = 4.00, intense 75:75 = 1.00. No errors.

Two construction problems, though, both invisible without the retention number.

**The bloom does not scale with dose.** Retention is 2.48 g/g [1], so 15 g holds 37 mL and 10 g holds 25 mL.

| | bloom | local ratio | drains during bloom? |
|---|---|---|---|
| 15 g | 40 mL | 2.7 : 1 | ~3 mL — essentially nothing. A true bloom (Ch. 2 §2.4.5) |
| 10 g | 40 mL | 4.0 : 1 | ~15 mL — over a third of it passes through |

**[derived]** These are different operations sharing a label. At 10 g the "bloom" is already a pour, so the phase structure the method describes does not survive the dose change.

**The two doses are not the same recipe scaled.** The 10 g "intense" is 1:1; the 15 g "intense" is 2:3. Both sit inside the stated range, but a reader scaling between them is changing the variable the method claims is causal.

![Figure 9.2 — the two recipes, and the model's verdict](/theory/fig/ch9_fig2_phaseratio.png)

### 9.8.3 The central claim does not survive

The premise is that redistributing water between phases changes *which compounds* reach the cup, because the phases differ in composition.

The phases are real. Batali's fraction study is unambiguous: early output is more bitter, sour and astringent at high TDS; late output is sweeter, more floral and more tea-like at low TDS [3]. But:

> **Every fraction goes into the same cup. The cup is the integral over all fractions. Reordering when the water is added does not select fractions — it only changes how much total is extracted, how evenly, and how much retained liquor is displaced.**

Batali obtained different profiles by *switching collection vessels* and analysing fractions separately. That is a fractionation experiment. This recipe collects everything, so the fraction structure cancels in the sum. The only routes left for pour distribution to reach the cup are Channels B, C, D and E (Chapter 7 §7.2) — not "phases."

### 9.8.4 What the model says actually happens — corrected against a trial

> **Note on provenance.** The first version of this section (v3.7) predicted a net of **+0.5 EY points** for the back-loaded recipe, i.e. that it would be *less* sour. A reader then brewed both 15 g recipes and reported: the back-loaded cup drew down slower, left visibly more fines on the bed surface and stranded on the filter walls, tasted more astringent and bitter, and — measured — **came in at the same TDS, 1.51%, as the front-loaded cup.** That trial falsified the prediction's sign and exposed a variable the analysis did not contain. What follows is the corrected account. The original is kept in Chapter 12 §12.3i.

**The variable that was missing: the depth of the standing column during the final drawdown.**

A recipe's phase split is also a specification of how deep the water stands at each moment, and the final phase is when the level falls through its whole range with nothing following to wash behind it. For a 15 g bed in a V60-02 (cone half-angle 30°, wet bed volume ≈ 3.3 mL/g → bed depth 52 mm, bed-line radius 30 mm):

| | final column | head h | compaction σ = ρg(h+L) | bypass ∝ h² | wetted wall band (slant) |
|---|---|---|---|---|---|
| Subtle 40-180-225 | 45 mL | **12.5 mm** | 622 Pa | 1.0× | 25 mm |
| Intense 40-90-225 | 135 mL | **28.6 mm** | 777 Pa | **5.2×** | **57 mm** |

**[derived]** Three consequences, and they match the trial point for point:

1. **Slower drawdown.** Higher head compacts the bed harder (Chapter 3 §3.5) — 777 vs 622 Pa — lowering permeability. Compaction is also the reason the extra head does *not* buy proportionally more flow: the feedback is self-limiting.
2. **A fines cap on the bed surface.** A 30 µm fine settles at ~0.25 mm/s (Chapter 4 §4.2.1). Clearing a 12 mm column takes ~50 s; clearing a 29 mm column takes **~114 s** — comparable to the whole drawdown. **The deep column is a settling tank**, and what it deposits is a fines layer on the bed surface, which further slows infiltration. The slow drawdown and the thick fines layer are the same event, not two.
3. **Stranding on the walls.** The wetted wall band is 57 mm of slant instead of 25 mm, with five times the bypass driving force running down it. The descending meniscus plasters fines onto more than twice the paper area, and that coffee leaves the flow path.

There is also a structural echo worth naming: a small middle pour followed by one large final pour is a miniature of the hybrid-brewer drain (Chapter 3 §3.7.3) — accumulate, then displace in one pass — which is exactly the configuration that delivers all its suspended fines to the paper at once.

### 9.8.4a The table above assumed an instantaneous pour — and that assumption is the recipe's hidden variable

Everything in the table above takes the 135 mL as if it were dumped on the bed at once. It was not; it was poured at some rate, and the bed was draining the whole time. Chapter 4 §4.3b works this through: head accumulates only while pour rate exceeds drain rate, and for this bed (draining ~1.8 mL/s at zero head) the same 135 mL builds **3 mm** of head at 2 g/s, **11 mm** at 3 g/s, **20 mm** at 6 g/s and **23 mm** at 10 g/s. The trial was poured aggressively — around 10 g/s from a gooseneck — so the 28.6 mm figure is nearly right *for that trial*. Poured at 2 g/s, the back-loaded recipe would have built **less** head than the front-loaded one's 12.5 mm final column, and the whole table above would invert.

A second variable rides along. A gooseneck stream at 10 g/s from 8 cm arrives at ~1.35 m/s and ~900 Pa of stagnation pressure on ~7 mm² — four orders of magnitude above the shear needed to move a coffee particle (Chapter 4 §4.3b.2). Landing on the thin film at the start of the final pour, it cratered the bed and resuspended fines *before* the column was deep enough to buffer it; a smooth stream is not braked by a column anyway (§4.3b.3). The settling cap and wall band then formed from that resuspended material. A Melodrip at the same rate would have built the same head and moved nothing.

So the trial did not vary the phase split alone. **It varied the phase split at a fixed high pour number (Π ≈ 6) with a cratering stream.** That is the configuration in which the phase split has its maximum effect, and the infographic's own precision — 4:1 versus 2:3 — is meaningless without stating the rate. E21 (Chapter 11) crosses the two recipes with pour rate and stream type to separate them.

### 9.8.4b Same TDS is not the same extraction

The trial's most informative number is the one that looked like a null result.

Both brews: 225 mL poured, ~37 g retained (2.48 g/g × 15 g), so ~188 g of beverage at 1.51% TDS → **2.84 g of dissolved solids, and a nominal EY of 18.9% for both.** Identical on both axes of the brewing control chart.

But stranded coffee contributes nothing. The same 2.84 g came out of a smaller *participating* dose:

| Stranded on walls + cap | Participating dose | EY on the coffee that actually brewed |
|---|---|---|
| 0 g | 15.0 g | 18.9% |
| 0.3 g | 14.7 g | 19.3% |
| 0.5 g | 14.5 g | 19.6% |
| **1.0 g** | 14.0 g | **20.3%** |
| 1.5 g | 13.5 g | 21.0% |

**[derived]** A visible wall-and-cap layer is plausibly 0.5–1.5 g of a 15 g dose. So the back-loaded brew pushed its participating coffee **0.7–2.1 points harder** to reach the same cup number — which on Frost's map [4] is the span from balanced to the harsh end.

![Figure 9.3 — column depth, stranding, and why equal TDS is not equal extraction](/theory/fig/ch9_fig3_column.png)

### 9.8.4c Why astringency rather than acidity

Three mechanisms, all downstream of the deep final column, all pointing the same way:

1. **Higher local EY** on the participating dose (above) — Channel A/B.
2. **Longer contact** from the slower drawdown, which preferentially recruits the **binding-retarded 4-vinylcatechol oligomers** (Chapter 2 §2.5b). These are late *because* they are retarded, and they are Hofmann's characterized harsh, lingering bitterants [81][82]. Extending a drawdown is the most direct way to recruit them.
3. **More colloid in the cup** — a capped, blinded bed and a settling column both put more suspended material through. Fines have no kinetic pool at all (f_s = 1, Chapter 2 §2.2), so they deliver their entire polymeric share instantly. **Astringency travels with Channel E more than with anything else.**

All three are consequences of one cause. And note what the observed sensory outcome was: **astringent and bitter**, which on the Frost axis sits at the *opposite* end from sour. The recipe produced a real, reproducible, detectable change — along an axis other than the one it advertises.

### 9.8.4d What this result does and does not mean for the theory

**It is not failure condition 1.** Chapter 7 §7.8's condition requires discrimination at matched EY **and matched turbidity**. Turbidity was visibly and substantially not matched — the trial reports more fines on the bed, on the walls, and by implication in the cup.

**But it is a genuine and quotable result in its own right:**

> **TDS and EY are not a sufficient statistic for the cup.** Two brews of the same coffee, identical in beverage mass and TDS and therefore in nominal extraction yield, were easily separated by a taster. The UC Davis finding that TDS and EY organize the sensory space [4][6] holds *within* a fixed brewing method; across bed states, colloid load and participating-dose move on their own axes.

That qualification is now carried in Chapter 1 §1.3 and Chapter 7 §7.2 under Channel E.

**And it corrects a real omission.** The v3.7 analysis treated a pour schedule as a sequence of water volumes. It is also a sequence of *column depths*, and column depth drives compaction, settling time and wall stranding — none of which appeared in the original mechanism table. The general lesson: **in a cone, the final phase's volume is a head specification, and head is the variable the geometry chapter identifies as the cone's weak point** (Chapter 5 §5.2–5.3).

### 9.8.5 Where the post is accidentally right

The cone-versus-flat framing is directionally correct, for a reason the post does not give. A pour schedule is, physically, a *head profile over time*. And a leaky cone is head-sensitive while a flat or sealed-wall brewer is not: the outer-ring flow share goes from 45% to 70% as head rises in a leaky cone, and stays at ~51% at any head in a flat bed (Chapter 5 §5.2, Figure 2). Bypass likewise scales as h² and only exists when the wall is a sink (§5.3).

So yes — this manipulation should do more in a V60 than in a Kalita or an April. The mechanism is head: compaction, settling time and wall stranding (§9.8.4), plus bypass and radial uniformity. Not extraction phases.

This now carries a sharp, cheap prediction the post would not make: **in a flat-bed brewer the two recipes should converge**, because a flat bed's flux is uniform at any head (Chapter 5 §5.2), its wall band is short and vertical, and its shallower, wider column has a much shorter settling path. Conversely the effect should be *larger* in an Origami or a Neo than in a classic V60, since a leakier wall makes the h² bypass term bigger. E20 tests exactly this.

### 9.8.6 A better approach to the same goal

Four alternatives, ordered by how directly they hit acidity.

1. **Actually fractionate — the post's idea, done properly.** Collect the last phase in a separate vessel and add back 0%, 50% or 100% of it. This is a genuine, continuous acidity dial with a mechanism Batali measured [3]: the late fraction is low-TDS, sweeter, less sour. It is reproducible, it works in *any* brewer, and it costs one extra vessel. It is also experiment E7 run as a technique rather than as a measurement.
2. **Water chemistry.** Alkalinity buffers perceived acidity directly (Chapter 10 §10.1). Going from 40 to 20 mg/L is a larger and more reliable lever than any pour schedule.
3. **Move EY deliberately.** Coarser or shorter for more acidity; finer or longer for less. Channel B is the biggest lever in the model and the only one you are already measuring.
4. **Bypass blending.** Brew 180 mL strong and dilute to 225 mL with hot water. This moves TDS at fixed EY — a different axis on the Frost map than grind provides, and the right tool if you want brightness without thinness.

### 9.8.7 The test — E20, rebuilt around the trial

The first trial answered the question it could and raised a sharper one. The rebuilt experiment is designed around the three measurements that were missing.

**The critical one: filter the refractometer sample.** Colloids scatter light and inflate a refractometer reading — Gagné documented a +0.38% TDS bias from an unfiltered espresso sample, and Barista Hustle's protocol requires filtering below 0.5 µm because paper filters are ~20× too coarse [39]. If the back-loaded cup carried visibly more suspended matter and neither sample was filtered, then **the two 1.51% readings do not mean equal dissolved solids.** The back-loaded cup's true dissolved TDS could be lower, in which case it extracted *less* and the astringency is coming almost entirely from colloids — a cleaner and more striking version of the same story. Until both samples are syringe-filtered, the equal-TDS result is provisional.

**The second: weigh what was stranded.** Scrape the wall band and the surface cap, dry to constant mass at 105 °C, weigh. This converts the participating-dose table above from a range into a number, and it is a measurement essentially nobody in coffee makes.

**The third: turbidity**, to separate "extracted more" from "carried more fines."

*Protocol.* 15 g, 1:15, one grind, one brewer, one water. Arm A 40–180–225; arm B 40–90–225. Each pour after the previous drains; same pour height and rate. n = 6 per arm. Then repeat the pair in a **flat-bed sealed-wall brewer** (April, or Orea with flat paper).

*Measure, per brew.* Syringe-filtered TDS (triplicate) → cup EY; **stranded dry mass** → participating-dose EY; turbidity; titratable acidity; slurry temperature at 30 s and at end; flow curve and drawdown time; photograph the bed surface and wall band before scraping. Triangle test ~36 assessments per brewer, plus intensity ratings for *sour*, *bitter* and *astringent* scored separately — the trial's key finding is that these move in different directions, and a triangle test alone would miss that.

*Predicts.* In the cone: filtered TDS equal or slightly **lower** for arm B; stranded mass higher for arm B by 0.3–1.5 g; participating-dose EY higher for arm B by 0.7–2 points; turbidity higher for arm B; astringent and bitter rated higher, **sour rated lower or equal**; drawdown longer. In the flat brewer: **all of these differences shrink substantially**, because the mechanism is head and a flat bed is head-insensitive.

*Fails if.* (a) The differences persist undiminished in the flat brewer — the mechanism is not head. (b) Stranded mass is equal and filtered TDS is equal, yet the cups still separate on astringency with matched turbidity — then failure condition 1 has fired for real. (c) Arm B rates *more sour*, which would mean the infographic's axis is right after all and the model has the sensory direction wrong.

### 9.8.8 What the two case studies have in common

4:6 and this recipe make the same *kind* of claim, and the model treats them differently for a specific reason.

**4:6's dial survives** because its mechanism is available: the coarse grind puts the brew in a time-limited regime, so anything that changes wetting completeness, slurry temperature or effective contact time moves EY — and EY moves flavour. The dial is real; only the explanation ("acids extract first") is wrong.

**The phase-ratio dial does not survive** because it is stated at fixed total water, fixed grind and fixed total time, which pins EY — and it claims an effect on composition *independent* of EY. That is precisely the claim Liang's ratio-flat equilibrium data bounds at ≤ 1 EY point [1], and which Chapter 7 §7.6 identifies as the thing bed state and pour structure cannot do.

**A fourth lesson, from working out what the trial actually varied.** A pour schedule stated in grams is under-determined. The same 135 mL at 2 g/s and at 10 g/s are different heads, different disturbances and — in a leaky cone — different brews (Chapter 4 §4.3b). Every recipe in circulation, including 4:6, omits the one number that decides whether its phase structure exists: **grams per second relative to the bed's drain rate.**

**A third lesson, from the trial.** Both case studies began as claims about *composition* and resolved into claims about *transport*. 4:6's dial is EY via wetting and temperature; the phase-ratio dial is colloid load and participating dose via column depth. In neither case did the pour schedule select compounds — but in both cases it changed the cup, because a pour schedule is a specification of head over time, and head drives compaction, settling, stranding and bypass. **Pour schedules are geometry instructions wearing chemistry clothes.**

**The general lesson, and a test to apply to the next infographic:** ask whether the technique changes *how much* is extracted or claims to change *what* is extracted. The first is always plausible and usually real. The second requires a selectivity mechanism, and the only ones the evidence supports — particle-size-dependent kinetics, binding retardation, size exclusion at the cell wall — are all properties of the coffee and the temperature, not of the pour schedule.
{% endraw %}

---

[← 8 · The folklore audit](/theory/08-folklore-scorecard/) · [Contents](/theory/) · [10 · The control map: getting the cup you want →](/theory/10-control-map/)
