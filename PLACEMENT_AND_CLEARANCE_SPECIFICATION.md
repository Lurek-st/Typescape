# V1.6 SUPERSESSION NOTICE

This file remains normative for **supporting-copy-to-photographic-subject** clearance.

V1.6 changes the oversized-headline model:
- BACKDROP headlines may sit behind and be occluded by foreground subjects;
- DISPLAY headlines retain stronger detached-clearance behavior;
- supporting typography may share the broad BACKDROP typographic field when local optical spacing and readability remain clean.

Do not interpret V1.4 supporting-copy protection as a requirement that giant BACKDROP typography remain detached from the subject.

# Quiet Editorial Poster V1.4 — Subject-Aware Typography Placement & Clearance Specification

**Status:** FROZEN REQUIREMENTS  
**Scope:** Subject-aware supporting-typography placement, subject hierarchy, no-overlap protection, clearance halos, handwritten optical envelope, negative-space candidate selection, placement scoring, headline-overlap exception, and placement Reality Gate  
**Parent system:** Quiet Editorial Poster V1.3  
**Integration status:** INTEGRATED INTO QUIET EDITORIAL POSTER V1.4. The requirements below are preserved as the normative subject-aware placement and clearance source; `SKILL.md`, `PROMPT_TEMPLATE.md`, layout rules, quality gates, rubric, and `references/subject-placement-system.md` implement them.

---

## 1. Purpose

V1.3 solved three typography problems:

1. selected diagonal headlines are realized as Rising Baseline rather than rigid rotation;
2. supporting copy is separated from the headline through Headline Island / Exclusion Zone / Text Islands;
3. exactly one handwritten English phrase is required.

The next repeated failure mode is different:

> supporting typography can still sit too close to photographed subjects even when it does not technically overlap them.

Examples include:

- descriptor placed uncomfortably close to a cup;
- handwritten phrase grazing food or product edges;
- keywords occupying a visually busy zone adjacent to the main subject;
- metadata inserted into nominal “empty” space that is not optically calm.

This produces a poster that is technically valid but aesthetically cramped.

V1.4 therefore introduces a subject-aware placement layer.

The objective is not simply:

> avoid overlap.

The objective is:

> preserve an intentional optical breathing field around important photographed subjects, and preferentially place supporting typography in semantically empty, visually calm negative space.

---

## 2. Relationship to V1.3

V1.3 remains fully valid for:

- source preservation;
- headline orientation arbitration;
- Rising-Baseline geometry;
- Headline Island;
- Headline Exclusion Zone;
- distributed Text Islands;
- mandatory handwritten phrase;
- headline luminance;
- one dominant typography direction;
- subject-priority hierarchy.

V1.4 adds a second spacing system:

### V1.3

`Typography ↔ Typography`

via:

- Headline Exclusion Zone;
- inter-island spacing;
- Density Spike Gate.

### V1.4

`Typography ↔ Photographic Subject`

via:

- semantic subject hierarchy;
- protected subject masks;
- subject clearance halos;
- safe-region scoring;
- optical clearance gates.

The two systems are cumulative.

A supporting text placement must satisfy **both**.

---

## 3. Core house rule

The oversized headline and supporting typography do not have equal overlap privileges.

### Oversized headline

May interact with the photographed subject when:

- the overlap is deliberate;
- subject readability remains intact;
- the composition improves;
- masking/depth is clean;
- no critical detail is compromised.

### Supporting typography

Includes:

- descriptor;
- handwritten script phrase;
- keywords;
- archive label.

Default rule:

> supporting typography should not overlap important photographic subjects and should maintain a clear optical safety margin from them.

V1.4 explicitly rejects the idea that:

> “not touching the subject” is sufficient.

Uncomfortable proximity is itself a placement failure.

---

## 4. Subject hierarchy

Every image must be decomposed into three semantic protection tiers.

### Tier A — Critical Protected Subjects

Highest protection.

Typical examples:

- face;
- hands;
- hero food/drink;
- main product;
- visible logo;
- readable product label;
- focal flower;
- focal object;
- key utensil/interaction object;
- any small detail essential to scene meaning.

Tier A rules:

- supporting typography: **no overlap**;
- strongest subject clearance;
- no ornament overlap unless clearly trivial and outside focal detail;
- headline overlap only through explicit intentional-overlap exception.

---

