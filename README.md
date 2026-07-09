# Ian Xiaohei Illustrations

> Turn the judgments, processes, states, and metaphors in your articles into clean, hand-drawn, quirky inline illustrations on pure white paper.
>
> 16:9 horizontal | Xiaohei IP | Pure white hand-drawn | Sparse red/orange/blue annotations | AI Agent Skill

---

## What This Repository Is

Ian Xiaohei Illustrations is an AI agent skill that guides AI agents in generating inline illustrations for articles, posts, blogs, Notion docs, and methodology content.

It is not a generic illustration prompt, and it is not a PPT infographic template. Its core goal: first understand the cognitive anchors in an article, then turn one of its judgments, processes, structures, states, or metaphors into a memorable 16:9 hand-drawn explanatory image.

The default visual IP is "Xiaohei" (from Chinese 小黑, "Little Black"): a small solid-black character with white dot eyes, thin legs, and a blank expression. Xiaohei is not a mascot, not a sticker, and not a decoration standing in the corner — Xiaohei is an absurd worker earnestly participating in the operation of a system.

In one sentence: **make the AI not just "add an image", but draw one key cognitive move from the article.**

The skill works out of the box in Claude Code, Codex, and Antigravity, with a portable prompt for ChatGPT, Claude.ai, and Gemini.

---

## Who It's For

Especially good for:

- People who write articles and need inline images and article illustrations
- People making knowledge content, methodology content, or AI workflow content
- People who want to draw abstract judgments as concrete metaphors
- People who want an illustration style lighter, stranger, and more personally recognizable than PPT infographics
- People producing content with AI agents who want a stable, reusable visual language

Not for:

- People who want commercial illustration, brand key visuals, or polished flat illustration
- People who want traditional PPT infographics, complex architecture diagrams, or flowcharts
- People who want children's cartoons, cute IPs, or sticker-pack styles
- People who want to cram long body text, lengthy explanations, or full course pages into one image
- People who need strictly editable vector source files

---

## What It Produces

Default output:

- 16:9 horizontal inline illustrations
- A shot list of 4-8 images per article
- For each image: theme, core idea, structure type, Xiaohei's action, and suggested annotation words
- Final PNG images, saved to `assets/<article-slug>-illustrations/` in the workspace

Not produced by default:

- PPTX / PDF / Keynote
- SVG / HTML / Canvas editable graphics
- Commercial posters or cover key visuals
- Text-heavy infographics

---

## Visual Style

This skill defaults to Ian's "Xiaohei quirky inline illustration" style:

- Pure white background — no paper texture, beige, shadows, or gradients
- Black hand-drawn line art, thin lines, slight wobble
- Generous whitespace; the main subject occupies only ~40%-60% of the canvas
- A few red, orange, and blue handwritten annotations
- One image expresses exactly one core action, structure, state, or metaphor
- Xiaohei must participate in the core action, never just decorate
- Quirky, creative, and clean — but never childish or cutesy

---

## Example Results

### Two Breakpoints

![Two Breakpoints](examples/images/01-two-breakpoints.png)

### Sort by Purpose

![Sort by Purpose](examples/images/02-sort-by-purpose.png)

### One Fish, Many Uses

![One Fish, Many Uses](examples/images/03-one-fish-many-uses.png)

### Handoff Path

![Handoff Path](examples/images/04-handoff-path.png)

### Information Well

![Information Well](examples/images/05-information-well.png)

### Idea Press

![Idea Press](examples/images/06-idea-press.png)

### Content Fermentation

![Content Fermentation](examples/images/07-content-fermentation.png)

### Trust Bridge

![Trust Bridge](examples/images/08-trust-bridge.png)

These images are style calibration samples, not composition templates. (They were generated for Chinese articles, so their annotations are in Chinese — the skill now defaults to English labels.) When using the skill, reinvent metaphors from your current article; do not copy the objects and compositions of old examples.

---

## Installation

Clone the repository:

```bash
git clone https://github.com/helloianneo/ian-xiaohei-illustrations.git
cd ian-xiaohei-illustrations
```

The skill folder that gets installed is `ian-xiaohei-illustrations/`. The root README, LICENSE, NOTICE, and examples are GitHub documentation.

### Codex (OpenAI Codex CLI)

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R ./ian-xiaohei-illustrations "${CODEX_HOME:-$HOME/.codex}/skills/"
```

Then use it in Codex:

```text
Use $ian-xiaohei-illustrations to design and generate 5 quirky Xiaohei inline illustrations for this article.
```

### Claude Code

```bash
mkdir -p ~/.claude/skills
cp -R ./ian-xiaohei-illustrations ~/.claude/skills/
```

Claude Code auto-discovers the skill from its `SKILL.md` description. Just ask:

```text
Generate quirky Xiaohei article illustrations for this article: <paste article>
```

For a single project, copy it into `.claude/skills/` inside the project instead.

### Antigravity (Google)

```bash
mkdir -p ~/.antigravity/skills
cp -R ./ian-xiaohei-illustrations ~/.antigravity/skills/
```

Antigravity uses the same `SKILL.md` convention and will pick the skill up automatically. (You can also install it per-workspace under `.antigravity/skills/`.)

### Gemini CLI

Add the skill as context by copying the folder into your project and referencing it in `GEMINI.md`:

```bash
cp -R ./ian-xiaohei-illustrations ./skills/ian-xiaohei-illustrations
echo "When asked for article illustrations, follow ./skills/ian-xiaohei-illustrations/SKILL.md" >> GEMINI.md
```

### ChatGPT, Claude.ai, Gemini (chat apps)

These apps don't load file-based skills. Use the condensed single-message version instead: copy the prompt from [PORTABLE_PROMPT.md](PORTABLE_PROMPT.md) into your custom instructions, a custom GPT, a Claude Project, or a Gemini Gem, then paste your article.

---

## How to Use

### Illustration planning only

```text
Use $ian-xiaohei-illustrations but do not generate images yet.
Analyze where this article deserves illustrations and output a shot list of about 5 images.
For each image specify: which paragraph it follows, theme, core idea, structure type, what Xiaohei is doing, and suggested label words.

