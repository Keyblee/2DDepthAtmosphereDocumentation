# Layers and depth

Every piece of art gets its depth from the nearest **Depth Layer 2D** above it in the hierarchy. Art without
one stays in focus: drawn exactly as it is.

![The technical demo: rulers from depth 1 at the back to 0 in focus, blurred and hazed by depth](Images/depth-scale.png)

## The depth scale

| Depth | Where | What happens |
|---|---|---|
| 1 | The horizon | Most blur and haze; follows the camera the most (almost fixed on screen). |
| 0.5 | Midground | Half of the way: blur and haze grow with the curves below. |
| 0 | The focus, your gameplay plane | Untouched. |
| -0.5 | Just in front | Blurred and darkened toward the foreground tint; moves against the camera. |
| -1 | Right in front of the lens | Most foreground blur and darkening. |

Depth is per layer, not per pixel: a layer is one flat card at one distance.

## Depth Layer 2D

Put it on the root of a background or foreground group (**Add Component > Depth & Atmosphere 2D > Depth Layer
2D**, or **GameObject > 2D Object > Depth & Atmosphere > Depth Layer**). It covers every Sprite Renderer and
Tilemap Renderer under it, except those under a nested Depth Layer 2D, which keeps its own depth. Use a nested
one for a single object at another distance: a bush right in front of the lens, a far bird. Other renderers
under it (Sprite Shapes, particles, meshes) move with its parallax but get no blur or haze.

| Field | What it does |
|---|---|
| Depth | -1 in front of the lens, 0 in focus (not touched), 1 at the horizon. |
| Loop | Repeat this layer sideways without end while the camera moves. See [Parallax and Loop](parallax-and-loop.md#loop). |
| Loop Width | Width of one repeat in world units. 0 uses the width of the layer's sprites. |
| Force Camera Path | Always draw this layer through an extra camera, even in UltraFast and Fast, so its blur can spread past each sprite's edges. Costs like a Balanced band. See [Quality modes](quality-modes.md#when-a-layer-needs-a-camera). |

The layer's inspector says how it is drawn (in its own shader, or by an extra camera and why) and warns you
when it has no sprites, when Loop meets a tilemap, or when another script also moves it.

Layers register themselves when they are enabled, so additive scenes, a camera in another scene or a prefab,
and layers spawned at runtime all work. Their renderers are cached when the hierarchy changes, never searched
each frame.

### Draw order

The effect never changes your sorting. Sort your layers as you always do (sorting layers and orders): the depth
only decides how blurred, hazed and darkened each layer is and how it moves. The detector suggests depths from
that draw order, so a scene that already sorts back to front gets sensible depths at once.

## Depth of field

Blur grows with the distance from the focus. Values are in mip levels of the art as it shows on screen, so they
do not depend on your textures' sizes: 1 is a soft blur, 3 is strong, 6 is a wash. The blur's size follows
screen pixels, so on a small screen the same value covers a little more of the scene.

| Value | What it does |
|---|---|
| Background Blur | Blur of a layer at depth 1 (the horizon). Clean up to 4 in UltraFast and Fast (3 in pixel art), where each sprite blurs inside its own rect; higher is capped there. Up to 6 in Balanced and Quality. |
| Foreground Blur | Blur of a layer at depth -1 (right in front of the lens). The same caps as Background Blur. |
| Blur Curve | How fast blur grows with depth: 1 is linear, higher keeps near layers sharper. |

Behind the focus, blur is `Background Blur × depth ^ Blur Curve`; in front, `Foreground Blur × (−depth) ^ Blur
Curve`. When a quality caps the blur, the camera's inspector says so.

Blur reads the texture's mipmaps. Sprites import without mipmaps by default: the camera's inspector lists those
textures and its **Fix** button turns **Generate Mip Maps** on for them (only when you press it; **Revert last
Fix** undoes it).
