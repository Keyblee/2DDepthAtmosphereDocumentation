# Looks and presets

A **look** is an asset with the values that give a scene its mood: depth of field, atmosphere, pixel art and
vignette. Pick one in the Depth Camera 2D's **Look** list and its values are copied into the camera. The
[parallax values](parallax-and-loop.md#parallax-values) belong to your scene, not to a look: applying a look
never changes how your layers move.

![The painted demo in six looks: Forest, Dusk, MorningMist, Night, Toxic and Underwater (left to right, top to bottom)](Images/looks.png)

## Included looks

They live in `Looks/`.

| Look | What it gives |
|---|---|
| Dusk | Warm sunset haze, a purple sky above, dark silhouettes in front. |
| Forest | Light, cool sky haze; lets colourful art carry the colour. |
| MorningMist | Pale grey haze and lots of low mist, soft silhouettes. |
| Night | Deep blue haze, dark sky, near-black silhouettes. |
| Toxic | Acid green haze and thick low mist. |
| Underwater | Dark teal below, light from the surface above; distance fades fast. |
| DesertHeat | Bleached sand haze low, pale blue sky; near layers stay clear. |
| PixelDusk | Dusk on the pixel grid, with dithered haze and 16 colour steps. |
| PixelHazeOnly | For pixel art purists: no blur at all, only dithered haze and mist. |

## Your own looks

1. Pick a look close to what you want and tweak the camera's **Look values**.
2. Press **Save As…** next to the Look field: the current values become a new look asset.

Or create one from the Project window with **Create > Depth & Atmosphere 2D > Look**, and edit its values in
its inspector.

The camera keeps its own copy of the values: editing a look asset afterwards does not change any scene until
you press **Reapply** (or pick the look again). That way a scene never changes behind your back, and two scenes
can start from the same look and drift apart.

## Changing looks at runtime

```csharp
using SebastianEscobar.DepthAtmosphere2D;
using UnityEngine;

public class CaveEntrance : MonoBehaviour
{
    public DepthLook2D caveLook;

    void OnTriggerEnter2D(Collider2D other)
    {
        if (DepthCamera2D.Active != null)
            DepthCamera2D.Active.ApplyLook(caveLook);
    }
}
```

`ApplyLook` copies every look value at once (the parallax values stay). To fade between two looks, change single values on
`DepthCamera2D.Active.Settings` over a few frames instead (see the [Scripting API](scripting-api.md)).
