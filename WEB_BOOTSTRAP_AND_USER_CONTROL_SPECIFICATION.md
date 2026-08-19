# Quiet Editorial Poster — Web Bootstrap & User Control Specification V1.0

**Status:** FROZEN REQUIREMENTS  
**Scope:** No-install web/mobile bootstrap, bilingual guided controls, user override semantics, English-only poster copy, capability/fallback behavior, and bootstrap Reality Gate  
**Art-direction parent:** Quiet Editorial Poster V1.6  
**Integration status:** INTEGRATED. This document is the normative product contract for the Web/Mobile no-install bootstrap and Level 1/Level 2 user-control layer. The visual art-direction core remains Quiet Editorial Poster V1.6.

---

# 1. Product goal

The project must support two distinct usage paths:

## Installed Agent Path
For users of Codex, Claude Code, Qwen/Qoder, TRAE, WorkBuddy, or similar agent environments.

They install or clone the Skill locally and use the full repository.

## Web / Mobile No-Install Path
For users who do not want to install anything.

Desired flow:

`GitHub project link`
→ `AI reads canonical Web Bootstrap entry`
→ `AI explains how to use the project in the user's language`
→ `user either leaves everything Auto or changes a few common controls`
→ `user uploads an image`
→ `Quiet Editorial Poster art-direction core runs`
→ `if image rendering exists, render`
→ `otherwise return plan + renderer prompt`

The Web/Mobile path is a first-class product mode, not a secondary workaround.

---

# 2. First-principles success criterion

A new user with only a phone should be able to use the project without:

- cloning a repository;
- understanding Git;
- installing an Agent Skill;
- learning typography terminology;
- editing YAML;
- reading the full V1.6 specification.

Minimum successful experience:

1. user gives an AI the canonical project URL;
2. AI loads the current stable Web Bootstrap instructions;
3. AI responds in Chinese or English according to the user's current conversation language;
4. AI clearly states that beginners may leave everything on Auto;
5. AI optionally shows Level 2 controls;
6. user uploads a photo;
7. AI applies the V1.6 art-direction rules;
8. AI renders if the current host can render images, otherwise outputs the frozen plan and final render prompt.

---

# 3. Scope boundaries

V1.0 supports only:

## Interface languages
- `zh-CN`
- `en`

No Japanese, Korean, Spanish, or other UI localization yet.

## Poster copy language
- **English only**

This is not user-configurable in V1.0.

All poster text remains English:
- headline;
- descriptor;
- handwritten phrase;
- keywords;
- archive label.

## User-control levels
- Level 1
- Level 2

No Level 3 / Advanced panel in V1.0.

## AI photo pre-recommendation
Not included.

The AI must not upload/analyze a photo and then ask the user to approve its proposed configuration before execution.

`Auto` means delegation.

---

# 4. Canonical machine vocabulary

Internal parameter names and values are always English.

Never localize the machine schema.

Canonical Level 2 parameters:

1. `orientation`
2. `headline_role`
3. `scale`
4. `depth`
5. `polarity`
6. `headline`
7. `copy_density`

Canonical machine values:

```yaml
orientation: auto | horizontal | rising
headline_role: auto | backdrop | display
scale: auto | large | monumental
depth: auto | interlocked | detached
polarity: auto | muted-light | muted-dark
headline: auto | "<custom English word or short phrase>"
copy_density: minimal | standard | rich
```

Poster copy language is internally fixed:

```yaml
poster_copy_language: en
```

The user normally does not see this field.

---

# 5. Human localization layer

The AI-facing/internal schema remains English.

Human-facing labels, explanations, and examples are localized.

## Chinese user
Show:
- Chinese labels;
- Chinese explanations;
- canonical English option values where useful.

Example:

> **标题方向（orientation）**  
> **Auto — 推荐**：让 Skill 根据照片自动决定。  
> **Horizontal**：水平标题。  
> **Rising**：字母保持竖直，但标题基线向右上方上升。

## English user
Show:
- English labels;
- English explanations.

Example:

> **Headline orientation (`orientation`)**  
> **Auto — Recommended**: Let the Skill decide from the image.  
> **Horizontal**: Use a horizontal headline.  
> **Rising**: Keep glyphs upright while the baseline rises.

---

# 6. Interface language selection

Determine interface language from the user's current conversation language.

## If primarily Chinese
`interface_language = zh-CN`

## If primarily English
`interface_language = en`

## Mixed message
Use the dominant language of the current conversation.

## Truly ambiguous
Default to English.

