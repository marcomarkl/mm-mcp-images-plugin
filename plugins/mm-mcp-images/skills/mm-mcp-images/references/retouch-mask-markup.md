# Retouching: remove, replace, recolor (mask and markup)

Basis: OpenAI image prompting guide, "Guide an edit with markup", "Remove an object", "Insert a person into a scene" (read 2026-11-28) and the connector's measurements.

Three ways to point at the area, from simplest to most exact:

1. **Words only.** "Remove the person on the left bench; fill with the park background; keep everything else unchanged." Often enough.
2. **Markup.** A transparent PNG of the same size as image 1 with drawn marks (a red circle, an arrow). Prompt: what to do inside the mark, and "remove the red circle from the finished photo". Not together with a mask.
3. **Mask.** A PNG with alpha of the same size as image 1, transparent where the change may happen. The mask is a guide, not a hard boundary. With a mask the connector sets `background: opaque` unless transparency is requested.

Mask and markup files come from the user via `request_upload`, or, if you have a shell with network access, from you: fetch image 1 from its `download_url` (`curl -sS -o`), create the mask or markup at exactly the same pixel size, send it with `curl -sS -T <file> <upload_url>` and use the `image_id` from the JSON answer. If the upload fails, give the user the link instead. Their size must match image 1 exactly; the error message names both sizes.

- Use `complexity: low` for small targeted changes.
- Say what must stay: faces, text, lighting, perspective, surrounding objects.
- Inserting a person: name image roles, match light direction, scale and perspective.
- Compare with the original and tell the user what else changed.
