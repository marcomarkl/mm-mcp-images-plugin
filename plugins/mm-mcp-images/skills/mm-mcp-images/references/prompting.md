# Writing a good image prompt

Basis: OpenAI image prompting guide, "Prompting fundamentals" (read 2026-11-28).

1. **Start with the result.** Name subject and intended use (product photo, ad, poster, diagram, icon), the composition and aspect ratio, and placement constraints. Choose `size` to match the use (see `social-media.md`).
2. **Structure long requests.** For anything complex write labeled sections: Scene, Subject, Details, Constraints. Any readable format works (sentences, lists, JSON-like); there is no special syntax.
3. **Describe what is visible.** Materials, lighting, colors, the medium (photo, watercolor, paper-cut, 3D render). Say "photorealistic" or "real photograph" if that is the goal. Camera terms work as hints for the look, not as exact simulation.
4. **People and actions.** Body framing ("full body visible, feet included"), gaze, relative size, how hands hold objects.
5. **Exact text.** See `text-in-images.md`.
6. **Exclusions.** State what must not appear: extra text, logos, watermarks, borders.
7. **One step at a time.** When refining, change one thing and restate what must stay (see `editing.md`).

## Turning a user's wish into a prompt

Users often give a short wish ("ein Bild für meinen Blog über Herbstwanderungen"). Ask at most one question if the use is unclear (where it will be shown, with or without text). Otherwise decide sensible details yourself, write the prompt in English or the user's language (both work), and tell the user in one sentence what you asked for, so they can correct it.

## Checking the result

Look at the preview before you answer: spelling of text, hands, counts, layout, unwanted text, whether the background is really transparent (`has_alpha`, `transparent_ratio`). Name problems honestly and offer one targeted fix. Do not regenerate on your own; every call costs the user money.

## What does not work reliably

Exact text placement in dense layouts, identical faces or objects across separate generations, precise numeric charts, pixel-exact preservation in edits. Say so when the user expects it, and suggest the workaround (fewer words, an edit of the previous image, compositing).
