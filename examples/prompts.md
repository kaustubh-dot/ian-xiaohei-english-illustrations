# Prompt Examples

Copy these prompts directly into Codex, Claude Code, or any agent with the skill installed. (In Claude Code you can drop the `Use $ian-xiaohei-illustrations` prefix — the skill triggers automatically from the request.)

## Illustration planning only

```text
Use $ian-xiaohei-illustrations but do not generate images yet.
Analyze where this article deserves illustrations and output a shot list of about 5 images.
For each image specify:
- Which paragraph it goes after
- The image's theme
- The core idea
- The structure type
- What Xiaohei is doing in the image
- Suggested elements
- Suggested label words

<paste article>
```

## Inline illustrations for an article

```text
Use $ian-xiaohei-illustrations to generate 4 quirky Xiaohei inline illustrations for the article below.
Requirements: 16:9 horizontal, pure white background, black hand-drawn line art, a few red/orange/blue handwritten annotations.
Each image expresses one core structure. No PPT infographics, no cute cartoons.

<paste article>
```

## Illustration strategy for a long article

```text
Use $ian-xiaohei-illustrations to build an illustration strategy for this long article.
Do not spread images evenly — pick only cognitive anchors: core judgments, input-output loops, before/after contrasts, common pitfalls, handoff paths.
Default to 6-8 images. Output the shot list first; do not generate images.

<paste article>
```

## One image for a single idea

```text
Use $ian-xiaohei-illustrations to generate one 16:9 inline illustration for this idea:

Trust isn't shouted into existence — it's laid down one piece of evidence at a time.

The scene should be quirky but clean, and Xiaohei must perform the core action.
At most 5 labels, kept short.
```

## Workflow topic

```text
Use $ian-xiaohei-illustrations to generate one image for "turning one piece of raw material into three kinds of content: traffic, trust, and conversion".
Do not draw a formal flowchart, and do not replicate the old one-fish-many-uses example.
Invent a new low-tech metaphor and let Xiaohei perform the core action.
```

## Edit an image: remove a title

```text
Use $ian-xiaohei-illustrations to edit this image.
Remove the "Workflow" title and its underline from the top-left corner; keep everything else unchanged.
Do not add any new text or objects.
```

## Edit an image: fix a typo

```text
Use $ian-xiaohei-illustrations to edit this image.
The label "convertion" is misspelled — replace it with "conversion" in the same handwriting style, size, color, and position.
Keep everything else exactly the same.
```

## Edit an image: strengthen Xiaohei's involvement

```text
Use $ian-xiaohei-illustrations — this image is directionally right, but Xiaohei feels decorative.
Keep the core idea and regenerate: make Xiaohei the one actually driving the structure.
Make the scene a bit stranger, but still pure white, clean, and light on text.
```

## Generate a style sample set

```text
Use $ian-xiaohei-illustrations to produce 5 Xiaohei inline illustrations on different themes.
Cover: information overload, product validation, content compounding, one-person company, building trust.
Generate each image separately; do not combine them into one.
```

## Illustrate a blog post's key argument

```text
Use $ian-xiaohei-illustrations to generate one hero-adjacent inline illustration for my blog post.
The core argument: "Most productivity systems fail because capture is easy but retrieval is broken."
Structure type: before/after contrast. Xiaohei should be doing the retrieving (and failing) on one side.
```

## Illustrate technical documentation

```text
Use $ian-xiaohei-illustrations to generate 3 illustrations for this developer documentation page.
Focus on: the request lifecycle, the caching layer decision, and the common misconfiguration pitfall.
Keep labels technical but short (1-3 words). No architecture-diagram look — keep it a hand-drawn scene.

<paste docs>
```

## Illustrate a newsletter issue

```text
Use $ian-xiaohei-illustrations to generate 2 images for this newsletter issue.
One for the opening hook, one for the main framework in the middle.
Slightly more playful than usual, but still deadpan and clean.

<paste newsletter>
```

## A diagram for a README

```text
Use $ian-xiaohei-illustrations to generate one image explaining what my open-source tool does:
input on the left, my tool as a strange machine in the middle (with Xiaohei operating it), output on the right.
Suitable to embed at the top of a GitHub README. At most 4 labels.
```

## A visual for a tweet/thread

```text
Use $ian-xiaohei-illustrations to generate one image for this tweet:

"You don't need more tools. You need one boring pipeline you actually run every day."

One glance should carry the whole idea. Maximum 3 labels.
```

## Non-English article (keep labels in the article's language)

```text
Use $ian-xiaohei-illustrations to generate 3 inline illustrations for the article below.
Keep the handwritten labels in the article's language, but use at most 3-5 labels per image and keep each label to 2-8 characters — regenerate with fewer labels if typos appear.

<paste article>
```
