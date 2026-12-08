# Pixel art

Pixel art keeps its pixels. Turn on **Pixel Art** in the look values (the PixelDusk and PixelHazeOnly looks
already do), or add a **Pixel Perfect Camera** to the main camera: while it is active, pixel art is always on.
Pixel art needs an orthographic camera: with a perspective one it is off (see
[Perspective cameras](perspective-cameras.md)).

![The pixel art demo: left untouched, right with PixelHazeOnly](Images/before-after-pixel-art.png)

## What changes

- **Blur snaps to the art's pixel grid**: each art pixel stays one solid block, never smeared across screen
  pixels. The grid comes from the sprites' Pixels Per Unit, or from the Pixel Perfect Camera's Assets Pixels Per
  Unit.
- **Haze, low mist, fog bands, light rays and the vignette are dithered** (an ordered Bayer pattern on the art's
  grid) instead of smooth gradients.
- **Colour Steps** can cut each channel to a few levels after the haze, for a limited palette.
- In Balanced and Quality, each band renders one texel per art pixel and is composited on the same grid, so the
  bands' pixels line up with the sprites' pixels. With a Pixel Perfect Camera, the bands also follow its
  snapping while the camera moves, so parallax layers move one whole pixel at a time.

For pixel art purists who want no blur at all, the **PixelHazeOnly** look keeps every sprite sharp and only
adds dithered haze and mist.

## Pixel art values

| Value | What it does |
|---|---|
| Pixel Art | Blur snaps to the art's pixel grid and haze is dithered instead of smooth. Always on while the camera has an active Pixel Perfect Camera (the inspector then shows it as Pixel Art (Pixel Perfect Camera), locked on). |
| Color Steps | Colour levels per channel after haze (0 = keep all). 2 and 3 would shift hues, so they draw as 4; 6 to 16 suits most pixel art. |
| Dither Strength | How strong the dither pattern is: 1 dithers fully, 0 gives flat steps. |

## Tips

- Use one Pixels Per Unit for all your art, matching the Pixel Perfect Camera's Assets Pixels Per Unit.
- Blur is capped at 3 mip levels in UltraFast and Fast in pixel art (a blurred pixel block bigger than that
  turns small sprites into flat blocks). Balanced and Quality go up to 6.
- Keep **Filter Mode** on Point for your sprites, as for any pixel art, and turn on **Generate Mip Maps** for the
  blur (the camera's **Fix** button does it).
- To blur pixel art smoothly instead, turn Pixel Art off and disable the Pixel Perfect Camera.
