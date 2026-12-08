# Performance

UltraFast costs about nothing on a phone. Everything else is measured below, so you can choose.

## Measured on a phone

Samsung Galaxy S23 FE (Exynos 2200, Xclipse 920 GPU, Vulkan, 2340 × 1080 at 120 Hz). GPU time per frame,
median of three rounds, in milliseconds; in brackets, what the effect adds to the same scene without it. The
camera stood still and the demo panel was hidden.

| Scene | Off | UltraFast | Fast | Balanced | Quality | UltraFast + extras | Balanced + extras |
|---|---|---|---|---|---|---|---|
| Painted | 5.7 | 5.8 (+0.2) | 6.7 (+1.1) | 6.8 (+1.1) | 8.2 (+2.5) | 6.7 (+1.0) | 7.0 (+1.4) |
| PixelArt | 6.0 | 6.2 (+0.2) | 5.5 (−0.5) | 5.9 (−0.1) | 5.8 (−0.2) | 6.3 (+0.3) | 6.0 (+0.0) |
| Cartoon | 6.0 | 5.9 (−0.2) | 6.5 (+0.5) | 6.7 (+0.6) | 8.7 (+2.7) | 6.7 (+0.7) | 6.6 (+0.6) |
| Technical | 5.9 | 6.0 (+0.1) | 5.7 (−0.3) | 7.0 (+1.0) | 6.9 (+1.0) | 5.6 (−0.3) | 6.7 (+0.7) |

"+ extras" adds a fog band, light rays and the vignette on top of the scene's own. Differences of about ±0.5 ms
are measurement noise (a negative number means the same as zero). Every mode ran at 118 to 120 fps except Quality in
the Cartoon scene (106 fps).

## What makes it grow

- **UltraFast**: almost nothing; one blurred texture read per sprite pixel instead of one plain read (four on
  layers with a blur of 3 or more, usually the foreground).
- **Fast**: nine reads per blurred sprite pixel, so it grows with the area of blurred sprites on screen and their
  overdraw (blurred layers stacked on top of each other).
- **Balanced**: one extra camera per band (usually 1 to 4) plus one full-screen composite each; blurred bands render at
  1/2 or 1/4 resolution, which keeps them cheap.
- **Quality**: one extra full-resolution camera and composite per layer. Ten layers are ten extra screens.
- **Layers drawn by a camera in UltraFast and Fast** (own materials, atlases, tilemaps, no mipmaps, Force
  Camera Path) cost like Balanced bands. The camera's inspector counts them.
- **Extras**: each fog band, light rays object and the vignette draws one more quad; the vignette only draws the
  ring around the screen's clear middle. Together, about +1 ms on the phone above in the worst scene.

The camera's inspector shows the cost of what is built now: extra camera renders per frame, extra screens of
pixels, and a level from LOWEST to VERY HIGH.

## CPU

- No scene searches per frame: layers register themselves and cache their renderers when the hierarchy changes.
- With parallax off and nothing changing, the effect only updates a few shader values per frame.
- Light rays with **Flicker** at 0 upload nothing per frame; they only follow the camera.
- Balanced and Quality hide and show renderers around each extra camera's render: a small cost per band.

## Keeping it light

- Use **UltraFast** on mobile; it looks almost like Fast.
- Turn on **Generate Mip Maps** for your layers' textures (the camera's **Fix** button) so they blur in their own
  shader instead of falling back to a camera.
- Group art into a few Depth Layers rather than many: fewer bands in Balanced, fewer cameras in Quality.
- Keep the extras you use; switched off, they cost nothing.
