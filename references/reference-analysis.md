# Reference Analysis — V1.6 Design DNA

This file records the observed visual grammar extracted from the supplied before/after examples and the first repeatability tests. It is descriptive, not a claim about the original developer's hidden implementation.

## Repeated patterns from supplied references

- source photograph is substantially preserved
- output is consistently portrait-oriented near 3:4
- large high-contrast serif headline
- headline acts as a background plane rather than a conventional caption
- small editorial serif copy with generous tracking
- historical reference pattern: one optional script line; **V1.3 production overrides this to exactly one mandatory handwritten English phrase**
- simple star motifs
- palette sampled from the source scene
- restrained warm/muted grading
- headline sometimes appears behind the foreground subject
- copy uses short concrete English words rather than long captions

## New evidence from repeatability testing

### Test result 1 — acceptable baseline

A café still life with flowers, tea/coffee carafe, and cups produced a coherent poster. The oversized headline was relatively muted and integrated into the background. This established the desired tonal behavior for large display type.

### Test result 2 — useful but only ~80/100

A sunlit drink scene produced a competent poster but exposed two weaknesses:

1. the original photograph contained a strong diagonal window-light / shadow structure, yet the supporting copy remained mostly horizontal and did not exploit that force line;
2. the oversized `GLOW` title used a relatively bright cream tone and became more visually prominent than intended.

These are now formalized as V1.1 requirements:

- source-structure coupling for one secondary text block when a dominant direction exists
- headline luminance gating to keep large type tonally quieter than natural highlights

## Engineering inference

The minimum sufficient mechanism remains:

`visual understanding + constrained copy system + layout grammar + source-direction read + headline luminance gate + high-fidelity image edit + QC`

A deterministic renderer is still unnecessary until repeated testing demonstrates a stable control failure that prompting cannot resolve.

## V1.1 → V1.2 orientation evidence

Further repeatability tests confirmed that V1.1's directional detector was functioning, but the routing policy was too conservative.

Observed pattern:
- large headline remained horizontal;
- one script/secondary line became diagonal;
- this repeated even on images where the major headline itself could plausibly carry the diagonal gesture.

Examples included:
- a night-table / hand-held glass composition with a strong utensil-and-hand diagonal;
- an outdoor hand-held coffee-cup composition with ample sky negative space and a gentle rising subject axis.

Engineering conclusion:

The failure was not “the image model cannot rotate a headline.”

It was a policy bias created by V1.1 instructions that explicitly preferred:
- secondary-copy rotation;
- mostly horizontal oversized headlines.

V1.2 therefore changes arbitration rather than merely increasing rotation commands.

The new minimum sufficient mechanism is:

`visual understanding + copy system + source-vector read + horizontal/diagonal candidate comparison + orientation house prior + luminance gate + high-fidelity image edit + QC`

## V1.2 → V1.3 typography-geometry evidence

The first successful V1.2 diagonal-headline generation validated orientation selection but exposed a geometry failure.

Observed failure:
- oversized headline was implemented as a rigidly rotated word block;
- glyph stems leaned with the word;
- support copy clustered too closely below/adjacent to the headline.

Reference comparison showed a different visual grammar:
- glyphs remain upright relative to the canvas;
- glyph baseline anchors rise linearly left-to-right;
- cap-line and baseline form approximately parallel sloped edges;
- terminal sides remain visually upright;
- the word envelope therefore resembles a parallelogram;
- support copy sits in separate editorial islands;
- a handwritten English phrase acts as a consistent human counterpoint.

V1.3 conclusion:

`diagonal orientation` and `diagonal geometry` are separate control problems.

V1.2 orientation arbitration is retained.

V1.3 changes diagonal realization to:

`upright glyphs + linear Rising Baseline + typography exclusion spacing + distributed support islands + exactly one handwritten phrase`

## V1.3 → V1.4 placement evidence

After V1.3's Rising-Baseline geometry and typography-island spacing were accepted, the next visible weakness was subject proximity.

Observed issue:
- supporting typography could remain technically non-overlapping yet sit too close to drink, food, tray, hand, flower, or other visual subjects;
- handwritten script was especially vulnerable because its optical ink envelope extends beyond a nominal box;
- “empty” background regions could still be poor small-type fields due to texture, contrast, or compositional conflict.

V1.4 conclusion:

`text-to-text spacing` and `text-to-subject clearance` are separate control problems.

V1.4 therefore adds:

`semantic subject hierarchy + critical-detail protection + clearance halos + negative-space quality + candidate ranking + joint island optimization + headline-only overlap exception`

## V1.4 → V1.5 headline-clearance / contrast evidence

A V1.4 Reality Gate poster showed the new supporting-copy placement system working, while exposing two headline-specific weaknesses:

1. the oversized headline remained slightly too close to the hero subject despite not technically overlapping it;
2. one region of the word crossed a similarly light/similarly colored background and became visibly weaker than the rest of the headline.

Control conclusion:

`supporting-copy subject clearance` and `headline subject interaction` require different policies.

Likewise:

`global headline luminance` and `local glyph discriminability` are different control problems.

V1.5 therefore adds:

`Detached/Interactive arbitration + Interaction Premium + headline detached clearance + multiple headline candidates + worst-glyph local contrast + contrast uniformity + placement-first repair + optional invisible tonal support`

## V1.6 reference-DNA recalibration

Re-review of the original four poster references identified a deeper shared structure:

- SLICE: monumental mostly horizontal backdrop title; dark field → muted light title; foreground plate/table structure visually sits above typography.
- CITRUS: monumental horizontal backdrop title; light green field → muted dark title; foreground glass sits above title field.
- GARDEN: monumental horizontal backdrop title; dark blue/green field → muted lighter title; microcopy coexists inside the giant typographic field.
- PISTACHIO: monumental Rising-Baseline backdrop title; foreground plate/hand/bag sit above title.

Control conclusion:

`monumental role + typographic field + adaptive polarity + foreground depth` is more fundamental than `Rising`.

V1.6 therefore removes the old orientation prior and restores horizontal masthead-like typography as an equal first-class outcome.

