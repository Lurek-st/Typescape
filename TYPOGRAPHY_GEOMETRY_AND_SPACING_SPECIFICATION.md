# V1.6 SUPERSESSION NOTICE

This file remains normative for Rising-Baseline geometry: upright glyphs, linear baseline rise, no rigid whole-word rotation, no shear, and no arbitrary glyph jitter.

For V1.6 production, the following older constraints are **role-dependent or superseded**:

- any general headline width prior around `65–100% poster width` is superseded by role-specific scale;
- BACKDROP initial calibration is approximately `0.90–1.30 canvas width` and `0.26–0.42 canvas height` cap-height;
- DISPLAY initial calibration is approximately `0.70–1.05 canvas width` and `0.18–0.30 canvas height` cap-height;
- the `0.30H / 0.45H` Headline Exclusion Zone remains for DISPLAY, but is not universal in BACKDROP mode.

See `HEADLINE_ROLE_AND_VISUAL_FIELD_SPECIFICATION.md`.

# Quiet Editorial Poster V1.3 — Typography Geometry & Spacing Specification

**Status:** FROZEN REQUIREMENTS  
**Scope:** Headline geometry, sloped-baseline construction, letter positioning, typography spacing, text-island layout, and handwritten-script signature  
**Parent system:** Quiet Editorial Poster V1.2  
**Integration status:** INTEGRATED INTO QUIET EDITORIAL POSTER V1.3. The requirements below are preserved as the normative typography geometry and spacing source; `SKILL.md`, `PROMPT_TEMPLATE.md`, layout/copy systems, quality gates, and rubric implement them.

---

## 1. Purpose

V1.2 successfully promoted headline orientation to a first-class art-direction decision and proved that the system can select a diagonal headline when appropriate.

The first V1.2 diagonal Reality Gate exposed a second-order failure:

> the system often interprets “diagonal headline” as a rigidly rotated horizontal text object.

That implementation is not the intended Quiet Editorial Poster house style.

The desired reference geometry is closer to:

> upright glyphs positioned along a clean linear rising baseline.

The letters themselves remain vertically upright. Their baseline anchors rise progressively from left to right, producing a precise parallelogram-like word envelope.

V1.3 also addresses two additional typography failures:

1. supporting copy clustering too close to the oversized headline;
2. handwritten script being optional rather than a consistent house-style signature.

The goal is not to make typography more decorative.

The goal is to make typography more **architecturally controlled, spacious, and repeatable**.

---

## 2. Relationship to V1.2

V1.2 orientation arbitration remains valid.

The following V1.2 concepts are retained:

- `DIAGONAL-PREFERRED`
- `BOTH-VALID`
- `HORIZONTAL-PREFERRED`
- diagonal house-style preference in BOTH-VALID cases
- source-vector analysis
- headline luminance gate
- one-dominant-direction principle
- subject preservation
- exact-copy discipline

V1.3 changes the **geometric realization** of a selected diagonal headline.

### Frozen reinterpretation

When V1.2 selects `DIAGONAL`, the default V1.3 realization is:

**SLOPED-BASELINE / RISING-BASELINE HEADLINE**

not:

**RIGIDLY ROTATED TEXT BLOCK**

Rigid rotation becomes exception-only.

---

## 3. Typography geometry modes

The headline geometry system contains three modes.

### 3.1 HORIZONTAL BASELINE

Standard horizontal typesetting.

- glyphs upright;
- shared horizontal baseline;
- normal kerning/tracking;
- controlled crop allowed.

Use when V1.2 selects horizontal.

---

### 3.2 RISING BASELINE — HOUSE DIAGONAL MODE

This is the default diagonal realization.

Properties:

- glyph local vertical axes remain parallel to the poster Y-axis;
- glyphs are not rigidly rotated with the word;
- glyphs are not sheared or perspective-warped;
- horizontal letter order and spacing are preserved;
- each successive glyph receives a vertical offset from one shared linear baseline function;
- the word rises from lower-left toward upper-right unless the source strongly justifies the opposite sign;
- upper and lower optical envelopes remain approximately parallel;
- left/right glyph stems remain upright;
- the overall headline envelope reads approximately as a parallelogram.

This mode should visually resemble:

> upright letters standing on a clean uphill line.

---

### 3.3 RIGID ROTATION — EXCEPTION ONLY

The entire word is rotated as one rigid object.

This is **not** the default Quiet Editorial Poster diagonal treatment.

It may be used only when:

- a future explicit style branch calls for experimental typography;
- the user explicitly asks for rigid rotation;
- or a later specification adds a justified exception.

