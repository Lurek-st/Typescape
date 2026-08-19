# V1.6 SUPERSESSION NOTICE

This file remains as historical V1.5 evidence and continues to govern **DISPLAY-role** headline clearance/local-contrast behavior where compatible.

For V1.6 production, the following V1.5 rules are **not universal**:

- `DETACHED by default` is superseded by independent `HEADLINE_ROLE` and `DEPTH_RELATION`;
- the `+8 Interaction Premium` is superseded for BACKDROP role;
- strict `Worst-Glyph Principle` is retained for DISPLAY but superseded by `Structural Word Recognition` for BACKDROP;
- universal placement-first tonal rescue remains useful for DISPLAY, while BACKDROP defaults to atmospheric integration and normally no tonal support.

See `HEADLINE_ROLE_AND_VISUAL_FIELD_SPECIFICATION.md`.

# Quiet Editorial Poster V1.5 — Headline Clearance & Local Contrast Specification

**Status:** FROZEN REQUIREMENTS  
**Scope:** Oversized-headline subject clearance, Detached/Interactive arbitration, headline placement candidates, local background contrast, worst-glyph discriminability, contrast uniformity, placement-first repair hierarchy, soft tonal underlay, and headline-specific Reality Gate  
**Parent system:** Quiet Editorial Poster V1.4  
**Integration status:** INTEGRATED INTO QUIET EDITORIAL POSTER V1.5. The requirements below are preserved as the normative headline-clearance and local-contrast source; `SKILL.md`, `PROMPT_TEMPLATE.md`, layout/subject-placement rules, quality gates, rubric, and `references/headline-contrast-system.md` implement them.

---

## 1. Purpose

V1.4 successfully introduced subject-aware placement for **supporting typography**:

- Tier A / Tier B / Tier C subject hierarchy;
- Critical Detail Micro-Masks;
- subject clearance halos;
- script optical clearance;
- negative-space candidate ranking;
- subject/text tangency avoidance.

A V1.4 Reality Gate then exposed two headline-specific weaknesses:

1. the oversized headline can sit unnecessarily close to the focal subject because its overlap privilege is defined, but its **default detached breathing distance** is not;
2. the headline can use a globally attractive muted color while individual glyphs become difficult to read against locally similar background luminance or color.

The second problem is especially visible when one word crosses mixed backgrounds such as:

- pale ceramic → dark wood;
- bright sky → dark architecture;
- cream fabric → deep shadow.

In such cases:

> the headline may be globally tasteful but locally inconsistent.

V1.5 therefore adds two first-class headline systems:

1. **Headline Spatial Interaction System**
2. **Headline Local Contrast Adaptation System**

The goal is not to make the headline louder.

The goal is:

> give the headline enough air from the focal subject by default, and keep every major glyph recognizably present without losing the quiet editorial character.

---

## 2. Relationship to V1.4

V1.4 remains fully valid for:

- source preservation;
- semantic subject hierarchy;
- supporting-copy clearance;
- negative-space quality;
- supporting text-island planning;
- handwritten script clearance;
- headline orientation arbitration;
- Rising-Baseline geometry;
- Headline Island / Exclusion Zone;
- headline luminance gate;
- controlled headline overlap privilege.

V1.5 does **not** remove headline interaction with subjects.

It changes the default logic from:

> headline may interact if aesthetically justified

to:

> first compare a clean detached headline against an interactive headline; Detached wins by default unless interaction creates a clearly stronger composition.

V1.5 also extends the existing global Headline Luminance Gate into a **local per-glyph contrast field**.

---

# PART I — HEADLINE SPATIAL INTERACTION

## 3. Two headline interaction modes

Every headline placement candidate must be classified as one of two modes.

### 3.1 DETACHED

The oversized headline remains clearly separated from Tier A / Tier B subjects.

Properties:

- no subject overlap;
- no accidental near-touch;
- no object-edge tangency;
- visible breathing room;
- headline behaves as independent image architecture.

This is the **default house mode**.

---

### 3.2 INTERACTIVE

The headline deliberately participates in photographic depth.

Possible behaviors:

