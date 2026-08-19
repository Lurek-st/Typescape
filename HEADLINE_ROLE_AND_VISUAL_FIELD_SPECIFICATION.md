# Quiet Editorial Poster V1.6 — Headline Role & Visual Field Specification

**Status:** FROZEN REQUIREMENTS  
**Scope:** Headline role, monumental scale, typographic proportion, z-order/depth behavior, contrast polarity, role-dependent legibility, supporting-copy interaction with backdrop typography, and image-driven orientation arbitration  
**Parent system:** Quiet Editorial Poster V1.5  
**Integration status:** INTEGRATED INTO QUIET EDITORIAL POSTER V1.6. This document is the normative source for headline role, scale, depth relation, type proportion, polarity, role-dependent legibility, backdrop/support-copy coexistence, and orientation arbitration. Where older V1.2–V1.5 documents conflict, this V1.6 document takes precedence.

---

## 1. Why V1.6 exists

V1.3–V1.5 solved several real failure modes:

- rigidly rotated diagonal words;
- supporting copy packed too close to the headline;
- supporting copy invading photographed subjects;
- headline subject crowding;
- locally disappearing headline glyphs;
- excessive tonal rescue.

Those fixes improved reliability, but repeated comparison with the original four visual references exposed a deeper drift:

> the system increasingly treats the headline as well-behaved text placed on top of a photograph, while the reference style often treats the headline as part of the image architecture itself.

The four reference anchors share a stronger design idea:

- the primary headline is monumental;
- the letters are unusually tall and visually narrow;
- the word often behaves like a magazine masthead / environmental typographic field;
- foreground photographic subjects may sit above the word and occlude it;
- headline contrast is muted and background-adaptive;
- the word is allowed to be atmospheric rather than UI-like;
- horizontal and rising layouts are both valid;
- orientation is not the defining house style — the **role and scale** of the typography are.

V1.6 therefore redefines the oversized headline from a single placement object into a **visual-field system**.

---

# PART I — REFERENCE-DNA OBSERVATIONS

## 2. Calibration anchors

The four original reference posters are treated as the visual DNA calibration set.

### Reference A — SLICE

Observed characteristics:

- monumental serif word;
- approximately horizontal;
- title occupies a large fraction of the upper/middle frame;
- large-scale photo subject sits visually in front of the word;
- dark background → muted lighter title;
- title is visible but substantially dimmer than the brightest plate/highlights;
- title behaves partly as backdrop architecture rather than a normal caption.

### Reference B — CITRUS

Observed characteristics:

- monumental horizontal word;
- tall, narrow display-serif proportions;
- large subject sits in front of the typographic field;
- relatively light green background → darker muted title;
- strong polarity reversal relative to SLICE;
- small descriptor/script can coexist spatially with the large backdrop field.

### Reference C — GARDEN

Observed characteristics:

- monumental horizontal word;
- title spans almost the entire upper width;
- dark blue-green photographic field → somewhat lighter desaturated title;
- title remains below the brightness of glass highlights;
- subject and decorative elements visually interlock with the headline field;
- supporting copy may sit over or within the broader typographic territory without becoming visually attached to a single letter.

### Reference D — PISTACHIO

Observed characteristics:

- monumental rising-baseline word;
- upright glyphs along a rising baseline;
- foreground plate/hand/bag occlude or visually sit above the word;
- muted light-mid title over darker warm background;
- title acts as a background plane rather than a detached label.

---

## 3. Reference-DNA conclusions

The reference set strongly supports these house-style conclusions:

1. **Monumental scale is more fundamental than diagonal orientation.**
2. **Backdrop behavior is a primary headline role, not an exception.**
3. **Foreground subject occlusion can be ordinary composition, not a rare “interactive effect.”**
4. **Headline polarity is adaptive to the background field.**
5. **Headline contrast is moderate rather than maximal.**
6. **Some glyph attenuation/occlusion is acceptable in backdrop mode if the word architecture remains recognizable.**
7. **Tall, narrow, high-contrast display-serif proportions matter substantially.**
8. **Horizontal and Rising Baseline are both valid; orientation must be source-driven.**
9. **Supporting microcopy can sometimes occupy the same broad visual field as backdrop typography.**
10. **The large headline should feel like image-making, not merely text placement.**

