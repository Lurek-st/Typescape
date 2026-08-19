# Quiet Editorial Poster — V1.6

Quiet Editorial Poster turns a source lifestyle / food / drink / still-life photograph into a restrained editorial-art poster.

The V1.6 visual core treats giant typography as a possible **typographic landscape inside the photograph**: monumental, restrained, adaptive in polarity, and able to sit behind the foreground subject.

---

# Two ways to use it

## 1. Web / Mobile — no installation

Best for users who simply want to use ChatGPT or another image-capable AI from a browser or phone.

### 中文快速开始

1. 把这个 GitHub 项目链接发给 AI。
2. 对 AI 说：

> **读取这个项目的 `WEB_BOOTSTRAP.md`，我想使用 Quiet Editorial Poster。**

3. AI 会自动使用中文说明。
4. 第一次用、或者不知道怎么选：**全部 Auto 即可。**
5. 上传照片。
6. 如果当前 AI 能生图/改图，就直接生成；如果不能，它会输出完整设计方案和最终生图 Prompt。

海报本身的文字当前只生成 **英文**。

### English quick start

1. Send this GitHub repository link to your AI.
2. Say:

> **Read this project's `WEB_BOOTSTRAP.md`. I want to use Quiet Editorial Poster.**

3. The AI will respond in English.
4. If you're new or unsure, **leave everything on Auto**.
5. Upload your photo.
6. If the current AI can render/edit images, it should generate the poster. Otherwise it should return the resolved design plan and final render prompt.

Poster copy is currently **English only**.

### Web/Mobile control levels

- **Level 1:** all Auto — zero-configuration delegation.
- **Level 2:** seven common controls with recommended defaults.

See:
- `WEB_BOOTSTRAP.md`
- `USER_CONTROL_GUIDE.md`
- `WEB_RUNTIME_CONTRACT.md`

No Level 3 / advanced panel is exposed in Web Bootstrap V1.0.

---

## 2. Installed Agent Skill

For Codex, Claude Code, Qwen/Qoder, TRAE, WorkBuddy, or another Agent-Skills-compatible environment:

- clone/install this repository as a Skill;
- invoke `quiet-editorial-poster`;
- upload/provide the source photo;
- optionally provide the same seven common user controls;
- otherwise let the Skill run on Auto.

The visual core remains in `SKILL.md` and the production references it lists under **Normative order**.

---

# Level 2 controls

Internal machine vocabulary is always English:

```yaml
orientation: auto | horizontal | rising
headline_role: auto | backdrop | display
scale: auto | large | monumental
depth: auto | interlocked | detached
polarity: auto | muted-light | muted-dark
headline: auto | "<custom English text>"
copy_density: minimal | standard | rich
```

Ordinary users do **not** need to write YAML. Natural language is enough.

Examples:

### 中文
> 标题用 Rising，大标题做 Backdrop + Monumental，其他全部自动。

### English
> Use Rising with a Backdrop + Monumental headline. Keep everything else automatic.

---

# V1.6 art-direction core

V1.6 separates five headline axes:

- ROLE
- DEPTH
- ORIENTATION
- SCALE
- POLARITY

Key behavior:

- BACKDROP / DISPLAY are both valid;
- HORIZONTAL / RISING are both first-class;
- no fixed Rising prior;
- BACKDROP may be monumental and sit behind foreground subjects;
- DISPLAY retains stronger glyph-level readability;
- dark fields usually receive muted-light type;
- light fields usually receive muted-dark type;
- poster copy remains English;
- source photograph remains the source of truth.

---

# Web Bootstrap V1.0 rules

- interface language: Chinese or English;
- internal parameters: English;
- poster copy: English only;
- Level 1 + Level 2 only;
- all Auto is the beginner default;
- recommended defaults are clearly marked;
- no photo-specific recommendation/approval loop by default;
- explicit non-Auto user choices are respected;
- capability is checked before claiming image rendering;
- no-install mode does not require MCP, shell commands, credentials, or local setup.

Normative Web/Mobile product contract:
- `WEB_BOOTSTRAP_AND_USER_CONTROL_SPECIFICATION.md`

---

# Status

**Art direction:** V1.6 — implementation frozen, Reality Gate ongoing.  
**Web/Mobile bootstrap:** V1.0 — integrated, awaiting no-install Reality Gate.