- subject occludes a portion of the headline;
- headline passes behind a foreground object;
- a clean Depth Sandwich is formed;
- limited intentional overlap creates stronger spatial integration.

Interactive does **not** mean:

> place the headline very close to a subject without actually overlapping it.

That ambiguous “almost touching” state is normally undesirable.

---

## 4. No ambiguous proximity band

For the headline, a near-subject relationship must read as one of two things:

1. clearly detached;
2. clearly interactive.

Avoid the ambiguous middle:

> not enough distance to feel detached, but not enough overlap/depth to feel intentionally interactive.

This is a headline-specific tangency principle.

If the headline enters the detached clearance halo but produces no clear occlusion/depth benefit:

**REVISE / REPOSITION.**

---

## 5. Headline subject envelope

Define:

`E_H`

as the visible optical envelope of the oversized headline.

For Rising Baseline this is approximately the parallelogram-like display envelope.

For horizontal headline it is the display-word envelope.

Define:

- `S_A` = Tier A subject core / critical-detail union
- `S_B` = Tier B subject core

Headline clearance is measured from `E_H` to these subject regions.

---

## 6. DETACHED headline clearance

Let:

- `H` = headline cap height;
- `C` = shorter canvas dimension.

### Tier A

Hard detached clearance:

`d_HA >= max(0.10H, 0.018C)`

Preferred:

`d_HA >= max(0.16H, 0.028C)`

### Tier B

Hard detached clearance:

`d_HB >= max(0.06H, 0.012C)`

Preferred:

`d_HB >= max(0.10H, 0.020C)`

These are optical planning priors.

They are intentionally smaller than supporting-script clearances because the oversized headline is architectural and visually diffuse, but they are large enough to avoid unmotivated crowding.

---

## 7. Adaptive detached clearance

Increase preferred headline clearance when:

- Tier A subject is small or delicate;
- subject has a clean silhouette;
- subject is isolated in strong negative space;
- logo/label/face/hand detail is close to the headline path;
- headline and subject have similar tonal weight;
- the headline is very large;
- the headline passes near a high-information subject edge.

Clearance may be slightly reduced when:

- the subject boundary is soft/defocused;
- the headline is exceptionally low-contrast and background-like;
- the image is spatially constrained;
- the reduced distance creates a clearly coherent composition.

Hard Tier A clearance remains mandatory in DETACHED mode.

---

## 8. INTERACTIVE headline requirements

Interactive mode is permitted only when all of the following hold:

1. the relationship is visibly intentional;
2. overlap/occlusion creates depth or integration;
3. critical details remain protected;
4. subject identity remains clear;
5. headline remains sufficiently readable;
6. masking/depth is clean;
7. the interaction does not make the composition visually busier;
8. no subject-specific tonal underlay is required to rescue the title.

Interactive mode is **not** a fallback for a bad detached placement.

---

## 9. Critical Detail protection in Interactive mode

Even when headline interaction is permitted, do not obscure:

- face;
- eyes;
- fingertips or key hand gesture;
- readable logo;
- readable label;
- food garnish essential to focal identity;
- foam art;
- flower center;
- critical utensil interaction;
- other frozen Critical Detail Micro-Masks.

A headline may disappear behind the subject.

The subject should not disappear behind the headline.

---

## 10. Detached vs Interactive arbitration

For each viable headline composition, evaluate:

- one best DETACHED candidate;
- one best INTERACTIVE candidate when interactive placement is genuinely available.

Score both.

Recommended candidate criteria:

| Criterion | Weight |
|---|---:|
| Subject relationship / breathing | 20 |
| Local headline contrast | 20 |
| Contrast uniformity across glyphs | 15 |
| Composition / visual balance | 15 |
| Source-vector / geometry harmony | 10 |
| Depth / spatial integration | 8 |
| Room preserved for supporting typography | 7 |
| Crop / frame fit | 5 |
| **Total** | **100** |

Let:

- `S_Detached`
- `S_Interactive`

### Frozen default

**DETACHED wins ties and near-ties.**

Interactive is selected only when:

`S_Interactive >= S_Detached + 8`

and all Interactive hard gates pass.