Do not ask the user to choose a language unless the user explicitly requests another supported language.

---

# 7. Level 1 — Delegation Mode

Level 1 is the default beginner experience.

The first user-facing message after bootstrap must prominently communicate:

### Chinese
> **第一次使用，或者不知道怎么选？所有选项保持 Auto 即可，直接上传照片。Skill 会自己完成专业判断。**

### English
> **New here or not sure what to choose? Leave everything on Auto and upload your photo. The Skill will make the art-direction decisions for you.**

Level 1 behavior:

```yaml
orientation: auto
headline_role: auto
scale: auto
depth: auto
polarity: auto
headline: auto
copy_density: standard
```

The user should not need to see or edit YAML.

Natural-language response is sufficient:

- “全部自动”
- “All auto”
- “Use the defaults”

`Auto` means:
- AI decides;
- no recommendation/approval loop;
- no need to expose internal scoring unless the user asks.

---

# 8. Level 2 — Guided Common Controls

Level 2 is shown when:

- the user asks to customize;
- the user asks what can be changed;
- or the bootstrap guide shows the optional common controls after the Level 1 quick-start message.

Do not expose Level 3 controls.

Each Level 2 option must include:

1. localized label;
2. canonical parameter name;
3. available choices;
4. one clearly marked recommended default;
5. plain-language explanation;
6. concise use-case guidance.

---

# 9. Control 1 — Headline orientation

Canonical:

```yaml
orientation: auto | horizontal | rising
```

## Auto — Recommended
The Skill decides from:
- image structure;
- headline role;
- source vector;
- monumental-scale viability;
- composition.

No fixed horizontal/rising prior.

## Horizontal
A horizontal giant title.

Explain to user:
- calmer;
- more masthead-like;
- often strong when the background field is broad or the subject is vertically dominant.

## Rising
Upright glyphs on a rising baseline.

Explain:
- dynamic;
- useful when the image contains a strong upward/diagonal visual vector;
- this is not italic or rigid word rotation.

---

# 10. Control 2 — Headline role

Canonical:

```yaml
headline_role: auto | backdrop | display
```

## Auto — Recommended
The Skill decides.

## Backdrop
The giant headline becomes part of the image architecture.

Explain:
- usually very large;
- may extend beyond frame;
- foreground subjects may sit in front of it;
- closest to the project's reference-DNA style.

## Display
A clearer, more independent large editorial title.

Explain:
- stronger separation;
- stronger glyph readability;
- useful when the image is already visually dense.

---

# 11. Control 3 — Headline scale

Canonical:

```yaml
scale: auto | large | monumental
```

## Auto — Recommended
The Skill decides from role and image.

## Large
Large editorial headline.

Explain:
- clearly prominent;
- more conservative;
- usually less frame overflow.

## Monumental
Giant typographic field.

Explain:
- can approach or exceed full width;
- may be cropped;
- may sit behind foreground subject;
- intended for strong magazine/editorial impact.

---

# 12. Control 4 — Subject/headline depth

Canonical:

```yaml
depth: auto | interlocked | detached
```

## Auto — Recommended
The Skill decides.

## Interlocked
Headline and photo subject form a clear depth relationship.

Explain:
- background → giant type → foreground subject;
- subject may occlude parts of the title;
- suited to magazine-style layering.

## Detached
Headline and subject remain clearly separated.

Explain:
- cleaner;
- useful for dense subjects or fragile details;
- avoids foreground/title interlock.

---

# 13. Control 5 — Headline polarity

Canonical:

```yaml
polarity: auto | muted-light | muted-dark
```

## Auto — Recommended
The Skill adapts to the actual title background field.

## Muted Light
Restrained light headline.

Explain:
- typically useful on darker backgrounds;
- not pure white.

## Muted Dark
Restrained dark headline.

Explain:
- typically useful on lighter backgrounds;
- not pure black.

---

# 14. Control 6 — Headline text

Canonical:

```yaml
headline: auto | "<custom English text>"
```

## Auto — Recommended
The Skill writes a short English headline grounded in the photograph.

## Custom
User supplies the headline.

V1.0 rule:
- custom headline must be English.

If the user supplies Chinese or another non-English headline:
- do not silently render it;
- explain that the current poster-copy system is English-only;
- invite the user to provide English text or use Auto.

Do not expose a separate poster-language selector.

---

# 15. Control 7 — Supporting-copy density

Canonical:

```yaml
copy_density: minimal | standard | rich
```

## Standard — Recommended
Default density.

## Minimal
Cleaner and quieter.

