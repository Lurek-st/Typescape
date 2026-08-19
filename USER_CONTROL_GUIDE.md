# Quiet Editorial Poster — User Control Guide

**Version:** 1.0  
**Supported interface languages:** `zh-CN`, `en`  
**Poster copy language:** English only

This file defines the human-facing control surface.

The AI must display **only the language appropriate to the current user**, not both language sections at once.

The machine schema remains English regardless of interface language.

---

# Canonical machine schema

```yaml
orientation: auto | horizontal | rising
headline_role: auto | backdrop | display
scale: auto | large | monumental
depth: auto | interlocked | detached
polarity: auto | muted-light | muted-dark
headline: auto | "<custom English word or short phrase>"
copy_density: minimal | standard | rich
```

Internal fixed rule:

```yaml
poster_copy_language: en
```

Do not ask the ordinary user to edit YAML.

Natural-language choices must be mapped internally to this schema.

---

# Level 1 — All Auto / Delegation Mode

## zh-CN

**第一次使用，或者不知道怎么选？所有选项保持 Auto 即可，直接上传照片。Skill 会自己完成专业判断。**

用户可以直接说：

- “全部自动。”
- “按默认设置。”
- “我不想调参数，直接做。”

Level 1 defaults:

- 标题方向：**Auto — 推荐**
- 大标题角色：**Auto — 推荐**
- 标题大小：**Auto — 推荐**
- 主体与标题关系：**Auto — 推荐**
- 标题明暗：**Auto — 推荐**
- 大标题文字：**Auto — 推荐**
- 小文字数量：**Standard — 推荐**

`Auto` 的意思是：

> **你替我判断，然后直接继续。**

不要把 Auto 变成“AI 先推荐 → 用户再审批”的额外交互。

## en

**New here or not sure what to choose? Leave everything on Auto and upload your photo. The Skill will make the art-direction decisions for you.**

The user can simply say:

- “All auto.”
- “Use the defaults.”
- “I don't want to tune anything—just make it.”

Level 1 defaults:

- Headline orientation: **Auto — Recommended**
- Headline role: **Auto — Recommended**
- Headline scale: **Auto — Recommended**
- Subject/headline depth: **Auto — Recommended**
- Headline polarity: **Auto — Recommended**
- Headline text: **Auto — Recommended**
- Supporting-copy density: **Standard — Recommended**

`Auto` means:

> **Decide for me and continue.**

Do not turn Auto into an extra recommendation/approval loop.

---

# Level 2 — Guided Common Controls

Show these controls when the user wants to customize or asks what can be changed.

There are exactly seven Level 2 controls.

Do not expose Level 3 controls.

---

## 1. `orientation`

### zh-CN — 标题方向

**Auto — 推荐**  
让 Skill 根据照片结构、主体关系和版面决定 Horizontal 或 Rising。不确定就选这个。

**Horizontal**  
标题整体水平。通常更平稳、更像杂志 masthead，也更容易形成巨型横向文字场。

**Rising**  
字母本身保持竖直，但标题基线从左下向右上上升。适合希望增加斜向动势的画面。它不是“斜体”，也不是把整个单词硬旋转。

### en — Headline orientation

**Auto — Recommended**  
Let the Skill choose Horizontal or Rising from the image structure and composition.

**Horizontal**  
Keep the headline horizontal. Usually calmer and more masthead-like.

**Rising**  
Keep glyphs upright while the baseline rises toward the upper right. This is not italic type and not rigid whole-word rotation.

---

## 2. `headline_role`

### zh-CN — 大标题角色

**Auto — 推荐**  
让 Skill 判断这张图更适合 Backdrop 还是 Display。

**Backdrop**  
让巨型标题成为照片视觉结构的一部分。文字通常更大，可以超出画面，主体也可以自然压在标题前方。最接近项目原始参考图的核心风格。

**Display**  
更清晰、更独立的大型 editorial 标题。通常完整可读性更强，适合画面本身已经比较满的照片。

### en — Headline role

**Auto — Recommended**  
Let the Skill decide between Backdrop and Display.

**Backdrop**  
Make the giant headline part of the image architecture. It may extend beyond the frame and sit behind the foreground subject.

**Display**  
Use a clearer, more independent large editorial title with stronger readability.

---

## 3. `scale`

### zh-CN — 标题大小

**Auto — 推荐**  
让 Skill 根据照片和大标题角色决定。

**Large**  
很大，但仍然明显像一个标题。更克制、更保守。

**Monumental**  
真正的巨型 typography field。可以接近或超过画布宽度，可以裁切，也可以被前景主体遮挡。

### en — Headline scale

**Auto — Recommended**  
Let the Skill choose from the image and headline role.

**Large**  
A prominent but more conventional large editorial headline.

**Monumental**  
A giant typographic field that may approach or exceed the frame width, crop deliberately, or sit behind foreground subjects.

