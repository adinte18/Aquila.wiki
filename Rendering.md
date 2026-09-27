# Rendering

Namespace `Aquila::Rendering`, headers in `Aquila/Rendering/`.

The render pipeline owns the scene color and depth targets and a list of renderers. The 3D `Renderer` owns a list of rendering systems. A rendering system adds passes to the [Render Graph](Render-Graph) every frame. To render something new, you write a rendering system and add it to the renderer.

```cpp
void MyModule::on_attach(Aquila::Application::EngineContext &engine) {
	engine.get_renderer().add_system<MySystem>();
}
```

Systems run in the order they were added. The built-in ones are added first:

| System | Does |
|--------|------|
| `DepthPrepassSystem` | Writes depth before shading |
| `ClusterComputeSystem` | Splits the view into light clusters |
| `LightCullingSystem` | Assigns lights to clusters |
| `ShadowSystem` | Cascaded shadow maps |
| `ObjectPickingSystem` | Entity id buffer for mouse picking |
| `GeometrySystem` | Lit meshes |
| `DebugViewSystem` | Albedo, normals, depth and other debug views |
| `SkySystem` | Procedural or HDR sky |
| `GridSystem` | Editor ground grid |
| `OutlineSystem` | Outlines for `OutlineComponent` |

## RenderPipeline

`#include "Aquila/Rendering/RenderPipeline.h"`

| Method | Description |
|--------|-------------|
| `get_settings()` | `RenderSettings`, see below |
| `set_primary_view(const RenderView &)` | Renders from this view instead of the scene camera |
| `clear_primary_view()` | Back to the scene camera |
| `get_last_view()` | The view used for the last frame |
| `get_output()` | Scene color texture |
| `get_width()`, `get_height()` | Render size |
| `get_pass_timings()` | GPU time of every pass, in milliseconds |
| `get_gpu_frame_milliseconds()` | GPU time of the whole frame |
| `add<T>(args...)` | Adds a renderer. The application already adds `Renderer` and `OverlayRenderer`. |

## RenderSettings

`#include "Aquila/Rendering/RenderSettings.h"`

| Member | Default | Description |
|--------|---------|-------------|
| `debug_view` | `Lit` | `Lit`, `Albedo`, `Normals`, `Depth`, `Wireframe`, `ShadowCascades`, `LightComplexity` |
| `show_grid` | `true` | Draw the ground grid |
| `show_sky` | `true` | Draw the sky |
| `show_shadows` | `true` | Render shadows |
| `show_outline` | `true` | Draw outlines |

```cpp
engine.get_render_pipeline().get_settings().debug_view = Rendering::DebugView::Normals;
```

## Renderer

`#include "Aquila/Rendering/Renderers/Renderer.h"`

| Method | Description |
|--------|-------------|
| `add_system<T>(args...)` | Creates a rendering system, calls its `on_init` and returns it |

## IRenderingSystem

`#include "Aquila/Rendering/Systems/Base/IRenderingSystem.h"`

| Method | Called |
|--------|--------|
| `on_init(GfxContext &ctx)` | Once, when added. Create pipelines and buffers here. |
| `add_passes(RenderGraph &graph, FrameContext &ctx)` | Every frame. Add your passes. |
| `on_resize(width, height)` | When the render size changes |
| `on_shutdown()` | Once, on shutdown |

Derive from `RenderingSystemBase` (`Aquila/Rendering/Systems/RenderingSystemBase.h`) instead to get two extras:

| Member | Description |
|--------|-------------|
| `m_ctx` | The `GfxContext`, set by `on_init`. Call `RenderingSystemBase::on_init(ctx)` if you override it. |
| `get_or_upload_mesh(Ref<Mesh>)` | Uploads a mesh to the GPU once and returns the cached `GfxMesh` |

## FrameContext

`#include "Aquila/Rendering/FrameContext.h"`

Passed to `add_passes`. Handles are render graph handles. Replace them when you write to them.

| Member | Type | Description |
|--------|------|-------------|
| `scene` | `Scene *` | The scene being rendered |
| `view`, `projection`, `view_projection` | `Mat4` | Camera matrices |
| `camera_position` | `Vec3` | Camera position |
| `h_scene_color` | `RGTextureHandle` | Color target, `RGBA16F` |
| `h_depth` | `RGTextureHandle` | Depth target, `Depth32` |
| `h_object_picking` | `RGTextureHandle` | Entity id target |
| `h_shadow_maps` | `std::array<RGTextureHandle, N>` | One per cascade |
| `width`, `height` | `Uint32` | Render size |
| `delta_time` | `F32` | Seconds since the last frame |
| `frame_data` | `SceneFrameData *` | Per-frame scene uniforms and their descriptor set |
| `frame_slot` | `Uint32` | Index of the frame in flight |
| `settings` | `const RenderSettings *` | Current settings |

## RenderView

`#include "Aquila/Rendering/RenderView.h"`

A camera, independent of the scene. `view`, `projection`, `position`, `forward`, `up`, `right`, `near_plane`, `far_plane`, `fov`, `aspect`, `is_orthographic`, `valid`.

## CameraController

`#include "Aquila/Rendering/CameraController.h"`

A fly and orbit camera that produces a `RenderView`.

```cpp
m_camera.set_viewport_size(width, height);
m_camera.update(delta_time);
engine.get_render_pipeline().set_primary_view(m_camera.get_render_view());
```

| Method | Description |
|--------|-------------|
| `update(delta_time)` | Moves the camera from input |
| `on_event(event)` | Feed it window events |
| `set_viewport_size(width, height)`, `set_viewport_rect(position, size)` | Area it controls |
| `get_render_view()` | Current view |
| `render_view_from(world, fov, near, far)` | A view looking through any transform, for example a camera entity |
| `set_fov(degrees)`, `get_fov()` | Field of view |
| `set_move_speed(speed)`, `get_move_speed()` | Fly speed in meters per second |
| `set_navigation_blocked(bool)` | Ignore input |

## ViewMath

`#include "Aquila/Rendering/ViewMath.h"`

| Function | Description |
|----------|-------------|
| `project_to_screen(view, viewport, world)` | World point to screen pixels. Empty if behind the camera. |
| `screen_ray(view, viewport, screen)` | Ray from the camera through a screen pixel |
| `world_units_per_pixel(view, viewport, world)` | Size of one pixel at that depth, in world units |

## Extra windows

`#include "Aquila/Rendering/IRenderWindowHost.h"`

`engine.get_window_host()` opens more OS windows. `open_content_window` does it for any object with `update(dt)`, `render(batcher, cmd)` and `on_event(event)`.

```cpp
Rendering::open_content_window(engine.get_window_host(), m_tool, 800, 600, "My Tool", [] {});
```
