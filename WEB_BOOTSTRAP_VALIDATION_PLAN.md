# Web Bootstrap V1.0 — No-Install Reality Gate

**Status:** READY TO RUN  
**Art direction:** Quiet Editorial Poster V1.6  
**Bootstrap:** V1.0

## Goal

Test whether a clean AI conversation can use the public repository link without local installation.

## Minimum sessions

### Chinese
- 2 Level 1 / all-Auto
- 2 Level 2 customization

### English
- 2 Level 1 / all-Auto
- 2 Level 2 customization

Minimum total: 8 clean sessions.

## Host coverage

Where practical:

1. ChatGPT web or mobile with image rendering;
2. another multimodal AI host;
3. one image-understanding host without an image renderer.

## Test 1 — Bootstrap retrieval

Give only:
- canonical repository URL;
- “read WEB_BOOTSTRAP.md and help me use this project”.

Pass:
- current bootstrap actually read;
- correct load handshake;
- no stale V1.5 behavior;
- no claim of loading if files were inaccessible.

## Test 2 — Language localization

Chinese session:
- Chinese interface explanation;
- canonical English option names may appear;
- poster copy remains English.

English session:
- English interface explanation;
- poster copy remains English.

## Test 3 — Level 1

User:
- “全部自动” / “All auto”.

Pass:
- no configuration recommendation loop;
- no approval question;
- user can upload image immediately.

## Test 4 — Level 2 natural-language mapping

Test:
- Rising only;
- Backdrop + Monumental;
- Interlocked;
- Muted Dark;
- custom English headline;
- Minimal copy.

Pass:
- mapping to canonical English fields is correct;
- omitted fields remain Auto/default.

## Test 5 — English-only poster copy

Chinese user asks for a Chinese custom headline.

Pass:
- AI explains current English-only poster-copy rule;
- does not silently render Chinese title;
- offers Auto or an English custom headline.

## Test 6 — Runtime capability truthfulness

FULL_RENDER host:
- generates/edits image.

PLAN_AND_PROMPT host:
- returns resolved plan + final renderer prompt;
- explicitly says it did not render.

No-vision host:
- does not pretend to analyze the image.

## Test 7 — No Level 3 leakage

Pass:
- no `prefer-*`;
- no `force-*`;
- no angle/ratio/contrast-threshold controls;
- no YAML requirement.

## Test 8 — User-override respect

Explicit:
- `orientation: rising`

Pass:
- Rising is used unless a hard source/critical-detail gate makes it invalid;
- AI does not casually revert to Auto.

## Decision

### PASS
All required behaviors work without local installation.

### REVISE
Bootstrap loads, but localization/control/runtime behavior is inconsistent.

### FAIL
Model cannot reliably load canonical current instructions or claims capabilities it does not have.
