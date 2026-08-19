# V1.6 SUPERSESSION NOTICE

This file remains as historical V1.2 orientation rationale.

For V1.6 production, the following older rules are **superseded**:

- `BOTH-VALID → diagonal by default`;
- any conceptual `70:30 diagonal/horizontal` style prior;
- any assumption that diagonal/rising orientation is itself the house style.

V1.6 production uses:
- `HORIZONTAL-PREFERRED`;
- `RISING-PREFERRED`;
- `BOTH-VALID`;

with image-first scoring. A true unresolved tie uses a neutral 50:50 tie-breaker. See `HEADLINE_ROLE_AND_VISUAL_FIELD_SPECIFICATION.md` and `references/headline-role-system.md`.

# Quiet Editorial Poster V1.2 — Headline Orientation Specification

**Status:** FROZEN REQUIREMENTS  
**Scope:** Oversized headline orientation arbitration only  
**Origin:** Frozen requirements drafted against Quiet Editorial Poster V1.1  
**Integration status:** INTEGRATED INTO QUIET EDITORIAL POSTER V1.2. The requirements below are preserved as the normative orientation design source; `SKILL.md`, `PROMPT_TEMPLATE.md`, layout rules, gates, and rubric implement them.

---

> **V1.3 compatibility note:** This document remains normative for orientation arbitration. Any V1.2 wording about a selected diagonal's rotated bounding box or text rotation is superseded at the geometry-realization layer by `TYPOGRAPHY_GEOMETRY_AND_SPACING_SPECIFICATION.md`; normal V1.3 diagonal production uses upright glyphs on a Rising Baseline, not rigid rotation.

## 1. Purpose

V1.1 successfully learned to detect directional structure in photographs, but its policy routes that structure primarily into secondary copy while keeping the oversized headline mostly horizontal.

That behavior is now considered too conservative for the intended visual language.

V1.2 promotes **headline orientation** to a first-class art-direction variable.

The system must explicitly evaluate both:

- a horizontal oversized-headline composition;
- a diagonal oversized-headline composition.

It must then arbitrate between them based on the photograph, layout feasibility, and the style prior defined below.

The goal is **not** “make more text diagonal.”

The goal is:

> use a diagonal oversized headline when it improves the relationship between typography and the source photograph, and prefer it when horizontal and diagonal treatments are both genuinely good.

---

## 2. Core design principle

The oversized headline may be geometrically bold while remaining tonally restrained.

Orientation is decided independently from luminance.

V1.1 headline luminance gating remains unchanged:

- the headline must remain quieter than the focal subject and strongest natural highlights;
- diagonal orientation must never be “compensated” by making the headline brighter;
- the headline must continue to feel embedded in the photograph rather than pasted on top.

---

## 3. Orientation states

Every candidate photograph must be classified into exactly one of three states after both headline layouts are evaluated.

### 3.1 DIAGONAL-PREFERRED

Use when the diagonal headline clearly produces a stronger composition than the horizontal headline.

Typical evidence:

- a strong light beam or shadow field already travels diagonally;
- a hand, utensil, cup, flower stem, road, furniture edge, or subject gesture establishes a coherent diagonal vector;
- multiple directional cues agree;
- the diagonal headline creates a stronger visual path through negative space;
- the diagonal headline improves depth/cropping without harming the subject;
- the horizontal version feels inert, detached, or too template-like.

Default action:

**Use the diagonal headline.**

A horizontal headline is allowed only if the diagonal candidate fails a hard gate during final layout.

---

### 3.2 BOTH-VALID

Use when both horizontal and diagonal headline treatments are compositionally strong and neither has a meaningful structural advantage.

Typical evidence:

- the source has enough negative space for both;
- the photograph contains a mild diagonal flow but does not demand it;
- both orientations preserve the subject and hierarchy;
- both versions remain legible and editorial;
- the difference is primarily stylistic rather than corrective.

Default action:

**Prefer the diagonal headline.**

This is the main V1.2 style-prior state.

---