### Tier B — Secondary Visual Subjects

Important but not primary focal identity.

Examples:

- secondary plate;
- vase;
- secondary cup;
- tray;
- cutlery;
- bag;
- chair;
- decorative plant;
- secondary food;
- packaging;
- prominent furniture element.

Tier B rules:

- supporting typography: normally no overlap;
- moderate clearance;
- limited ornament interaction may be allowed if visually harmless;
- headline interaction may be allowed when clean.

---

### Tier C — Background Structure

Normally available for typography subject to readability.

Examples:

- wall;
- floor;
- table surface;
- sky;
- blurred architecture;
- window;
- pavement;
- defocused foliage;
- non-focal structural background.

Tier C is not automatically “safe.”

It must still pass:

- texture complexity;
- tonal stability;
- edge congestion;
- contrast;
- composition balance;
- perspective/structure conflicts.

---

## 5. Subject-map output

Before text placement, the art-direction layer must freeze:

- Tier A subject list;
- Tier B subject list;
- Tier C background fields;
- primary focal subject;
- critical protected details;
- approximate subject boundaries;
- usable negative-space fields.

The prompt-only implementation may describe these semantically.

A future deterministic implementation may represent them as masks.

---

## 6. Protected Subject Core

For each Tier A and Tier B subject, define a protected core region:

`S_A` for Tier A  
`S_B` for Tier B

Supporting typography must not enter these regions.

For deterministic implementations:

- use a semantic segmentation mask where available;
- otherwise use a conservative bounding polygon / contour.

Bounding boxes alone are acceptable only when segmentation is unavailable and the resulting protection remains conservative.

---

## 7. Subject Clearance Halo

The protected core alone is insufficient.

Create an optical clearance region around subjects.

Let `H` = headline cap height.

Let `M` = median height of standard supporting small-copy text.

Let `S` = script optical height.

### Tier A halo

Hard minimum clearance:

`d_A >= max(0.12H, 1.75M)`

Preferred:

`d_A >= max(0.18H, 2.50M)`

### Tier B halo

Hard minimum:

`d_B >= max(0.08H, 1.25M)`

Preferred:

`d_B >= max(0.12H, 1.75M)`

These are optical-distance priors.

They are not intended as exact pixel-level laws for prompt-only generation.

The practical requirement is:

> supporting text should look clearly detached from the subject, not merely technically non-overlapping.

---

## 8. Adaptive halo scaling

Clearance should increase when the subject is:

- small and visually delicate;
- high contrast;
- isolated against clean background;
- semantically important;
- logo/label rich;
- surrounded by visually sparse space.

Clearance may decrease slightly when:

- the subject boundary is soft/blurred;
- the background is visually dense;
- the available canvas is unusually constrained;
- the supporting text is very small and low contrast.

However:

- Tier A no-overlap remains absolute;
- reduced clearance must never make the placement feel cramped.

---

## 9. Critical Detail Micro-Masks

Some important subject details require more protection than the object as a whole.

Examples:

- cup logo;
- brand name;
- product label;
- face;
- fingertips;
- food garnish;
- flower center;
- drink foam art;
- object handle;
- utensil tip.

Define these as Critical Detail Micro-Masks.

For supporting typography:

- no overlap;
- use Tier A clearance even if the parent object is Tier B.

This prevents “technically legal” placements that cover the most meaningful small feature.

---

## 10. Script Optical Envelope

Handwritten script requires special treatment because its visible ink often extends beyond a conventional rectangular text box.

Define:

`E_script`

as the actual optical envelope of:

- ascenders;
- descenders;
- terminal strokes;
- ligatures;
- swashes;
- natural cursive overshoot.

Then expand it by a script-specific buffer.

### Script subject clearance

Against Tier A:

`d_script_A >= max(0.15H, 2.00S)`

Preferred:

`>= max(0.20H, 2.75S)`

Against Tier B:

`d_script_B >= max(0.10H, 1.50S)`

Preferred:

`>= max(0.14H, 2.00S)`

The script line should generally have **more optical clearance** than compact serif micro-copy.

Reason:

> cursive typography reads as spatially looser and visually extends beyond its nominal box.

---

## 11. Supporting typography overlap policy

### Descriptor

- Tier A overlap: forbidden;
- Tier B overlap: normally forbidden;
- prefer calm negative space.

### Handwritten script

