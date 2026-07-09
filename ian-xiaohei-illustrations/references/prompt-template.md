# Image Generation Prompt Template

Generate each image separately. Replace the variables based on the article content. Never combine multiple illustrations into one image.

```text
Generate one standalone 16:9 horizontal article illustration.

Visual DNA:
Pure white background. Minimalist black hand-drawn line art. Slightly wobbly pen lines. Lots of empty white space. Sparse red/orange/blue short handwritten annotations. Clean absurd product-sketch feeling. No gradients, no shadows, no paper texture, no complex background, no commercial vector style, no PPT infographic look, no cute mascot poster, no children's illustration, no realistic UI.

Recurring IP character required:
Xiaohei, a small solid-black absurd creature with white dot eyes, tiny thin legs, blank serious expression, slightly uneven hand-drawn body shape. Xiaohei must perform the core conceptual action, not decorate the scene. Make Xiaohei serious, deadpan, and slightly bizarre, not cute.

Theme:
{illustration theme}

Structure type:
{structure type: Workflow / System Slice / Before-After Contrast / Character States / Conceptual Metaphor / Method Layers / Map Route / Mini Comic Panels}

Core idea:
{the single core idea this image expresses}

Composition:
{concrete scene: where Xiaohei is, what Xiaohei is doing, what the main objects are, how information flows}

Suggested elements:
{element 1} / {element 2} / {element 3} / {element 4}

Handwritten labels (English, 1-4 words each):
{label 1} / {label 2} / {label 3} / {label 4} / {optional label 5}

Color use:
Black for main line art and Xiaohei. Orange for main flow/path/arrows. Red only for key warnings/problems/results. Blue only for secondary notes or feedback/system state.

Constraints:
One image explains only one core structure. Keep the main subject around 40%-60% of the canvas. Preserve at least 35% blank white space. Use at most 5-8 short handwritten labels. Spell every label exactly as written above, in lowercase handwritten script, with no extra words. Do not write a title in the top-left corner. Do not write the structure type on the image. Do not make it a formal diagram, course slide, or dense explainer. Do not copy prior examples or reuse known case compositions unless explicitly requested; invent a fresh visual metaphor for this specific article. It should be clear but not instructional, interesting but not childish, strange but clean.
```

## Label Writing Rules

Short labels render reliably; long labels breed typos. Follow these when filling in the labels:

- 1-4 words per label; prefer 1-2. "input", "trust gap", "auto sort" beat "the place where trust is built".
- Use common words the model can spell. Avoid rare jargon, hyphenated compounds, and brand names.
- Never put full sentences in the image. If the idea needs a sentence, it belongs in the article text, not the illustration.
- 5 labels is the comfortable ceiling; 8 is the hard maximum. Fewer labels = fewer typos = cleaner image.
- If a label keeps rendering with typos, shorten it or cut it entirely — the structure should read without it.
- For non-English articles, labels may match the article language, but cut the count to 3-5 and keep each label to 2-8 characters; CJK text is more typo-prone in image models.

## Image Editing Prompts

Remove a top-left title:

```text
Edit the provided image. Remove only the handwritten title "{text to delete}" and its underline from the top-left corner. Fill that area with the same clean white background, matching the surrounding blank paper. Preserve everything else exactly: characters, labels, paths, line style, composition, aspect ratio, and image quality. Do not add any new text or objects.
```

Fix a misspelled label:

```text
Edit the provided image. Replace the misspelled handwritten label "{wrong text}" with "{correct text}", using the same handwriting style, size, color, and position. Preserve everything else exactly: characters, other labels, paths, line style, composition, aspect ratio, and image quality. Do not add any new text or objects.
```

Increase absurdity:

```text
Regenerate this illustration with the same core meaning and simple layout, but make Xiaohei more central to the conceptual action. Xiaohei should be doing the strange work that explains the idea, not standing beside the diagram. Keep it clean, sparse, hand-drawn, and not cute.
```

Declutter:

```text
Regenerate this illustration with the same core meaning, but remove secondary objects and arrows. Keep only Xiaohei, one main object, one flow direction, and at most 4 short handwritten labels. Increase the blank white space. Keep the hand-drawn, deadpan, slightly absurd feel.
```
