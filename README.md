# Krita 3D Projection Painter

A professional 3D texturing and projection-painting plugin integrated directly into **Krita**. Work with 3D models, create artistic brushstrokes, set up studio lighting, and paint directly onto model surfaces using Krita's native painting tools.

[![Krita 3D Projection Painter — latest video](https://img.youtube.com/vi/fFhEsgU0YtA/maxresdefault.jpg)](https://www.youtube.com/watch?v=fFhEsgU0YtA)

**[Get Krita 3D Projection Painter on itch.io](https://tijerinart.itch.io/krita-3d-projection-painter)** · [Latest major-update devlog](https://tijerinart.itch.io/krita-3d-projection-painter/devlog/1712994/major-update-to-krita-3d-projection-painter)

## Latest Major Update — Krita 5 & 6 + Four New 3D Connectors

**Krita 3D Projection Painter is now fully compatible with Krita 5 and Krita 6 desktop versions.** This update also introduces four brand-new direct connections with **Blender, Roblox Studio, Unreal Engine 5, and Character Creator**.

Send models and textures from these applications to Krita, paint them using Krita's tools, and return your changes to the original application through a unified Return workflow.

### Four New Direct 3D Application Connectors

Four independent connector packages are included:

- **Blender:** Send 3D models and textures to Krita for painting and projection, then return the edited textures to Blender.
- **Roblox Studio:** Send selected models, surfaces, or decals to Krita and update the edited textures directly in the Roblox scene.
- **Unreal Engine 5:** Send meshes and textures from the Content Browser or toolbar to Krita. Modified textures are reimported while preserving their original color and material settings.
- **Character Creator:** Send lightweight character exports with their essential material maps — color, normal, roughness, metalness, and transparency when needed — then apply the updated textures directly to the character without reimporting the model.

**Smart Texture Return:** The unified Return button detects which texture maps have been modified and sends back only those files through a shared temporary folder. The 3D model and untouched textures are not unnecessarily exported or overwritten.

### Bones — Interactive Character Posing

Models with compatible skeletons can now be posed directly in the 3D viewport. Activate Bones, select individual joints, and rotate them in real time. Move arms and legs to expose difficult-to-paint areas such as armpits, body sides, and inner legs. The character keeps its new pose when you leave Bones mode and continue painting.

Skeleton compatibility has also been improved for Roblox and Character Creator characters, including auxiliary-layer handling and joint alignment.

### FBX Import Assistant

FBX importing now includes a guided assistant with options to identify the model source (Character Creator, Roblox, Mixamo, or Standard), correct its orientation along the X, Y, or Z axes, and locate its associated .fbm texture folder. A floating progress indicator provides feedback while large models load.

### Improved Real-Time PBR Lighting

The 3D viewport now correctly combines Diffuse/Color, Normal, Roughness, Metalness, Ambient Occlusion, and Opacity/Transparency maps. Frontal lighting has been improved, soft cast shadows have been added, and reflections have been balanced for more natural-looking skin, hair, clothing, and eyes.

The viewport also stops automatic rendering when the camera is idle, reducing resource consumption.

### Materials, Channels, and Stability

- Switch texture channels without unnecessarily reloading or altering the illuminated preview.
- Keep opacity masks independent for each material, preventing transparency data for hair, eyelashes, corneas, and fabrics from overwriting one another.
- Fixed crashes and freezes when loading or replacing textures during a session.
- Updated the Blender connector button with a minimalist white logo.

## Compatibility

- **Krita:** Versions 5 and 6 (desktop).
- **Operating systems:** Windows, Linux, and macOS.
- **Android:** Not supported. Krita for Android does not provide the integrated Python interpreter required to run Python plugins.

## Overview

Krita 3D Projection Painter brings a hardware-accelerated OpenGL 3D viewport and a complete 3D texturing workflow into Krita. Its three dedicated workspaces — **Brushstrokes Mode, Light Studio Mode, and Krita Paint Mode** — provide specialized environments for creating surface details, lighting models, and painting textures without switching to external applications.

## Three Dedicated Workspaces

### Brushstrokes Mode

Create and manipulate artistic strokes directly on 3D model surfaces. This dedicated 3D stroke-generation and grooming system is particularly useful for fur, feathers, scales, hair, and other organic details.

- Comb and redirect stroke flow directly across the model's surface.
- Add, remove, and resize strokes, including across large polygon faces.
- Adjust density, elongation, alignment, variation, opacity, and other stroke properties.
- Use built-in brush tips or import custom transparent PNG brushes.
- Save and load portable brush configurations using `.k3dbs` preset files.
- Bake the finished brushstrokes into a new layer in Krita.

A demonstration scene is available when entering Brushstrokes Mode without a model loaded.

### Light Studio Mode

Set up and preview lighting on your 3D models before creating the final textures.

- Use and rotate 360° HDRI environments.
- Create custom studio lighting setups and adjust sky, horizon, ground, sunlight, and spotlights.
- Edit material properties such as Roughness, Metalness, Specular, and Normal Maps.
- Organize and assign material properties to UV islands.
- Calculate Ambient Occlusion and preview the result.
- Bake lighting and Ambient Occlusion into separate, editable Krita layers.

### Krita Paint Mode

Paint directly onto 3D models using Krita's native brushes, graphics-tablet support, and pen-pressure sensitivity. The 3D viewport appears over the Krita canvas, allowing natural painting while viewing the result on the model.

- **Deferred batch projection:** Brushstrokes are accumulated and projected together after a configurable pause, allowing uninterrupted painting.
- **Non-destructive workflow:** Painting takes place in an isolated document named `3D_Krita_Paint`, keeping the original document untouched.
- **Automatic compilation:** Pending strokes are processed before operations such as camera movement, undo/redo, exporting, or leaving the mode.
- **Precise planar projection:** Prevents strokes from passing through the mesh and affecting opposite or rear-facing surfaces.
- **UV seam correction:** Improved seam handling reduces unwanted white gaps and artifacts along UV borders.
- **Floating navigation bar:** Access camera controls directly over the canvas, with the option to show or hide the bar.

## Advanced Projection & Texture Tools

- **Isolate UV:** Select and temporarily isolate specific parts of a model using their UV islands.
- **Custom 3D brush gallery:** Choose custom brush tips or capture shapes drawn on Krita's active layer. Adjust Size, Opacity, Spacing, and Random Rotation.
- **Dynamic texture resolution:** View and change the active material's texture resolution directly from the viewport.
- **Unpainted-area detection:** An internal B&W alpha-coverage system tracks projected pixels and helps protect areas that have already been painted.
- **Cylindrical unroll and projection:** Apply seamless wrap-around projection for details such as facial features, skin tones, and tattoos.
- **Direct UV texture editing:** Work directly on textures while viewing their UV layout on Krita's canvas.
- **Real-time symmetry:** Project symmetrically across the model, with an adjustable center guide.

## Project Protection & Management

- **Auto-Save and recovery:** Background safety snapshots preserve the 3D model, painting layers, coverage masks, and workspace settings.
- **K3DP projects:** Save and recover complete projects using the `.k3dp` project format.
- **Object and material organization:** Manage FBX/OBJ objects and their textures individually or together.
- **Custom preferences:** Configure keyboard shortcuts, viewport navigation, and other workflow settings.

## In Detail

The animated demonstrations below follow the same order as the GIFs on the official itch.io project page.

![Animated demonstration 1](https://img.itch.zone/aW1nLzMwOTk0NTk0LmdpZg==/original/HSRvMo.gif)

![Animated demonstration 2](https://img.itch.zone/aW1nLzMwOTk1MDczLmdpZg==/original/%2FTfak6.gif)

![Animated demonstration 3](https://img.itch.zone/aW1nLzMwOTk1NDUwLmdpZg==/original/9NY1H4.gif)

![Animated demonstration 4](https://img.itch.zone/aW1nLzMwOTk1NjkyLmdpZg==/original/CKS1tC.gif)

![Animated demonstration 5](https://img.itch.zone/aW1nLzMwOTk0OTQwLmdpZg==/original/mPrMVQ.gif)

![Animated demonstration 6](https://img.itch.zone/aW1nLzMwOTk0ODM3LmdpZg==/original/a7r5xB.gif)

![Animated demonstration 7](https://img.itch.zone/aW1nLzMwOTk1MTI2LmdpZg==/original/aaDTNi.gif)

## Installation

1. Download the latest plugin package from the [itch.io project page](https://tijerinart.itch.io/krita-3d-projection-painter).
2. In Krita, use **Tools → Scripts → Import Python Plugin…** and select the downloaded ZIP.
3. Restart Krita.
4. Open **Settings → Configure Krita → Python Plugin Manager** and enable **Krita 3D Projection Painter**.
5. Restart Krita again if Krita requests it.

Menu labels can vary slightly between Krita versions. See the official [Krita Python plugin installation guide](https://docs.krita.org/en/user_manual/python_scripting/install_custom_python_plugin.html) for general installation help.

## Basic Workflow

1. Open the plugin from Krita's **Settings → Dockers** menu.
2. Load an OBJ or FBX model.
3. Choose the workspace that matches your task: Brushstrokes, Light Studio, or Krita Paint.
4. Create surface details, configure lighting, or paint directly onto the model.
5. Bake or edit the resulting textures and layers in Krita.
6. Export the finished texture maps.

The exact controls available depend on the plugin version. Consult the current release page and video demonstrations for the latest interface.

## Requirements

- Krita 5 or Krita 6 desktop version with Python-plugin support.
- Windows, Linux, or macOS.
- A system with compatible OpenGL graphics support.
- OBJ or FBX models with properly unwrapped UV coordinates for projection and texture baking.

**Krita for Android is not supported.** The Android version does not provide the integrated Python interpreter required by this plugin.

## Links

- **[Download / project page](https://tijerinart.itch.io/krita-3d-projection-painter)**
- [Latest video demonstration](https://www.youtube.com/watch?v=fFhEsgU0YtA)
- [Major update devlog](https://tijerinart.itch.io/krita-3d-projection-painter/devlog/1712994/major-update-to-krita-3d-projection-painter)
- [Krita official website](https://krita.org/)
- [Krita Python scripting documentation](https://docs.krita.org/en/user_manual/python_scripting.html)
- [Report a bug or request a feature](../../issues)
- [Releases](../../releases)
- [Source code](../../)

## Credits

Created by **José Tijerín**.

Krita 3D Projection Painter is an independent Python plugin for Krita and is not officially endorsed by the Krita Foundation. Refer to the repository's license file for the applicable license terms.

## Previous Video Demonstration

The previous video is kept here for reference.

[![Previous Krita 3D Projection Painter demo](https://img.youtube.com/vi/AlXvTVcftxo/maxresdefault.jpg)](https://youtu.be/AlXvTVcftxo)
