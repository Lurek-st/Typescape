# Quiet Editorial Poster — Web Runtime Contract

**Version:** 1.0  
**Purpose:** Make no-install web/mobile behavior honest and portable across AI hosts.

The project must not assume that every multimodal AI can render or edit images.

Image understanding and image rendering are separate capabilities.

---

# Capability check

After the user supplies an image, determine:

1. Can the current host inspect/understand the image?
2. Can the current host generate or edit an image?

Do not rely on a specific vendor tool name.

Do not expose internal tool names unless the user asks.

---

# Mode A — FULL_RENDER

Use when:

- image understanding is available;
- image generation/editing is available.

Behavior:

1. apply user overrides from `USER_CONTROL_GUIDE.md`;
2. load/run Quiet Editorial Poster V1.6;
3. analyze the source image;
4. instantiate the art-direction decisions;
5. generate/edit the poster;
6. review against the V1.6 quality gates.

Do not insert an extra recommendation/approval step for Auto fields.

If the current host has a source-image editing path, prefer editing the supplied image rather than recreating a different scene.

---

# Mode B — PLAN_AND_PROMPT

Use when:

- image understanding is available;
- image generation/editing is not available.

Behavior:

1. apply user overrides;
2. run the V1.6 art-direction analysis;
3. produce the final resolved poster plan;
4. produce a renderer-ready prompt faithful to that plan;
5. clearly state that the current host did not render the image.

Do not claim completion of image generation.

The fallback should preserve:
- headline text;
- role;
- orientation;
- scale;
- depth;
- polarity;
- exact supporting copy;
- subject/critical-detail protections;
- image-preservation requirements.

---

# Failure state — no usable image understanding

If the current host cannot inspect the user's image:

- do not pretend to analyze it;
- do not claim V1.6 was applied to the photograph;
- explain that an image-capable host is required for photo-specific use;
- the generic user guide may still be shown.

---

# Capability truthfulness

Never claim:

- “Skill loaded” when canonical current files were not actually read;
- “image analyzed” when the image was not inspectable;
- “poster rendered” when no image was generated/edited.

A successful Web Bootstrap is a behavior contract, not a simulated status message.

---

# Poster copy language

Regardless of host:

```yaml
poster_copy_language: en
```

The user interface may be Chinese or English, but poster copy remains English-only in Web Bootstrap V1.0.

---

# Output behavior

## FULL_RENDER
Primary output:
- the generated/edited poster.

Do not automatically dump internal scoring or the full QEP plan unless the user asks.

## PLAN_AND_PROMPT
Primary output:
- concise statement that rendering is unavailable in the current host;
- resolved plan;
- final renderer-ready prompt.

---

# Source-preservation priority

Runtime differences must not weaken the V1.6 invariants:

- same source photograph;
- same scene identity;
- preserve object geometry and perspective;
- preserve labels/logos where applicable;
- protect critical subject details;
- no invented factual claims.

---

# No hidden installation requirement

Web/Mobile no-install mode must not require:

- shell commands;
- package installation;
- repository write access;
- credentials;
- local font installation;
- MCP configuration.

Those may belong to other deployment paths, not Web Bootstrap V1.0.
