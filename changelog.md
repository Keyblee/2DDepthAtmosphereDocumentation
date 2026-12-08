# Changelog

## 1.0.0

First release, for Unity 6 (6000.0) with URP 17 and the 2D Renderer.

- Depth Camera 2D with four qualities (UltraFast, Fast, Balanced, Quality), layer detection, looks and a visible
  cost.
- Depth Layer 2D: depth from -1 to 1, Loop for infinite backgrounds, Force Camera Path.
- Depth of field, sky-gradient haze, low mist and foreground darkening.
- Parallax with an anchor, that never saves its positions in the scene.
- Orthographic and perspective cameras: with a perspective camera, depth from Z or by hand, and draw order by Z
  when sorting values tie. Tested with Cinemachine 3.
- Pixel art: blur on the art's grid, dithered haze, colour steps, Pixel Perfect Camera support.
- Extras: Fog Band 2D, Light Rays 2D and a vignette.
- Nine looks: Dusk, Forest, MorningMist, Night, Toxic, Underwater, DesertHeat, PixelDusk, PixelHazeOnly.
- HLSL include and Shader Graph sub graph for your own shaders.
- Five demo scenes with a live panel and a before/after split.

Unity 2022.3 (URP 14) is coming in an update.