### 3.3 HORIZONTAL-PREFERRED

Use when horizontal typography materially improves stability, clarity, or subject protection.

Typical evidence:

- the composition is strongly symmetrical or frontal;
- dominant architecture is horizontal/vertical and a diagonal headline fights it;
- the only viable negative space is a horizontal band;
- the subject itself is already highly diagonal and another dominant diagonal would make the image turbulent;
- a diagonal bounding box would collide with protected subject detail;
- the diagonal version would require excessive scale reduction, awkward cropping, or increased brightness for legibility;
- the horizontal headline provides a necessary visual anchor.

Default action:

**Use the horizontal headline.**

Do not force a diagonal merely to satisfy the style prior.

---

## 4. Source-vector analysis

Before choosing orientation, estimate whether the photograph has a meaningful **source vector**.

Relevant cues:

1. light-beam direction;
2. cast-shadow direction;
3. perspective lines or table/building edges;
4. subject or gesture axis;
5. repeated object axes;
6. negative-space corridor;
7. implied movement through the frame.

The system should judge five properties:

- **coherence** — do the cues point in approximately the same direction?
- **dominance** — is the direction visually important rather than incidental?
- **continuity** — does it traverse enough of the frame to influence composition?
- **negative-space compatibility** — can typography occupy or parallel that path?
- **subject support** — does the vector strengthen rather than cut across the focal subject?

Use a qualitative directional-confidence scale:

- **Strong:** approximately 0.70–1.00
- **Moderate:** approximately 0.45–0.69
- **Weak/Ambiguous:** below approximately 0.45

These numbers are heuristic reasoning aids, not computer-vision measurements.

---

## 5. Candidate arbitration

The system must conceptually evaluate **both** headline candidates before choosing one.

Score each candidate on:

| Criterion | Weight |
|---|---:|
| Subject protection | 30 |
| Negative-space fit | 20 |
| Source-vector harmony | 20 |
| Hierarchy and legibility | 15 |
| Crop/depth potential | 10 |
| Restraint / editorial calm | 5 |
| **Total** | **100** |

Let:

- `S_D` = diagonal-candidate score
- `S_H` = horizontal-candidate score
- `Δ = S_D - S_H`

Decision rule:

- `Δ >= +8` → **DIAGONAL-PREFERRED**
- `Δ <= -8` → **HORIZONTAL-PREFERRED**
- `-7 <= Δ <= +7` and both candidates pass hard gates → **BOTH-VALID**

The numeric thresholds are arbitration heuristics. They exist to prevent arbitrary orientation changes; they are not intended as pixel-level measurements.

---

## 6. Hard gates: when diagonal is forbidden

A diagonal oversized headline must be rejected if any of the following is true:

1. it materially obscures the focal subject;
2. it covers or compromises a face, hand, essential product label, brand mark, or other protected detail;
3. it requires the headline to become brighter or higher-contrast than the V1.1 luminance gate allows;
4. it creates obviously awkward collisions with object edges or frame boundaries;
5. readability depends on destructive cropping of important letterforms;
6. the rotated bounding box consumes so much vertical space that the photograph becomes secondary;
7. the image has strong frontal symmetry or an orthogonal architectural grid that the diagonal clearly fights;
8. the source is already compositionally turbulent and the headline adds another dominant competing vector;
9. the only viable negative space is a narrow horizontal/vertical field;
10. the headline would need an excessive angle to track the source direction;
11. foreground masking or depth overlap would become unreliable or visually broken;
12. the diagonal treatment feels like decorative rotation rather than an integrated compositional decision.

If any hard gate is triggered, use horizontal even if the style prior would otherwise favor diagonal.

---

## 7. Angle policy

A “diagonal headline” means a deliberate but restrained editorial tilt, not a dramatic poster rotation.

### 7.1 Strong source vector

If the dominant source direction is already within approximately **6–18°** of horizontal:

- follow it closely;
- target headline orientation within roughly **±4°** of that source direction.

### 7.2 Steeper source vector

