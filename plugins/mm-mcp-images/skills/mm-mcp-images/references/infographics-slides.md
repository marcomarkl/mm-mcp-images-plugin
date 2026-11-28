# Infographics, diagrams and slides

Basis: OpenAI image prompting guide, "Explain a process visually", "Create scientific and educational visuals", "Build slides, diagrams, and charts" (read 2026-11-28).

- Landscape sizes such as `1536x1024` or `1536x864` (16:9), `quality: high`, sunburst.
- Give the exact title, labels and numbers in the prompt, in reading order, and describe the layout: "three steps from left to right with arrows", "legend at the bottom".
- Keep it short: few labels, short words. Dense text is the most error-prone part.
- Numbers in charts are drawn, not computed: check every value and label against the user's data. For precise charts recommend a real charting tool and offer the image as an illustration.
- Leave `complexity` at the default for layouts; if the layout is right but text is hard to read, try a higher quality at the same complexity.
