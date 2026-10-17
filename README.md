# Krita 3D Projection Painter

A 3D projection and texture-painting plugin for **Krita**. Load a 3D model in Krita, project artwork onto it, and work with the model's UV texture directly on Krita's canvas.

[![Krita 3D Projection Painter — latest demo](https://img.youtube.com/vi/AlXvTVcftxo/maxresdefault.jpg)](https://youtu.be/AlXvTVcftxo)

**[Get Krita 3D Projection Painter on itch.io](https://tijerinart.itch.io/krita-3d-projection-painter)** · [Latest major-update devlog](https://tijerinart.itch.io/krita-3d-projection-painter/devlog/1712994/major-update-to-krita-3d-projection-painter)

## Overview

Krita 3D Projection Painter brings a 3D model viewport into Krita and connects projection painting with Krita's native painting workflow. The model is displayed in the plugin's 3D view, while the UV texture is displayed and edited **directly on Krita's canvas**. The workflow no longer uses a shared 2D/3D viewer.

## Features

- **Integrated 3D viewport:** Inspect and paint on a model inside Krita.
- **Projection painting:** Project Krita artwork onto the 3D model and bake it into UV texture space.
- **UV painting on Krita's canvas:** Work on the UV texture in Krita's own canvas rather than a separate shared 2D/3D view.
- **Texture toolbar:** Access texture-related operations from the updated workflow.
- **Lighting bake improvements:** Updated lighting-bake workflow, including ambient-occlusion improvements.
- **Smoother normals:** Improved normal smoothing for model shading.
- **Basic lighting preview:** Preview basic lighting on the 3D model.
- **Model import:** Supports OBJ and FBX models.
- **Texture editing:** Extract a model's base texture, edit it in Krita, and import it back.
- **UV seam handling:** Seam-bleeding support helps reduce visible gaps along UV island borders.
- **Projection controls:** Use planar projection and cylindrical projection workflows.
- **Symmetry:** Mirror supported painting and projection operations across the X axis.
- **Texture export:** Export texture maps in common image formats supported by the plugin.

For the current release and full feature details, see the [itch.io project page](https://tijerinart.itch.io/krita-3d-projection-painter) and [major-update devlog](https://tijerinart.itch.io/krita-3d-projection-painter/devlog/1712994/major-update-to-krita-3d-projection-painter).

## In Detail

The animated demonstrations below follow the same order as the GIFs on the official itch.io project page.

![Animated demonstration 1](https://img.itch.zone/aW1nLzMwOTk0NTk0LmdpZg==/original/HSRvMo.gif)

![Animated demonstration 2](https://img.itch.zone/aW1nLzMwOTk1MDczLmdpZg==/original/%2FTfak6.gif)

![Animated demonstration 3](https://img.itch.zone/aW1nLzMwOTk1NDUwLmdpZg==/original/9NY1H4.gif)

![Animated demonstration 4](https://img.itch.zone/aW1nLzMwOTk1NjkyLmdpZg==/original/CKS1tC.gif)

![Animated demonstration 5](https://img.itch.zone/aW1nLzMwOTk0OTQwLmdpZg==/original/mPrMVQ.gif)

![Animated demonstration 6](https://img.itch.zone/aW1nLzMwOTk0ODM3LmdpZg==/original/a7r5xB.gif)

![Animated demonstration 7](https://img.itch.zone/aW1nLzMwOTk1MTI2LmdpZg==/original/aaDTNi.gif)

## Demo

[![Watch the latest video](https://img.youtube.com/vi/AlXvTVcftxo/maxresdefault.jpg)](https://youtu.be/AlXvTVcftxo)

## Installation

1. Download the latest plugin package from the [itch.io project page](https://tijerinart.itch.io/krita-3d-projection-painter).
2. In Krita, use **Tools → Scripts → Import Python Plugin…** and select the downloaded ZIP.
3. Restart Krita.
4. Open **Settings → Configure Krita → Python Plugin Manager** and enable **Krita 3D Projection Painter**.
5. Restart Krita again if Krita requests it.

Menu labels can vary slightly between Krita versions. See the official [Krita Python plugin installation guide](https://docs.krita.org/en/user_manual/python_scripting/install_custom_python_plugin.html) for general installation help.

## Basic workflow

1. Open the plugin from Krita's **Settings → Dockers** menu.
2. Load an OBJ or FBX model.
3. Use the 3D viewport to inspect the model and set up the projection.
4. Project artwork onto the model and bake the result into its UV texture.
5. Edit the UV texture directly on Krita's canvas as needed.
6. Export the resulting texture when finished.

The exact controls available depend on the plugin version. Consult the current release page and demo for the latest interface.

## Requirements

- Krita with Python-plugin support
- A system with compatible OpenGL graphics support
- A supported 3D model and its associated textures, where applicable

## Links

- **[Download / project page](https://tijerinart.itch.io/krita-3d-projection-painter)**
- [Latest demo video](https://youtu.be/AlXvTVcftxo)
- [Major update devlog](https://tijerinart.itch.io/krita-3d-projection-painter/devlog/1712994/major-update-to-krita-3d-projection-painter)
- [Krita official website](https://krita.org/)
- [Krita Python scripting documentation](https://docs.krita.org/en/user_manual/python_scripting.html)
- [Report a bug or request a feature](../../issues)
- [Releases](../../releases)
- [Source code](../../)

## Credits

Created by **José Tijerín**.

Krita 3D Projection Painter is a Python plugin for Krita. Refer to the repository's license file for the applicable license terms.