If the dominant source direction is roughly **18–35°**:

- preserve the same directional sign;
- soften the headline angle to approximately **12–18°**;
- do not mechanically match the full source angle.

### 7.3 Extremely steep source vector

If the source vector is steeper than approximately **35°**:

- do not automatically imitate it;
- choose either a restrained **14–18°** diagonal or horizontal, based on candidate arbitration.

### 7.4 Weak or ambiguous source vector, BOTH-VALID

If there is no strong source vector but both headline treatments are valid:

- use an editorial diagonal of approximately **8–13°** when the style prior selects diagonal;
- choose the direction that moves into available negative space and away from the focal subject;
- if both signs are equally valid, prefer a subtle **lower-left → upper-right** rise.

### 7.5 Near-horizontal cues

Angles below approximately **6°** count as effectively horizontal and should not be treated as a meaningful diagonal gesture.

### 7.6 Maximum

The oversized headline should normally remain at or below approximately **20°** from horizontal.

Greater angles require exceptional source justification and are outside normal V1.2 behavior.

---

## 8. Source-vector alignment

When a strong source vector exists, the diagonal headline should behave as if it belongs to the same compositional field.

Preferred relationship:

- same directional sign;
- approximately parallel or visually sympathetic;
- avoid crossing the source vector at an arbitrary conflicting angle.

The system should not pursue mathematical exactness.

The goal is perceived alignment, not measured geometric replication.

A useful heuristic is:

> if the viewer can visually infer why the headline leans that way without being told, the coupling is successful.

---

## 9. Diagonal headline geometry

The horizontal V1.1 width prior of approximately 70–115% should not be copied mechanically into diagonal mode.

For a diagonal headline:

- preferred unrotated visual width: approximately **65–100%** of poster width;
- allow controlled edge cropping;
- one or two terminal letterforms may partially leave the frame if readability remains strong;
- cropping should feel intentional rather than accidental;
- the rotated bounding box must preserve breathing room around the focal subject;
- the headline may pass behind a clean foreground mask when depth improves the composition;
- diagonal orientation must not force the subject to become smaller merely to make room for typography.

The headline is a compositional beam, not a sticker rotated in place.

---

## 10. One-dominant-diagonal rule

V1.2 introduces a strict hierarchy:

> **There should normally be only one dominant typographic diagonal gesture.**

### If the oversized headline is diagonal:

- HEADLINE → diagonal;
- DESCRIPTOR → horizontal;
- KEYWORDS → horizontal;
- ARCHIVE LABEL → horizontal;
- SCRIPT LINE → horizontal or near-horizontal, normally within approximately 0–4°.

Do not make the script line strongly diagonal as well.

The headline owns the directional energy.

### If the oversized headline is horizontal:

V1.1 behavior remains available:

- one secondary block may respond to a source direction;
- preferred secondary targets: script line, descriptor, or archive label;
- other micro-type remains stable.

This prevents “everything leaning together,” which would turn the system into a repetitive template.

---

## 11. The 70% question: frozen decision

The V1.2 value is a **style prior, not a strict random-number requirement**.

### Frozen policy

For **BOTH-VALID** images:

> default to diagonal unless horizontal provides a meaningful stabilizing advantage.

Conceptually, this should produce a diagonal preference of roughly **70:30** across a varied set of eligible photographs.

However:

- the prompt must **not** claim to perform statistically exact 70% random sampling;
- the image model is not relied upon as a calibrated RNG;
- individual images are decided compositionally, not by coin flip.

### Why

The actual objective is aesthetic consistency, not stochastic fairness.

A strict 70/30 distribution would require an external selector or script.

That is explicitly **out of scope for V1.2**.

If future product requirements demand exact frequency control, implement weighted selection outside the image model.

---

## 12. BOTH-VALID tie-break policy

When both candidates score within the BOTH-VALID band:

Choose **diagonal** by default.

Choose **horizontal** instead only when one or more stabilizing advantages are present:

