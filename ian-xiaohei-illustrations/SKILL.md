---
name: ian-xiaohei-illustrations
description: Generate Ian-style article illustrations. Use when the user asks to create "quirky", "Xiaohei", "hand-drawn" "article illustrations", "inline images", "illustration suggestions", "shot lists", or "remove title / edit image" tasks for articles, posts, blogs, Notion docs, workflow documentation, methodologies, processes, structures, states, metaphors, or opinions. Defaults to the Xiaohei IP, pure-white hand-drawn style, sparse red/orange/blue annotations, and a clean, restrained, but wildly imaginative visual language.
---

# Ian Xiaohei Quirky Article Illustrations

## Core Positioning

Design and generate 16:9 horizontal inline illustrations for articles. The goal is not commercial illustration, PPT infographics, or cute cartoons — it is to turn a key judgment, process, structure, state, or metaphor from the article into a clean, quirky, creative, readable-but-not-instructional hand-drawn explanatory image.

The default visual IP is "Xiaohei": a solid-black creature with white dot eyes, thin legs, and a blank expression, earnestly doing something absurd yet coherent. Xiaohei must participate in the core action of the scene — never just stand at the side as decoration.

## Two Paths: Standard and Easy Mode

- **Standard path** (capable models): follow the workflow below and invent an original metaphor per image using `references/composition-patterns.md`.
- **Easy Mode** (small/fast models, or whenever unsure): open `references/easy-mode.md` and follow it mechanically. It replaces metaphor invention with lookup tables and a fill-in-the-blank recipe card. If you cannot confidently invent a fresh, coherent metaphor, Easy Mode is the correct choice — a clean menu-picked image always beats a broken original one.

## Read These References First

Load them as the task requires — do not stuff everything into context at once:

- `references/easy-mode.md`: Zero-creativity path — lookup tables, metaphor menu, recipe card. Start here if you are a small model.
- `references/style-dna.md`: Style DNA, colors, text, and hard prohibitions.
- `references/xiaohei-ip.md`: Xiaohei's appearance, personality, action library, and prohibitions.
- `references/composition-patterns.md`: Structure types, original-metaphor method, and anti-copying rules.
- `references/prompt-template.md`: Per-image generation prompt template.
- `references/qa-checklist.md`: Post-generation checks and iteration rules.
- `references/troubleshooting.md`: Fixes for common image-model failures.
- `assets/examples/`: Low-frequency visual calibration only — not part of the default generation path. Never copy the compositions, objects, or labels of these examples.

## Workflow

### 1. Digest the Article

Read the user's article, link, Notion page, Markdown file, or screenshot content. Extract:

- What is the core argument
- Which paragraphs carry a cognitive turning point
- Which content benefits from a visual explanation
- Which parts should stay as text and need no image

Do not spread images evenly. Prioritize "cognitive anchors", for example: a core judgment, two breakpoints, an input-output loop, a fork/split, a before/after contrast, one-source-many-uses, a handoff path, common pitfalls, or a character state change.

### 2. Produce the Illustration Strategy First

If the user only asks to "analyze where images fit / think about what needs illustrating", output a shot list first. For each image, specify:

- Which paragraph it goes after
- The image's theme
- The core idea it expresses
- The structure type
- What Xiaohei is doing in the image
- Suggested elements
- Suggested short handwritten label words

Default to 4-8 images. Very short articles get 1-3; even long articles should rarely exceed 9. Enough is enough — do not turn the article into a picture book.

### 3. Generate One Image at a Time

If the user explicitly asks to "generate / output / make images", do not stop to wait for confirmation; use the built-in image generation tool and generate each image separately. Never combine multiple illustrations into one image.

Each image expresses exactly one core structure. The prompt must include:

- 16:9 horizontal article illustration
- Pure white background
- Black hand-drawn line art
- A few red/orange/blue handwritten English annotations
- Generous empty white space
- Xiaohei as the core action subject
- No PPT, no commercial illustration, no childish cuteness, no complex architecture diagrams, no title text in the top-left corner

Do not replicate past examples. The examples only convey style density and how Xiaohei participates. Never directly reuse existing compositions such as "conveyor-belt breakpoints / Xiaohei pulling the judgment lever / the source fish / the stamp toolbox / the pitfall path" — unless the user explicitly asks to replicate a specific image. Reinvent a strange-but-coherent metaphor from the current article every time.

### 4. Check and Iterate

After generation, run `references/qa-checklist.md`. Regenerate or locally edit first if any of these appear:

- Xiaohei is merely decorative
- The canvas is too crowded
- It looks like a flowchart/PPT
- Too much text or serious typos
- A title like "Common Pitfalls / Workflow / System Architecture" appears in the top-left corner
- The style is too cute, childish, or stiff
- The background is not clean pure white

### 5. Save and Deliver

If the user is working inside a workspace, copy the final images to:

```text
assets/<article-slug>-illustrations/
```

Name them in order:

```text
01-topic-name.png
02-topic-name.png
```

Keep the original generated files. Never overwrite existing assets unless the user explicitly asks for replacement.

## Output Style

Strategy output before generation should be short and precise. Delivery after generation should include:

- How many images were generated
- What each image is for
- Save paths
- Which images are the most reliable and which are optional

Do not write long essays about style theory; let the images speak for themselves.

## Language Note

The default annotation language is English (short handwritten labels render most reliably). If the source article is in another language and the user wants matching labels, keep every label to 1-4 words / 2-8 characters and reduce the label count — the shorter the text, the more stable the generation.