For ordinary V1.3 production:

> rigid rotation does not satisfy the diagonal-house-style requirement.

---

## 4. Mathematical definition of Rising Baseline

Use poster coordinates:

- `x` increases to the right;
- `y` increases downward.

Let the headline's visual rise angle be `α`, where positive `α` means the word rises toward the right.

For glyph `i`, let:

- `x_i` = horizontal baseline anchor produced by normal text shaping;
- `x_0` = reference anchor, normally the first glyph baseline anchor;
- `y_0` = baseline position of the reference glyph.

Then the target baseline position is:

`y_i = y_0 - tan(α) * (x_i - x_0)`

The horizontal position remains:

`x'_i = x_i`

The glyph's local rotation remains:

`θ_glyph_i = 0°`

The glyph's local shear remains:

`shear_i = 0`

Therefore the diagonal effect comes from **vertical translation by position**, not from rotating each glyph.

### Meaning

- the baseline path has slope;
- the glyphs do not.

This distinction is mandatory.

---

## 5. Linear-baseline regularity

The baseline must appear intentional and mathematically clean.

### Required

- glyph baseline anchors follow one linear trend;
- no arbitrary per-letter vertical jumps;
- no wavy or irregular path;
- no manual-looking staircase;
- no individual letter rotation used to fake the slope.

### Visual tolerance

For prompt-only image generation:

- the baseline should visually fit one straight line;
- glyph stems should appear upright within normal rendering variation.

For future deterministic rendering:

- baseline residual should normally remain within approximately `0.02H`;
- a looser visual QC threshold of approximately `0.04H` may be used for model-generated images.

`H` = headline cap height.

---

## 6. Parallelogram envelope

For an uppercase headline with approximately equal cap height:

- baseline anchors form one sloped line;
- cap-top anchors form a second approximately parallel sloped line;
- left and right terminal boundaries remain visually vertical;
- the overall word envelope approximates a parallelogram.

This is the target visual structure.

### Reject

- rotated rectangular text box;
- trapezoid from perspective warp;
- italic shear of the entire word;
- letters leaning together as one block;
- inconsistent cap-line heights unrelated to the linear slope.

---

## 7. Letter positioning and spacing

### 7.1 Shape horizontally first

The word must first be treated as normal upright typography.

Use:

- one selected editorial serif;
- normal font shaping;
- consistent kerning;
- one global tracking value.

Only after horizontal shaping should the linear vertical displacement be applied.

### 7.2 Preserve horizontal advances

Do not change horizontal letter order or independently re-space letters to create the diagonal.

The slope is produced by `Δy`, not by irregular `Δx`.

### 7.3 Tracking

Preferred headline tracking should remain restrained.

Implementation prior:

- approximately `-0.03em` to `+0.05em`,
- adjusted globally, not glyph-by-glyph.

The intended look is elegant and editorial, not widely spaced display lettering.

### 7.4 No per-glyph stylization

Do not:

- rotate individual glyphs;
- skew individual glyphs;
- randomly scale letters;
- vary opacity letter-by-letter;
- vary color letter-by-letter;
- vertically offset letters outside the common linear rule.

---

## 8. Angle and total-rise policy

V1.2's source-aware angle logic remains the starting point, but V1.3 adds a **total-rise constraint** because angle alone does not account for word length.

Let:

- `W` = shaped headline width before baseline displacement;
- `H` = headline cap height;
- `α` = rising-baseline angle.

Total baseline rise across the word is approximately:

`ΔY = W * tan(α)`

Normalized rise:

`R = ΔY / H`

### Preferred house range

- baseline angle: approximately **8–18°**
- normal maximum: approximately **20°**
- preferred normalized rise `R`: approximately **0.45–1.20**

### Hard caution zone

If:

- `R > 1.35`, reduce the angle or select horizontal;
- `R < 0.30`, the diagonal gesture may be too weak to justify itself unless the source vector specifically requires a subtle slope.

### Why

A 15° slope on a short word and the same 15° slope on a long word produce very different vertical travel.

V1.3 controls both:

- angle;
- total rise.

---

## 9. Direction sign

### Default house direction

When both signs are equally valid:

**lower-left → upper-right**

This remains consistent with V1.2.

### Source-driven exception

Use upper-left → lower-right only when:

- the photograph has a strong opposing source vector;
- the alternate sign clearly improves negative-space use and subject protection.

Do not alternate signs merely for variety.

---

## 10. Headline size and crop

For Rising Baseline mode:

- preferred unwarped width: approximately **65–100%** of poster width;
- one line by default;
- controlled terminal cropping allowed;
- do not reduce the photographic subject to make room for typography;
- do not distort the word to fit.

Cropping must occur at the canvas boundary, not by deforming glyphs.

The headline remains a compositional beam, but now the beam is created by its **baseline geometry**, not by rigid rotation.

---

## 11. Headline Island

The oversized headline must be treated as its own primary typography island.

### Frozen rule

**The Headline Island contains the headline and no supporting copy.**

Supporting editorial text must not be visually attached directly to the headline as a dense stack.

A small ornament may enter the headline field only if it does not create clutter.

---

## 12. Headline Exclusion Zone

Define the visible headline envelope `E_H` as the smallest practical polygon enclosing the display word.

For Rising Baseline, this is approximately the parallelogram envelope.

Let `H` be headline cap height.

Create a typography exclusion zone by expanding the headline envelope outward.

### Hard minimum

No supporting text bounding box may enter:

`E_H + 0.30H`

### Preferred breathing distance

Target:

`E_H + 0.45H`

when negative space allows.

### Interpretation

The minimum optical distance from the headline to the nearest supporting text should be at least approximately:

- **0.30H hard minimum**
- **0.45H preferred**

This rule directly prevents the V1.2 failure where descriptor, script, and keywords clustered immediately below the large headline.

### Exceptions

Photographic subjects may overlap the headline through a clean Depth Sandwich.

The exclusion zone applies to **typography-to-typography spacing**, not to intentional photo/headline occlusion.

---

## 13. Supporting Text Islands

Supporting copy must be distributed into spatially distinct text islands.

Possible groups:

- `DESCRIPTOR`
- `SCRIPT LINE`
- `KEYWORDS`
- `ARCHIVE LABEL`

### Minimum structure

In addition to the Headline Island, use at least **two supporting text islands** when all four supporting groups are present.

### Maximum density

A single supporting island may contain no more than **two copy groups**.

Therefore this is forbidden:

> DESCRIPTOR + SCRIPT + KEYWORDS + ARCHIVE all stacked into one local block.

### Typical valid distributions

Example A:

- Island 1: HEADLINE
- Island 2: DESCRIPTOR + KEYWORDS
- Island 3: SCRIPT
- Island 4: ARCHIVE

Example B:

- Island 1: HEADLINE
- Island 2: DESCRIPTOR + SCRIPT
- Island 3: KEYWORDS + ARCHIVE

Example C:

- Island 1: HEADLINE
- Island 2: DESCRIPTOR
- Island 3: SCRIPT + KEYWORDS
- Island 4: ARCHIVE

The exact arrangement remains photo-dependent.

---

## 14. Inter-island spacing

Let `L_s` be the line height of standard small supporting copy.

Between separate supporting islands:

### Hard minimum

`d >= max(0.12H, 1.25L_s)`

### Preferred

`d >= max(0.20H, 1.75L_s)`

This is an optical spacing rule, not a strict pixel measurement for prompt-only generation.

The goal is clear visual separation at thumbnail scale.

---

## 15. Density Spike Gate

Reject or revise if a local region visually contains:

- a headline edge;
- descriptor;
- handwritten script;
- keywords;

all compressed into one compact neighborhood.

The test is perceptual:

> when the poster is viewed at thumbnail size, supporting copy should read as separate editorial islands rather than one dense text cloud attached to the headline.

If the headline and three supporting groups appear as one cluster, the layout fails even if no boxes technically overlap.

---

## 16. Mandatory Handwritten Script Signature

V1.3 changes the script line from optional to mandatory.

### Frozen requirement

Every finished poster must contain:

**exactly one handwritten English phrase**

`N_script = 1`

Not zero.

Not two.

Not several decorative handwritten fragments.

---

## 17. Handwritten phrase copy

Preferred:

- 3–6 words;
- lowercase by default;
- sensory, atmospheric, or observational;
- grounded in the visible scene;
- no unsupported factual claims;
- no motivational slogan;
- no location/ingredient/brand invention.

Examples of structural tone:

- `soft light, quiet table`
- `a slow green afternoon`
- `warm glass, late sun`

These are style examples, not fixed copy.

---

## 18. Handwritten visual style

The script should feel:

- human;
- light;
- elegant;
- slightly imperfect;
- editorial;
- natural.

Prefer:

- fine monoline cursive;
- restrained handwritten italic;
- subtle signature-like rhythm.

Avoid:

- heavy brush lettering;
- wedding-calligraphy flourishes;
- childish handwriting;
- marker/graffiti style;
- fake signature branding;
- highly ornamental swashes;
- illegible script.

The script is a human counterpoint to the architectural serif headline.

---

## 19. Script scale

Implementation prior:

- script visual height approximately **0.12–0.22H**
- or approximately **1.3–2.2×** the descriptor's capital height.

It must be clearly visible without becoming a second headline.

---

## 20. Script placement

The handwritten phrase must:

- sit in usable negative space;
- avoid focal subject and protected details;
- remain outside the Headline Exclusion Zone;
- avoid becoming mechanically locked to the exact same position across posters.

It may:

- sit alone as its own island;
- share one supporting island with exactly one other copy group if spacing remains generous;
- follow a subtle object contour or local visual rhythm.

It must not:

- be squeezed directly under the headline;
- become part of a three- or four-group dense text stack.

---

## 21. Script direction and directional dominance

The handwritten glyphs themselves may naturally slant because of cursive letterform design.

That is **not** the same as rotating the script text block.

### If the headline uses Rising Baseline

The headline owns the dominant geometric direction.

Therefore the script line trajectory should normally be:

- horizontal;
- near-horizontal;
- or a very gentle curve.

Preferred net baseline angle:

**0–5°**

Do not make the script baseline parallel to the 8–18° rising headline.

### If the headline is horizontal

V1.2 remains available:

- the script may become the single secondary directional gesture when source-justified.

This distinction preserves one dominant typographic direction without suppressing natural handwritten letterform slant.

---

## 22. Descriptor, Keywords, and Archive behavior

### Descriptor

- compact editorial serif/small caps;
- stable orientation;
- may share one island with keywords or script;
- not attached directly to the headline.

### Keywords

- exactly three concrete terms;
- generous but restrained tracking;
- usually horizontal;
- useful as a material/sensory metadata line.

### Archive label

- small peripheral metadata;
- preferably placed near an edge or quiet corner;
- often acts as a distant balancing island;
- should not be used merely to fill empty space.

---

## 23. Typography hierarchy

Frozen visual priority:

1. photographic subject / natural light
2. oversized serif headline
3. handwritten script signature
4. descriptor / keywords
5. archive metadata
6. ornaments

The script is now structurally required, but it still remains subordinate to the headline and subject.

---

## 24. Relationship to Headline Luminance Gate

V1.2 luminance rules remain unchanged.

Rising-baseline geometry does not justify increased brightness.

The headline must remain:

- source-derived;
- muted;
- slightly desaturated;
- below strongest natural highlights;
- low-contrast enough to feel embedded.

The script may be slightly brighter than the headline for legibility, but it must not become a luminous focal point.

---

## 25. Geometry hard gates

A Rising Baseline headline fails if any of the following occurs:

1. the word is visibly rigidly rotated instead of baseline-shifted;
2. glyph stems lean with the baseline;
3. the whole word is sheared or perspective-warped;
4. individual glyphs rotate inconsistently;
5. vertical offsets do not follow one clean linear trend;
6. the cap-line and baseline do not read as approximately parallel;
7. normalized rise is excessive and destabilizes the poster;
8. the headline requires deformation to fit;
9. cropping destroys word recognition;
10. the geometry looks playful/experimental rather than refined editorial.

---

## 26. Spacing hard gates

The typography spacing fails if:

1. any supporting text enters the `0.30H` Headline Exclusion Zone;
2. descriptor + script + keywords + archive become one dense local stack;
3. fewer than two supporting islands are used when all four supporting groups are present;
4. a supporting island contains more than two copy groups;
5. supporting islands visually merge at thumbnail scale;
6. the headline no longer has obvious breathing space;
7. the script is squeezed into leftover space rather than intentionally placed.

---

## 27. Script hard gates

The poster fails if:

1. no handwritten phrase appears;
2. more than one handwritten phrase appears;
3. handwritten copy contains unsupported factual claims;
4. script becomes the dominant visual text;
5. script is illegible;
6. script copies the same strong baseline angle as a Rising Baseline headline;
7. script is rendered as heavy brush/graffiti/wedding calligraphy inconsistent with the house style.

---

## 28. Anti-template rule

V1.3 must not turn the new geometry into another rigid preset.

Do not make every poster:

- identical 12° rise;
- identical upper-left headline placement;
- identical script position;
- identical island layout.

The system still responds to:

- source-vector strength;
- word length;
- negative space;
- subject protection;
- architectural stability;
- color/light structure.

