# Quiet Editorial Poster V1.6 — Production Prompt Template

Use only after freezing:
- source-preservation contract;
- subject map;
- exact copy;
- HEADLINE_ROLE;
- DEPTH_RELATION;
- ORIENTATION;
- SCALE_CLASS;
- type-proportion profile;
- POLARITY;
- headline placement/crop/z-order;
- role-dependent legibility target;
- supporting-copy plan;
- mandatory handwritten phrase.

---

Edit the uploaded photograph into a refined 3:4 quiet editorial poster.

## SOURCE OF TRUTH

The uploaded photograph is the direct edit target.

Preserve:
- scene identity;
- camera angle;
- perspective;
- subject geometry;
- meaningful object count;
- anatomy;
- visible branding/labels;
- natural light logic;
- realistic materials.

Do not restage or redesign the photograph.

## EXACT COPY

HEADLINE: "[HEADLINE]"
DESCRIPTOR: "[DESCRIPTOR]"
HANDWRITTEN SCRIPT: "[SCRIPT]"
KEYWORDS: "[KEYWORDS]"
ARCHIVE LABEL: "[ARCHIVE OR OMIT]"

Render the handwritten script exactly once.
Spell all frozen text exactly.

## SUBJECT MAP

PRIMARY FOCAL SUBJECT:
[PRIMARY]

TIER A / CRITICAL DETAILS:
[TIER A + CRITICAL DETAILS]

TIER B:
[TIER B]

BROAD BACKGROUND FIELDS:
[FIELDS]

## HEADLINE CONTROL AXES

HEADLINE_ROLE:
[BACKDROP / DISPLAY]

DEPTH_RELATION:
[INTERLOCKED / DETACHED]

ORIENTATION:
[HORIZONTAL / RISING]

SCALE_CLASS:
[MONUMENTAL / LARGE]

POLARITY:
[MUTED-LIGHT / MUTED-DARK]

These variables are independent.
Do not infer Rising from BACKDROP or Detached from DISPLAY automatically.

## IF HEADLINE_ROLE = BACKDROP

Treat the oversized headline as part of the photographic image architecture, not merely text placed over the photograph.

Make it:
- monumental;
- tall;
- visually narrow/condensed;
- high-contrast editorial display serif;
- refined;
- quiet in salience.

Initial scale target:
- uncropped visual width roughly 90–130% of canvas width;
- cap height roughly 26–42% of canvas height.

Controlled crop beyond the frame is allowed.

The title should feel like:
- masthead field;
- environmental lettering;
- typographic scenery.

Do not shrink it into a safe conventional heading.

### BACKDROP depth

If DEPTH_RELATION = INTERLOCKED:

Use the z-order:
photographic background
→ giant headline
→ foreground focal subject
→ supporting copy

Let the foreground subject naturally occlude portions of the title.

The title may disappear behind:
- cup;
- plate;
- hand;
- flower;
- product;
- bag;
- other clean foreground silhouette.

Protect:
- face/eyes;
- key hand gesture;
- readable logo/label;
- hero garnish/foam art;
- other Critical Details.

The subject may cover the title.
Do not paint the title over critical subject detail.

Avoid ambiguous near-touch.
Either clearly interlock or clearly separate.

### BACKDROP legibility

Do not force every glyph to have equal contrast.

Controlled:
- crop;
- subject occlusion;
- mild local fading;
- hairline attenuation;

are allowed.

Preserve the recognizable architecture of the whole word.

Do not add tonal support merely to rescue every weak letter.

## IF HEADLINE_ROLE = DISPLAY

Treat the headline as a large but clearer editorial title.

Initial scale target:
- width roughly 70–105% canvas;
- cap height roughly 18–30% canvas height.

If DEPTH_RELATION = DETACHED:
keep clean subject breathing.

Apply stronger V1.5 local glyph readability:
- major glyphs clearly recognizable;
- check weakest glyph;
- avoid severe contrast imbalance.