---

# PART II — ORTHOGONAL HEADLINE CONTROL MODEL

## 4. Separate the headline into independent control axes

V1.6 freezes five separate headline variables:

### A. HEADLINE_ROLE
- `BACKDROP`
- `DISPLAY`

### B. DEPTH_RELATION
- `DETACHED`
- `INTERLOCKED`

### C. ORIENTATION
- `HORIZONTAL`
- `RISING`

### D. SCALE_CLASS
- `LARGE`
- `MONUMENTAL`

### E. POLARITY
- `MUTED-LIGHT`
- `MUTED-DARK`

These axes must not be conflated.

Examples:

- BACKDROP + INTERLOCKED + HORIZONTAL + MONUMENTAL + MUTED-DARK
- BACKDROP + INTERLOCKED + RISING + MONUMENTAL + MUTED-LIGHT
- DISPLAY + DETACHED + HORIZONTAL + LARGE + MUTED-LIGHT
- DISPLAY + DETACHED + RISING + LARGE + MUTED-DARK

---

# PART III — HEADLINE ROLE

## 5. BACKDROP role

### Definition

The headline becomes a graphic layer of the photograph.

It functions more like:

- masthead field;
- environmental lettering;
- typographic scenery;
- image architecture;

than ordinary foreground text.

### Required character

A BACKDROP headline is normally:

- monumental;
- low-to-moderate contrast;
- visually behind the focal subject when clean depth is possible;
- tolerant of controlled crop;
- tolerant of partial subject occlusion;
- structurally recognizable as a word even if individual glyphs are not perfectly exposed.

### BACKDROP is the primary house-style role

If BACKDROP and DISPLAY are both genuinely strong:

> **choose BACKDROP.**

This is a deliberate house-style prior derived from the four visual reference anchors.

This prior is role-specific and does **not** imply a fixed orientation prior.

---

## 6. DISPLAY role

### Definition

The headline behaves as a large but more conventional editorial title.

It remains part of the image composition, but:

- is more detached;
- is expected to preserve clearer glyph-level readability;
- typically occupies less canvas area;
- uses more explicit breathing space from the focal subject.

DISPLAY is preferred when:

- no clean typographic backdrop field exists;
- foreground masking would be fragile;
- the subject fills most of the frame;
- the headline must remain highly readable;
- monumental type would damage the photograph;
- the word is too long/complex for backdrop treatment;
- background contrast is too heterogeneous for a stable backdrop field.

---

## 7. Role arbitration

Evaluate one strong BACKDROP candidate and one strong DISPLAY candidate whenever both are viable.

Suggested score:

| Criterion | BACKDROP relevance |
|---|---:|
| Monumental-scale viability | 20 |
| Clean subject/depth layering potential | 20 |
| Background field continuity | 15 |
| Word-shape compatibility | 15 |
| Subject remains visually dominant | 10 |
| Contrast/polarity stability | 10 |
| Supporting-copy compatibility | 5 |
| Crop tolerance | 5 |
| **Total** | **100** |

DISPLAY is evaluated against equivalent composition/readability criteria.

Let:

- `S_B = best BACKDROP score`
- `S_D = best DISPLAY score`

Classification:

- `S_B - S_D >= +8` → `BACKDROP-PREFERRED`
- `S_D - S_B >= +8` → `DISPLAY-PREFERRED`
- otherwise → `BOTH-VALID`

For `BOTH-VALID`:

> choose BACKDROP unless a specific readability/source-preservation reason favors DISPLAY.

This is the only strong house prior added by V1.6.

---

# PART IV — DEPTH RELATION

## 8. DETACHED

Headline and focal subject occupy separate visual territories.

Use when:

- role = DISPLAY;
- subject silhouette does not support clean masking;
- overlap would obscure critical detail;
- typography already has enough visual presence without depth interlock.

Retain V1.5 detached subject-clearance rules for DISPLAY headlines.

---

## 9. INTERLOCKED

