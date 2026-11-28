# Style transfer and variations

Basis: OpenAI image prompting guide, "Transfer a visual style", "Turn a drawing into a realistic image" (read 2026-11-28).

- Image 1 is the content to keep, image 2 the style reference: "Render image 1 in the style of image 2: brushwork, palette, lighting. Keep the composition and subjects of image 1."
- Without a reference image, name the style concretely (medium, era, technique, colors) instead of a living artist's name.
- Sketch to photo: "Turn this drawing into a realistic photograph; keep layout and proportions; do not add elements or text."
- Variations: `n` up to 10 in one call, or several flare drafts; each image is billed. For variations of one image, edit it with a short instruction and a moderate change.
- Keep `quality: medium` for exploring; render the chosen variant again at higher quality if needed.
