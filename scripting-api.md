# Scripting API

Everything is in the `SebastianEscobar.DepthAtmosphere2D` namespace.

```csharp
using SebastianEscobar.DepthAtmosphere2D;
using UnityEngine;

// Change the look in a cave, and fade the haze in.
DepthCamera2D depth = DepthCamera2D.Active;
depth.ApplyLook(caveLook);
depth.Settings.Haze = Mathf.MoveTowards(depth.Settings.Haze, 0.8f, Time.deltaTime);
```

Changes to `Settings` and to a layer's `Depth` show on the next frame. Changing `Quality`, adding or removing
layers or renderers is picked up on its own too; call `Rebuild()` only to force it.

## DepthCamera2D

The component on the main camera, orthographic or perspective. Only one is active at a time.

| Member | What it is |
|---|---|
| `static DepthCamera2D Active` | The Depth Camera 2D that owns the effect, or null. |
| `DepthQuality Quality` | UltraFast, Fast, Balanced or Quality. |
| `DepthLook2D Look` | The look last applied. Editing it does not change the camera until it is applied again. |
| `DepthAtmosphereSettings Settings` | The camera's own copy of every value. Change them freely at runtime. |
| `Vector3 Anchor` | The camera position at which every layer sits where it was placed (the Parallax Anchor). |
| `float ComparisonSplit` | Before/after comparison: left of this point (0 to 1 across the screen) the camera shows the original art; -1 turns it off. While it is on, Balanced bands render at full resolution. |
| `DepthSource DepthSource` | Perspective cameras: `FromZ` gives each layer its depth from its Z; `Manual` uses each layer's `Depth`. |
| `DepthDrawOrder DrawOrder` | Perspective cameras: `ByZWhenTied` draws the farther layer first when sorting values tie; `BySortingValues` uses sorting values only. |
| `float FocusZ` | Perspective with From Z: the Z of the gameplay plane (depth 0). |
| `bool AutoHorizon` | Perspective with From Z: the horizon (depth 1) is the farthest layer's Z. |
| `float HorizonZ` | Perspective with From Z: the horizon Z when `AutoHorizon` is off. |
| `bool IsPerspective` | The camera is a perspective camera. |
| `float HorizonInUse` | The horizon Z From Z uses this frame. |
| `void ApplyLook(DepthLook2D look)` | Copies a look's values into `Settings`, except the parallax values, which belong to the scene. |
| `void Rebuild()` | Drops every temporary change and builds the layers' materials or cameras again, now. |

## DepthLayer2D

Gives an object and its children a depth.

| Member | What it is |
|---|---|
| `float Depth` | -1 in front of the lens, 0 in focus, 1 at the horizon. |
| `float EffectiveDepth` | The depth the effect uses: `Depth`, or the depth from the layer's Z with a perspective camera set to From Z. Never saved. |
| `bool Loop` | Repeat the layer sideways without end. |
| `float LoopWidth` | Width of one repeat in world units; 0 uses the layer's sprites' width. |
| `bool ForceCameraPath` | Always draw the layer through an extra camera, even in UltraFast and Fast. |

## DepthLayerRegistry

Every enabled Depth Layer 2D, in any loaded scene.

| Member | What it is |
|---|---|
| `static IReadOnlyList<DepthLayer2D> Layers` | The enabled layers. |
| `static event Action Changed` | A layer was enabled or disabled. |

## DepthAtmosphereSettings