The headline is clearly integrated into photographic depth.

Normal BACKDROP z-order:

`photographic background`
→ `headline backdrop`
→ `foreground focal subject`
→ `supporting typography`
→ `ornaments`

The subject is allowed to occlude the title.

### INTERLOCKED is not “near-touch”

Valid:
- subject clearly covers part of a letter;
- title runs behind a plate/cup/flower/hand;
- title is obviously a deeper plane.

Invalid:
- title sits 5–20 px from the subject with no clear relationship;
- a letter almost touches an object edge;
- masking is ambiguous or accidental.

V1.5’s ambiguous-near-touch rejection remains valid.

---

## 10. Critical Detail rule

Even in BACKDROP + INTERLOCKED:

- preserve face;
- preserve eyes;
- preserve key hand gesture;
- preserve readable logo/label;
- preserve hero garnish/foam art;
- preserve critical product detail.

Preferred implementation:

> the subject occludes the headline.

Do not solve depth by painting the headline over the critical subject.

---

# PART V — MONUMENTAL SCALE

## 11. Scale is a first-class style variable

V1.6 explicitly supersedes earlier “65–100% width” language as the general backdrop target.

That older range may still be appropriate for DISPLAY.

BACKDROP requires a larger visual envelope.

---

## 12. Scale metrics

Let:

- `W_c` = poster width
- `H_c` = poster height
- `W_h` = un-cropped visual headline width
- `H_cap` = headline cap height

Define:

`R_w = W_h / W_c`

`R_h = H_cap / H_c`

---

## 13. BACKDROP scale prior

Initial calibration prior:

### Width

`R_w ≈ 0.90 – 1.30`

Typical:
- nearly full width;
- full width;
- intentionally exceeding canvas.

### Cap height

`R_h ≈ 0.26 – 0.42`

The title should visibly occupy a major architectural portion of the poster.

### Controlled crop

Allowed:
- terminal crop;
- partial top/bottom crop;
- off-canvas letter extremity;

when word identity remains structurally recoverable.

Preferred crop:
- visually intentional;
- normally not so severe that the word becomes impossible to infer.

These ranges are **initial V1.6 calibration priors**, to be validated in Reality Gate.

---

## 14. DISPLAY scale prior

Initial prior:

### Width
`R_w ≈ 0.70 – 1.05`

### Cap height
`R_h ≈ 0.18 – 0.30`

DISPLAY may still be very large.

It simply does not need to function as an environmental background plane.

---

## 15. Anti-shrink gate

If role = BACKDROP and the title visually behaves like ordinary heading text:

**REVISE.**

Indicators:

- cap height too small to participate in the image;
- large unused background field remains;
- subject and title read as unrelated layers;
- title could be mistaken for a standard social-media headline.

BACKDROP must earn the name through scale.

---

# PART VI — TYPEFACE PROPORTION PROFILE

## 16. Reference-derived type character

Preferred large-headline profile:

- high-contrast editorial display serif;
- tall capitals;
- visually narrow/condensed proportions;
- fine hairlines;
- refined serifs;
- long vertical strokes;
- elegant, slightly fashion/editorial character;
- enough internal contrast to remain graphic at large size.

---

## 17. Designed proportion, not crude stretching

The desired effect may visually resemble vertical stretching.

However, production behavior should prefer:

1. actual condensed/narrow display typeface;
2. variable-font `wdth` axis;
3. display optical sizing where supported;
4. purpose-designed alternate glyphs;
5. only very small geometric correction if absolutely necessary.

Do not use large blind `scaleX` / `scaleY` distortion as the normal way to create the house proportions.

### Prompt-only semantic target

Use language such as:

> “very tall, narrow, high-contrast editorial display serif, refined condensed proportions, elongated vertical rhythm, fine hairlines, designed proportions rather than mechanically stretched lettering.”

---

## 18. Mechanical scaling guardrail

For a future deterministic renderer:

- prefer 100% geometric scale using the correct font instance;
- if minor correction is unavoidable, treat roughly 95–105% anisotropic scaling as a calibration operation, not a style generator;
- larger distortion should trigger font-instance/typeface reconsideration.

