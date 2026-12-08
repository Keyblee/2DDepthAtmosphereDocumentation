# Troubleshooting

## Nothing changes

- With a **perspective** camera and Depth Source From Z, a layer's depth comes from its Z: a layer at Focus Z is
  in focus and drawn as it is. See [Perspective cameras](perspective-cameras.md).
- Check that your art is under a **Depth Layer 2D** with a depth other than 0. Art in focus is drawn as it is.
- Look in the **Game view**: the Scene view always shows your art untouched (only the parallax shows there).
- Only one Depth Camera 2D works at a time; a second one stays idle until the first is turned off (it says so in
  the Console).
- Values at 0 do nothing: a look with Haze 0 and Background Blur 0 leaves distant layers as they are.

## A layer does not blur in UltraFast or Fast

UltraFast and Fast blur with the texture's mipmaps. Sprites import without them by default. The camera's
inspector lists the textures without mipmaps: press **Fix (turn on mipmaps)…** to turn on **Generate Mip Maps**
for them (it shows the list first; **Revert last Fix** turns them off again). Until then, such a layer is drawn
through an extra camera, so it blurs anyway but costs like a Balanced band.

## A layer is "drawn by an extra camera"

In UltraFast and Fast that happens when a renderer in the layer uses its own material, is packed in a **Sprite
Atlas**, is a **tilemap**, has no mipmaps, or the layer has **Force Camera Path** on. The layer's inspector says
which one. It still looks right; it only costs more (see
[Quality modes](quality-modes.md#when-a-layer-needs-a-camera)).

- **Sprite atlases:** a blurred mip of an atlas mixes in neighbouring sprites, so atlased art always goes through
  a camera. Leave background art out of atlases, or accept the camera's cost.
- **Tilemaps:** blurring each tile alone would show seams between tiles, so tilemaps always go through a camera.
- **Your own materials:** the pack never replaces them. To blur inside your own shader, see
  [Custom shaders](custom-shaders.md).

## Straight edges on blurred sprites

In UltraFast and Fast each sprite blurs inside its own rect. A sprite whose art touches its rect's edge shows a
straight cut when strongly blurred. Fixes: keep a few transparent pixels around the art in the image, lower the blur, or turn on the layer's **Force
Camera Path** so its blur spreads past the edges. Above 4 mip levels (3 in pixel art) the blur is capped in these
qualities for the same reason; the inspector says so.

## Small sprites turn into blocks

A strong blur reads such a small mip that a tiny sprite becomes a flat block. The blur never goes below a mip
with 4 texels on the sprite's short side, but very small sprites on far layers look best with less blur, or in
Balanced.

## The parallax fights with my own

If another script (your own parallax, Cinemachine's) also moves a layer, the layer's inspector warns you and the
camera offers **Turn off our Parallax**. Turn off **Parallax** in the look values and keep yours: blur and
atmosphere keep working. See [Parallax and Loop](parallax-and-loop.md#with-your-own-parallax-or-cinemachine).

## Layers jump when I press Play

They sit where you placed them when the camera is at the **Parallax Anchor**. If your camera starts somewhere
else in Play (a spawn point, a follow script), press **Here** on the camera at that position, or move the anchor
there.

## A looping layer shows gaps or seams

Make the art's left and right edges match, or set **Loop Width** a little smaller than the art to overlap the
copies. Loop repeats sprites only: tilemaps in a looping layer do not repeat.

## Pixel art looks smooth, or smooth art looks pixelated

Pixel art is on when the look's **Pixel Art** is on, or whenever the camera has an active **Pixel Perfect
Camera** (the inspector then shows Pixel Art (Pixel Perfect Camera), locked on). Disable the Pixel Perfect Camera
to blur smoothly. See [Pixel art](pixel-art.md).

## Balanced or Quality draw nothing

They borrow one **unnamed Unity layer** for a moment while each extra camera draws. If all 32 Unity layers have
names, the Console says so: free one layer (clear its name in Tags and Layers). UltraFast and Fast need it too
for layers drawn by a camera (own materials, atlases, tilemaps, no mipmaps, Force Camera Path).

## My scene shows as changed

The effect never saves its changes (materials, parallax positions, the extras' objects): they are undone before
the scene is saved. If the scene is marked as changed, something else changed it. You can save it safely.
