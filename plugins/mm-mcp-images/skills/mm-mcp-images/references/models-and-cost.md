# Choosing model, quality and complexity

Basis: OpenAI image prompting guide (read 2026-11-28) and the connector's own measurements. `connector_status` lists the models available to the user's key and what each accepts.

## Models

| Model | Use it for |
|---|---|
| `gpt-image-2.6-sunburst` (default) | final images, dense or small text, exact layout, faithful edits, consistent characters |
| `gpt-image-2.6-flare` | drafts, quick variations, many tries; same price, 2 to 5 times faster |
| `gpt-image-2.5-sunburst`, `gpt-image-2.5-flare` | only when the user asks for 2.5 or wants a comparison; no GIF, SVG or `complexity` |

Both 2.6 models cost the same per token. A sensible loop: explore with flare at `low` or `medium`, then render the chosen idea with sunburst.

## Quality

`quality` sets how much fine detail the model can render (texture, small lettering) and drives cost and time.

| quality | When | Typical output tokens at 1024x1024 (measured) |
|---|---|---|
| `low` | drafts, thumbnails, exploring ideas | about 800 |
| `medium` (default) | most finished images | about 1,450 |
| `high` | dense text, infographics, slides, product labels | about 1,750 |
| `xhigh`, `max` | final art where every detail matters | about 3,100 and 7,000 |

Output tokens cost 30 USD per million: one `medium` 1024x1024 image is roughly 0.04 USD, one `max` image roughly 0.21 USD. Larger sizes need more tokens (a 3840x2160 `high` image measured about 3,300). Every image of `n` is billed. Input images cost about 1,024 image input tokens per megapixel at 8 USD per million.

Sunburst at `high` and above usually takes longer than 40 seconds: the call then returns `pending` with a `job_id`, and `image_status` picks the result up. Tell the user it is still running rather than waiting silently.

## Complexity (2.6 only)

`complexity` controls how much the model plans the composition before rendering: `low`, `medium`, `high` (default). It costs nothing extra.

- Open prompts that leave design decisions to the model: keep `high`.
- Fully specified designs: little visible difference.
- Targeted edits that should change one detail: start with `low`.

Change one setting at a time (quality or complexity) and compare.

## Cost and budget

Results report `cost` in USD and EUR at the ECB rate of the booking day. Before an expensive request (`xhigh` or `max`, 4K, `n` above 4, several references) say what it will roughly cost. `budget_exceeded` means nothing was charged; offer a cheaper variant that fits the remaining budget (lower quality, smaller size, smaller `n`, flare) or tell the user they can raise the budget on the account page.
