# Headline Contrast System — V1.6

V1.6 makes headline contrast **role-dependent**.

## 1. Polarity first

Evaluate the actual headline field.

- predominantly dark → MUTED-LIGHT
- predominantly light → MUTED-DARK
- mixed → compare both

Do not default to cream.

## 2. Moderate contrast

Headline needs enough separation to exist as typography, but normally remains below focal-subject salience.

Avoid:
- pure white;
- pure black;
- aggressive outline;
- strong drop shadow.

## 3. DISPLAY

Retain V1.5 stronger discipline.

For each major glyph:
- inspect local background;
- evaluate boundary visibility;
- check weak glyphs;
- check contrast uniformity.

Repair:
reposition → geometry → coherent tone → tonal refinement → invisible support → exceptional edge support.

## 4. BACKDROP

Do not apply strict per-glyph equality.

Evaluate:
- whole-word recognizability;
- landmark visibility;
- overall typographic field;
- subject priority.

Allowed:
- controlled local fading;
- hairline loss;
- foreground occlusion;
- controlled crop.

Do not brighten every weak letter.

## 5. Mixed field

For BACKDROP:
1. compare placement;
2. compare muted-light and muted-dark;
3. choose strongest whole-word structure;
4. allow natural local variation;
5. tonal support only if word architecture would otherwise collapse.

For DISPLAY:
retain V1.5 local contrast discipline.

## 6. Tonal support

BACKDROP:
- default none.

DISPLAY:
- V1.5 fallback.

Any support must remain invisible and must not materially alter Tier A subjects.

## 7. Failure

DISPLAY fails on major-glyph loss.

BACKDROP fails when:
- several consecutive letters disappear;
- word identity collapses;
- title becomes meaningless texture;
- polarity is obviously wrong.