Every value of a look (and the scene's parallax values). See the pages for what each does:
[depth of field](layers-and-depth.md#depth-of-field), [atmosphere](atmosphere-and-extras.md#atmosphere),
[parallax](parallax-and-loop.md#parallax-values), [pixel art](pixel-art.md#pixel-art-values),
[vignette](atmosphere-and-extras.md#vignette).

| Member | Type |
|---|---|
| `BackgroundBlur`, `ForegroundBlur`, `BlurCurve` | float |
| `HazeColor`, `HazeTop` | Color |
| `Haze`, `HazeCurve`, `LowMist` | float |
| `ForegroundTint` | Color |
| `ForegroundDarken` | float |
| `Parallax` | bool |
| `ParallaxStrength`, `ForegroundParallax`, `VerticalParallax` | float |
| `PixelArt` | bool |
| `ColorSteps` | int |
| `DitherStrength` | float |
| `Vignette` | bool |
| `VignetteStrength` | float |
| `VignetteColor` | Color |
| `void CopyFrom(DepthAtmosphereSettings other)` | Copies every value from `other`. |
| `DepthAtmosphereSettings Clone()` | An independent copy. |

## DepthLook2D

A saved look (**Create > Depth & Atmosphere 2D > Look**).

| Member | What it is |
|---|---|
| `DepthAtmosphereSettings Settings` | The look's values. |

## FogBand2D

A drifting band of fog at a depth. Fields as in [Atmosphere and extras](atmosphere-and-extras.md#fog-band-2d):
`Depth`, `Height`, `Softness`, `Density`, `Speed` (Vector2), `NoiseScale`, `Tint`, `UseHazeColor`, `AutoSort`,
`SortingLayerName`, `SortingOrder`.

## LightRays2D

Shafts of light at a depth. Fields as in [Atmosphere and extras](atmosphere-and-extras.md#light-rays-2d):
`Depth`, `Angle`, `Count`, `Width`, `Spread`, `Length`, `Intensity`, `Flicker`, `Tint`, `UseHazeColor`, `AutoSort`,
`SortingLayerName`, `SortingOrder`.

## DepthQuality

`UltraFast`, `Fast`, `Balanced`, `Quality`. See [Quality modes](quality-modes.md).

## DepthSource

`FromZ`, `Manual`: where a perspective camera takes each layer's depth from.

## DepthDrawOrder

`ByZWhenTied`, `BySortingValues`: how a perspective camera orders layers whose sorting values tie.

## DepthMath

The numbers behind the effect, for your own shaders and scripts.

| Member | What it is |
|---|---|
| `float ClampDepth(float depth)` | NaN becomes 0 (focus); everything else is clamped to -1..1. |
| `float Blur(float depth, DepthAtmosphereSettings s)` | Blur in mip levels for a depth. |
| `float Haze(float depth, DepthAtmosphereSettings s)` | Haze amount (0 to 1) for a depth. |
| `float LowMist(float depth, DepthAtmosphereSettings s)` | Low mist amount for a depth. |
| `float Darken(float depth, DepthAtmosphereSettings s)` | Foreground darkening for a depth (only in front of the focus). |
| `float ParallaxFollow(float depth, DepthAtmosphereSettings s)` | Fraction of the camera's motion a layer follows (negative: moves against it). |
| `float BandResolution(DepthQuality q, float blur)` | Render-texture scale of a band: blurred bands render smaller. |
| `float MaxBlur(bool inSprite, bool pixel)` | Highest blur that still looks clean: 4 in the sprite (3 in pixel art), 6 with cameras. |
| `int ColorSteps(int steps)` | Colour steps as drawn: 0 and 1 keep every colour; 2 and 3 draw as 4. |
| `float RenderBlur(float blur, float resolution)` | Blur left to apply to a band rendered at a lower resolution. |

## DepthCostEstimator, DepthCost and DepthCostLevel

What the camera's inspector shows in its cost box.

| Member | What it is |
|---|---|
| `static DepthCost Estimate(DepthCamera2D cam)` | The cost of the effect as it is built now (nothing when the camera is off). |
| `DepthCost.ExtraCameras` | Extra camera renders per frame. |
| `DepthCost.ExtraScreens` | Extra pixels drawn per frame, in screens (1 = one full screen). |
| `DepthCost.Level` | A `DepthCostLevel`: `Lowest`, `Low`, `Medium`, `High` or `VeryHigh`. |
| `DepthCost.FallbackLayers` | Layers that cannot blur in their own shader in UltraFast and Fast and go through a camera. |

## DepthRendererSupport and DepthRendererSupportRules

Whether a renderer can blur in its own shader (UltraFast, Fast) or needs an extra camera, and why.

| Member | What it is |
|---|---|
| `InSpriteLit` | Default lit sprite: drawn with the pack's lit sprite shader. |
| `InSpriteUnlit` | Default unlit sprite: drawn with the pack's unlit sprite shader. |
| `CustomMaterial` | Uses its own material: never swapped, drawn through a camera. |
| `Atlas` | Packed in a Sprite Atlas: drawn through a camera. |
| `Tilemap` | A tilemap: drawn through a camera. |
| `NoMipmaps` | Its texture has no mipmaps (the camera's Fix button turns them on). |
| `static DepthRendererSupport Classify(Renderer r)` | How a renderer can be drawn. |
| `static bool CanUseSprite(DepthRendererSupport s)` | True for `InSpriteLit` and `InSpriteUnlit`. |

## Demo components

`DepthDemoPanel` and `DemoCameraPan` (namespace `SebastianEscobar.DepthAtmosphere2D.Demo`) drive the demo
scenes; see [Demo scenes](demo-scenes.md).
