# Quality modes

Pick one on the Depth Camera 2D. All four give the same depth, haze, mist, darkening and parallax; they differ
in how the blur is drawn and what it costs.

![The same view in UltraFast, Fast, Balanced and Quality (left to right, top to bottom)](Images/quality-modes.png)

| Quality | How it draws | Extra cameras | Measured on a phone (GPU) |
|---|---|---|---|
| UltraFast | In each sprite's own shader: one blurred texture read per pixel, four from a blur of 3 up. | None | up to +0.2 ms |
| Fast | In each sprite's own shader: a softer 9-read blur. | None | up to +1.1 ms |
| Balanced | Layers grouped into bands (in front, near, middle, far), one extra camera per band; blurred bands render at 1/2 or 1/4 resolution. | One per band, usually 1 to 4 | up to +1.1 ms |
| Quality | One extra full-resolution camera per layer: the smoothest blur. | One per layer | up to +2.7 ms |

Measured on a Samsung Galaxy S23 FE (Vulkan, 2340 × 1080) in the four demo scenes, as GPU time over the same
scene without the effect, the worst scene of each column. The camera's inspector quotes the same numbers. See
[Performance](performance.md) for the whole table and what makes the cost grow.

## Which one

- **UltraFast** for mobile and most games. It looks almost like Fast.
- **Fast** when a large, very blurred layer shows UltraFast's coarser blur.
- **Balanced** when blur must spread past the sprites' edges (soft silhouettes, blurred tilemaps, sprite atlases)
  or when your sprites use their own materials. Fine on recent phones.
- **Quality** for desktop and consoles, or few layers. With many layers it adds one full-screen render each.

## In the sprite (UltraFast, Fast)

While the camera is on, each layer's sprites draw with the pack's own sprite material (lit if the original was
*Sprite-Lit-Default*, unlit if it was *Sprite-Unlit-Default*). The originals come back when the camera is turned
off, before the scene is saved and when Unity closes. No extra cameras, no render textures.

The blur stays inside each sprite's rect: a strong blur on a sprite whose art reaches its edges can show a
straight cut there. Keep a few transparent pixels around such art, lower the blur, or turn on the layer's
**Force Camera Path**.

## With cameras (Balanced, Quality)

Each band (Balanced) or layer (Quality) is drawn by a hidden extra camera into a render texture, then
composited in front of the main camera in its draw order, with the blur, haze and darkening. 2D lights still
light the sprites. No renderer feature, no project setting and no reserved Unity layer: the pack borrows an
unnamed Unity layer for a moment while each extra camera draws.

A Balanced band only joins layers that are next to each other in draw order and on the same side of the focus,
so the draw order is always right. That usually makes 1 to 4 bands; you get more when layers of different blur
take turns in the draw order, or when a fog band or light rays sit between two layers of the same kind.

## When a layer needs a camera

In UltraFast and Fast, a layer draws through an extra camera (like a Balanced band) when any of its renderers:

- uses **its own material** (not *Sprite-Lit-Default* or *Sprite-Unlit-Default*): the pack never touches your
  materials. Use the [custom shader include](custom-shaders.md) to blur inside your own shader instead;
- is packed in a **Sprite Atlas**: a blurred mip would mix in neighbouring sprites;
- is a **tilemap**: blurring each tile alone would show seams;
- has **no mipmaps**: press **Fix** on the camera to turn them on;
- or the layer has **Force Camera Path** on.

The camera's inspector counts those layers in its cost box and names each one with its reason.
