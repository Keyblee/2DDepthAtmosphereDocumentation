# Getting started

Three steps: the camera, the layers, a look. Your scene needs URP with the 2D Renderer and an orthographic or a
perspective camera ([Perspective cameras](perspective-cameras.md)). Your art can stay exactly where it is, all at
Z = 0 (with a perspective camera and art at Z = 0, set the camera's **Depth Source** to **Manual** so the depths
below apply).

## 1. Add the Depth Camera 2D

Select your main camera and choose **GameObject > 2D Object > Depth & Atmosphere > Camera**, or add the
component with **Add Component > Depth & Atmosphere 2D > Depth Camera 2D**. The menu leaves the camera's
projection as it is.

Only this camera shows the effect. The Scene view and other cameras keep showing your art untouched, so you
can always compare.

## 2. Give your art a depth

The camera's inspector lists the scene's **Depth Layers**. Press **Detect Layers**: it finds the groups of
background and foreground art among the scene's root objects (or inside the object you pick in **Inside**),
skips gameplay objects (anything with a collider, a rigidbody or a camera) and suggests a depth for each from
its draw order: what draws before your gameplay sorts behind it, what draws after sorts in front. Turn on
**By Sorting Layer** to get one group per sorting layer instead. Review the list and press **Add Depth
Layer(s)**.

Each group gets a [Depth Layer 2D](layers-and-depth.md) on its root, with a depth from -1 (right in front of the
lens) through 0 (the gameplay plane, untouched) to 1 (the horizon). Change it with the slider next to each
layer in the camera's list, or on the layer itself. Anything without a layer stays in focus.

You can also add a layer by hand: **GameObject > 2D Object > Depth & Atmosphere > Depth Layer** creates an
empty one to put art under, or add **Depth & Atmosphere 2D > Depth Layer 2D** to an existing group's root.

## 3. Pick a look and a quality

Choose a **Look** in the camera's inspector: it copies a preset's values into the camera (see
[Looks and presets](looks-and-presets.md)). Then pick a **Quality** (see [Quality modes](quality-modes.md)).
UltraFast is the default and costs about nothing.

That's it. Press Play, or move the camera in the Scene view, to see the parallax.

## The camera's inspector

| Field | What it does |
|---|---|
| Quality | How the blur is drawn: UltraFast, Fast, Balanced or Quality. The box under it shows what it costs. |
| Look | Applies a look's values to this camera (all but the parallax values, which belong to the scene). **Reapply** copies them again after you edit the look asset; **Save As…** saves the current values as a new look. Editing the look asset later does not change the scene until you apply it again. |
| Parallax Anchor | The camera position at which every layer sits exactly where you placed it. It is set to the camera's position when you add the component. **Here** sets it to where the camera is now. |

Under **Look values** are every value of the look, grouped as in the pages that explain them:
[depth of field](layers-and-depth.md#depth-of-field), [atmosphere](atmosphere-and-extras.md#atmosphere),
[parallax](parallax-and-loop.md#parallax-values), [pixel art](pixel-art.md#pixel-art-values) and
[vignette](atmosphere-and-extras.md#vignette).

The **Warnings** part tells you about anything that costs more or needs your hand: layers drawn by an extra
camera and why, textures without mipmaps (with a **Fix** button), and other scripts moving a layer. See
[Troubleshooting](troubleshooting.md).

## Things to know

- **Nothing the effect does is saved in your scene.** The pack swaps your sprites' materials for its own while
  the camera is on, moves the layers for parallax, and creates its extras' objects; all of it is undone before
  the scene is saved and when the component is turned off.
- **One camera at a time.** A second Depth Camera 2D stays idle until the first is turned off.
- **2D lights** keep working on your sprites in every quality: sprites with *Sprite-Lit-Default* stay lit,
  sprites with *Sprite-Unlit-Default* stay unlit.
- Want to see it on real art first? Open the [demo scenes](demo-scenes.md).
