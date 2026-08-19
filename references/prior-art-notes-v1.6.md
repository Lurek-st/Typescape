# V1.6 Prior-Art Notes

These notes document external design/typography constraints that informed V1.6 implementation. They do not override the frozen visual specification.

## 1. Designed width variation is preferable to crude scaling

Adobe InDesign documentation states that scaling changes character proportions and can distort type, and recommends using typefaces designed as condensed/expanded when available.

V1.6 consequence:
- prompt for designed tall/narrow condensed proportions;
- future renderer should prefer true condensed instances or variable-font width control.

## 2. OpenType has a registered Width axis

OpenType defines the registered `wdth` axis for varying text from narrower to wider.

V1.6 consequence:
- a deterministic renderer can use `wdth` rather than raw geometric squeeze when supported.

## 3. Optical size is a real design axis

OpenType defines `opsz` for optical-size variation, including display-oriented instances.

V1.6 consequence:
- future rendering can select display optical sizing rather than merely enlarging a text-cut font.

## 4. Image-background contrast matters locally

W3C contrast guidance and failure techniques emphasize that features of a background image can interfere with text recognition when local contrast is insufficient.

V1.6 consequence:
- DISPLAY continues local contrast checks;
- BACKDROP intentionally relaxes per-glyph equality but still requires whole-word structure and appropriate polarity.

## 5. Accessibility thresholds are not copied blindly into decorative BACKDROP

The giant BACKDROP headline is an artistic display layer, not body copy.

V1.6 uses:
- role-dependent legibility;
- whole-word recognition for BACKDROP;
- stronger glyph-level clarity for DISPLAY.

This preserves editorial atmosphere while preventing complete word collapse.