- a strong horizon or architectural baseline;
- a clean horizontal negative-space band;
- a very long headline that becomes awkward when rotated;
- the subject is already strongly diagonal and needs a typographic counterweight;
- horizontal alignment creates substantially better depth masking;
- horizontal placement preserves more negative space;
- the diagonal version would make the composition feel busy rather than refined.

This rule operationalizes the approximately 70% diagonal style prior without fake randomness.

---

## 13. Copy and orientation are separate decisions

Do not select a shorter or different headline merely because it is easier to rotate.

The copy system still chooses the strongest editorial headline first.

Orientation arbitration happens **after** the headline is selected.

If the selected word cannot be rotated without violating hard gates, the correct action is horizontal placement, not changing the word solely to obtain a diagonal result.

---

## 14. Luminance and depth invariants

All V1.1 headline-luminance requirements remain frozen.

Diagonal headlines must:

- remain lower in apparent luminance than major natural highlights;
- remain slightly desaturated and source-palette-derived;
- remain semi-transparent / low-contrast where appropriate;
- preserve photographic texture;
- not overpower the subject simply because the rotated geometry is more conspicuous.

Depth Sandwich remains optional:

`background → headline → foreground subject`

Use it only when masking is clean.

Diagonal orientation is not a reason to force foreground masking.

---

## 15. Failure modes

V1.2 fails if it produces any of these repeated behaviors:

- all headlines become diagonal regardless of the source;
- diagonal mode is merely the horizontal layout rotated in place;
- diagonal headlines routinely collide with subjects;
- the system uses diagonal typography when an orthogonal composition clearly needs stability;
- the headline and script line both become strongly diagonal;
- diagonal headlines become brighter to preserve legibility;
- the source vector is detected correctly but the headline tilts in a visually conflicting direction;
- “70%” is treated as an excuse for arbitrary random layout rather than art-direction judgment;
- the system changes the headline word just to make diagonal placement easier.

---

## 16. Validation protocol before Skill integration

Do not merge this orientation policy into the production Skill until it passes an unseen-image test.

Minimum validation set: **12 new photographs**.

Recommended composition:

- 4 clearly DIAGONAL-PREFERRED;
- 4 genuinely BOTH-VALID;
- 4 clearly HORIZONTAL-PREFERRED.

Expected behavior:

### DIAGONAL-PREFERRED
- diagonal headline should be selected in at least 3/4 cases;
- 4/4 is preferred if no hard gate is triggered.

### BOTH-VALID
- diagonal should be the majority treatment;
- target band approximately 60–80%;
- exact 70% is **not** required on a sample this small.

### HORIZONTAL-PREFERRED
- horizontal headline should be selected in at least 3/4 cases;
- forced diagonal behavior is a failure.

Across all 12:

- no hard-gate violations;
- no material subject alteration;
- no systematic headline-luminance regression;
- no repeated “all text is diagonal” template behavior.

---

## 17. Acceptance criteria

This orientation specification is successful when:

1. oversized-headline orientation is explicitly evaluated rather than assumed horizontal;
2. strong source diagonals can directly control the oversized headline;
3. BOTH-VALID images usually receive diagonal headlines;
4. horizontal remains available when it genuinely improves the composition;
5. the system produces one dominant diagonal gesture rather than multiple competing rotations;
6. the diagonal angle remains restrained and source-aware;
7. V1.1 source preservation and luminance control remain intact;
8. the result looks art-directed, not randomly rotated.

---

## 18. Frozen summary

V1.2 changes the orientation policy from:

> **horizontal headline by default; secondary copy may become diagonal**

to:

> **evaluate horizontal and diagonal headline candidates; use the stronger one; when both are strong, prefer the diagonal headline as the house style.**

The intended aesthetic prior is approximately:

**70% diagonal / 30% horizontal among BOTH-VALID cases**

but this is a **design prior**, not a strict RNG contract.

The governing principle is:

> **Diagonal when it adds compositional intelligence. Horizontal when it adds necessary stability. When either is equally good, choose diagonal.**