- Tier A overlap: forbidden;
- Tier B overlap: forbidden by default;
- strongest clearance requirement among supporting text.

### Keywords

- Tier A overlap: forbidden;
- Tier B overlap: normally forbidden;
- may sit near low-saliency background structure if sufficiently separated.

### Archive label

- Tier A overlap: forbidden;
- Tier B overlap: normally forbidden;
- preferably peripheral.

Supporting typography should not use intentional subject occlusion as a design device.

That privilege belongs primarily to the oversized headline.

---

## 12. Oversized headline exception policy

The headline may overlap or be partially occluded by subjects only if all are true:

1. the overlap is compositionally intentional;
2. the main headline remains readable enough;
3. critical subject identity remains readable;
4. critical detail micro-masks are respected;
5. overlap improves depth or integration;
6. the result remains calmer than a simple overprint;
7. no mask artifact appears.

Allowed examples:

- flower stem in front of headline;
- cup edge interrupting a large serif letter;
- hand foreground masking a small portion of title;
- food object covering a terminal letter fragment.

Not allowed:

- title crossing a face;
- title covering a readable logo;
- title obscuring food/drink focal texture;
- random letter/object collision;
- overlap used merely because no clean text area exists.

---

## 13. Negative-space candidate definition

A candidate region is not considered good merely because it contains no subject.

A valid supporting-text candidate should score well on:

1. subject clearance;
2. low semantic importance;
3. tonal stability;
4. local texture simplicity;
5. adequate contrast;
6. sufficient physical area;
7. typography-island separation;
8. edge safety;
9. compositional balance;
10. orientation compatibility.

---

## 14. Negative-Space Quality Map

Conceptually define:

`N(p)`

as negative-space quality at location `p`.

High-quality negative space tends to have:

- stable luminance;
- low edge density;
- low local texture;
- low semantic importance;
- sufficient subject distance;
- no bright highlight cluster;
- no critical perspective collision;
- no competing visual anchor.

Examples of potentially high-quality fields:

- clean wall;
- open sky;
- defocused wall;
- calm table patch;
- soft shadow field;
- simple window region.

Examples of low-quality fields even when “empty”:

- dense branches;
- patterned fabric;
- busy food textures;
- strong reflected highlights;
- intersection of architecture lines;
- high-frequency background clutter.

---

## 15. Texture Complexity Penalty

Supporting typography should avoid high-frequency regions.

Conceptual local texture penalty:

`T(B)`

for candidate text box `B`.

Increase penalty for:

- dense foliage;
- sharp food texture;
- woven pattern;
- repeating tiles;
- high-frequency table grain at text scale;
- small objects behind text;
- strong bokeh clusters;
- high-contrast edge networks.

A textured region may still be used for a very large headline.

It is usually poor for small supporting copy.

---

## 16. Tonal Stability

Supporting typography works best when local background tone is stable.

Evaluate:

- mean luminance;
- luminance variance;
- local contrast;
- color variance.

High local variation decreases candidate quality.

The placement system should prefer:

> visually quiet fields over visually noisy fields.

---

## 17. Readability compatibility

Candidate region must support the intended text without requiring aggressive styling.

Reject a candidate if legibility would require:

- bright white text against the house style;
- heavy outline/stroke;
- drop shadow;
- opaque box;
- oversized supporting text;
- excessive local darkening.

The placement should adapt to the photograph.

The photograph should not be heavily modified merely to accommodate supporting copy.

---

## 18. Candidate region generation

For each supporting text island, generate multiple candidate regions before choosing one.

Prompt-only implementation:

- reason over 3–6 plausible regions.

Future deterministic implementation:

- sample candidate boxes from safe negative-space map.

Never place supporting text using the first merely feasible empty spot.

---

## 19. Supporting Text Placement Score

For a candidate supporting island `B`, conceptually score:

`Q(B) =`
`w_c * C_subject`
`+ w_n * N_negative_space`
`+ w_r * R_readability`
`+ w_b * B_balance`
`+ w_i * I_island_separation`
`+ w_t * T_tonal_stability`
`- w_x * X_texture`
`- w_e * E_edge_risk`
`- w_o * O_subject_proximity`
`- w_k * K_competing_anchor`

Recommended relative weights:

| Criterion | Weight |
|---|---:|
| Subject clearance | 30 |
| Negative-space quality | 20 |
| Readability compatibility | 15 |
| Composition balance | 10 |
| Text-island separation | 10 |
| Tonal stability | 5 |
| Texture penalty | -5 |
| Edge/crop risk | -2 |
| Subject-proximity penalty | -2 to -10 |
| Competing-anchor penalty | -3 |

Weights are planning heuristics, not mandatory numerical computation for prompt-only use.

---

## 20. Hard clearance before scoring

Candidate scoring happens **after** hard protection.

A region is discarded before scoring if:

- supporting typography overlaps Tier A;
- supporting typography overlaps a Critical Detail Micro-Mask;
- script violates Tier A or Tier B script hard clearance;
- supporting text violates V1.3 Headline Exclusion Zone;
- text cannot fit without destroying legibility;
- candidate lies mostly outside safe canvas margins.

The ranking system chooses among valid candidates.

It does not override hard gates.

---

## 21. Preferred search order for supporting copy

For each supporting text island:

### First choice
Clean background negative space.

### Second choice
Calm table/wall/floor/sky field away from subjects.

### Third choice
Moderately textured background with sufficient subject clearance and strong readability.

### Last resort
Closer placement near secondary subjects, but only if hard clearance remains satisfied.

Do not use Tier A proximity as a convenience fallback.

---

## 22. Supporting copy priority by mobility

Some text groups should be easier to relocate than others.

Recommended mobility order:

1. archive label — highest mobility;
2. keywords;
3. descriptor;
4. handwritten script — lower mobility because style/optical envelope matters;
5. headline — governed separately by headline composition.

When the layout is constrained:

- move archive/keywords first;
- do not squeeze script against subject merely to preserve a less important metadata position.

---

## 23. Handwritten placement policy

The handwritten phrase is mandatory but should never become a placement liability.

Preferred placement:

- calm negative space;
- visually separated from subject;
- visually separated from headline;
- enough surrounding whitespace to preserve handwriting character.

If no good script region exists:

1. reduce script scale slightly within V1.3 limits;
2. move lower-priority metadata;
3. reduce ornament count;
4. reconsider text-island grouping;
5. only then choose the least-bad valid script region.

Do not violate subject clearance.

---

## 24. Subject-first fallback

When a photograph has very little negative space:

Priority is:

1. preserve subject;
2. preserve mandatory script;
3. preserve headline;
4. reduce optional archive label;
5. simplify descriptor/keyword grouping;
6. reduce ornament count;
7. use fewer support groups if allowed by future copy policy.

Do not solve a crowded source by covering the subject with supporting text.

---

## 25. Safe Canvas Margin

Supporting typography should also avoid uncomfortable frame proximity.

Default hard margin:

`>= 0.035 * min(canvas_width, canvas_height)`

Preferred:

`>= 0.055 * min(canvas_width, canvas_height)`

Archive label may approach the hard margin.

Handwritten script should normally remain closer to preferred margin.

Controlled headline cropping remains governed separately.

---

## 26. Subject / text tangency gate

Even without overlap, a text edge that exactly kisses a subject edge often looks accidental.

Reject/revise when:

- text baseline appears tangent to cup rim;
- script stroke visually touches a plate edge;
- keyword line nearly aligns into a food edge;
- descriptor corner appears to touch a flower stem;
- small text sits exactly on a silhouette contour.

Maintain enough clearance that the relationship reads as deliberate.

---

## 27. Alignment-with-subject caution

Do not mechanically align supporting text to every subject edge.

Good:
- text uses negative-space structure;
- text balances the subject.

Bad:
- descriptor glued to cup side;
- script following sandwich tray edge too closely;
- archive label attached to object contour;
- keywords centered directly under food just because the object is centered.

Supporting typography should complement the photograph, not label it like a diagram.

---

## 28. Composition balance

A candidate region may be technically safe but compositionally poor.

Check:

- left/right mass balance;
- top/bottom visual weight;
- relationship to headline;
- subject focal direction;
- visual path through the poster.

Avoid placing all supporting typography on the same side if that produces a heavy text cluster.

Subject clearance is necessary but not sufficient.

---

## 29. Multi-island global optimization

Supporting islands must be chosen jointly, not independently.

Reason:

A locally excellent region for descriptor may block the only suitable script region.

Therefore:

1. generate candidates for all supporting islands;
2. evaluate combinations;
3. select a globally balanced set.

