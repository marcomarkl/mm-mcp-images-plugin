# Transparent backgrounds and cutouts

Basis: OpenAI image prompting guide, "Create a transparent product cutout" (read 2026-11-28) and the connector's measurements.

- Ask for an isolated subject in the prompt and set `background: transparent` with `output_format: png` or `webp` (jpeg cannot be transparent). For PNG omit `output_compression`.
- A drawn checkerboard is not transparency. Check the result: `has_alpha: true` and a plausible `transparent_ratio` (share of see-through pixels).
- Cutout from a photo: `edit_image` with the photo, `background: transparent`, `quality: medium`; prompt: extract the product, centered, crisp edges, no halo, keep geometry and label, no backdrop or shadow.
- For later edits of a transparent asset, repeat "keep the transparent background".
- With a mask the model sometimes turns the whole background transparent. The connector therefore sets `background: opaque` with a mask unless you ask for transparency; if a result shows a large `transparent_ratio` you did not want, the result carries a `hint`.
