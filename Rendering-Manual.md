# Rendering Manual

How a frame is put together, where your rendering code fits in, and how to use the built-in features: resolution, picking, outlines, debug views and extra windows. The class list is on the [Rendering](Rendering) page. Writing a pass step by step is in [Adding a Render Pass](Guide-Render-Pass).

## One frame

When a frame is rendered, the render pipeline does this, in order:

1. Recompute the world matrices of every moved entity.
2. Pick the view: the one set with `set_primary_view`, or the scene's active camera.
3. Upload the frame data: camera, time, lights, material slots, environment.
4. Ask every renderer to add its passes to the [render graph](Render-Graph). First the 3D `Renderer`, then the `OverlayRenderer`.
5. Ask every renderer for its final passes onto the window.
6. Compile the graph: drop unused passes, work out barriers and memory.
7. Execute it and submit.

Steps 4 and 5 are where your code runs. Nothing is drawn while you add passes: you describe the frame, and the graph runs it afterwards.

## Where your code goes

| You want to | Write | Add it to |
|-------------|-------|-----------|
| Draw into the 3D scene: meshes, effects, debug geometry | A rendering system with `add_passes` | `engine.get_renderer().add_system<T>()` |
| Post-process the scene image | A rendering system that reads and writes `ctx.h_scene_color` | `engine.get_renderer().add_system<T>()` |
| Draw 2D on top of everything, after the scene is on screen | A rendering system with `blit_to_swapchain` | `engine.get_overlay_renderer().add_system<T>()` |
| Show UI | Nothing. Use the [UI](UI-Manual), it already runs as an overlay system. | |
| Draw a quick shape in the editor viewport | A UI view over the viewport. The transform gizmo does this. | |

Your systems run after the built-in ones of the same renderer, in the order you add them. You can't run a pass before the built-in geometry. What you can do is read what the built-ins produced (`ctx.h_depth`, `ctx.h_scene_color`) and draw on top.

### Talking to your system

`add_system` returns a reference to the system. Keep it and change its public settings from your module. It lives until the application shuts down.

```cpp
class FogSystem final : public Rendering::RenderingSystemBase {
  public:
	Vec3 color = Vec3(0.6F, 0.7F, 0.8F);
	F32 density = 0.02F;
	...
};

void FogModule::on_attach(Application::EngineContext &engine) {
	m_fog = &engine.get_renderer().add_system<FogSystem>();
}

void FogModule::set_density(F32 density) {
	m_fog->density = density;
	Foundation::FrameScheduler::get()->request_frame();
}
```

- There is no `remove_system`. To switch a system off, give it an `enabled` flag and add no passes while it is false.
- `add_passes` runs every frame, so read your settings there, not in `on_init`.
- Capture settings by value into the execute lambda. It runs after `add_passes` has returned.

## Render settings

`engine.get_render_pipeline().get_settings()` holds the switches the editor's Show menu and Shading dropdown change: `debug_view`, `show_grid`, `show_sky`, `show_shadows`, `show_outline`. Your systems get them as `ctx.settings`.

Respect them where they make sense:

```cpp
void FogSystem::add_passes(RG::RenderGraph &graph, Rendering::FrameContext &ctx) {
	if (!enabled || ctx.settings->debug_view != Rendering::DebugView::Lit) {
		return;
	}
	...
}
```

The built-in geometry pass draws nothing unless `debug_view` is `Lit`: the debug views replace it.

## Resolution

The scene renders into its own color and depth targets, not into the window. By default they have the window size. `engine.get_render_output()` is the finished scene color.

Render at another size, for example to match a panel:

```cpp
engine.request_render_resize(panel_width, panel_height);
```

- The resize happens at the start of the next frame, and every rendering system gets `on_resize(width, height)`. Recreate your own targets there.
- The scene image is always stretched onto the whole window at the end. The editor covers the window with its UI and shows `get_render_output()` in the viewport panel instead.
- `ctx.width` and `ctx.height` are the render size. Use them for your targets and your full-screen passes, never the window size.

## Picking

Find the entity under a pixel:

```cpp
auto &picking = engine.get_object_picking();
picking.on_picked.connect([this](SceneManagement::Entity entity) { on_entity_clicked(entity); });
picking.request_pick(x, y);
Foundation::FrameScheduler::get()->request_frame();
```

- `x` and `y` are pixels of the render output, not the window. Inside a panel, subtract the panel position and scale by render size over panel size.
- The answer arrives in `on_picked` a frame or two later, because the GPU has to finish first. Keep requesting frames until it arrives, or pick only on click and let the click's frame carry it.
- A click on nothing gives a null entity. Check `entity.exists()`.
- Only meshes are pickable, and only visible ones.

## Outlines

Add `OutlineComponent` to an entity to draw an outline around it. That is how the editor highlights the selection.

```cpp
entity.add_component<OutlineComponent>(OutlineComponent{ .color = Vec4(1.F, 0.6F, 0.F, 1.F), .thickness = 3.F });
```

Remove the component to remove the outline. `show_outline` in the render settings hides all of them.

## GPU timings

After a frame, `engine.get_render_pipeline().get_pass_timings()` lists every pass that ran with its GPU time in milliseconds, and `get_gpu_frame_milliseconds()` the whole frame. The values are from the frame that finished two frames ago, so they lag slightly, and they are empty for the first frames.

In the editor: Show, Overlays, GPU Timings.

## Extra windows

`engine.get_window_host()` opens more OS windows. Each one draws 2D content through its own callbacks and doesn't show the 3D scene.

```cpp
class StatsWindow {
  public:
	void update(F32 delta_time) {}
	void render(Graphics::Renderer2D &renderer, GFX::GfxCommandList &cmd) {
		renderer.draw_rect({ .position = { 10.F, 10.F }, .size = { 200.F, 40.F }, .color = { 0.2F, 0.2F, 0.2F, 1.F } });
	}
	void on_event(Platform::Events::Event &event) {}
};

m_window_id = Rendering::open_content_window(engine.get_window_host(), m_stats_window, 400, 300, "Stats",
											  [this] { m_window_id = nullptr; });
```

- The content object must outlive the window. Keep it as a member.
- The last argument runs when the user closes the window. Close it yourself with `engine.get_window_host().request_close(id)`.
- Its events go to `on_event` of the content, not to modules.
- For UI in an extra window, give the content its own `Canvas`, like the editor's tool windows (`UI::DevTools::WidgetGalleryWindow` is a small example).