This is a workflow guardrail, not a current prompt hard gate.

---

## 19. Role-aware word length

BACKDROP headline preferred word length:

**5–9 letters**

This matches the reference calibration well and supports monumental scale.

DISPLAY may use:

**4–11 letters**

Longer words may still work in BACKDROP if:
- condensed proportions are strong;
- crop remains controlled;
- whole-word architecture remains recognizable.

Do not choose a weaker word solely because it fits more easily.

---

# PART VII — ROLE-DEPENDENT LEGIBILITY

## 20. DISPLAY legibility

DISPLAY retains V1.5’s stronger rules:

- major glyphs should remain immediately recognizable;
- Worst-Glyph Principle applies;
- contrast uniformity matters;
- large local fade is a revision condition.

---

## 21. BACKDROP legibility

BACKDROP intentionally uses a different standard.

The primary question becomes:

> **Does the word remain structurally recognizable as an environmental typographic field?**

Not:

> Is every stroke equally clear?

BACKDROP may allow:

- foreground-subject occlusion;
- mild local attenuation;
- hairline loss against texture;
- controlled crop;
- some glyph/background merging.

---

## 22. Structural Word Recognition Gate

For BACKDROP, pass when:

- the overall word can be recognized at normal viewing size;
- enough major letter landmarks remain visible;
- crop/occlusion reads as deliberate;
- title still contributes clear typographic architecture;
- no entire long segment of the word disappears into the background.

Reject/revise when:

- word identity is lost;
- several consecutive letters become unrecognizable;
- title becomes visual noise rather than a word;
- masking/crop appears accidental.

---

## 23. Worst-Glyph rule becomes role-dependent

### DISPLAY
Keep V1.5 Worst-Glyph hard/revise logic.

### BACKDROP
Do **not** require every glyph to independently pass the same strict threshold.

Instead check:

- whole-word recognition;
- distribution of visible landmarks;
- continuity of typographic structure.

This prevents V1.5 readability optimization from over-brightening or over-correcting backdrop typography.

---

# PART VIII — ADAPTIVE CONTRAST POLARITY

## 24. Polarity is background-driven

Do not default to cream/ivory.

Evaluate the actual headline background field.

### If background field is predominantly dark

Choose:
`MUTED-LIGHT`

Examples:
- smoky parchment;
- desaturated blue-gray;
- dusty warm ivory;
- muted rose-beige.

### If background field is predominantly light

Choose:
`MUTED-DARK`

Examples:
- olive-gray;
- warm taupe;
- muted umber;
- dusty charcoal;
- desaturated brown-gray.

---

## 25. Moderate opposition

The headline should oppose the background enough to separate,

but should not use maximal polarity.

House principle:

> **contrast polarity should be clear; contrast magnitude should remain restrained.**

The focal photographic subject and strongest natural highlights retain visual priority.

---

## 26. Mixed-background field

When one title crosses mixed luminance:

1. evaluate alternate placement;
2. evaluate MUTED-LIGHT;
3. evaluate MUTED-DARK;
4. choose the polarity that preserves the best whole-word architecture;
5. allow natural local variation in BACKDROP role;
6. only then consider very subtle tonal support.

Do not:
- switch letter color individually;
- alternate dark/light glyphs;
- force every hairline to equal contrast.

---

## 27. Role-dependent contrast

### BACKDROP

Target:
- moderate separation;
- atmospheric integration;
- subject remains dominant;
- natural local fading is acceptable.

### DISPLAY

Target:
- clearer separation;
- stronger local glyph recognizability;
- still subordinate to the focal subject.

---

## 28. Highlight ceiling

Regardless of polarity:

- headline should normally stay dimmer/less salient than the brightest focal subject highlight;
- avoid pure white and pure black by default;
- avoid bright-title rescue that turns the title into the primary luminous object.

---

# PART IX — TONAL SUPPORT

## 29. BACKDROP tonal-support policy

Default:

`TONAL SUPPORT = NONE`

Because BACKDROP is allowed to integrate with the image.

Do not add tonal underlay merely to equalize every glyph.

