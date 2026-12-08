# Custom shaders

The pack never touches your own materials. A layer whose sprites use their own material is drawn through an
extra camera, which already blurs, hazes and darkens it in every quality (see
[Quality modes](quality-modes.md#when-a-layer-needs-a-camera)).

To give the depth look to art that is **not** under a Depth Layer 2D (a particle, a special effect, a sprite with
your own shader on the gameplay plane), use the HLSL include or the Shader Graph sub graph. They draw exactly
like the pack's own sprite shaders: the same blur, sky-gradient haze, low mist and darkening, and the same pixel
art grid and dithering.

The values (blur, haze…) are your material's: a Depth Camera 2D does not set them. Like the pack's shaders, the
effect only shows in the camera that owns it; the Scene view and other cameras see your art untouched. Blur reads
the texture's mipmaps, so turn on **Generate Mip Maps** for that texture.

## HLSL include

```hlsl
#include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Core.hlsl"
#include "Assets/SebastianEscobar/DepthAtmosphere2D/Shaders/DepthAtmosphere2D.hlsl"

TEXTURE2D(_MainTex);
SAMPLER(sampler_MainTex);
CBUFFER_START(UnityPerMaterial)
    float _MyBlur;
    half _MyHaze;
CBUFFER_END

// vertex
o.screenY = DepthAtmosphere2D_ScreenY(o.positionCS);

// fragment
DepthAtmosphere2DParams p = DepthAtmosphere2D_DefaultParams();
p.texelSize = DepthAtmosphere2D_TexelSize(TEXTURE2D_ARGS(_MainTex, sampler_MainTex));
p.blur = _MyBlur;
p.haze = _MyHaze;
return DepthAtmosphere2D_Apply(i.color, i.uv, TEXTURE2D_ARGS(_MainTex, sampler_MainTex), i.screenY, p);
```

Keep your values inside `CBUFFER_START(UnityPerMaterial)` so the shader stays SRP Batcher compatible, and get
the texture's size with `DepthAtmosphere2D_TexelSize` rather than declaring `_MainTex_TexelSize` outside it.

| Function | What it does |
|---|---|
| DepthAtmosphere2D_DefaultParams | Parameters with no effect (sharp, no haze, no darkening): set what you need on top. |
| DepthAtmosphere2D_TexelSize | The texture's size for `p.texelSize` (1/width, 1/height, width, height), read from the texture itself. |
| DepthAtmosphere2D_ScreenY | 0 at the bottom of the view, 1 at the top. Call it in the vertex stage on the clip-space position and pass it on. |
| DepthAtmosphere2D_PixelArt | True while the Depth Camera 2D draws pixel art (its look, or a Pixel Perfect Camera). |
| DepthAtmosphere2D_Sample | The texture, blurred by `p.blur`. Fragment stage only. |
| DepthAtmosphere2D_Atmosphere | Haze, low mist and darkening on a final colour. Fragment stage only. |
| DepthAtmosphere2D_Apply | `color ×` the blurred texture, then the atmosphere: the whole unlit case in one call. |
| DepthAtmosphere2D_float, DepthAtmosphere2D_half | The sub graph's Custom Function entry points. |

**Lit shaders:** sample with `DepthAtmosphere2D_Sample`, apply your lighting, then `DepthAtmosphere2D_Atmosphere`,
so the haze is not lit (the pack's lit sprites do the same).

### Parameters

| Parameter | What it does |
|---|---|
| texelSize | The texture's size: `DepthAtmosphere2D_TexelSize(...)`. |
| blur | Mip levels of blur (0 = sharp). |
| haze | 0 to 1: fade into the haze gradient. |
| lowMist | 0 to 1: extra mist low in the view. |
| darken | 0 to 1: fade toward tint (foreground silhouettes). |
| hazeLow | Haze colour at the bottom of the view. |
| hazeTop | Haze colour at the top of the view. |
| tint | Foreground darkening colour. |

To match a layer at a given depth, use the same values the camera would: `DepthMath.Blur`, `DepthMath.Haze`,
`DepthMath.LowMist` and `DepthMath.Darken` give them from a depth and the camera's settings (see the
[Scripting API](scripting-api.md)).

## Shader Graph sub graph

Add the **DepthAtmosphere2D** sub graph (`Shaders/DepthAtmosphere2D.shadersubgraph`) to a Sprite Unlit or Sprite
Lit graph and connect its output to Base Color and Alpha.

| Input | What to connect |
|---|---|
| Texture | The sprite's texture (`_MainTex`). |
| UV | UV0. |
| Color | The vertex colour (the sprite's tint), times your own tint. |
| ScreenY | 0 at the bottom of the view, 1 at the top: Screen Position (Default) → Split → G. |
| Blur | Mip levels of blur (0 = sharp). |
| Haze | 0 to 1: fade into the haze gradient. |
| LowMist | 0 to 1: extra mist low in the view. |
| Darken | 0 to 1: fade toward Tint. |
| HazeLow | Haze colour at the bottom of the view. |
| HazeTop | Haze colour at the top of the view. |
| Tint | Foreground darkening colour. |

The output is the final colour with alpha, like `DepthAtmosphere2D_Apply`.
