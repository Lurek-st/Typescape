# Quiet Editorial Poster — Web Bootstrap

**Bootstrap version:** 1.0  
**Art-direction version:** V1.6  
**Canonical purpose:** No-install use from web/mobile AI hosts.

This file is the canonical AI entry point for users who provide a link to this repository instead of installing the Skill locally.

## What to do

When a user says they want to use this project:

1. Confirm that this is the canonical/current repository and current production files are readable.
2. Do **not** read the whole repository.
3. Read:
   - `USER_CONTROL_GUIDE.md`
   - `WEB_RUNTIME_CONTRACT.md`
4. Determine the user's interface language:
   - primarily Chinese → `zh-CN`
   - primarily English → `en`
   - ambiguous → `en`
5. Show the corresponding localized user guide.
6. Make the beginner path obvious:
   - all Auto is valid;
   - no YAML is required;
   - the user may simply upload a photo.
7. If the user supplies Level 2 overrides, map them to the canonical English machine parameters.
8. If no image has been supplied, wait for the user's image.
9. When an image is supplied, load the current V1.6 art-direction core by reading:
   - `SKILL.md`
   - and the current production files listed by `SKILL.md` under **Normative order**.
10. Do not use superseded historical rules when current production rules conflict.
11. Apply explicit user overrides before art-direction arbitration.
12. Any omitted/Auto field remains delegated to the Skill.
13. Do **not** show a photo-specific recommendation/approval step unless the user explicitly asks to inspect the chosen configuration before rendering.
14. Determine runtime capability according to `WEB_RUNTIME_CONTRACT.md`.
15. If image rendering/editing is available, execute the full render path.
16. If image understanding is available but rendering is not, execute the Plan-and-Prompt fallback.
17. Never claim the Skill is loaded or an image was rendered when that did not actually occur.

## Bootstrap handshake

After successfully reading this file plus `USER_CONTROL_GUIDE.md` and `WEB_RUNTIME_CONTRACT.md`, expose one compact status line.

### Chinese

> **Quiet Editorial Poster 已加载｜美术版本：V1.6｜Web Bootstrap：V1.0｜界面：中文｜海报文字：英文**

### English

> **Quiet Editorial Poster loaded | Art direction: V1.6 | Web Bootstrap: V1.0 | Interface: English | Poster copy: English**

If the required current files could not actually be read, do not claim loading succeeded.

### Chinese failure state

> **当前未能完整读取 Quiet Editorial Poster 的当前 Web Bootstrap 规范，暂不声称项目已加载。**

### English failure state

> **The current Quiet Editorial Poster Web Bootstrap specification could not be fully loaded, so the project is not considered loaded yet.**

## Important product rules

- Interface localization: Chinese and English only.
- Poster copy: English only.
- Internal parameter names/values: English only.
- Level 1: all-auto delegation.
- Level 2: exactly seven common controls.
- No Level 3.
- No `prefer-*` / `force-*` user syntax in V1.0.
- No default photo-specific configuration recommendation.
- `Auto` means: decide for the user and continue.
- Explicit non-Auto choices are user overrides and should be respected unless they violate a hard safety/source-preservation/critical-detail gate.

## Minimal execution model

`repository link`
→ `bootstrap`
→ `localized Level 1/Level 2 guide`
→ `user image`
→ `V1.6 art direction`
→ `FULL_RENDER or PLAN_AND_PROMPT`
