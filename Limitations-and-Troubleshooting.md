# Limitations and Troubleshooting

## Current Scope

- Still images only; animation/frame export and automated batch queues are not included.
- Export format is PNG; indexed-PNG encoding is not implemented.
- Whole-image palette sampling is regular pixel sampling, not palette optimization or color clustering.
- Pre-lighting palette preview is designed around standard materials and their albedo textures/colors.
- Some complex custom shaders may depend on scene globals, render modes, or project resources that are not reproduced in the isolated preview world.
- The live preview shader and CPU still pipeline share the same intent but use different execution paths; palette lookup quantization and edge sampling can create small visual differences.

## Blank or Missing Preview

1. Confirm the resource type is renderable and loads in the current Godot version.
2. Check that the editor is using a working graphics driver; headless/dummy rendering is not a visual preview environment.
3. Try a standard mesh or packed scene to distinguish unsupported custom shader dependencies from plugin loading errors.
4. Disable custom materials or the optional pre-lighting palette pass to isolate shader compatibility.

## Palette Looks Unexpected

- Confirm whether the selected mode reads the first row or samples the whole image.
- Whole-image mode samples pixels at regular positions; it may miss colors or pick duplicates. Increase the requested count or author an ordered palette image for deterministic control.
- Disable the pre-lighting material pass when the source textures contain full color and should not be converted through luminance.
- Use **Clear** to remove palette mapping and restore preview surface materials.

## Export and Framing

The output is always processed, even when the live **Processed** toggle is off. The output is a square canvas matching the selected resolution. Any transparent margin is due to the camera framing and the model's projected bounds, not a crop from the scrollable UI.

