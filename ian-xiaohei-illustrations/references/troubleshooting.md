# Troubleshooting

Common image-model failures and the fastest fixes. Use this alongside `qa-checklist.md`: the checklist tells you *what* failed, this file tells you *how* to fix it.

## Text Problems

### Misspelled or garbled labels

- Cause: too many labels, long labels, or uncommon words.
- Fix, in order:
  1. Local edit: use the "fix a misspelled label" prompt in `prompt-template.md`.
  2. Shorten the label (1-2 common words) and regenerate.
  3. Cut the label entirely — a good structure reads without it.
- Prevention: list every label explicitly in the prompt and add "Spell every label exactly as written above, with no extra words."

### Hallucinated extra text

- Symptom: labels, captions, or watermark-like text you never asked for.
- Fix: regenerate and add "Do not add any text other than the labels listed above."
- If only one stray label appears, local-edit it out (same technique as removing a title).

### Unwanted top-left title

- Symptom: "Workflow", "Common Pitfalls", or the theme name written like a slide header.
- Fix: use the "remove a top-left title" edit prompt.
- Prevention: keep the constraint "Do not write a title in the top-left corner. Do not write the structure type on the image."

## Style Drift

### Looks like a PPT / infographic

- Symptoms: tidy grid, boxes with rounded corners, uniform arrows, a header row.
- Fix: regenerate; strip the composition down to one hand-drawn scene, remove borders and grids, cut arrows to one main orange flow.
- Strengthen the prompt: "hand-drawn on blank paper, casual sketch, not a slide, no layout grid, no boxes with headers".

### Too cute / mascot-ified

- Symptoms: big sparkly eyes, blush marks, rounded commercial character design, smiling.
- Fix: regenerate; emphasize "deadpan, blank white dot eyes, serious, slightly bizarre, not cute, not a mascot, no smile, no blush".

### Background not pure white

- Symptoms: beige tint, paper texture, vignette, soft shadows.
- Fix: regenerate; put "pure white background, #FFFFFF, no texture, no shadow, no vignette" early in the prompt.

### Vector / too polished

- Symptoms: perfectly smooth lines, uniform stroke width, flat-design fills.
- Fix: emphasize "slightly wobbly thin pen lines, uneven hand-drawn outline, no vector smoothness, no fill colors".

## Composition Problems

### Xiaohei is only decoration

- Test: remove Xiaohei mentally — does the metaphor still work? If yes, it fails.
- Fix: rewrite the Composition line so Xiaohei physically performs the verb of the core idea (pull, press, sort, guard, weigh...), then regenerate.

### Canvas too crowded

- Fix: use the "declutter" prompt in `prompt-template.md`. Keep one object, one action, one flow, at most 4 labels.

### Multiple ideas crammed into one image

- Fix: split into two images. Each image gets exactly one structure type and one core idea.

### Wrong aspect ratio

- Fix: state "16:9 horizontal" both at the start of the prompt and in the constraints. If the tool supports an explicit size parameter, set it there too (e.g. 1600x900 / landscape).

### Too similar to an old example

- Fix: keep the core idea, but swap the main object and Xiaohei's action using the object/action pools in `composition-patterns.md`.

## Process Problems

### Model refuses or returns empty results

- Try rephrasing "absurd creature" as "small quirky black character"; some safety filters react to unusual phrasing.
- Regenerate once before changing anything — transient failures are common.

### Results vary wildly between images in one set

- Keep the Visual DNA and character paragraphs word-for-word identical across all prompts in the set; only vary Theme, Core idea, Composition, elements, and labels.

### Edits destroy the rest of the image

- Make edit instructions maximally narrow: name exactly what changes, then list everything that must be preserved (characters, labels, paths, line style, composition, aspect ratio).
- If two local edits in a row fail, regenerate from the original prompt instead of stacking edits.
