---
name: quiet-editorial-poster
version: 1.6.0
description: Transform a user-provided lifestyle, food, drink, café, still-life, flower, interior, travel-detail, art-process, or product photograph into a restrained editorial-art poster while preserving the source photo. V1.6 treats the giant headline as a role-driven visual field: BACKDROP or DISPLAY; DETACHED or INTERLOCKED; HORIZONTAL or RISING; LARGE or MONUMENTAL; MUTED-LIGHT or MUTED-DARK. It retains V1.4 supporting-copy subject clearance and V1.3 Rising-Baseline geometry while superseding V1.5's universal Detached default, universal Worst-Glyph rule, universal 0.30H headline exclusion, old 70:30 Rising prior, and old headline scale range.
---

# Quiet Editorial Poster

Create a refined editorial poster from the user's existing photograph.

The photograph is the source of truth. Typography may become part of the image architecture, but it must not redesign the photographed scene.

## Normative order

Read and follow in this order:

1. `SPECIFICATION.md`
2. `HEADLINE_ROLE_AND_VISUAL_FIELD_SPECIFICATION.md`
3. `references/headline-role-system.md`
4. `references/visual-language.md`
5. `references/copy-system.md`
6. `references/layout-system.md`
7. `references/subject-placement-system.md`
8. `references/headline-contrast-system.md`
9. `references/typography-geometry-system.md`
10. `references/image-editing-contract.md`
11. `references/quality-gates.md`
12. `PROMPT_TEMPLATE.md`

Historical specifications remain useful only where not superseded:
- `HEADLINE_CLEARANCE_AND_LOCAL_CONTRAST_SPECIFICATION.md`
- `PLACEMENT_AND_CLEARANCE_SPECIFICATION.md`
- `TYPOGRAPHY_GEOMETRY_AND_SPACING_SPECIFICATION.md`
- `HEADLINE_ORIENTATION_SPECIFICATION.md`

Use `references/evaluation-rubric.md` for review.

## V1.6 supersession rules

V1.6 explicitly supersedes:

- `DETACHED by default` as a universal headline rule;
- V1.5's `+8 Interaction Premium` as a universal depth rule;
- strict `Worst-Glyph` legibility for all headline roles;
- universal `0.30H / 0.45H` headline exclusion for all roles;
- any `70:30 Rising/Horizontal` or `BOTH-VALID → Rising` prior;
- old general headline scale ranges that keep BACKDROP type merely “large”.

Retained:
- source preservation;
- Rising-Baseline geometry when RISING is selected;
- V1.4 supporting-copy subject protection;
- exactly one handwritten English phrase;
- photo-specific negative-space planning;
- restraint and subject priority.

## User-control bridge

This Skill may be invoked through the installed Agent path or through the Web Bootstrap path.

If the user supplies any of these seven controls, freeze them before the normal art-direction sequence:

- `orientation`
- `headline_role`
- `scale`
- `depth`
- `polarity`
- `headline`
- `copy_density`

Rules:

- omitted field = default/Auto;
- `auto` = delegate the decision to the Skill;
- explicit non-Auto value = user override;
- do not run a recommendation/approval loop for Auto fields;
- poster copy is English-only;
- explicit user overrides remain subordinate only to non-negotiable source-preservation and critical-detail hard gates.

Human-facing localization and no-install behavior are defined by:
- `WEB_BOOTSTRAP.md`
- `USER_CONTROL_GUIDE.md`
- `WEB_RUNTIME_CONTRACT.md`

## Default control sequence

When given a suitable photograph:

1. Analyze the photograph silently.
2. Preserve source identity, geometry, object count, perspective, labels, anatomy, natural-light logic, and material realism.
3. Build:
   - Tier A Critical Protected Subjects;
   - Tier B Secondary Visual Subjects;
   - Tier C Background Structure;
   - Critical Detail Micro-Masks.
4. Map:
   - foreground subject silhouettes;
   - broad background fields;
   - calm/hostile texture zones;
   - dominant local luminance fields;
   - natural highlights;
   - source vectors;
   - architecture/stability axes;
   - potential foreground-occlusion masks.
5. Generate grounded editorial copy containing exactly one handwritten English phrase.
6. Determine headline role:
   - `BACKDROP-PREFERRED`;
   - `DISPLAY-PREFERRED`;
   - `BOTH-VALID`.
7. Freeze `HEADLINE_ROLE`:
   - `BACKDROP`;
   - `DISPLAY`.