Prompt-only implementation may perform conceptual joint planning.

Future deterministic implementation may solve a discrete layout optimization problem.

---

## 30. Subject clearance and V1.3 Text Islands

Both constraints apply simultaneously.

For every supporting island:

- outside Headline Exclusion Zone;
- outside subject protected cores;
- outside required subject halos;
- adequately separated from other text islands;
- readable;
- compositionally balanced.

A region that satisfies only text-to-text spacing but fails subject clearance is invalid.

---

## 31. Ornament subject policy

Ornaments are lower priority than typography.

Stars should avoid:

- Tier A subject cores;
- faces/hands;
- hero food/drink;
- logos/labels;
- critical detail micro-masks.

Small ornaments may enter Tier B halos only if:

- visually subtle;
- not mistaken for subject detail;
- not cluttering the subject boundary.

When in doubt, remove the ornament.

---

## 32. Prompt semantics for future integration

When integrated, prompt language should explicitly include:

> Identify the main photographic subjects and preserve a clear optical breathing field around them. Supporting typography — descriptor, handwritten phrase, keywords, and archive label — must preferentially occupy semantically empty negative space. Do not merely avoid overlap: avoid uncomfortable proximity. Keep supporting text clearly separated from food, drinks, hands, faces, products, logos, labels, flowers, and other focal objects.

For script:

> Treat the handwritten phrase as having a loose optical envelope, including ascenders, descenders, and terminal strokes. Give it more subject clearance than compact serif micro-copy.

For headline:

> The oversized headline may interact with or be partially occluded by a photographed subject only when the overlap is deliberate, clean, and aesthetically justified. This exception does not apply to supporting typography.

---

## 33. Prompt-only implementation plan

V1.4 first implementation remains prompt-first.

The control layer should freeze:

- Tier A subjects;
- Tier B subjects;
- critical detail micro-masks;
- safe negative-space fields;
- forbidden proximity zones;
- 3–6 candidate regions per support island;
- final selected island positions;
- script-specific clearance;
- headline overlap decision if any.

Then pass the frozen plan to the image model.

---

## 34. Deterministic/hybrid implementation path

If prompt-only placement remains unstable, future implementation may use:

1. segmentation or object masks;
2. mask dilation for subject halos;
3. distance transform for continuous clearance;
4. edge/texture maps;
5. tonal variance map;
6. candidate box generation;
7. global candidate scoring;
8. deterministic typography compositor;
9. optional foreground/headline masking.

Possible technologies include:

- segmentation model;
- OpenCV morphology/distance transform;
- SVG/Canvas/Pillow/browser renderer.

The exact technology is not frozen by this specification.

The visual behavior is.

---

## 35. Implementation Escalation Gate

Do not immediately add segmentation/compositing code after one poor generation.

Test prompt-first implementation.

Escalate if, across eligible V1.4 Reality Gate outputs:

- more than approximately 20% of accepted-looking outputs still place supporting copy uncomfortably close to Tier A subjects;
- or script proximity remains a repeated failure in more than approximately 20%;
- and one targeted prompt revision fails to materially improve the failure class.

At that point:

> treat subject-clearance placement as an implementation-capability limitation.

Escalate to mask/distance-field planning.

Do not continue inflating the prompt indefinitely.

---

## 36. V1.4 Hard Gates

### G-A — Tier A Supporting-Text Overlap

Automatic reject if descriptor/script/keywords/archive overlap Tier A core.

### G-B — Critical Detail Overlap

Automatic reject if supporting text overlaps logo, label, face, hand detail, hero garnish, foam art, or equivalent critical detail.

### G-C — Script Subject Clearance

Automatic reject/revise if handwritten optical envelope violates required subject clearance.

### G-D — Subject Tangency

Reject/revise if supporting text visually kisses or grazes a focal-object edge.

### G-E — Uncomfortable Proximity

Reject/revise if supporting typography is technically non-overlapping but optically cramped against Tier A/Tier B subjects.

### G-F — Unsafe Negative Space

Reject/revise if small text is placed in a highly textured / high-contrast region when a materially better calm region is available.

### G-G — Headline Exception Misuse

Reject if subject overlap privileges intended for headline are applied to supporting copy.

### G-H — Global Balance

Revise if all supporting islands migrate to one safe zone and create a new density imbalance.

---

