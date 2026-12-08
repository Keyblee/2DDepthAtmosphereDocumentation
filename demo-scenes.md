# Demo scenes

Five scenes in `Demo/Scenes/`, each with a live panel to switch every effect, quality and look, and a before/after
split. Open one and press Play. The camera pans on its own; **A/D**, the arrow keys or a gamepad stick take
over, and the auto pan resumes a moment after you let go.

To move between scenes from the panel's **Scene** list, add the five scenes to **File > Build Profiles** (the
scene list). The panel also works without it, in the scene you opened.

| Scene | Art | Starts with |
|---|---|---|
| DepthPainted | A painted forest: hills, trees, rocks and grass in front. | Forest look, Fast. |
| DepthPixelArt | A pixel art cave with a Pixel Perfect Camera. | PixelHazeOnly look, Fast. |
| DepthCartoon | A cartoon cave with lava and crystals. | Night look, Fast. |
| DepthPerspective | The painted forest pushed back in Z, seen by a perspective camera that takes each depth from Z. | Forest look, Fast. |
| DepthTechnical | Rulers, shapes and labels at depths 1, 0.75, 0.5, 0.25, 0 and in front: shows exactly what each value does. | MorningMist look, Fast. |

![The cartoon demo: left untouched, right with the Night look](Images/before-after-cartoon.png)

The art comes from Unity's free 2D sample projects (see `Third-Party Notices.txt`). You may delete the `Demo`
folder: the rest of the pack does not depend on it.

## Depth Demo Panel

**Add Component > Depth & Atmosphere 2D > Demo > Depth Demo Panel**: a foldable UI Toolkit panel that drives the
Depth Camera 2D live. On top: scene, look, quality and the before/after split; below, tabs to switch each effect
and tune blur, atmosphere, parallax (with each layer's depth and Loop), pixel art, and the fog bands and light
rays. It shows the estimated cost and the frame rate. Everything it changes comes back when it goes away. It
only works in Play.

| Field | What it does |
|---|---|
| Document | The UI Document that shows the panel (`Demo/UI/DepthDemoPanel.uxml`). |
| Depth | The camera the panel drives; the active Depth Camera 2D when empty. |
| Looks | The looks offered in the Look list. |
| Scenes | The demo scenes offered in the Scene list (they must be in the build's scene list). |

## Demo Camera Pan

**Add Component > Depth & Atmosphere 2D > Demo > Demo Camera Pan**: pans the camera back and forth so the
parallax shows. It reads the Input System when the project uses it, the legacy Input Manager otherwise.

| Field | What it does |
|---|---|
| Min X | Leftmost camera x. |
| Max X | Rightmost camera x. |
| Speed | Auto pan speed (units per second). |
| Manual Speed | Speed while a key is held (units per second). |
| Resume After | Seconds after letting go before the auto pan resumes. |
| Auto Pan | Pan on its own when no key is held. |