<paste article>
```

### Generate inline illustrations directly

```text
Use $ian-xiaohei-illustrations to generate 4 quirky Xiaohei inline illustrations for the article below.
Requirements: 16:9 horizontal, pure white background, black hand-drawn line art, a few red/orange/blue handwritten annotations.

<paste article>
```

### Generate one image for a single concept

```text
Use $ian-xiaohei-illustrations to generate one inline illustration for: "Trust isn't shouted into existence — it's laid down one piece of evidence at a time."
The scene should be quirky but clean, and Xiaohei must perform the core action.
```

### Remove a title or wrong text from an image

```text
Use $ian-xiaohei-illustrations to edit this image: remove the "Workflow" title in the top-left corner and keep everything else unchanged.
```

More examples in [examples/prompts.md](examples/prompts.md).

---

## Workflow

The skill's process:

1. Read the article, Markdown, Notion content, screenshots, or the topic the user gives
2. Extract core arguments, cognitive turning points, process structures, and paragraphs suited to visualization
3. Output a shot list first: each image gets exactly one cognitive anchor
4. Choose a structure type for each image: Workflow, System Slice, Before/After Contrast, Character States, Conceptual Metaphor, Method Layers, Map Route, or Mini Comic Panels
5. Reinvent a low-tech, quirky-but-coherent physical metaphor
6. Give Xiaohei the core action
7. Call the image model separately for each image
8. Check against the QA checklist: white background, whitespace, Xiaohei's action, label quality, non-PPT feel, no old-example replication
9. Save final PNGs and report their purpose and paths

---

## Directory Structure

```text
.
├── README.md
├── LICENSE
├── NOTICE.md
├── PORTABLE_PROMPT.md
├── examples/
│   ├── images/
│   │   ├── 01-two-breakpoints.png
│   │   ├── 02-sort-by-purpose.png
│   │   └── ...
│   └── prompts.md
└── ian-xiaohei-illustrations/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    ├── assets/
    │   └── examples/
    └── references/
        ├── easy-mode.md
        ├── style-dna.md
        ├── xiaohei-ip.md
        ├── composition-patterns.md
        ├── prompt-template.md
        ├── qa-checklist.md
        └── troubleshooting.md
```

The part that actually needs installing into your agent is the subdirectory:

```text
ian-xiaohei-illustrations/
```

---

## Things to Know

- **Works with small/cheap models too.** The skill ships an [Easy Mode](ian-xiaohei-illustrations/references/easy-mode.md) — a zero-creativity path built from lookup tables, a pre-approved metaphor menu, and a fill-in-the-blank recipe card. A small model following it mechanically produces on-style illustrations without having to invent anything.
- Shorter text in images is more stable. Keep labels to 1-4 words.
- Each image expresses one core structure — don't turn the article into a manual.
- Xiaohei must perform the core action; if the image works fully without Xiaohei, Xiaohei is too decorative.
- Example images are only for calibrating line density, whitespace, color restraint, and how Xiaohei participates — never replicate their compositions.
- AI image models can produce typos, hallucinated labels, style drift, or unwanted titles — always review after generating. See [troubleshooting.md](ian-xiaohei-illustrations/references/troubleshooting.md) for fixes.
- If typos persist, cut the number of labels and regenerate.

---

## Related Projects

- [Ian Handdrawn PPT](https://github.com/helloianneo/ian-handdrawn-ppt) — Hand-drawn technical PPT-style page image generation skill
- [Awesome Claude Code Skills](https://github.com/helloianneo/awesome-claude-code-skills) — Curated collection of Claude Code Skills / Agents / Plugins
- [Obsidian + Claude AI Second Brain](https://github.com/helloianneo/obsidian-ai-second-brain) — Guide to building a personal knowledge base with Obsidian + Claude AI

---

## About the Author

**Ian** — Product designer / one-person-company practitioner / AI builder

Building a one-person company with an AI team. This Xiaohei illustration skill is one small tool in Ian's AI-powered personal production system.

- GitHub: [helloianneo](https://github.com/helloianneo)
- X/Twitter: [@ianneo_ai](https://x.com/ianneo_ai)
- Website: [www.ianneo.xyz](https://www.ianneo.xyz)
- Email: hello.neoc@gmail.com
---

## Credits

This repository is an English fork of the original **[ian-xiaohei-illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations)** by [Ian (helloianneo)](https://github.com/helloianneo). All credit for the concept, visual style, Xiaohei character IP, skill architecture, and example illustrations goes to Ian.

---

## Changes in This Fork

- Translated all skill files, references, prompts, and documentation from Chinese to English
- Added an Easy Mode recipe card (metaphor menu + fill-in-the-blank template) to [`PORTABLE_PROMPT.md`](PORTABLE_PROMPT.md) so cheap models in chat apps can produce on-style illustrations without inventing metaphors

---

## License

MIT License. See [LICENSE](LICENSE). Attribution requirements in [NOTICE.md](NOTICE.md).
