# Parallax and Loop

The parallax works with your art all at the same Z, with an orthographic camera or a perspective one with Depth
Source Manual (with From Z the perspective itself makes it: see [Perspective cameras](perspective-cameras.md)). Each layer follows the camera
by its depth: the horizon almost stays on screen, the focus does not move at all, and layers in front slide the
other way.

## How it moves

- Behind the focus a layer follows `depth × Parallax Strength` of the camera's motion: at depth 1 and strength
  0.9 it moves with 90 % of the camera, so it drifts slowly across the screen.
- In front of the focus it moves against the camera by `depth × Foreground Parallax`.
- Vertical motion is the horizontal one times **Vertical Parallax**.
- Layers in focus (depth 0) are never moved.

The **Parallax Anchor** on the Depth Camera 2D is the camera position at which every layer sits exactly where
you placed it. It is set when you add the component; press **Here** to set it to the camera's current position
after you change where your level starts.

**Nothing the parallax moves is saved.** In the editor you see the parallax while you move the camera, but the
layers go back to where you placed them before the scene is saved. You can still move a layer by hand at any
time: your move is kept, the parallax adds on top of it. A moving parent (a platform, a scrolling group) carries
its layers along, and a nested layer moves by its own depth, not its parent's on top.

The Scene view shows the parallax too, because the layers really move: it is the easiest way to see how the
effect works.

## Parallax values

| Value | What it does |
|---|---|
| Parallax | Move layers with the camera by depth. Turn it off if another script already does parallax; blur and atmosphere keep working. |
| Parallax Strength | How much a layer at depth 1 follows the camera (1 = stays fixed on screen). |
| Foreground Parallax | How fast layers in front move against the camera (depth -1). |
| Vertical Parallax | Vertical parallax as a fraction of the horizontal one. |

## Loop

Turn on **Loop** on a Depth Layer 2D to repeat it sideways without end: the layer measures its width (or uses
**Loop Width**) and places copies side by side so they always cover the view, however far the camera goes.
The copies are temporary, never saved, and follow the layer's look in every quality.

- Use it for skies, mountains, cloud strips and other backgrounds that tile horizontally.
- Make the art's left and right edges match, or overlap the repeats a little with a smaller **Loop Width**.
- Loop repeats sprites only: tilemaps in a looping layer do not repeat (the layer warns you).

## With your own parallax or Cinemachine

- **Cinemachine or a camera follow script**: works as it is. The Depth Camera 2D runs after them each frame
  (late in LateUpdate), so the parallax always uses the camera's final position. Tested with Cinemachine 3.
- **Your own parallax script**: turn off **Parallax** in the look values. The depth effect keeps blurring and
  hazing your layers wherever your script puts them, and nothing of ours moves them. If both move the same
  layer, the layer's inspector warns you and the camera offers **Turn off our Parallax**.
- **Cinemachine's own parallax (or any extension that moves layers)**: the same as your own script.
