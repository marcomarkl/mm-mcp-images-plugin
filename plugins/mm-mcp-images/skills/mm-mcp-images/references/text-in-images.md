# Text inside images

Basis: OpenAI image prompting guide, "Render exact text" (read 2026-11-28).

- Put every word that must appear in quotes, exactly as it should read, and say where it goes and in what style: `Headline at the top, bold sans serif, white: "Herbstfest 2026"`.
- Spell unusual words, names and brands letter by letter if needed (`"Wörthersee" (W-Ö-R-T-H-E-R-S-E-E)`).
- Add "no other text, no watermark".
- Keep the amount of text small. For small or dense text compare `medium` and `high`; prefer sunburst.
- Check the result letter by letter, including umlauts and ß. If one word is wrong, edit the image (`edit_image` with the result as input): "Correct the word X to Y, keep everything else unchanged".
- For translations of an existing graphic, edit it with `quality: high` and ask to keep layout, fonts and colors.