The `+8` requirement is the **Interaction Premium**.

Its purpose is to prevent the headline from drifting toward the subject merely because interaction is allowed.

---

## 11. Interaction Premium interpretation

The exact number is an art-direction heuristic, not a statistical measurement.

The intended behavior is:

> subject interaction must earn its complexity.

If a detached placement is already beautiful:

**keep it detached.**

If interaction creates clearly better depth:

**allow interaction.**

---

## 12. Headline placement candidates

Do not freeze headline placement from the first viable region.

After orientation and geometry mode are known, generate approximately:

**3–5 viable headline placement candidates**

spanning, when possible:

- detached negative-space placement;
- alternate detached placement;
- source-vector-responsive placement;
- optional interactive/depth placement.

Candidate generation must consider:

- subject clearance;
- local contrast;
- headline geometry;
- crop;
- negative-space field;
- future supporting-copy room.

---

## 13. Headline and supporting-copy planning order

V1.5 freezes the planning order as:

1. semantic subject map;
2. source-vector / orientation arbitration;
3. headline geometry;
4. headline placement candidates;
5. Detached / Interactive arbitration;
6. local-contrast analysis;
7. freeze headline placement/tone/support;
8. only then finalize supporting text islands.

Reason:

> the oversized headline consumes the largest typographic field and changes the remaining safe space.

Supporting copy should adapt to the frozen headline, not vice versa.

---

# PART II — LOCAL HEADLINE CONTRAST

## 14. Global luminance is insufficient

A single headline tone may cross backgrounds of very different luminance.

Therefore the existing rule:

> “headline should be muted and below the brightest natural highlights”

remains necessary but is not sufficient.

V1.5 adds:

> evaluate headline/background contrast locally across the word.

---

## 15. Glyph optical regions

For each headline glyph `i`, define:

`G_i`

as its visible glyph optical region.

For prompt-only reasoning, estimate a glyph-level background patch.

For future deterministic rendering, use the glyph mask and its immediate local background.

Do not judge headline readability solely from:

- whole-word average;
- whole-image average;
- one representative background sample.

---

## 16. Local background field

For each glyph `G_i`, inspect the underlying background:

`B_i`

including:

- local luminance;
- local color/lightness similarity;
- texture/edge density;
- highlight clusters;
- shadow transitions.

The key question is:

> can the glyph boundary remain visually recoverable over its actual background?

---

## 17. Local discriminability

Define conceptually:

`C_i = local discriminability of glyph i`

`C_i` should reflect:

- lightness separation;
- chromatic separation;
- boundary visibility;
- background texture;
- local edge competition.

Prompt-only implementation may evaluate this qualitatively.

Future deterministic implementation may combine:

- relative luminance contrast;
- perceptual lightness difference;
- boundary-gradient contrast;
- texture penalty.

No single accessibility threshold is frozen as the house aesthetic target.

The Quiet Editorial Poster may intentionally use softer contrast than body text, but glyph identity must remain clear.

---

## 18. Worst-glyph principle

Do not accept a headline because the **average** word is readable.

Evaluate the weakest major glyph.

Define:

`C_min = min(C_i)`

The headline fails local-contrast QC if one or more major glyphs visually disappear into the photograph, even when other letters remain strong.

This is the specific failure V1.5 is designed to prevent.

---

## 19. Contrast uniformity

A good headline should not read as:

> strong on the right, disappearing on the left.

Define conceptually:

`U_C = contrast uniformity across glyphs`

Future deterministic implementations may use a robust ratio such as:

`U_C = P10(C_i) / median(C_i)`

or an equivalent perceptual measure.

Initial implementation prior:

- `U_C >= ~0.55` is desirable;
- values far below this indicate one region of the word is disproportionately weak.

This is a calibration prior, not a universal visual law.

---

## 20. Glyph-loss gate

At normal poster viewing size:

- every major glyph should remain identifiable;
- no major letter should lose a substantial portion of its outer form into the background.

At thumbnail/phone-preview scale:

- the headline word should remain recognizable without zooming.

If a viewer must infer a letter only from word context because its stroke/background separation has disappeared:

**REVISE.**

---

## 21. Boundary-visibility principle

The important quantity is often not fill brightness but:

> whether the boundary of the glyph remains distinct from the local photograph.

Therefore a headline can remain low-contrast and elegant if:

- enough of each glyph perimeter remains visible;
- the overall word remains recoverable.

Do not force uniformly high contrast.

Aim for:

> soft but unmistakable.

---

## 22. Texture interaction

Headline typography can tolerate more texture than supporting copy because of scale.

However:

- high texture + low luminance difference;
- strong subject edge + thin serif;
- bright highlight + light headline;

can create glyph loss.

Candidate placement receives a penalty when a large portion of thin serif detail crosses:

- bright ceramic;
- dense foliage;
- high-frequency highlights;
- thin architectural edge clusters;
- strong reflective textures.

---

# PART III — HEADLINE TONE SELECTION

## 23. Whole-word tone coherence

Default headline uses one coherent source-derived tone.

Preferred palette families:

- smoked ivory;
- parchment;
- warm taupe;
- muted brown;
- dusty olive-gray;
- dusty rose-gray;
- low-saturation charcoal where appropriate.

Do not solve mixed-background contrast by making individual letters unrelated colors.

---

## 24. No per-glyph color rescue

Forbidden by default:

- one light glyph + one dark glyph;
- alternating letter colors;
- per-letter opacity correction;
- independent letter shadows.

These destroy the editorial headline as one visual object.

If one coherent headline tone cannot work across the placement:

> change placement before introducing per-glyph adaptation.

---

## 25. Light-tone vs dark-tone candidate

For each serious headline placement, evaluate at least conceptually:

- one muted light-tone candidate;
- one muted dark-tone candidate;

derived from the source palette.

Choose whichever provides:

- better worst-glyph discriminability;
- better uniformity;
- better integration;
- lower visual aggression.

Do not assume oversized headline must always be cream.

---

## 26. Global Headline Luminance Gate remains

Even when local contrast needs improvement:

- headline must remain subordinate to the photographic subject;
- headline should not become one of the brightest dominant masses;
- headline should remain slightly desaturated;
- headline should remain integrated rather than sticker-like.

Local readability does not override subject priority.

---

# PART IV — PLACEMENT-FIRST REPAIR HIERARCHY

## 27. Repair order

When a headline candidate has poor local contrast or poor subject clearance, repair in this order:

### Stage 1 — Reposition

Try:

- translate the whole headline;
- move along negative-space corridor;
- increase subject clearance;
- move weak glyphs away from locally similar background.

This is the preferred repair.

---

### Stage 2 — Geometry micro-adjustment

If needed, adjust within frozen style:

- modest scale change;
- modest rise-angle change;
- modest crop change;
- slight baseline origin shift.

Do not change the geometry mode merely for convenience.

---

### Stage 3 — Whole-word tone switch

Try a coherent source-derived:

- lighter muted tone;
- darker muted tone.

Do not use pure white / pure black by default.

---

### Stage 4 — Whole-word opacity / tonal refinement

Adjust:

- whole-headline opacity;
- saturation;
- local tonal integration.

Do not vary glyphs independently.

---

### Stage 5 — Invisible Contrast Support

Use a subtle soft tonal underlay only when:

- placement is otherwise clearly superior;
- whole-word tone alone is insufficient;
- the needed correction is small;
- protected subjects are not altered.

---

### Stage 6 — Minimal edge support — exceptional fallback

Only if the design cannot be saved by earlier stages.

Potential techniques:

- extremely soft low-radius glow;
- extremely subtle edge separation;
- print-like tonal bloom.

Avoid visible:
- stroke;
- hard outline;
- obvious drop shadow.

If edge support becomes noticeable as an effect:

**REJECT / REPOSITION.**

---

## 28. Placement-first invariant

Do not rescue a fundamentally poor placement using styling effects.

If repositioning can solve:

- subject crowding;
- glyph loss;
- mixed-background contrast;

without materially damaging composition:

**reposition.**

This is a frozen V1.5 principle.

---

# PART V — INVISIBLE CONTRAST SUPPORT

