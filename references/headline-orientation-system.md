# Headline Orientation System — V1.3 Compatibility Layer

This reference retains V1.2 orientation arbitration.

V1.3 changes only how a selected diagonal headline is geometrically realized.

## 1. Evaluate both orientation candidates

Always consider:
- HORIZONTAL
- DIAGONAL

## 2. Candidate score

| Criterion | Weight |
|---|---:|
| Subject protection | 30 |
| Negative-space fit | 20 |
| Source-vector harmony | 20 |
| Hierarchy and legibility | 15 |
| Crop/depth potential | 10 |
| Restraint/editorial calm | 5 |

`Δ = S_D - S_H`

- `Δ >= +8` → DIAGONAL-PREFERRED
- `Δ <= -8` → HORIZONTAL-PREFERRED
- otherwise, if both pass gates → BOTH-VALID

## 3. BOTH-VALID house style

Default to diagonal.

Use horizontal when a meaningful stabilizing advantage exists.

Conceptual population target remains roughly 70:30 diagonal/horizontal among BOTH-VALID, but this is a style prior, not strict RNG.

## 4. Orientation hard gates

Do not select diagonal when it:
- obscures focal/protected details;
- damages logo/label/face/hand;
- needs excessive brightness;
- fights strong symmetry/orthogonal architecture;
- adds chaos;
- lacks a viable negative-space path;
- needs excessive total rise.

## 5. Angle seed

Orientation arbitration may still propose a source-aware angle:

- source 6–18° → follow approximately;
- source 18–35° → soften to roughly 12–18°;
- source >35° → restrained 14–18° or horizontal;
- weak source + BOTH-VALID → roughly 8–13°;
- normal maximum ~20°.

But V1.3 also checks **normalized total rise** based on word width/cap height.

## 6. Geometry handoff

If selected orientation = HORIZONTAL:
- geometry mode = HORIZONTAL-BASELINE.

If selected orientation = DIAGONAL:
- geometry mode = RISING-BASELINE.

Do **not** hand off “rotate the word by alpha.”

Instead hand off:
- upright glyph constraint;
- baseline slope angle;
- rise direction;
- normalized rise target.

See `typography-geometry-system.md`.

## 7. One dominant direction

If Rising Baseline headline is used:
- supporting copy does not create another strong diagonal;
- script trajectory normally 0–5° or gentle curve.

If horizontal headline is used:
- one secondary directional gesture may be used when source-justified.

## 8. Luminance invariant

Orientation does not change headline luminance gating.

Diagonal/rising geometry remains muted, source-derived, and subordinate.