## 37. V1.4 Placement Rubric Addition

When integrated, add explicit scoring for:

### Subject clearance — 12 points

- 12: generous, intentional breathing around all important subjects;
- 10: strong, minor proximity;
- 7: technically safe but visually close;
- 3: repeated cramped relationships;
- 0: subject overlap / major clearance failure.

### Negative-space quality — 8 points

- 8: supporting typography occupies calm, readable, low-conflict fields;
- 6: mostly good;
- 4: some texture/readability compromise;
- 0: small text placed in visually hostile background despite better alternatives.

### Script placement — 5 points

- 5: script has independent breathing room and clear subject clearance;
- 4: good with minor compromise;
- 2: close to subject / visually squeezed;
- 0: overlap or obvious placement failure.

These weights should be integrated by redistributing the existing V1.3 composition/spacing rubric rather than simply increasing the total score beyond 100.

---

## 38. V1.4 Reality Gate

Minimum:

**12 unseen photographs**

Recommended categories:

- 3 sparse single-subject images;
- 3 multi-object table / café scenes;
- 2 person/hand/product images;
- 2 flower/still-life images;
- 2 visually dense backgrounds.

At least:

- 4 should contain strong Tier A critical details;
- 4 should have limited negative space;
- 4 should have abundant negative space.

---

## 39. Reality Gate success criteria

Across 12 images:

### Tier A protection

- 12/12: no supporting-text overlap with Tier A;
- 12/12: no critical-detail overlap.

### Clearance

- at least 10/12 should show clearly comfortable Tier A spacing;
- no accepted image may show obvious subject/text tangency.

### Script

- 12/12 mandatory script remains exactly once;
- at least 10/12 show comfortable script-to-subject clearance.

### Negative-space quality

- at least 10/12 place supporting copy primarily in visually calm candidate regions;
- no accepted output should place small text on a clearly hostile texture when a better safe field exists.

### Existing V1.3 gates

Still required:

- source preservation;
- Rising-Baseline geometry;
- headline luminance;
- Headline Exclusion Zone;
- supporting Text Islands;
- exact copy;
- typography direction hierarchy.

---

## 40. Reality Gate failure interpretation

If supporting copy overlaps subjects:

> specification or implementation failure.

If supporting copy does not overlap but still looks cramped:

> clearance-halo / candidate-ranking failure.

If script specifically grazes subjects:

> script optical-envelope failure.

If text consistently chooses visually busy but empty regions:

> negative-space quality model failure.

If all text is safe but composition becomes lopsided:

> global multi-island optimization failure.

Different failure classes must not be conflated.

---

## 41. Anti-template requirement

V1.4 must not reduce placement to:

> always put descriptor upper-left, script lower-left, keywords bottom-right.

What is frozen:

- subject hierarchy;
- no-overlap rules;
- clearance principles;
- candidate scoring;
- safe-space preference.

What remains adaptive:

- actual text location;
- island membership;
- alignment;
- script location;
- balance solution.

The final poster must remain photo-specific.

---

## 42. Acceptance criteria

V1.4 Placement & Clearance is successful when:

1. supporting typography normally avoids photographed subjects;
2. supporting typography also avoids uncomfortable subject proximity;
3. Tier A/Tier B protection is semantically differentiated;
4. critical details receive stronger protection;
5. script receives its own optical-envelope clearance;
6. small copy prefers calm negative space over merely empty space;
7. placement is chosen from multiple candidates rather than first-fit;
8. text islands are globally balanced;
9. headline retains controlled overlap privileges;
10. supporting text does not inherit those privileges;
11. V1.3 typography geometry remains intact;
12. the system remains adaptive rather than template-driven.

---

## 43. Frozen V1.4 decision

V1.3 defines:

> how typography relates to other typography.

V1.4 defines:

> how supporting typography relates to photographed subjects.

The house placement rule is:

> **Protect the subject first. Preserve optical breathing space. Put small copy in semantically empty, visually calm regions. Treat proximity as a continuous aesthetic cost, not merely a binary overlap test.**

The exception rule is:

> **The oversized headline may intentionally interact with subject depth. Supporting typography normally may not.**

The handwritten rule is:

> **The mandatory script gets a larger optical clearance envelope than compact micro-copy.**

The global principle is:

> **Do not ask “Where can the text fit?” Ask “Where can the text live without stealing air from the photograph?”**