Use subtle support only if:
- whole-word architecture is collapsing;
- placement/polarity cannot solve it;
- the correction remains invisible.

---

## 30. DISPLAY tonal-support policy

Retain V1.5 hierarchy:

1. reposition;
2. geometry adjustment;
3. coherent tone switch;
4. whole-word tonal refinement;
5. invisible tonal support;
6. minimal edge support only as exceptional fallback.

---

# PART X — SUPPORTING COPY INSIDE A BACKDROP FIELD

## 31. V1.3 Headline Exclusion Zone becomes role-dependent

The previous rule:

> supporting copy must remain outside a 0.30H hard Headline Exclusion Zone

remains valid for `DISPLAY`.

It is **too restrictive for BACKDROP** and conflicts with the reference DNA.

---

## 32. BACKDROP Overlay Permit

When role = BACKDROP:

supporting typography may occupy the same broad visual field as the giant headline if:

- it remains clearly legible;
- it does not attach awkwardly to one letter edge;
- hierarchy remains obvious;
- it does not create a dense text cloud;
- it does not cover the focal subject;
- it uses stable tonal/negative-space pockets.

Allowed:
- descriptor across counters/gaps between large letters;
- small serif text over a low-contrast portion of giant type;
- script over a quiet backdrop-title region;
- keywords inside a broad backdrop territory.

This is normal magazine-style layering, not an error.

---

## 33. BACKDROP micro-spacing rule

Instead of a large universal exclusion halo, use local optical separation.

Supporting copy should avoid:

- sitting directly on a high-contrast headline stroke edge;
- tangency with large serif terminals;
- small text exactly following a giant glyph contour;
- a dense overlap where microcopy becomes unreadable.

Preferred minimum local optical gap from a dominant large-title stroke:

approximately `0.05H – 0.12H`

when no intentional overlay is used.

This is an initial visual prior.

---

## 34. DISPLAY exclusion rule

If role = DISPLAY:

retain:

- hard `0.30H`
- preferred `0.45H`

Headline Island remains exclusive.

---

# PART XI — ORIENTATION ARBITRATION RESET

## 35. Remove fixed diagonal house prior

V1.6 explicitly supersedes:

> “BOTH-VALID → diagonal by default”

and the old conceptual:

> “70:30 diagonal/horizontal”

style prior.

These rules caused orientation collapse.

---

## 36. New orientation states

Use:

- `HORIZONTAL-PREFERRED`
- `RISING-PREFERRED`
- `BOTH-VALID`

The word `DIAGONAL` is replaced by `RISING` at this layer because the desired geometry is a Rising Baseline, not rigid rotation.

---

## 37. Orientation score

Evaluate:

| Criterion | Weight |
|---|---:|
| Subject / critical-detail compatibility | 20 |
| Headline-role compatibility | 20 |
| Background-field fit | 15 |
| Source-vector harmony | 15 |
| Monumental-scale viability | 10 |
| Word-shape / crop fit | 10 |
| Supporting-copy room | 5 |
| Editorial calm / balance | 5 |
| **Total** | **100** |

Let:

`Δ_O = S_Rising - S_Horizontal`

Classification:

- `Δ_O >= +8` → `RISING-PREFERRED`
- `Δ_O <= -8` → `HORIZONTAL-PREFERRED`
- otherwise → `BOTH-VALID`

---

## 38. BOTH-VALID arbitration

When BOTH-VALID:

### First tie-break

Choose the orientation that better supports the selected headline role.

For BACKDROP, prefer the orientation that gives:
- larger coherent typographic field;
- cleaner subject interlock;
- better crop;
- more stable polarity;
- stronger whole-word architecture.

For DISPLAY, prefer:
- source vector;
- negative-space fit;
- detached balance.

### Second tie-break

If still effectively tied:

> use a neutral **50:50 random tie-breaker**.

There is no diagonal/rising style prior.

Randomness is permitted only after the visual evidence cannot meaningfully distinguish the two orientations.

---

## 39. Anti-collapse gate

During validation:

if BOTH-VALID cases repeatedly collapse to one orientation despite comparable evidence,