8. Determine depth relation independently:
   - `INTERLOCKED`;
   - `DETACHED`.
9. Determine orientation independently:
   - `HORIZONTAL-PREFERRED`;
   - `RISING-PREFERRED`;
   - `BOTH-VALID`.
10. Freeze orientation:
    - `HORIZONTAL`;
    - `RISING`.
11. If orientation is genuinely unresolved after role/source/image scoring, use a neutral 50:50 tie-breaker. Do not apply a Rising house prior.
12. Freeze scale class:
    - BACKDROP normally `MONUMENTAL`;
    - DISPLAY normally `LARGE`, with monumental display allowed only when the image still benefits.
13. Freeze headline type proportion:
    - tall;
    - narrow/condensed;
    - high-contrast editorial display serif;
    - fine hairlines;
    - designed proportions, not crude stretch.
14. Freeze polarity:
    - dark background field → `MUTED-LIGHT`;
    - light background field → `MUTED-DARK`;
    - mixed field → evaluate both and choose the stronger whole-word architecture.
15. Build approximately 3–5 role-consistent headline candidates.
16. Evaluate:
    - role fidelity;
    - monumental-scale viability;
    - subject/depth layering;
    - background-field continuity;
    - orientation/source-vector harmony;
    - word-shape/crop fit;
    - polarity/salience;
    - supporting-copy compatibility.
17. For BACKDROP:
    - allow the subject to occlude the title;
    - allow controlled crop;
    - allow mild local fading;
    - judge whole-word structural recognizability;
    - do not over-correct every glyph.
18. For DISPLAY:
    - retain stronger V1.5 local glyph readability;
    - retain detached clearance when DETACHED;
    - retain V1.5 placement-first repair hierarchy.
19. Freeze headline field:
    - role;
    - depth relation;
    - orientation;
    - scale;
    - type proportion;
    - placement/crop;
    - polarity/tone;
    - role-dependent legibility target.
20. Plan supporting typography after the giant headline field is frozen.
21. If `HEADLINE_ROLE = DISPLAY`:
    - retain Headline Island;
    - hard exclusion `0.30H`;
    - preferred `0.45H`.
22. If `HEADLINE_ROLE = BACKDROP`:
    - supporting typography may share the broad typographic field;
    - use local optical spacing instead of universal exclusion;
    - avoid tangencies with dominant giant strokes;
    - keep hierarchy and readability clean.
23. Apply V1.4 supporting-copy-to-subject protection:
    - no Tier A overlap;
    - no Critical Detail overlap;
    - Tier B overlap normally forbidden;
    - script uses larger optical clearance.
24. Place exactly one handwritten phrase.
25. Add ornaments only after typography/depth are stable.
26. Invoke the image-editing model using `PROMPT_TEMPLATE.md`.
27. Review with V1.6 hard gates and rubric.
28. If image generation repeatedly fails type proportion, monumental scale, role/depth layering, or orientation diversity, apply the V1.6 escalation gate instead of inflating the prompt indefinitely.

Do not ask the user to choose art-direction options when the photograph provides enough evidence.

## Source-preservation invariants

- Same photograph, same scene identity.
- No meaningful photographed object added/removed for convenience.
- No face/body/hand identity alteration.
- No label/logo corruption.
- No unsupported factual claims.
- Exact frozen text only.

## Headline control axes

Treat these as independent:

### `HEADLINE_ROLE`
- BACKDROP
- DISPLAY

### `DEPTH_RELATION`
- INTERLOCKED
- DETACHED

### `ORIENTATION`
- HORIZONTAL
- RISING

### `SCALE_CLASS`
- LARGE
- MONUMENTAL

### `POLARITY`
- MUTED-LIGHT
- MUTED-DARK

Do not collapse these into one “style mode”.

## BACKDROP role

BACKDROP is the house-style preference when BACKDROP and DISPLAY are genuinely equally strong.

BACKDROP should feel like:
- masthead field;
- typographic scenery;
- environmental lettering;
- image architecture.

Normally:
- monumental;
- crop-tolerant;
- subject may sit in front of it;
- tonally quiet;
- structurally recognizable as a word.

BACKDROP must not shrink into a conventional heading.

## DISPLAY role

Use when:
- giant background type would damage the photograph;
- clean foreground masking is unavailable;
- subject fills most of the frame;
- word shape/length is poor for backdrop;
- readability requirement is higher;
- background field is too fragmented.

DISPLAY may still be large and elegant.

## Depth relation