## 29. Definition

**Invisible Contrast Support** is a low-frequency, feathered tonal adjustment behind a headline region.

It is not:

- a text box;
- a visible gradient card;
- a drop shadow;
- a glow sticker;
- a dark rectangle.

The viewer should perceive:

> clearer typography

not:

> an underlay element.

---

## 30. Allowed tonal support

If the headline is light:

- gently reduce background luminance only where needed.

If the headline is dark:

- gently lift background luminance only where needed.

Treatment should be:

- broad;
- feathered;
- low amplitude;
- source-color-aware;
- photographically plausible.

---

## 31. Underlay strength prior

Prompt-only target:

- “barely perceptible”;
- enough to recover weak glyph boundaries;
- not enough to visibly alter the photograph.

Future deterministic implementation prior:

- approximately 4–10% local luminance adjustment;
- feather radius roughly `0.35H–0.90H`;
- no hard boundary.

These are initial calibration priors.

---

## 32. Protected-subject restriction

Invisible Contrast Support should normally modify:

- Tier C background;
- non-critical low-semantic fields.

Do **not** visibly darken/lighten:

- face;
- hand;
- hero food/drink;
- product;
- logo/label;
- critical detail;

to make the headline easier to read.

If contrast fails because a headline crosses a Tier A subject:

> move the headline, change interaction mode, or use clean foreground occlusion.

Do not “fix” the subject.

---

## 33. Underlay shape

The support region should follow:

- headline optical envelope;
- local weak-contrast patches;
- surrounding photographic gradients.

Avoid:

- rectangular geometry;
- obvious pill/card shapes;
- one flat block beneath the whole word when only a small region needs help.

---

## 34. Underlay hard gate

Reject if a viewer can easily identify:

> “there is a dark/light patch behind the title.”

The correction should disappear into the photograph.

---

# PART VI — WHEN PLACEMENT MUST CHANGE

## 35. Mandatory reposition conditions

A headline placement must be changed when any of the following occurs:

1. DETACHED mode violates Tier A hard clearance;
2. headline sits inside the ambiguous proximity band without clear interaction;
3. a major glyph becomes locally unreadable;
4. contrast uniformity is severely unbalanced;
5. a coherent light or dark headline tone cannot solve the weak glyphs;
6. fixing contrast would require per-glyph color/opacity;
7. fixing contrast would require a clearly visible underlay;
8. underlay would materially modify a Tier A subject;
9. the headline creates subject-edge tangency without depth benefit;
10. the placement leaves insufficient viable space for mandatory script/supporting islands when another headline candidate avoids the conflict;
11. the headline crosses a busy region when an equally strong calmer candidate exists.

---

## 36. Placement-change preference

When two candidates are similar in composition:

prefer the one with:

- more Tier A breathing room;
- stronger worst-glyph contrast;
- more uniform glyph visibility;
- less need for correction effects;
- more room for supporting typography.

This prevents choosing a visually fragile placement merely because it is slightly more dramatic.

---

# PART VII — HEADLINE PLACEMENT SCORE

## 37. Candidate score

For headline placement candidate `P`, use conceptually:

`Q_H(P) =`
`+ subject_relationship`
`+ worst_glyph_contrast`
`+ contrast_uniformity`
`+ composition_balance`
`+ geometry/source_harmony`
`+ negative_space_quality`
`+ support_layout_room`
`+ depth_value`
`- texture_conflict`
`- correction_cost`
`- tangency_risk`

Recommended relative weights:

| Criterion | Weight |
|---|---:|
| Subject relationship / clearance | 20 |
| Worst-glyph local contrast | 18 |
| Contrast uniformity | 12 |
| Composition balance | 15 |
| Geometry / source-vector harmony | 10 |
| Negative-space quality | 8 |
| Supporting-layout room | 7 |
| Depth value | 5 |
| Crop/frame fit | 5 |
| Correction cost | penalty |
| Texture/tangency risk | penalty |

These are art-direction planning heuristics, not strict prompt arithmetic.

---

## 38. Correction-cost penalty

A candidate should be penalized if it needs:

