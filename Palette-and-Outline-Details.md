# Palette and Outline Details

## Palette Sampling

The palette image is loaded as an ordinary image. The selected mapping mode determines where candidate colors come from:

- Luminance ramp and first-row RGB modes read colors horizontally from row zero.
- Whole-image RGB mode samples up to the configured count from regularly spaced linear pixel positions across the image. Transparent samples are ignored.

Whole-image mode accepts non-indexed color images; it does not require indexed PNG metadata. It is simple deterministic sampling, not median-cut, k-means, or another palette optimization method. If sampled pixels repeat colors, the effective palette may contain fewer unique colors than the requested count.

## Output Mapping

Luminance mode computes weighted RGB luminance and chooses a palette position along the ordered ramp. RGB modes compare squared RGB distance and choose the nearest candidate color. Pixel alpha is retained. Fully transparent output pixels are not remapped.

The live shader uses a precomputed 3D-color lookup texture for fast preview mapping. Still capture performs the corresponding nearest-color search directly on the CPU image. Small differences can occur because the live lookup is quantized.

## Outline Inputs

The outline pass detects alpha boundaries and color differences. With geometry edges enabled, the secondary viewport contributes coverage, encoded normals, and depth. A discontinuity in depth or a sufficiently different surface normal marks an edge. Width, opacity, and tint control the resulting stroke.

Geometry capture is a second render pass, so disabling geometry-edge detection reduces work. Color and silhouette detection remain available without that pass.

