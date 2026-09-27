# Creating a Module

A module is a class that plugs into the application. Everything you build on Aquila, including the editor, is a module. Write one when you want to add behaviour: a tool, a simulation, a debug view, a render feature.

## 1. Write the class

```cpp
#include "Aquila/Application/EngineContext.h"
#include "Aquila/Application/IModule.h"
#include "Aquila/Foundation/FrameScheduler.h"
#include "Aquila/Scene/EntityManager.h"
#include "Aquila/Scene/Components/TransformComponent.h"

using Aquila::SceneManagement::Components::TransformComponent;

struct SpinComponent {
	F32 degrees_per_second = 90.F;
};

class SpinModule final : public Aquila::Application::IModule {
  public:
	void on_attach(Aquila::Application::EngineContext &engine) override {
		m_engine = &engine;
	}

	void on_pre_render(F32 delta_time) override {
		auto *entities = m_engine->get_scene().get_entity_manager();
		entities->for_each<SpinComponent, TransformComponent>([&](SpinComponent &spin, TransformComponent &transform) {
			Vec3 rotation = transform.get_local_rotation_euler();
			rotation.y += spin.degrees_per_second * delta_time;
			transform.set_local_rotation_euler(rotation);
		});
		Aquila::Foundation::FrameScheduler::get()->request_frame();
	}

  private:
	Aquila::Application::EngineContext *m_engine = nullptr;
};
```

## 2. Add it to an application

Standalone, in your own `main.cpp`:

```cpp
Aquila::Application::Application app(spec);
app.add_module<SpinModule>();
app.run();
```

Inside the editor, add it in `Editor/Source/main.cpp`, after the editor:

```cpp
app.add_module<Editor::EditorModule>();
app.add_module<SpinModule>();
```

For a standalone app, give it its own executable and link the engine:

```cmake
add_executable(SpinDemo main.cpp SpinModule.cpp)
aquila_link_engine(SpinDemo)
```

Sources are globbed, so re-run `cmake --preset ...` after adding files to an existing target.

## 3. Know what is ready when

| Moment | Ready | Do here |
|--------|-------|---------|
| Constructor | Nothing | Store constructor arguments. No GPU, no scene. |
| `on_attach` | Window, GPU, scene, renderers, and the UI if the editor was added before your module | Create GPU resources, add rendering systems, register components, build UI, keep `&engine` |
| `on_pre_render` | Everything | Per-frame work. Runs only on frames that render. |
| `on_event` | Everything | React to input |
| `on_resize` | Everything | The window changed size |
| `on_render_resize` | Everything | The render output changed size |
| `on_detach` | Everything, GPU is idle | Release what you created, disconnect signals |

Modules attach in the order you add them and detach in reverse. A module added while the app is already running attaches immediately.

## 4. Frames only run when asked

Aquila renders on demand. Input events wake it up. Nothing else does. If your module changes something on screen from `on_pre_render`, a timer or another thread, call:

```cpp
Aquila::Foundation::FrameScheduler::get()->request_frame();
```

Call it every frame for anything animated. Mouse moves alone don't request a frame.

## 5. Handle input politely

Every module gets every event, in the order modules were added, even events another module already used. The UI marks the events it consumes as `handled`. Check that first:

```cpp
void on_event(Aquila::Platform::Events::Event &event) override {
	if (event.handled) {
		return;
	}
	Aquila::Platform::Events::EventDispatcher dispatcher(event);
	dispatcher.dispatch<Aquila::Platform::Events::KeyPressedEvent>([](auto &key) {
		return key.get_key_code() == Aquila::Platform::Events::KeyCode::R;
	});
}
```

Return `true` from the dispatch callback to mark the event handled for modules after you. For "is this key down right now", poll `Platform::Input::is_key_pressed(key)` in `on_pre_render` instead.

## 6. Two sizes

The render output follows the window unless a module asks for another size.

| Size | Callback | Read it from |
|------|----------|--------------|
| Window | `on_resize` | `engine.get_window()` |
| Render output | `on_render_resize` | `engine.get_render_pipeline().get_width()` / `get_height()` |

`engine.request_render_resize(width, height)` renders at a size of your choosing. Only one module should call it. The `WorldSpace` and `ScreenCamera` UI canvases follow the render size, because they draw into the scene image. The others follow the window.

## 7. Where things are

| You want | Use |
|----------|-----|
| Entities | `engine.get_scene().get_entity_manager()`, see [Scene](Scene) |
| A new component in the inspector | `ComponentRegistry`, see [Components](Components) |
| To draw something in 3D | A rendering system, see [Adding a Render Pass](Guide-Render-Pass) |
| Render settings | `engine.get_render_pipeline().get_settings()` |
| A custom camera | `engine.get_render_pipeline().set_primary_view(view)`, see [Rendering](Rendering) |
| Buttons and panels | See [UI Manual](UI-Manual) |
| A separate OS window | `engine.get_window_host()`, see [Rendering](Rendering) |
| GPU buffers and textures | `engine.get_context()`, see [GFX](GFX) |

## Talking to other modules

There is no module lookup. `add_module` returns the module, so pass it along yourself:

```cpp
auto &physics = app.add_module<PhysicsModule>();
app.add_module<DebugDrawModule>(physics);
```

## Rules

- Everything runs on the main thread. Engine objects are not thread safe. If you use threads, hand results back and apply them in `on_pre_render`.
- Don't create GPU resources in the constructor. The GPU doesn't exist yet.
- Rendering systems you add are owned by the renderer and outlive your module. Don't let them hold pointers into your module past `on_detach`.
- You can't remove a module, reorder modules, or insert a rendering system between two built-in ones. New systems always run after the built-in ones.
- To add editor windows or workspaces, pass the `EditorModule` to your module and call `add_window` / `add_workspace`, see [Editor](Editor).
- Keep `on_pre_render` cheap. It blocks the frame.
