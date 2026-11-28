# Product photos and mockups

Basis: OpenAI image prompting guide, "Create a transparent product cutout", "Refine an image across turns" (read 2026-11-28).

- Use the user's real product photo as image 1 (`request_upload`) and say "preserve product geometry, colors and label exactly".
- Clean studio shot: white or neutral background, soft even light, slight shadow, centered, `1024x1024` or `1024x1536`, `quality: medium` or `high` for labels.
- Lifestyle scene: describe the setting, light and props, and keep the product unchanged; edit from the cutout or the original photo.
- Mockups (billboard, poster, packaging, screen): give the exact headline in quotes and say where the product sits. Refine in single steps (lighting, then text, then background).
- For a transparent cutout see `transparency.md`.
- Check label text and product shape against the original; a real product must not change in ways that would mislead buyers. Point out visible differences.
