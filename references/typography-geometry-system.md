# Typography Geometry System — V1.3

This reference operationalizes `TYPOGRAPHY_GEOMETRY_AND_SPACING_SPECIFICATION.md`.

## 1. Geometry modes

### HORIZONTAL-BASELINE
- upright glyphs;
- horizontal baseline.

### RISING-BASELINE
Default diagonal realization.
- upright glyphs;
- one straight linear rising baseline;
- no rigid whole-word rotation;
- no shear/perspective warp.

### RIGID-ROTATION
Exception-only. Not ordinary production behavior.

## 2. Rising-Baseline model

Canvas:
- x rightward;
- y downward.

For glyph i:

`y_i = y_0 - tan(alpha) * (x_i - x_0)`

`x'_i = x_i`

`glyph_rotation_i = 0°`

`glyph_shear_i = 0`

Shape horizontally first; then apply one linear y-offset rule.

## 3. Visual target

Target:
- upright stems;
- linear baseline;
- approximately parallel cap-line;
- vertical-ish terminal sides;
- parallelogram-like word envelope.

Reject:
- rotated rectangle;
- trapezoid;
- whole-word italic shear;
- wavy baseline;
- staircase;
- random glyph jitter.

## 4. Tracking

Use one global tracking value.

Implementation prior:
`-0.03em to +0.05em`

Do not vary tracking glyph-by-glyph.

## 5. Angle and total rise

Let:
- W = shaped width;
- H = cap height.

`DeltaY = W * tan(alpha)`

`R = DeltaY / H`

Preferred:
- alpha 8–18°;
- normal max ~20°;
- R 0.45–1.20.

Caution:
- R >1.35 → reduce angle or horizontal;
- R <0.30 → diagonal may be too weak unless source-justified.

## 6. Direction

Default:
lower-left → upper-right.

Opposite sign only when source/layout clearly justifies it.

## 7. Headline Island

The headline is a dedicated island.

Supporting copy does not occupy the Headline Island.

## 8. Headline Exclusion Zone

Expand the headline envelope:

- hard: 0.30H;
- preferred: 0.45H.

No supporting-copy box enters the hard zone.

## 9. Supporting Text Islands

Support groups:
- descriptor;
- script;
- keywords;
- archive.

When all four exist:
- at least two supporting islands.

Per island:
- max two groups.

Inter-island:
- hard `max(0.12H, 1.25Ls)`;
- preferred `max(0.20H, 1.75Ls)`.

## 10. Handwritten signature

Exactly one.

Preferred:
- 3–6 words;
- lowercase;
- fine monoline cursive / restrained handwritten italic;
- scale 0.12–0.22H;
- outside Headline Exclusion Zone.

If headline = Rising Baseline:
- script block trajectory 0–5° or gentle curve;
- do not create a second strong parallel diagonal.

## 11. Density Spike Gate

At thumbnail size, reject/revise if headline edge + multiple support groups read as one text cloud.

The viewer should perceive:
- headline island;
- distinct support islands;
- real breathing space.

## 12. Prompt-only limitation

Prompt semantics must explicitly distinguish:
- sloped baseline;
- upright glyphs;
- no rigid rotation.

If repeated outputs still collapse into rigid rotation/non-linear placement in >~25% of eligible cases after one targeted prompt revision, escalate to deterministic/hybrid typography.