- strong underlay;
- edge effect;
- aggressive tone;
- major crop compromise;
- reduced subject clarity.

A naturally readable placement should beat a fragile placement that requires rescue.

---

# PART VIII — PROMPT SEMANTICS FOR FUTURE INTEGRATION

## 39. Headline clearance semantics

Future production prompt should express:

> By default, keep the oversized headline clearly detached from the hero subject with visible breathing room. Do not let it drift unnecessarily close to the drink, food, hand, face, flower, product, logo, or other focal object. If headline interaction is selected, make the relationship clearly intentional through clean overlap or foreground occlusion; avoid the awkward middle state where the title nearly touches the subject without a clear depth effect.

---

## 40. Local contrast semantics

Future production prompt should express:

> Evaluate the headline against the actual local background behind every major glyph. Do not judge readability from the whole word average. No major letter should disappear into a locally similar background. Preserve the quiet, muted headline tone, but maintain enough local boundary contrast that each glyph remains immediately recognizable.

---

## 41. Contrast-uniformity semantics

Future prompt should express:

> Avoid a headline that is strong on one side and nearly invisible on the other. Keep glyph visibility reasonably uniform across the word. If one region falls onto a similarly bright or similarly colored background, reposition the headline before increasing brightness.

---

## 42. Placement-first semantics

Future prompt should explicitly state:

> Repair poor readability in this order: reposition first, then make a small geometry adjustment, then switch the whole-word tone, then make a subtle whole-word tonal/opacity refinement, then use a barely perceptible feathered tonal underlay. Do not use a visible stroke, heavy shadow, or opaque backing shape.

---

# PART IX — QUALITY GATES

## 43. G-A — Detached Headline Clearance

If interaction mode = DETACHED:

- Tier A hard clearance must pass;
- no accidental near-touch;
- breathing should be visually clear.

Failure:
**REVISE / REPOSITION.**

---

## 44. G-B — Ambiguous Proximity

Reject/revise if:

- headline nearly touches a subject;
- no clean overlap/occlusion exists;
- no clear detached breathing exists.

The relationship must read as either:

- detached;
- intentionally interactive.

---

## 45. G-C — Interactive Justification

If interaction mode = INTERACTIVE:

pass only if interaction produces clear depth/compositional gain.

Fail if interaction is merely:

- close placement;
- random overlap;
- masking convenience;
- compensation for lack of negative space.

---

## 46. G-D — Worst-Glyph Contrast

Reject/revise if any major glyph loses immediate recognizability against its actual background.

Do not accept a headline based on average word readability.

---

## 47. G-E — Contrast Uniformity

Reject/revise if one part of the headline is visibly much weaker than the rest.

Especially reject:

- first letters fading into bright background;
- terminal letters disappearing into highlights;
- central letters lost against similarly toned subject/background.

---

## 48. G-F — Thumbnail Readability

At phone/poster thumbnail scale:

- headline word remains recognizable;
- no major glyph requires zooming or contextual guessing.

The title may remain subtle.

It may not become visually incomplete.

---

## 49. G-G — Tone Coherence

Fail if local contrast is rescued through:

- unrelated per-glyph colors;
- obvious alternating tone;
- per-letter shadows;
- inconsistent opacity.

Headline remains one coherent typographic object.

---

## 50. G-H — Underlay Invisibility

If tonal support is used:

- no visible rectangle;
- no obvious spotlight;
- no obvious dark patch;
- no alteration of Tier A subject appearance.

If support itself becomes noticeable:

**REJECT / REPOSITION.**

---

## 51. G-I — Placement-First Compliance

Reject/revise if a visible stroke/shadow/underlay is used while a materially better headline placement was available.

---

# PART X — REALITY GATE

## 52. V1.5 validation set

Minimum:

**12 unseen photographs**

Recommended:

- 3 mixed bright/dark background headline fields;
- 3 light subject on light background scenes;
- 2 dark subject on dark background scenes;
- 2 sparse negative-space scenes;
- 2 subject-dense scenes with potential headline interaction.

At least:

