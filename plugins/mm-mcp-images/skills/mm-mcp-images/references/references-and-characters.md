# Several reference images and consistent characters

Basis: OpenAI image prompting guide, "Combine references", "Keep a character consistent" (read 2026-11-28).

## Several inputs

- `edit_image` takes up to 16 images. Image 1 is the one being edited; the others are references.
- Name each input by number and role in the prompt: "Image 1: the room to keep. Image 2: the sofa to place by the window. Image 3: the color palette."
- Prefer "edit image 1 by adding the lamp from image 2 on the desk" over "combine these images".
- The user's own photos come in through `request_upload` (a link they open on phone or computer) or `import_image` for an address they gave. Never ask for base64 or try to pass a chat attachment.

## A character across several images

1. Create one clear reference image of the character first (neutral pose, full body, plain background) and keep its `image_id`.
2. For each new scene, edit with that reference as an input and restate the defining features (face, hair, clothing, colors, proportions).
3. Keep style words identical across scenes.
4. Consistency across separate generations is a known weakness; check each result and fix drift with a targeted edit rather than a new generation.