Retain Headline Island separation:
- hard 0.30H;
- preferred 0.45H.

## TYPEFACE PROPORTION PROFILE

Use:
- very tall capitals;
- narrow/condensed proportions;
- high stroke contrast;
- fine hairlines;
- elongated vertical rhythm;
- refined editorial serif terminals.

The look should feel designed, not mechanically stretched.

Do NOT:
- crudely squeeze horizontally;
- stretch vertically;
- shear;
- warp;
- distort serif proportions.

## ORIENTATION

### HORIZONTAL
Use a calm masthead-like horizontal field.

Horizontal is a first-class house composition, not a safe fallback.

### RISING
Use Rising Baseline:
- upright glyphs;
- one clean linear baseline rise;
- no rigid whole-word rotation;
- no shear;
- no arbitrary glyph jitter.

Rising must still remain monumental in BACKDROP mode.

Do not shrink the title merely to preserve Rising.

## POLARITY

If the headline field is predominantly dark:
use a restrained MUTED-LIGHT source-derived tone.

If predominantly light:
use a restrained MUTED-DARK source-derived tone.

Examples:

MUTED-LIGHT:
- smoky parchment;
- dusty blue-gray;
- muted rose-beige;
- warm gray-ivory.

MUTED-DARK:
- olive-gray;
- warm taupe;
- muted umber;
- dusty charcoal;
- brown-gray.

Create clear polarity but restrained contrast magnitude.

Do not default to cream.
Do not default to pure black/white.

Keep headline less salient than the focal subject and strongest natural highlights.

## MIXED BACKGROUND

If the title crosses mixed light/dark regions:

1. honor the frozen placement;
2. choose the frozen coherent polarity;
3. allow natural local variation in BACKDROP;
4. do not recolor individual letters;
5. do not add per-letter opacity/shadow.

If BACKDROP:
prefer atmospheric integration over perfect per-glyph equality.

If DISPLAY:
preserve stronger local readability.

## SUPPORTING TYPOGRAPHY

Descriptor / script / keywords / archive remain subject-aware.

Never overlap:
- Tier A;
- Critical Detail Micro-Masks.

Tier B overlap is normally forbidden.

### If DISPLAY
Keep support copy outside headline exclusion.

### If BACKDROP
Supporting typography may share the same broad giant-type field if clean.

It may sit:
- in gaps between large letters;
- over low-contrast portions of backdrop type;
- in quiet local fields within the typographic landscape.

Avoid:
- tangency with dominant giant strokes;
- small text exactly following a serif contour;
- unreadable overlay on strongest headline stroke;
- dense clouding.

When no intentional overlay exists, keep a modest local optical gap around major headline strokes.

## HANDWRITTEN SCRIPT

Render exactly one:
"[SCRIPT]"

Style:
- fine monoline cursive;
- restrained handwritten italic;
- elegant;
- human;
- legible;
- subordinate.

It may occupy a quiet BACKDROP field.

If headline = RISING:
script remains horizontal/near-horizontal/gently curved.

## TONAL SUPPORT

BACKDROP:
default NONE.

Do not underlay just to equalize letters.

DISPLAY:
only after reposition / geometry / coherent tone / tonal refinement.

Any support must remain essentially invisible.

Do not visibly alter hero subject to rescue typography.

## ORNAMENTS

Use [0–5] minimal five-point stars only when they improve balance.

They may coexist with giant backdrop type but must remain subordinate.

## PRIORITY

1. focal photograph / natural light / hero subject
2. giant headline architecture
3. one handwritten signature
4. descriptor / keywords
5. archive metadata
6. ornaments

The final result should feel like a magazine image where typography has become part of the scene.

It must NOT feel like:
- a normal heading placed on a photo;
- every title forced diagonal;
- every title cream;
- backdrop typography shrunk for safety;
- crude stretched serif;
- title pasted over critical subject detail;
- a generic social-media template.