- 4 should strongly test local contrast uniformity;
- 4 should test detached headline clearance;
- 3 should offer a genuine Interactive candidate;
- 3 should strongly favor Detached.

---

## 53. Reality Gate — headline clearance

Across 12:

- 12/12 no unintended Tier A headline collision;
- at least 10/12 show clearly comfortable detached breathing when DETACHED is selected;
- no accepted output contains ambiguous near-touch.

Interactive cases:

- only accepted when interaction produces visible depth/compositional benefit.

---

## 54. Reality Gate — local contrast

Across 12:

- 12/12 accepted headlines remain word-recognizable at normal view;
- at least 10/12 show no materially weak glyph region;
- no accepted output may have several letters visibly disappearing against same-tone background;
- at least 10/12 require no visible correction effect.

---

## 55. Reality Gate — repair hierarchy

Record for each generated headline:

- original placement candidate;
- whether reposition was needed;
- tone candidate chosen;
- whether underlay used;
- whether edge support used.

Expected house behavior:

- placement/tone solve most cases;
- underlay remains uncommon;
- visible edge support approaches zero.

---

# PART XI — IMPLEMENTATION ESCALATION

## 56. Prompt-first policy

V1.5 first implementation remains prompt-first.

Do not immediately add computer-vision contrast measurement.

First test whether explicit:

- Detached/Interactive arbitration;
- local glyph contrast;
- placement-first repair;
- soft underlay hierarchy;

are sufficient.

---

## 57. Escalation Gate

Escalate headline placement/contrast planning if, after one targeted prompt revision:

- >~20% of accepted-looking outputs still have obvious weak-glyph contrast;
- or >~20% show unwanted headline/subject crowding;
- or invisible underlay repeatedly becomes visible;
- or placement decisions repeatedly fail on mixed backgrounds.

Then treat the problem as implementation-capability limitation.

Possible deterministic/hybrid path:

1. subject masks;
2. headline optical envelope;
3. local luminance/color sampling;
4. per-glyph background analysis;
5. candidate placement search;
6. tone candidate evaluation;
7. contrast-uniformity scoring;
8. soft background support mask;
9. deterministic typography compositor.

---

## 58. Future deterministic metrics

A future implementation may calculate:

- relative luminance;
- CIE perceptual lightness;
- local edge contrast;
- texture density;
- glyph-boundary contrast;
- worst-glyph score;
- robust contrast-uniformity ratio;
- distance-to-subject field.

These are implementation options, not frozen technology requirements.

The frozen requirement is the visual behavior.

---

# PART XII — ACCEPTANCE CRITERIA

## 59. V1.5 is successful when

1. headline no longer drifts unnecessarily close to hero subjects;
2. Detached is the default interaction mode;
3. Interactive must earn its complexity;
4. near-touch without clear depth is rejected;
5. headline placement is evaluated against local background, not global average;
6. worst-glyph readability matters;
7. glyph visibility remains reasonably uniform across mixed backgrounds;
8. placement is changed before styling effects are added;
9. headline uses one coherent tone;
10. soft tonal underlay remains invisible and uncommon;
11. protected subjects are never visibly altered to rescue headline readability;
12. V1.4 supporting-copy placement remains intact;
13. V1.3 Rising-Baseline geometry remains intact;
14. the result stays quiet, photographic, and editorial rather than becoming high-contrast advertising typography.

---

# 60. Frozen V1.5 decision

V1.4 defines:

> where supporting typography can live around photographed subjects.

V1.5 defines:

> how the oversized headline should keep or intentionally break subject distance, and how it stays locally readable across heterogeneous photographic backgrounds.

The headline interaction rule is:

> **Detached by default. Interactive only when interaction is clearly better. Avoid ambiguous near-touch.**

The contrast rule is:

> **Judge the weakest glyph, not the average word.**

The repair rule is:

> **Placement first → geometry micro-adjustment → whole-word tone → whole-word tonal refinement → invisible tonal underlay → edge support only as exceptional fallback.**

The underlay rule is:

> **If the viewer notices the underlay, it is too strong.**

The governing principle is:

> **Give the headline air before giving it effects. Keep the word quiet, but never let part of it disappear.**
