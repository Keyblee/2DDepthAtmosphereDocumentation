# Depth & Atmosphere 2D

Give a layered 2D scene real depth with one component on the camera. Layers behind the gameplay plane blur
and fade into a sky-coloured haze, layers in front blur and darken into silhouettes, and everything moves with
a parallax. Your art, sprites, 2D lights and materials stay as they are.

![The painted demo: left untouched, right with Depth & Atmosphere 2D](Images/hero.png)

## What you get

- **Depth of field** behind and in front of the focus, by depth, with its own curve.
- **Atmosphere:** haze with a sky gradient (one colour low, one high), low mist that pools at the bottom of the
  view, and foreground darkening toward a colour.
- **Parallax** with an infinite **Loop** per layer. Everything can stay at Z = 0. Turn it off if you
  already use your own parallax or Cinemachine.
- **Four qualities:** UltraFast and Fast blur inside each sprite's shader (about free); Balanced and Quality draw
  layers with extra cameras for a blur that spreads past the sprite's edges.
- **Pixel art:** blur snapped to the art's pixel grid, dithered haze and colour steps, with or without the Pixel
  Perfect Camera.
- **Extras:** drifting fog bands, light rays and a vignette. Off, they cost nothing.
- **Looks:** one-click presets (Dusk, Forest, Morning Mist, Night, Toxic, Underwater, Desert Heat, two pixel art
  looks), and your own.
- **2D lights** keep lighting your sprites in every quality.
- **Nothing is saved in your scene** by the effect: materials, parallax positions and the extras' objects are
  temporary. The Scene view always shows your art untouched.

## Pages

- [Getting started](getting-started.md): the camera, the layers and a look, in three steps.
- [Layers and depth](layers-and-depth.md): what depth means, how to set it, depth of field values.
- [Quality modes](quality-modes.md): the four qualities, what they cost on a phone, when a layer needs a camera.
- [Parallax and Loop](parallax-and-loop.md): the parallax, infinite backgrounds, Cinemachine.
- [Perspective cameras](perspective-cameras.md): depth from Z or by hand, draw order, Cinemachine.
- [Atmosphere and extras](atmosphere-and-extras.md): haze, low mist, darkening, fog bands, light rays, vignette.
- [Pixel art](pixel-art.md): pixel grid blur, dithering, colour steps, Pixel Perfect Camera.
- [Looks and presets](looks-and-presets.md): the included looks and how to make your own.
- [Custom shaders](custom-shaders.md): the HLSL include and the Shader Graph sub graph.
- [Scripting API](scripting-api.md): every public type and member.
- [Performance](performance.md): measured costs and how to keep them low.
- [Demo scenes](demo-scenes.md): the five demo scenes and their live panel.
- [Troubleshooting](troubleshooting.md): sprite edges, atlases, tilemaps, mipmaps and more.
- [Changelog](changelog.md)

## Requirements

Unity 6 (6000.0) with URP 17 and the 2D Renderer, and an orthographic or perspective camera. Tested on DirectX 11, Vulkan,
GLES 3.0 and WebGL 2; it only uses features that Metal and DirectX 12 support too. Unity 2022.3 (URP 14) is coming in an update.
