# Workspace and Custom Viewports

## Editor Workspace

`plugin.gd` is the editor integration layer. It creates the `PixelArtRenderShop` workspace control, adds it to `EditorInterface.get_editor_main_screen()`, hides it until selected, and exposes the **Render Shop** tab. The workspace UI and render behavior live in `pixel_art_render_workspace.gd`.

This separation keeps editor registration/lifecycle concerns apart from the rendering interface. The plugin removes its workspace when disabled.

## Primary Render Viewport

The workspace creates a custom `SubViewport` with `own_world_3d = true`. Its world contains:

- `RenderWorld`: environment, key light, and camera
- `ProjectionRoot`: temporary transform for projection conversion
- `AssetRoot`: loaded preview instances

The viewport texture is shown by a `TextureRect` in the workspace. It is not displayed through a stretch-owning `SubViewportContainer`; the plugin explicitly sets the square target size from the output-resolution selector. The displayed canvas may be fitted, enlarged, and scrolled independently.

This architecture allows interactive camera control and continuous live shader processing while maintaining an output-resolution render target. It also avoids editing the currently open scene or using the editor's active 3D viewport as the render source.

## Geometry Capture Viewport

A second private `SubViewport` mirrors the camera and projection transforms. When depth/normal outline detection is needed, a temporary geometry-capture pass renders encoded surface normals, depth, and coverage. It can be disabled when unused. The still outline code compares this data against neighboring output pixels.

## Source Safety

Packed scenes are instantiated under the private preview world. Palette preview assigns per-surface overrides to those temporary nodes. Source scenes and materials are not saved or rewritten by preview or export operations.

