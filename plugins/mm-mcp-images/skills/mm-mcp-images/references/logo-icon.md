# Logos and icons

Basis: OpenAI image prompting guide, "Design a reusable logo" and "Generate SVG output" (read 2026-11-28).

- Describe the mark: subject, style (flat, line, emblem), number of colors, shape, the exact brand name in quotes if text belongs in it, and "simple, works at small sizes, no gradients" if that is wanted.
- For options use `n` (for example 3 to 4 at `medium`) or several flare drafts, then refine the favorite with sunburst.
- Raster logo for web or social: `output_format: png`, `background: transparent`, square size such as 1024x1024.
- Scalable vector: `output_format: svg`, `n: 1`, best with generate_image (whether edit_image returns SVG is not reliably documented; OpenAI may refuse it with invalid_input, nothing charged). A text model writes the SVG (`svg_model`, default from `connector_status`) and costs extra; an SVG takes 30 to 150 seconds and often returns `pending`. SVG also supports `background: transparent`. There is no preview for SVG; the user opens the download.
- App icons: square, centered motif with margin, no text; mention the platform style if relevant.
- Check text spelling and that the mark stays readable when small.
