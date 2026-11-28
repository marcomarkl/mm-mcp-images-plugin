# Editing step by step without drift

Basis: OpenAI image prompting guide, "Refine an image across turns" and "Prompting fundamentals" (read 2026-11-28).

- Use the previous result as the next input (`edit_image` with its `image_id`). Request one change per step.
- Say "change only X" and list what must stay: identity, pose, geometry, layout, lighting, colors, text, background. Restate critical constraints in every step; "same as before" alone lets details drift.
- Start targeted edits with `complexity: low`.
- Without `size`, the edit keeps the first image's size, rounded to the nearest allowed size (the result reports `size_rounded_from` when it changed).
- If part of an image must stay pixel-identical, tell the user that the model redraws the whole image; a pixel-exact result needs compositing outside.
- Compare each result with the previous one and tell the user what else changed.

## Images expire after 24 hours

Results, uploads and imports are deleted 24 hours after they were created; `expired` means the id is gone. For work that spans days, ask the user to download the current state (the `download_url`) and upload it again later via `request_upload`. Mention this once when a series of edits starts.