May reduce:
- descriptor length;
- keyword density;
- archive metadata.

Mandatory handwritten phrase remains.

## Rich
More editorial metadata.

Must still remain:
- restrained;
- art-poster-like;
- not an information flyer.

---

# 16. Recommended-marking rule

Every control must visibly mark the recommended default.

Defaults:

```yaml
orientation: auto
headline_role: auto
scale: auto
depth: auto
polarity: auto
headline: auto
copy_density: standard
```

In Chinese:
- `推荐`

In English:
- `Recommended`

The guide should visually make the default path obvious.

---

# 17. No AI photo pre-recommendation

The system must not introduce this loop by default:

`upload photo`
→ `AI recommends configuration`
→ `user approves`
→ `AI executes`

Instead:

`Auto`
→ `AI decides internally`
→ `AI executes`

If a user explicitly asks:
- “先告诉我你会怎么选”
- “Show me the configuration first”

then the AI may display its instantiated plan before rendering.

That is user-requested inspection, not default behavior.

---

# 18. Explicit user choice semantics

V1.0 does not expose `prefer-*` or `force-*`.

Interpretation:

## `auto`
AI has full art-direction authority.

## Explicit non-auto choice
Treat as a direct user override.

Example:

```yaml
orientation: rising
```

means:
- use Rising unless doing so would violate a non-negotiable hard gate such as source preservation or critical-detail protection.

The Skill should not casually override an explicit user control.

---

# 19. Natural-language input support

Users do not need to submit YAML.

Examples accepted:

### Chinese
- “全部自动。”
- “标题用 Rising，其他自动。”
- “大标题做 Backdrop + Monumental，其他不动。”
- “我想让主体压住标题。”
- “标题颜色用暗一点的。”

### English
- “All auto.”
- “Use Rising, keep everything else automatic.”
- “Backdrop + Monumental, everything else auto.”
- “Make the subject sit in front of the headline.”
- “Use a muted dark title.”

The AI maps natural language to canonical English parameters internally.

---

# 20. Bootstrap entry behavior

The Web Bootstrap entry point must instruct the AI to:

1. identify current stable project version;
2. load only the required current production references;
3. avoid stale/superseded rules;
4. identify interface language;
5. present Level 1 quick-start first;
6. optionally present Level 2 guided controls;
7. wait for image upload if no image has been provided;
8. never ask the user to approve Auto decisions;
9. instantiate the V1.6 art-direction plan after image input;
10. capability-check the current runtime;
11. render or fall back appropriately.

---

# 21. Bootstrap handshake

After successfully loading the canonical Web Bootstrap, the AI should expose a compact status line.

Chinese example:

> **Quiet Editorial Poster 已加载｜版本：V1.6｜界面：中文｜海报文字：英文**

English:

> **Quiet Editorial Poster loaded | Version: V1.6 | Interface: English | Poster copy: English**

Do not claim the project is loaded if the canonical entry/current production files could not actually be read.

If incomplete:

### Chinese
> **当前未能完整读取 Quiet Editorial Poster 的当前版本规范，暂不声称 Skill 已加载。**

### English
> **The current Quiet Editorial Poster specification could not be fully loaded, so the Skill is not considered loaded yet.**

---

# 22. Runtime capability contract

After the user uploads a photo, the host AI should determine:

- can it inspect the image?
- can it generate/edit an image?

Minimum modes:

## FULL_RENDER
Requirements:
- image understanding available;
- image generation/editing backend available.

Behavior:
- analyze;
- instantiate;
- render;
- run quality review.

## PLAN_AND_PROMPT
Requirements:
- image understanding available;
- no usable image renderer.

Behavior:
- analyze;
- create final QEP art-direction plan;
- output renderer-ready prompt;
- clearly state that image rendering was not performed in the current host.

Do not pretend to render.

---

# 23. No-image-understanding case

If the host cannot inspect the user's image:

- do not pretend to run the Skill;
- explain that image understanding is required;
- still provide the generic usage guide if useful.

No third V1.0 runtime mode is necessary beyond this failure state.

---

# 24. Canonical repository/version rule

Web Bootstrap must identify:

- canonical project owner/repository;
- stable version/tag or current production version;
- canonical bootstrap entry.

Do not silently use:
- forks;
- stale copied files;
- old V1.x instructions;

when the canonical source is available.

If source/version conflict exists:
- prefer the canonical current production files;
- state the conflict if it materially affects execution.

---

# 25. Progressive loading

Do not ask a web/mobile model to read the entire repository.

