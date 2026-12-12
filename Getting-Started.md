# Getting Started

## Requirements

- Godot 4.7.2 or newer
- Godot editor running with an available renderer and GPU driver for the interactive preview

## Open the Plugin Host

The repository root is a minimal Godot project with Pixel Art Render Shop enabled. Open it in Godot and select the **Render Shop** main-screen tab. No demo scene is required.

## Install into an Existing Project

1. Copy `addons/densetsu_pixel_art_render_shop` into the target project's `addons/` folder.
2. Open **Project > Project Settings > Plugins**.
3. Enable **Pixel Art Render Shop**.
4. Open the **Render Shop** main-screen tab.

The plugin has no external addon dependencies. It uses Godot editor APIs and the four shaders shipped beside its scripts.

## Load an Asset

Use **Open Asset** to select project resources, or drag supported files from Godot's FileSystem dock into the workspace. Packed scenes are instantiated in an isolated preview world. Meshes, materials, textures, and shaders receive simple preview geometry when needed.

The tool loads resources for preview and does not save modifications back to the source files. Palette material preview uses surface overrides on the preview instance.

## First Render

1. Frame the model with the camera controls.
2. Choose a projection and output resolution.
3. Optionally adjust lighting, palette, color correction, and outlines.
4. Press **Capture Still** to stage the processed image.
5. Press **Export PNG** to write it into `res://pixel_renders/`.

The exported image is always processed. The **Processed** checkbox changes only the live viewport display.

