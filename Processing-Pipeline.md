# Processing Pipeline

This page describes the still and live-preview paths as implemented by the plugin.

## 1. Isolated 3D Scene

The workspace creates its own `SubViewport` and `World3D`. The loaded preview instance, camera, environment, and directional light live in that world, separate from the user's edited scene. Packed scenes are instantiated for preview; standalone meshes, materials, textures, and shaders receive generated preview geometry. Multiple loaded assets are arranged side by side.

## 2. Projection and Lighting

The camera renders the preview with configurable lighting and background. Perspective uses the camera's perspective projection. Axonometric modes use orthographic views. Oblique modes apply a shear transform to the preview root, with configurable side, angle, and depth foreshortening.

The optional pre-lighting palette material pass wraps supported standard-material albedo in a palette lookup shader. This changes only the temporary preview instance's surface overrides, not source material resources.

## 3. Render Target and Pixel Sampling

The primary `SubViewport` is resized to the chosen square output resolution. The live canvas displays that texture using nearest-neighbor filtering. The canvas may be scaled for inspection and scrolled without changing the render target. A separate shader draws the optional output-pixel dot grid.

## 4. Still Capture

On still capture, the workspace reads the primary viewport image and fits it to the selected square dimensions with nearest-neighbor resizing. Empty space is transparent, not cropped. If geometry-based outlines are enabled, a second isolated viewport captures surface normal and depth information at the same resolution.

Still post-processing order:

1. Fit/canvas placement at the selected output resolution.
2. Color correction: exposure, contrast, saturation, gamma, and tint.
3. Palette mapping: luminance ramp or nearest RGB.
4. Outline pass: alpha/silhouette, color, and optional normal/depth discontinuities.

The **Processed** checkbox is only a display switch for the live workspace. Still capture and PNG export always use this processing pipeline regardless of that checkbox.

## 5. Live Processed Preview

The live view uses a `canvas_item` shader that samples the active 3D viewport texture with nearest-neighbor pixel snapping, then applies the interactive correction, palette, and outline settings on the GPU. It overlays the raw 3D preview rather than replacing or resizing the 3D render target. This keeps edits visible without generating a new still for each change.

## 6. Export

PNG export captures a fresh still, runs the same ordered CPU processing stages, and writes the result at the selected resolution into `res://pixel_renders/`. Name collisions are handled with numbered filenames; existing exports are preserved.