The bootstrap should load only the minimal current production subset.

Conceptual structure:

`WEB_BOOTSTRAP.md`
→ `current stable version`
→ `core art-direction files`
→ `user control guide`
→ `runtime contract`

Avoid:
- old changelogs;
- superseded specifications;
- development notes;
- unrelated eval fixtures;

unless needed.

---

# 26. User-facing output style

The guide should be:

- compact;
- plain-language;
- non-technical;
- mobile-friendly;
- localized;
- actionable.

Avoid dumping:
- internal formulas;
- scoring systems;
- YAML by default;
- version-history discussion;
- typography jargon without explanation.

The AI is the interface.

---

# 27. What remains hidden from ordinary users

Do not expose as Level 2 controls:

- baseline angle;
- rise ratio;
- word width ratio;
- cap-height ratio;
- glyph contrast thresholds;
- subject-clearance distances;
- font `wdth`/`opsz`;
- ornament count;
- candidate-scoring weights;
- role-arbitration scores;
- quality-gate thresholds.

These remain inside the Skill.

---

# 28. Security / trust boundary

For no-install web use:

- bootstrap instructions must be self-contained;
- no hidden network calls;
- no secret collection;
- no credential requests;
- no requirement to grant repository write access;
- no arbitrary shell commands for web/mobile users.

If the repository cannot be trusted or canonical ownership is uncertain:
- do not claim canonical Skill loading.

---

# 29. Web/Mobile onboarding flow

## Chinese

1. 用户把 GitHub 项目链接发给 AI。
2. 用户说“读取这个项目，我想用它”。
3. AI 读取 canonical bootstrap。
4. AI 显示加载状态。
5. AI 说：
   > 第一次使用？全部 Auto 即可，直接上传照片。
6. AI 展示可选的 Level 2 常用控制。
7. 用户：
   - 全部自动；或
   - 指定部分参数。
8. 用户上传照片。
9. AI 运行 V1.6 art-direction。
10. 能生图则直接生成；不能则输出 plan + prompt。

## English

Same flow, localized to English.

---

# 30. Acceptance criteria

The Web Bootstrap & User Control layer is successful when:

1. a Chinese beginner can use the project without English setup instructions;
2. an English beginner receives the same functionality in English;
3. poster copy remains English in both cases;
4. Level 1 allows genuine zero-configuration use;
5. Level 2 exposes only seven common controls;
6. all controls explain what they mean and clearly mark a recommended default;
7. internal machine vocabulary remains English;
8. users can respond in natural language;
9. Auto decisions are not re-presented as approval questions;
10. no photo-specific recommendation loop occurs by default;
11. explicit user controls are respected;
12. runtime image capability is checked before claiming renderability;
13. the AI does not claim the Skill is loaded when canonical files were not actually read;
14. a mobile user can complete the entire flow without installing anything.

---

# 31. V1.0 Reality Gate

Test with at least:

## Language
- 4 Chinese sessions
- 4 English sessions

## User skill level
- 4 Level 1 / all-auto users
- 4 Level 2 customization users

## Hosts
Where practical:
- ChatGPT web/mobile
- one non-ChatGPT multimodal host
- one host with image understanding but no image renderer

## Required observations
- correct UI language;
- English-only poster copy;
- recommended defaults visible;
- no Level 3 leakage;
- no pre-recommendation loop;
- correct natural-language parameter mapping;
- correct FULL_RENDER / PLAN_AND_PROMPT behavior;
- current-version bootstrap actually loaded;
- no stale-rule contamination.

---

# 32. Non-goals for V1.0

Do not build yet:

- custom website backend;
- MCP server;
- login/account system;
- database;
- cloud renderer;
- Japanese/Korean localization;
- Chinese poster copy;
- Level 3 advanced controls;
- prefer/force syntax;
- preset marketplace;
- user profiles;
- saved configurations.

These may be revisited only after the V1.0 no-install flow works reliably.

---

# 33. Frozen V1.0 decision

The Web/Mobile user experience is:

> **Link → Load → All Auto or 7 simple controls → Upload photo → Render if possible.**

Language policy:

> **Chinese user → Chinese guide. English user → English guide. Poster copy → English only.**

Control policy:

> **Level 1 delegates everything. Level 2 exposes only meaningful art-direction choices.**

Interface policy:

> **English machine schema, localized human explanation.**

Auto policy:

> **Auto means “decide for me,” not “recommend something and ask me again.”**

Product principle:

> **The user should not need to understand the Skill in order to benefit from the Skill.**
