# Animated GIFs (2.6 only)

Basis: OpenAI image prompting guide, "Generate a looping GIF" (read 2026-11-28) and the connector's measurements.

- `output_format: gif`, `frame_count` 2 to 16 (default 9), `frame_duration_ms` from 20 (default 200). Loop length = frames x duration.
- All frames share one sheet whose longest edge is at most 3840 pixels: 4 frames of `1024x640` fit, 4 of `1024x1024` do not; smaller sizes such as `512x512` allow more frames.
- For a smooth loop describe a start pose the subject returns to, the motion in between, and whether the camera stays still.
- No mask, no compression. A GIF takes about 15 seconds with flare at `low`; with sunburst it can return `pending`.
- The preview shows only the first frame; the user sees the animation in the download.
