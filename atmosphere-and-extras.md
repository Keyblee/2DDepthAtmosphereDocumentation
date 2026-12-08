# Atmosphere and extras

The atmosphere is part of every look: haze behind the focus, mist pooling low in the view, and silhouettes in
front. The extras (fog bands, light rays and the vignette) are optional; off, they cost nothing.

![Fog band, light rays and vignette in the cartoon demo](Images/extras.png)

## Atmosphere

- **Haze** fades layers behind the focus into a sky gradient: **Haze Color** low in the view, **Haze Top** high.
  Pick both from your sky and distant layers melt into it. It grows as `Haze × depth ^ Haze Curve`.
- **Low mist** adds more haze low in the view, as `Low Mist × √depth`, so valleys and the bottom of far layers
  look misty.
- **Foreground darkening** turns every layer in front of the focus toward **Foreground Tint**, by **Foreground
  Darken**: silhouettes that frame the scene without stealing attention.

| Value | What it does |
|---|---|
| Haze Color | Haze colour at the bottom of the view. Match the sky near the horizon. |
| Haze Top | Haze colour at the top of the view. Match the sky above. |
| Haze | How much a layer at depth 1 fades into the haze. Near 1 with a low Haze Curve, every layer behind the focus disappears into the sky. |
| Haze Curve | How fast haze grows with depth: higher keeps near layers clearer. Below 0.5, even layers just behind the focus fade almost as much as the horizon. |
| Low Mist | Extra mist that pools low in the view, on layers behind the focus. |
| Foreground Tint | The colour layers in front of the focus darken toward. |
| Foreground Darken | How far layers in front of the focus go toward Foreground Tint. |

## Fog Band 2D

A horizontal band of drifting procedural fog at a depth: it moves with that depth's parallax and draws in front
of the layers deeper than it. Create one with **GameObject > 2D Object > Depth & Atmosphere > Fog Band** or
**Add Component > Depth & Atmosphere 2D > Fog Band 2D**. It spans the camera's whole width; its height and
vertical place are yours.

| Field | What it does |
|---|---|
| Depth | Depth of the fog, like a layer's: it moves with that parallax and draws in front of deeper layers. |
| Height | Height of the band in world units, centred on this object. |
| Softness | 0: hard top and bottom edges. 1: fades from the centre line. |
| Density | How thick the fog is. |
| Speed | Drift of the fog, in world units per second (x and y). |
| Noise Scale | Size of the fog's puffs: higher is finer. |
| Tint | Colour of the fog, multiplied by the haze gradient when Use Haze Color is on. |
| Use Haze Color | Colour the fog with the Depth Camera's haze gradient (multiplied by Tint). |
| Auto Sort | Draw just in front of the layers deeper than Depth (behind the nearer ones, for a negative depth). Turn it off to use the sorting layer and order below. |
| Sorting Layer Name | The sorting layer to draw in when Auto Sort is off. |
| Sorting Order | The order in that sorting layer when Auto Sort is off. |

## Light Rays 2D

Shafts of light hanging from the object, slanted by **Angle**. They are additive (they only brighten), fade
toward their far end and at their sides, flicker gently, move with the parallax of their depth and draw just in
front of the layers deeper than them. Create them with
**GameObject > 2D Object > Depth & Atmosphere > Light Rays** or
**Add Component > Depth & Atmosphere 2D > Light Rays 2D**, and place the object where the light comes from (above the top of the view, usually).

| Field | What it does |
|---|---|
| Depth | Depth of the rays, like a layer's: they move with that parallax and draw in front of deeper layers. |
| Angle | Slant in degrees: 0 hangs straight down, negative leans the far end to the left. |
| Count | Number of rays (up to 32). |
| Width | Width of each ray in world units. |
| Spread | Width of the whole group of rays in world units, centred on this object. |
| Length | How far the rays reach from this object, in world units. |
| Intensity | How bright the rays are. |
| Flicker | How much each ray dims and brightens over time. 0 keeps them still (and uploads nothing per frame). |
| Tint | Colour of the rays, multiplied by the haze colour when Use Haze Color is on. |
| Use Haze Color | Colour the rays with the Depth Camera's haze colour (multiplied by Tint). |
| Auto Sort | Draw just in front of the layers deeper than Depth. Turn it off to use the sorting layer and order below. |
| Sorting Layer Name | The sorting layer to draw in when Auto Sort is off. |
| Sorting Order | The order in that sorting layer when Auto Sort is off. |

Fog bands and rays create a temporary quad each, never saved in the scene, and follow pixel art (dithered, on
the art's grid) when the look asks for it. In the Scene view they follow the game camera, so you can place them.

## Vignette

A soft darkening toward the screen's corners, tinted by the look. It is part of the look values and off by
default.

| Value | What it does |
|---|---|
| Vignette | Turns the vignette on. |
| Vignette Strength | How dark the corners get. |
| Vignette Color | The colour the corners fade to. |

The vignette draws only the ring around the screen's clear middle, so it costs little; see
[Performance](performance.md).
