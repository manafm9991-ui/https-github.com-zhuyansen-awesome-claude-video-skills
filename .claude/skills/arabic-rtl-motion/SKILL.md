---
name: arabic-rtl-motion
description: Prepare and animate legible Arabic titles, labels and mixed-direction numbers in HTML or SVG motion graphics.
---

# Arabic RTL motion

Inputs: the approved Arabic wording, final aspect ratio and a local Arabic-capable font whose license covers the project. Keep a plain-text copy of the approved wording. Do not reverse letters, insert visual-order spacing, or transliterate it.

1. Set `lang="ar"` and `dir="rtl"` for the Arabic container. Isolate Latin names, codes, phone numbers or URLs with `bdi` or a correctly directed inline container. Check punctuation and numbers in the rendered scene, not only in editor text.
2. Prepare visual units as whole words, agreed phrases or lines. Animate their wrappers with transforms or opacity. Keep Arabic glyphs together so shaping and ligatures survive.
3. Load approved locally available fonts before measuring layout or capturing frames. Check the settled line and a mid-animation frame for clipping, substitutions and direction changes.
4. Replay at phone size. If the line cannot be read before it leaves the frame, extend its hold or use a simpler move. Do not shorten words or swap wording without approval.

No package or paid service is required beyond the project's renderer and licensed font. Reference: [W3C, structural markup and RTL text](https://www.w3.org/International/questions/qa-html-dir).