investigate hidden prior leakage.

The Skill should be capable of producing both:

- horizontal monumental typography;
- rising-baseline monumental typography.

---

# PART XII — HORIZONTAL BACKDROP

## 40. Horizontal is a first-class house composition

Horizontal headline is not the “safe fallback.”

It can be the strongest composition when:

- the background field is broad;
- the subject is vertically dominant;
- the headline behaves like a masthead;
- horizontal type creates a calm photographic plane;
- subject occlusion naturally cuts through the title.

For BACKDROP + HORIZONTAL:

- use monumental scale;
- allow crop;
- allow foreground subject occlusion;
- preserve designed tall/narrow proportions;
- use adaptive polarity.

---

# PART XIII — RISING BACKDROP

## 41. Rising remains a first-class house composition

Retain V1.3 geometry:

- upright glyphs;
- linear rising baseline;
- no rigid word rotation;
- no shear/perspective warp.

For BACKDROP + RISING:

- scale remains monumental;
- subject may occlude the word;
- baseline follows source/layout evidence;
- rise must not force the title into a smaller safe label.

The word should still feel like a giant field, not a diagonal sticker.

---

# PART XIV — SCALE / ORIENTATION COUPLING

## 42. Do not sacrifice scale merely to preserve orientation

If Rising requires shrinking a BACKDROP word substantially below backdrop scale:

compare a horizontal monumental candidate.

Prefer:

> strong horizontal BACKDROP

over:

> weak undersized Rising title.

Likewise, do not force horizontal if Rising enables a clearly stronger monumental field.

Priority:

1. role;
2. monumental scale;
3. source/subject integration;
4. orientation.

---

# PART XV — SUBJECT PRIORITY

## 43. Headline as background does not mean headline dominates

Even at monumental size:

- focal subject remains the primary photographic read;
- headline is a large secondary architecture;
- supporting copy remains tertiary.

Scale and salience are different variables.

A title can be physically enormous while remaining tonally quiet.

This is a central V1.6 house principle.

---

# PART XVI — ORNAMENTS

## 44. Backdrop ornament integration

Minimal stars may:

- sit in front of backdrop typography;
- occupy gaps between letters;
- support the editorial field.

They must not:
- cover critical subjects;
- become brighter than focal highlights;
- compensate for poor typography;
- turn the poster into a sticker collage.

Ornament count remains restrained.

---

# PART XVII — PROMPT SEMANTICS FOR FUTURE INTEGRATION

## 45. BACKDROP prompt semantics

Future production prompt should include language equivalent to:

> Treat the oversized headline as part of the photographic image architecture, not merely text placed on top. Make it monumental, tall, narrow, and editorial. It may extend beyond the frame and may sit behind the foreground subject, with the subject cleanly occluding parts of the word. The title should remain tonally quiet and atmospheric while preserving recognizable whole-word structure.

---

## 46. Proportion prompt semantics

> Use a very tall, narrow, high-contrast editorial display serif with refined condensed proportions, fine hairlines, elongated vertical rhythm, and designed letterforms. Do not simulate this look with crude mechanical stretching or skewing.

---

## 47. Polarity prompt semantics

> If the headline field is dark, use a restrained muted-light title. If the field is light, use a restrained muted-dark title. Create clear but moderate polarity. Keep the title less visually bright/salient than the focal photographic subject and its strongest highlights.

---

## 48. Role-dependent legibility prompt semantics

### BACKDROP

> Do not over-correct every glyph. Controlled subject occlusion, crop, and mild local fading are allowed. Preserve the recognizable architecture of the whole word.

### DISPLAY

> Keep every major glyph clearly recognizable and apply the stronger V1.5 local-contrast rules.

---

## 49. Orientation prompt semantics

> Decide Horizontal versus Rising from the photograph, headline role, source vector, background field, and subject interlock. Do not default to Rising. If both are equally strong after visual arbitration, use a neutral random tie-breaker.

---

# PART XVIII — HARD GATES

## 50. G-A — Role mismatch

Reject/revise if a role is declared BACKDROP but:

- scale is ordinary;
- title reads like a normal heading;
- no meaningful typographic field is created.

---

## 51. G-B — Backdrop subject priority

Reject if monumental title becomes more visually salient than the hero subject due to:

- excessive brightness;
- excessive saturation;
- excessive local contrast;
- aggressive outline/shadow.

---

## 52. G-C — Backdrop word collapse

Reject/revise if:
- whole word becomes unrecognizable;
- several consecutive letters disappear;
- crop/occlusion reads accidental.

Mild glyph attenuation alone is not failure.

---

## 53. G-D — Mechanical distortion

Reject/revise if the letterforms visibly look crudely stretched, squashed, or warped rather than designed as tall/condensed display type.

---

## 54. G-E — Polarity mismatch

Revise if:
- light title disappears on light field while dark option was viable;
- dark title disappears on dark field while light option was viable;
- headline uses maximum black/white contrast unnecessarily.

---

## 55. G-F — Orientation prior leakage

Investigate/revise if orientation appears chosen from a style habit rather than image evidence.

Signs:
- repeated Rising despite horizontal field superiority;
- repeated horizontal despite clear rising source vector;
- explanation relies on “house style percentage.”

---

## 56. G-G — Backdrop microcopy exclusion overreach

Revise if BACKDROP mode artificially pushes all supporting copy far away solely because an old DISPLAY exclusion halo was applied.

Supporting microcopy may occupy the same broad backdrop field when clean.

---

## 57. G-H — Display exclusion underreach

If DISPLAY role:
retain V1.5/V1.4 text-to-headline separation.

Do not apply BACKDROP overlay permission to a DISPLAY title.

---

# PART XIX — EVALUATION DIMENSIONS FOR FUTURE RUBRIC

## 58. Headline role fidelity

Suggested future rubric dimension:

**15 points**

Evaluate:
- BACKDROP actually behaves as environmental typography;
- DISPLAY actually behaves as clear display title;
- role matches source.

---

## 59. Monumental scale / visual-field integration

Suggested:

**12 points**

Evaluate:
- title scale;
- frame crop;
- subject interlock;
- giant-type architecture.

---

## 60. Typeface proportion character

Suggested:

**8 points**

Evaluate:
- tall/narrow display quality;
- high-contrast serif character;
- no crude stretch.

---

## 61. Polarity / salience

Suggested:

**10 points**

Evaluate:
- background-adaptive light/dark choice;
- restrained contrast;
- subject remains primary.

---

## 62. Orientation appropriateness

Suggested:

**8 points**

Evaluate:
- image-driven selection;
- no fixed orientation bias;
- Rising geometry correctness when used.

These weights must later be redistributed within a 100-point integrated rubric.

---

# PART XX — V1.6 REALITY GATE

## 63. Validation philosophy

V1.6 must not be validated by only attractive café/still-life images.

The Reality Gate should deliberately include images where:

- giant backdrop type is clearly appropriate;
- giant backdrop type is clearly inappropriate;
- horizontal is strongly better;
- Rising is strongly better;
- both orientations are valid;
- background is dark;
- background is light;
- background is mixed.

---

## 64. Minimum validation set

Recommended minimum:

**16 unseen photographs**

### Role coverage

- 8 clearly BACKDROP-eligible
- 4 clearly DISPLAY-preferred
- 4 BOTH-VALID role cases

### Orientation coverage

Within the set, deliberately include:

- 4 strongly HORIZONTAL-favored
- 4 strongly RISING-favored
- 4 BOTH-VALID orientation
- remaining 4 unconstrained

### Polarity coverage

- at least 4 dark headline fields
- at least 4 light headline fields
- at least 4 mixed headline fields

---

## 65. Reality Gate — role

Targets:

- BACKDROP-eligible cases should usually produce genuinely monumental typography;
- DISPLAY-preferred cases should not be forced into giant background type;
- BOTH-VALID should reflect house BACKDROP prior without sacrificing the source.

Failure mode:

> everything becomes BACKDROP.

That is role overfit.

---

## 66. Reality Gate — scale

For accepted BACKDROP outputs:

- title must visibly function as a major visual field;
- no systematic shrinkage toward V1.5-size title;
- controlled crop/occlusion may occur;
- subject remains visually primary.

If BACKDROP outputs consistently feel merely “large” rather than “monumental”:

**scale prior is too weak.**

---

## 67. Reality Gate — orientation

Strongly HORIZONTAL cases:
- should remain horizontal.

Strongly RISING cases:
- should use Rising Baseline.

BOTH-VALID cases:
- should demonstrate that both orientations remain reachable;
- if all/most repeatedly choose one direction without visual justification, investigate orientation prior leakage.

Do not impose a global output percentage as the final success metric.

---

## 68. Reality Gate — polarity

Expected:

- dark headline field → usually MUTED-LIGHT;
- light headline field → usually MUTED-DARK;
- mixed field → whichever gives stronger whole-word architecture.

No accepted output should default to cream purely from habit.

---

## 69. Reality Gate — legibility by role

### DISPLAY
- retain strong glyph-level recognition.

### BACKDROP
- whole word remains structurally recognizable;
- controlled glyph attenuation/subject occlusion is allowed;
- no unnecessary tonal rescue.

---

## 70. Reality Gate — type proportion

Accepted outputs should consistently read as:

- tall;
- narrow;
- refined;
- display/editorial;

not:

- ordinary serif enlarged;
- crudely stretched type;
- wide book serif;
- generic social-media font.

---

# PART XXI — IMPLEMENTATION ESCALATION

## 71. Prompt-first policy

V1.6 should first be tested as a prompt/control-system upgrade.

Do not immediately add deterministic font rendering.

---

## 72. Escalate if type proportions are unstable

If image-model generation repeatedly fails to create:

- tall/narrow designed glyph proportions;
- stable monumental scale;
- clean backdrop occlusion;
- consistent orientation decisions;

then move the typography layer toward deterministic/hybrid composition.

Possible future implementation:

1. deterministic serif/variable-font selection;
2. `wdth` / `opsz` / `wght` axis control;
3. SVG/Canvas/Pillow/browser text compositor;
4. subject segmentation mask;
5. backdrop z-order compositing;
6. role-aware crop;
7. polarity analysis;
8. local texture/luminance evaluation.

---

# PART XXII — FROZEN V1.6 DECISIONS

## 73. Headline role

The headline is not always foreground text.

It may be:

\[
\boxed{\text{BACKDROP}}
\]

or:

\[
\boxed{\text{DISPLAY}}
\]

BACKDROP is the house-style preference when both are equally strong.

---

## 74. Scale

For BACKDROP:

> **monumental, frame-participating, crop-tolerant.**

Do not shrink the title into a safe label.

---

## 75. Depth

BACKDROP may sit behind the focal subject.

Foreground subject occlusion is normal when clean.

Near-touch without depth remains invalid.

---

## 76. Typeface proportion

Use:

> **tall, narrow, high-contrast editorial display-serif proportions.**

Prefer designed condensed/variable-width behavior over crude mechanical stretching.

---

## 77. Polarity

Use adaptive moderate polarity:

\[
\text{dark field} \rightarrow \text{muted-light headline}
\]

\[
\text{light field} \rightarrow \text{muted-dark headline}
\]

The title remains less salient than the focal photographic subject.

---

## 78. Legibility

DISPLAY:
> strongest glyph-level readability.

BACKDROP:
> whole-word structural recognizability.

Do not force BACKDROP to behave like UI text.

---

## 79. Supporting copy

DISPLAY:
> retain Headline Exclusion Zone.

BACKDROP:
> supporting copy may coexist within the broad giant-type field when visually clean.

---

## 80. Orientation

No fixed diagonal/rising prior.

Choose:
- HORIZONTAL when it best fits;
- RISING when it best fits.

If truly tied after visual arbitration:

> neutral 50:50 random tie-breaker.

---

## 81. Governing principle

> **The giant headline is not merely information placed on the photograph. In its strongest mode, it becomes a quiet typographic landscape inside the photograph: monumental in scale, restrained in salience, adaptive in polarity, and capable of sitting behind the subject as part of the image itself.**