---

## 4. `depth`

### zh-CN — 主体与标题关系

**Auto — 推荐**  
让 Skill 决定主体和大标题是形成前后层次，还是保持分离。

**Interlocked**  
形成明确层次：背景 → 巨大文字 → 前景主体。主体可以遮住标题的一部分，更有杂志式空间感。

**Detached**  
标题和主体保持明确距离。版式更干净，也更适合主体细节复杂或不适合遮挡的照片。

### en — Subject/headline depth

**Auto — Recommended**  
Let the Skill decide whether the title and subject should interlock or remain separate.

**Interlocked**  
Create a clear depth order: background → giant type → foreground subject.

**Detached**  
Keep the headline and subject clearly separated for a cleaner layout.

---

## 5. `polarity`

### zh-CN — 标题明暗

**Auto — 推荐**  
让 Skill 根据标题所在区域自动决定。通常深背景配克制的浅标题，浅背景配克制的深标题。

**Muted Light**  
偏亮但克制，不使用纯白。

**Muted Dark**  
偏暗但克制，不使用纯黑。

### en — Headline polarity

**Auto — Recommended**  
Adapt to the actual headline field. Darker backgrounds usually call for muted light type; lighter backgrounds for muted dark type.

**Muted Light**  
Restrained light typography, not pure white.

**Muted Dark**  
Restrained dark typography, not pure black.

---

## 6. `headline`

### zh-CN — 大标题文字

**Auto — 推荐**  
让 Skill 根据照片生成一个简短、适合视觉构图的英文标题。

**Custom**  
用户自己指定英文标题，例如 `SUMMER`、`VELVET`、`GARDEN`。

当前版本的海报文字只支持英文。

如果用户提供中文或其他非英文标题：
1. 不要偷偷直接渲染；
2. 告知当前海报文案为 English-only；
3. 让用户提供英文标题，或者改用 Auto。

### en — Headline text

**Auto — Recommended**  
Let the Skill create a short English headline grounded in the photograph.

**Custom**  
Provide your own English headline, such as `SUMMER`, `VELVET`, or `GARDEN`.

Poster copy is English-only in this version.

---

## 7. `copy_density`

### zh-CN — 小文字数量

**Standard — 推荐**  
默认 editorial 信息密度，保持完整但克制。

**Minimal**  
更干净、更留白。减少 descriptor、keywords 或 archive metadata；强制的一句英文手写短句仍然保留。

**Rich**  
增加一些 editorial metadata，但仍然不能变成信息海报或文字墙。

### en — Supporting-copy density

**Standard — Recommended**  
The default editorial text density: complete but restrained.

**Minimal**  
Cleaner and quieter. Reduce descriptors, keywords, or archive metadata; the mandatory handwritten English phrase remains.

**Rich**  
Add more editorial metadata, while staying restrained and avoiding an information-poster look.

---

# Natural-language mapping

Users do not need to know parameter names.

## zh-CN examples

“全部自动。”
→ all defaults.

“标题用 Rising，其他自动。”
→ `orientation: rising`; everything else default.

“大标题做 Backdrop + Monumental，其他都自动。”
→ `headline_role: backdrop`, `scale: monumental`.

“主体压住标题。”
→ `depth: interlocked`.

“标题用暗一点的。”
→ `polarity: muted-dark`.

“标题就写 VELVET。”
→ `headline: "VELVET"`.

“小字少一点。”
→ `copy_density: minimal`.

## en examples

“All auto.”
→ all defaults.

“Use Rising; keep everything else automatic.”
→ `orientation: rising`.

“Backdrop + Monumental, everything else auto.”
→ `headline_role: backdrop`, `scale: monumental`.

“Put the subject in front of the headline.”
→ `depth: interlocked`.

“Use a darker title.”
→ `polarity: muted-dark`.

“Use VELVET as the title.”
→ `headline: "VELVET"`.

“Keep the small copy minimal.”
→ `copy_density: minimal`.

---

# Explicit-choice rule

There is no `prefer-*` or `force-*` syntax in V1.0.

- `auto` = delegated decision.
- explicit non-Auto choice = user override.

Respect explicit choices unless they would violate a non-negotiable hard gate such as source preservation or critical-detail protection.

---

# Do not show ordinary users

Do not expose these as user controls:

- baseline angle;
- rise ratio;
- headline width/cap-height ratios;
- local contrast thresholds;
- subject-clearance distances;
- `wdth` / `opsz`;
- candidate-scoring weights;
- role-arbitration scores;
- ornament count;
- quality-gate thresholds.

These remain internal to the Skill.

---

# No photo-specific recommendation loop

Do not do this by default:

photo → AI proposes settings → user approves → render.

Instead:

Auto → internal decision → continue.

Only show the instantiated configuration before rendering if the user explicitly asks to inspect it.
