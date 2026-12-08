# Perspective cameras

Depth & Atmosphere 2D works with an orthographic camera and with a perspective one. Many 2D games use a
perspective camera and push the far art back in Z, so the camera's own perspective makes the parallax. Others use
a perspective camera with everything at Z = 0. Both work: you choose where each layer's depth comes from.

When the camera is perspective, the Depth Camera 2D inspector shows a **Perspective** section. With an
orthographic camera it stays hidden and nothing changes.

## Depth Source

| Setting | What it does |
|---|---|
| From Z | The default. Each layer's depth comes from its Z: a layer at **Focus Z** is in focus (0), a layer at the horizon is at 1, a layer at the camera is at -1. The layer's Depth slider is greyed out and its inspector shows the depth it gets from Z. Nothing is written into your layers or saved in the scene. |
| Manual | Each layer uses its own **Depth** slider, as with an orthographic camera. Use it when Z does not mean distance in your scene (for example, everything at Z = 0). |

Choosing **From Z** in the inspector also sets **Draw Order** to By Z When Tied and turns off our **Parallax**;
choosing **Manual** sets **Draw Order** to By Sorting Values. You can change both afterwards.

## Focus Z and the horizon

| Setting | What it does |
|---|---|
| Focus Z | The Z of your gameplay plane. Layers there are drawn as they are. |
| Auto Horizon | On: the horizon is the farthest layer's Z, so the deepest layer gets depth 1. |
| Horizon Z | The Z where depth reaches 1, when Auto Horizon is off. Layers past it stay at 1. |

Behind the focus, a layer's depth is how far it sits between Focus Z and the horizon. In front of the focus, it is
how far it sits between Focus Z and the camera. A layer whose depth from Z is within 0.05 of 0 counts as in focus
(with the horizon 40 units behind the focus, that is anything within 2 units of it). These values
are only used with **From Z**.

## Draw Order

| Setting | What it does |
|---|---|
| By Z When Tied | When two layers have the same sorting layer and order in layer, the farther one draws first. This is what a scene laid out in Z expects. Different sorting values always win. |
| By Sorting Values | Sorting layer and order in layer only, as with an orthographic camera. |

The fog bands and light rays sort among your layers the same way.

## Parallax

- **From Z:** the camera's perspective already moves the far layers slower than the near ones. Our **Parallax**
  starts off; if you turn it on, the inspector warns that it doubles the perspective's and offers to turn it off.
- **Manual:** our Parallax works exactly as with an orthographic camera (see
  [Parallax and Loop](parallax-and-loop.md)).
- **Loop** works in both: the copies cover the view at the layer's distance, also while the field of view
  changes.

## Extras

**Fog Band 2D** and **Light Rays 2D** keep using their own **Depth** for their haze, their parallax and where they
sort among your layers, also with From Z. Set it to the depth of the layers around their Z (the layer inspector
shows each layer's depth from Z).

## Qualities

UltraFast and Fast work as with an orthographic camera: the blur is inside each sprite's shader.

In Balanced and Quality each extra camera copies the main camera's projection, so a band's layers keep their
place and size. A band draws at reduced resolution only when all its layers share one Z; otherwise it draws at
full resolution, which never shimmers but costs more. What Balanced costs on a phone with a perspective camera is
measured in the next update; until then, profile your scene or use Fast.

## Pixel art

Pixel art needs an orthographic camera: its blur snaps to the art's pixel grid, which a perspective camera does
not keep. With a perspective camera the pixel art values are ignored, layers blur and draw as usual, and the
inspector says so.

## Cinemachine

Tested with Cinemachine 3 (3.1) in orthographic and perspective: a follow camera updating in LateUpdate, Smart
Update and FixedUpdate, a Confiner 2D, a blend between two cameras and a field of view zoom. The effect follows
the camera every frame with no lag, and the fog bands and Loop cover the view while it zooms. Cinemachine is not
required.

## Demo

The **DepthPerspective** demo scene is the painted forest pushed back in Z: each layer sits at the distance its
depth calls for and is scaled so the view frames the same art. The camera is perspective (field of view 40) with
Depth Source From Z. See [Demo scenes](demo-scenes.md).
