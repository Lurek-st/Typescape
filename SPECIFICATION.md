# Quiet Editorial Poster Skill V1.6 — Frozen Integrated Specification

**Version:** 1.6.0  
**Status:** FROZEN FOR V1.6 REALITY GATE  
**Date:** 2026-08-19  
**Supersedes:** V1.5.0  
**Primary source:** `HEADLINE_ROLE_AND_VISUAL_FIELD_SPECIFICATION.md`

## 1. Mission

Transform a source photograph into a quiet editorial poster where the giant headline may function as part of the image architecture itself.

Pipeline:

`source → semantic subject map → headline role → depth relation → orientation → monumental scale/type proportion → adaptive polarity → role-dependent legibility → supporting-copy placement → image edit → QC`

## 2. V1.6 control model

Headline is defined by five independent variables:

- `HEADLINE_ROLE = BACKDROP | DISPLAY`
- `DEPTH_RELATION = INTERLOCKED | DETACHED`
- `ORIENTATION = HORIZONTAL | RISING`
- `SCALE_CLASS = LARGE | MONUMENTAL`
- `POLARITY = MUTED-LIGHT | MUTED-DARK`

## 3. Explicitly superseded V1.5/older rules

The following are no longer universal:

1. DETACHED default;
2. +8 Interactive premium;
3. Worst-Glyph everywhere;
4. 0.30H/0.45H exclusion everywhere;
5. any fixed Rising-vs-Horizontal probability prior or automatic BOTH-VALID direction preference;
6. the older sub-monumental general headline-width target as a universal scale rule.

## 4. Retained rules

- source preservation;
- Rising-Baseline geometry;
- V1.4 supporting-copy subject protection;
- exactly one handwritten phrase;
- no ambiguous near-touch;
- quiet subject-first hierarchy;
- no crude mechanical type distortion.

## 5. BACKDROP

BACKDROP is environmental typography.

Normal character:
- monumental;
- tall/narrow display serif;
- crop-tolerant;
- frequently INTERLOCKED;
- subject may occlude title;
- moderate background-adaptive polarity;
- whole-word structural recognition rather than universal per-glyph clarity.

If BACKDROP and DISPLAY are genuinely tied:
choose BACKDROP.

## 6. DISPLAY

DISPLAY is a clearer large editorial heading.

Prefer when:
- no coherent backdrop field;
- foreground masking is fragile;
- subject dominates the entire frame;
- word shape/length conflicts with monumental treatment;
- legibility needs are stronger.

DISPLAY retains V1.5 stronger glyph-level contrast discipline.

## 7. Role arbitration

Evaluate best viable BACKDROP and DISPLAY candidates.

Initial threshold:
- >=8 point advantage → preferred role;
- otherwise BOTH-VALID.

BOTH-VALID → BACKDROP house prior unless source/readability argues otherwise.

## 8. Depth relation

### INTERLOCKED
Clean z-order:
`background → headline → foreground subject`

Normal for many BACKDROP cases.

### DETACHED
Separate territories.

Normal for many DISPLAY cases.

Near-touch without clear depth or clear breathing remains invalid.

## 9. Scale

### BACKDROP
Initial calibration:
- width ratio `0.90–1.30`
- cap-height ratio `0.26–0.42`

### DISPLAY
Initial calibration:
- width ratio `0.70–1.05`
- cap-height ratio `0.18–0.30`

Controlled crop is permitted.

## 10. Typeface proportion

Preferred:
- tall;
- narrow/condensed;
- high-contrast display serif;
- fine hairlines;
- elongated vertical rhythm.

Use designed proportions.

A future renderer should prefer:
- true condensed instances;
- variable-font `wdth`;
- optical-size `opsz`;
- appropriate `wght`;

over crude scaling.

## 11. Orientation

States:
- HORIZONTAL-PREFERRED
- RISING-PREFERRED
- BOTH-VALID

No global direction prior.

A genuine final tie uses neutral 50:50 random arbitration.

Rising retains upright glyph / linear baseline geometry.

## 12. Scale-over-orientation rule

Do not shrink BACKDROP merely to preserve Rising.

If horizontal enables stronger monumental typography:
choose horizontal.

If Rising enables the stronger typographic field:
choose Rising.

Priority:
`role > scale > subject integration > orientation`

## 13. Polarity

- dark field → MUTED-LIGHT;
- light field → MUTED-DARK;
- mixed field → evaluate both.

Contrast:
- clear enough to separate;
- restrained enough to remain photographic.

Headline normally remains below hero highlight salience.

## 14. Role-dependent legibility

### DISPLAY
V1.5 Worst-Glyph + contrast-uniformity.

### BACKDROP
Structural Word Recognition:
- whole word identifiable;
- landmarks survive;
- controlled crop/occlusion/fading allowed.

Do not overcorrect backdrop typography.

## 15. Supporting-copy relationship

### DISPLAY
Retain:
- Headline Island;
- hard 0.30H;
- preferred 0.45H.

### BACKDROP
Permit shared broad field.

Use local optical spacing.
Initial non-overlay stroke gap:
`0.05H–0.12H`

V1.4 photographic-subject clearance remains mandatory.

## 16. Tonal support

BACKDROP:
- none by default.

DISPLAY:
- V1.5 placement-first hierarchy.

Visible underlay remains a failure.

## 17. Evaluation

Use `references/quality-gates.md` then `references/evaluation-rubric.md`.

- ACCEPT >=85 and no hard gate;
- REVISE 70–84 and no hard gate;
- REJECT <70 or any hard gate.

## 18. Escalation

If prompt-only generation cannot reliably reproduce:
- role;
- monumental scale;
- type proportion;
- z-order;
- polarity;
- orientation diversity;

move toward deterministic typography/segmentation rather than adding endless prompt clauses.

## 19. V1.6 governing principle

> The giant headline is a typographic landscape inside the photograph: monumental in scale, restrained in salience, adaptive in polarity, and able to sit behind the foreground subject as part of the image itself.