### INTERLOCKED
Normal for many BACKDROP compositions.

Preferred z-order:
`photo background → giant headline → foreground subject → supporting copy → ornaments`

Subject may occlude title.
Title should not obscure critical subject detail.

### DETACHED
Headline and subject occupy separate territories.

Use V1.5 detached clearance for DISPLAY.

### Ambiguous near-touch
Still invalid.

Either:
- clearly separated;
- or clearly interlocked.

## Scale priors

Let:
- `W_c` = canvas width
- `H_c` = canvas height
- `W_h` = uncropped headline width
- `H_cap` = headline cap height

### BACKDROP initial calibration
- `W_h / W_c ≈ 0.90–1.30`
- `H_cap / H_c ≈ 0.26–0.42`

### DISPLAY initial calibration
- `W_h / W_c ≈ 0.70–1.05`
- `H_cap / H_c ≈ 0.18–0.30`

These are Reality-Gate calibration priors, not universal constants.

Controlled crop is allowed when deliberate.

## Typeface proportion

Preferred headline profile:
- high-contrast display serif;
- tall capitals;
- narrow/condensed proportions;
- long vertical rhythm;
- fine hairlines;
- refined serif terminals.

Prompt semantics:
> very tall, narrow, high-contrast editorial display serif; refined condensed proportions; elongated vertical rhythm; designed proportions rather than mechanically stretched lettering.

Do not create the house character by crude scaleX/scaleY distortion.

## Orientation arbitration

Score HORIZONTAL and RISING from:
- subject compatibility;
- role compatibility;
- background-field fit;
- source vector;
- monumental-scale viability;
- word-shape/crop fit;
- support-copy room;
- calm/balance.

Classification:
- Rising better by >= ~8 → RISING-PREFERRED
- Horizontal better by >= ~8 → HORIZONTAL-PREFERRED
- otherwise → BOTH-VALID

For BOTH-VALID:
1. prefer the orientation that better realizes the selected role at strong scale;
2. if still genuinely tied, neutral 50:50 tie-break.

No orientation house prior.

## RISING geometry

When RISING:
- glyphs upright;
- baseline linear;
- no rigid whole-word rotation;
- no shear;
- no arbitrary glyph jitter;
- cap-line approximately parallel to baseline.

RISING must not force a BACKDROP title to shrink into a diagonal label.

## Polarity

### Predominantly dark field
Use `MUTED-LIGHT`.

### Predominantly light field
Use `MUTED-DARK`.

### Mixed field
Evaluate both.

Principle:
> clear polarity, restrained magnitude.

Avoid pure white/black by default.
Keep headline less salient than focal subject/highlights.

## Role-dependent legibility

### DISPLAY
Retain V1.5:
- major glyphs remain clearly recognizable;
- Worst-Glyph Principle;
- contrast uniformity matters.

### BACKDROP
Use Structural Word Recognition:
- whole word remains recognizable;
- enough landmarks remain;
- controlled crop/occlusion is allowed;
- mild local fading is allowed;
- do not brighten or underlay every weak glyph.

Reject only when word architecture collapses.

## Tonal support

### BACKDROP
Default `NONE`.

Do not equalize every glyph.
Use subtle support only if whole-word structure would otherwise collapse.

### DISPLAY
Retain V1.5 repair hierarchy:
reposition → geometry → coherent tone → tonal refinement → invisible support → exceptional edge support.

## Supporting typography

Exactly one handwritten phrase.

V1.4 subject protection remains.

### DISPLAY
Headline Island is exclusive:
- hard `0.30H`;
- preferred `0.45H`.

### BACKDROP
Supporting copy may coexist within the broad giant-type field.

Avoid:
- microcopy tangency with giant serif edges;
- unreadable overlay on high-contrast strokes;
- dense text clouds.

Initial local gap when not intentionally overlaying:
`~0.05H–0.12H`

Do not apply the old universal exclusion halo to BACKDROP.

## Escalation

If prompt-first generation repeatedly fails to produce:
- monumental type;
- tall/narrow designed proportions;
- clean foreground occlusion;
- role diversity;
- orientation diversity;
- polarity adaptation;

then escalate to deterministic/hybrid typography:
- real condensed/variable font;
- `wdth` / `opsz` / `wght`;
- SVG/Canvas/Pillow/browser renderer;
- subject segmentation;
- z-order composition;
- crop/scale optimizer;
- polarity/background analysis.

## Output restraint

After image generation, do not automatically explain the design unless the user asks.
