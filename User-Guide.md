# User Guide

## Sources and Layout

Load one or more Godot project assets with **Open Asset** or FileSystem drag-and-drop. Supported renderable resources include packed scenes, meshes, materials, textures, and shaders. Multiple assets are arranged side-by-side for comparison. Their source resources are not edited.

The **Canvas scale** selector offers Fit, 1x, 2x, and 4x. Fit uses the available preview area; larger scales can be navigated with the scrollbars. The square canvas has the same output dimensions as the selected still resolution. The optional 16-pixel dot grid is an editor guide and is not included in exported images.

## Camera and Projection

- Left-drag: orbit the view
- Middle-drag: pan the focus point
- Mouse wheel: zoom
- Numeric controls: orbit yaw/pitch, zoom, clip distance, and horizontal/vertical focus

Four camera slots store and restore projection settings alongside camera values. Settings are persisted as project metadata in Godot's editor settings.

Projection choices are Perspective, Isometric, Dimetric, Trimetric, Cabinet, Cavalier, and Military. Axonometric presets use orthographic camera views. Oblique presets shear the preview projection; side, angle, and foreshortening settings tune that transform.

## Render and Lighting

Choose a square output resolution from 64 through 4096 pixels. Lighting controls adjust the key light, ambient energy/color, and transparent/background color. The **Processed** toggle switches between raw rendering and the real-time processed view; it does not change still export.

Use **Capture Still** to calculate and retain the processed image. **Export PNG** renders and saves a fresh processed still under the project-root `pixel_renders/` folder. Existing images are not overwritten; a numeric suffix is selected when a name already exists.

## Palette

Palette mapping supports:

- **Luminance ramp**: sample the palette image's first row and map rendered luminance across that ordered ramp.
- **Nearest RGB (first row)**: use colors from the first row as candidate colors.
- **Nearest RGB (whole image)**: sample up to the configured count of pixels at regular intervals across the image, then map each output pixel to the nearest sampled RGB color.

Whole-image sampling works with ordinary non-indexed images. It is not a color-clustering algorithm: repeated samples can reduce the number of unique palette colors. Transparent samples are skipped. The **Clear** button removes palette mapping and restores preview surface materials.

The optional pre-lighting material pass remaps standard-material albedo through the palette before lighting. It is intended for grayscale/value-driven textures. Leave it disabled when matching full-color rendered output.

## Outlines

Outlines can combine silhouette/alpha boundaries, color changes, and optional geometry edges. Geometry edges compare captured depth and surface normals. Tune width, opacity, tint, and the color/depth/normal thresholds. Outline width is specified in output pixels and supports fractional values.