What is fixed is the **geometric grammar**, not the exact layout.

---

## 29. Production prompt semantics for later integration

When V1.3 is integrated, a selected Rising Baseline headline must be described to the image model with semantics equivalent to:

> Keep every headline glyph upright and vertically aligned with the canvas. Do not rotate, skew, shear, or perspective-warp the letters. Arrange the upright glyphs along one clean straight rising baseline from lower-left to upper-right, using a consistent linear vertical offset per glyph. The word should form a precise parallelogram-like envelope. This is a sloped-baseline composition, not a rigidly rotated text block.

The prompt must freeze:

- headline word;
- geometry mode;
- baseline angle;
- baseline direction;
- placement field;
- exclusion zone intent;
- text-island plan;
- exact handwritten phrase.

---

## 30. Implementation neutrality

This specification defines the required visual result.

It does not require a specific rendering technology.

Possible implementations:

### A. Prompt-only image editing

Fastest and lowest-complexity.

Use first for Reality Gate testing.

### B. Deterministic typography compositor

Potential later implementation using:

- SVG;
- Canvas;
- Pillow;
- browser renderer;
- other glyph-level compositor.

This becomes preferable if image generation repeatedly fails to preserve upright glyph geometry.

### C. Hybrid

- image model for art direction / masking / grading;
- deterministic renderer for typography;
- final compositing for depth.

V1.3 intentionally defines geometry precisely enough to support any of these routes.

---

## 31. Implementation Escalation Gate

Do **not** automatically add a renderer merely because one image fails.

First test the frozen prompt semantics.

Escalate from prompt-only to deterministic/hybrid typography if, across eligible Rising Baseline cases:

- more than approximately **25%** repeatedly collapse into rigid rotation or non-linear glyph placement;
- or the same failure persists after one targeted prompt revision without changing the frozen specification.

At that point the problem is considered an implementation-capability limitation rather than a specification problem.

Do not keep adding increasingly long prompt language indefinitely.

---

## 32. Validation protocol before Skill integration

Minimum validation set:

**12 unseen photographs**

Recommended composition:

- 6 where V1.2 selects diagonal/rising-baseline;
- 3 BOTH-VALID cases;
- 3 HORIZONTAL-PREFERRED controls.

Some images may overlap the first two categories.

### Rising-Baseline geometry targets

Across eligible rising-baseline outputs:

- no accepted output may be simple rigid rotation;
- at least 5/6 should show clearly upright glyph stems;
- at least 5/6 should show a visually linear baseline;
- no accepted output should show arbitrary per-letter vertical jitter.

### Spacing targets

Across all 12:

- 12/12 pass the `0.30H` Headline Exclusion Zone visually;
- no output contains all supporting groups in one dense local block;
- posters with all four supporting groups use at least two supporting islands.

### Script targets

Across all 12:

- exactly one handwritten English phrase in 12/12;
- script remains legible and subordinate;
- no duplicate handwritten fragments;
- no strong script/header competing diagonals.

### Existing V1.2 gates

Also retain:

- source preservation;
- orientation arbitration;
- headline luminance;
- subject priority;
- copy accuracy.

---

## 33. Acceptance criteria

V1.3 Typography Geometry & Spacing is successful when:

1. a selected diagonal headline is normally realized as a Rising Baseline, not rigid rotation;
2. glyph stems remain upright while the baseline rises linearly;
3. the headline envelope reads as a clean parallelogram-like form;
4. word length and baseline angle jointly control total rise;
5. the headline has an explicit breathing zone;
6. supporting copy is distributed as text islands rather than attached as one dense cluster;
7. every poster contains exactly one handwritten English phrase;
8. the script adds human softness without competing with the headline's geometry;
9. V1.2 orientation and luminance logic remain intact;
10. the system remains source-responsive rather than becoming a new fixed template.

---

## 34. Frozen V1.3 decision

V1.2 solved:

> **Should the oversized headline be horizontal or diagonal?**

V1.3 now freezes:

> **What does a high-quality diagonal headline geometrically mean, and how must the rest of the typography breathe around it?**

The house diagonal is:

> **upright glyphs + one linear rising baseline + parallelogram envelope**

not:

> **a rigidly rotated word**

The spatial grammar is:

> **headline island + exclusion zone + distributed supporting text islands**

The human signature is:

> **exactly one restrained handwritten English phrase per poster**

Governing principle:

> **Let the headline move without making the letters fall over. Give the headline room to breathe. Distribute supporting copy as islands. Keep one handwritten human accent in every poster.**
