# Application

`#include "Aquila/Application/ApplicationNew.h"`

`Application` owns the window, the GPU context, the render pipeline and the scene. You don't subclass it. You add modules to it.

```cpp
ApplicationSpec spec;
spec.name = "My App";
spec.width = 1280;
spec.height = 720;

Aquila::Application::Application app(spec);
app.add_module<MyModule>();
app.run();
```

## ApplicationSpec

| Member | Type | Default | Description |
|--------|------|---------|-------------|
| `name` | `std::string` | `"Aquila"` | Window title |
| `width` | `Uint32` | `1920` | Window width |
| `height` | `Uint32` | `1080` | Window height |
| `start_hidden` | `bool` | `false` | Create the window hidden. A module shows it later. |

## Application

| Method | Description |
|--------|-------------|
| `T &add_module<T>(args...)` | Creates a module and returns it. Call before `run()`. |
| `void run()` | Starts the main loop. Returns when the window closes. |
| `void close()` | Stops the main loop. |

## Main loop

Frames are rendered on demand. When nothing requests a frame, the loop sleeps until the next input event. Call `Foundation::FrameScheduler::get()->request_frame()` whenever something needs to be redrawn, or every frame if it animates.

Each frame:

1. Window events are dispatched to modules (`on_event`).
2. `on_pre_render(delta_time)` runs on every module.
3. The render pipeline renders the scene and the frame is presented.

---

# IModule

`#include "Aquila/Application/IModule.h"`

Base class for everything you plug into the application. Override only what you need.

```cpp
class MyModule final : public Aquila::Application::IModule {
  public:
	void on_attach(Aquila::Application::EngineContext &engine) override {
		m_engine = &engine;
	}

	void on_event(Aquila::Platform::Events::Event &event) override {
		Aquila::Platform::Events::EventDispatcher dispatcher(event);
		dispatcher.dispatch<Aquila::Platform::Events::KeyPressedEvent>([](auto &key) {
			return key.get_key_code() == Aquila::Platform::Events::KeyCode::Space;
		});
	}

  private:
	Aquila::Application::EngineContext *m_engine = nullptr;
};
```

| Method | Called |
|--------|--------|
| `on_attach(EngineContext &engine)` | Once, when the scene and rendering exist. Keep a pointer to `engine` if you need it later. |
| `on_detach()` | Once, on shutdown, in reverse attach order. The GPU is idle. |
| `on_pre_render(F32 delta_time)` | Every frame, before rendering. |
| `on_event(Event &event)` | For every window and input event. |
| `on_resize(Uint32 width, Uint32 height)` | When the main window is resized. |
| `on_render_resize(Uint32 width, Uint32 height)` | When the render output is resized (see `request_render_resize`). |

---

# EngineContext

`#include "Aquila/Application/EngineContext.h"`

The only engine surface a module sees.

| Method | Returns |
|--------|---------|
| `get_window()` | The main `Window` |
| `get_context()` | The `GFX::GfxContext`, used to create GPU resources |
| `get_scene()` | The active `SceneManagement::Scene` |
| `get_render_pipeline()` | The `Rendering::RenderPipeline` |
| `get_renderer()` | The 3D `Rendering::Renderer`. Add your own rendering systems here. |
| `get_overlay_renderer()` | The `Rendering::OverlayRenderer`, which runs 2D rendering systems such as the UI |
| `get_object_picking()` | The `Rendering::ObjectPickingSystem` |
| `get_render_output()` | The scene color texture the pipeline renders into |
| `get_window_host()` | `Rendering::IRenderWindowHost`, for opening extra OS windows |
| `request_render_resize(width, height)` | Renders at this size instead of the window size, for example to match a viewport panel |
| `request_close()` | Closes the application |

---

# Events

`#include "Aquila/Platform/Events/Event.h"`

`EventDispatcher::dispatch<T>(func)` calls `func` only if the event is a `T`. Return `true` from `func` to mark the event as handled.

| Event | Header | Data |
|-------|--------|------|
| `KeyPressedEvent`, `KeyReleasedEvent`, `KeyTypedEvent` | `InputEvent.h` | `get_key_code()` |
| `MouseButtonPressedEvent`, `MouseButtonReleasedEvent` | `InputEvent.h` | Button and position |
| `MouseMovedEvent`, `MouseScrolledEvent` | `InputEvent.h` | Position or scroll offset |
| `WindowResizeEvent`, `ViewportResizeEvent` | `WindowEvent.h` | `get_width()`, `get_height()` |
| `WindowCloseEvent`, `WindowFocusEvent` | `WindowEvent.h` | |

# Input

`#include "Aquila/Platform/Input.h"`

Polling instead of events.

| Function | Description |
|----------|-------------|
| `Platform::Input::is_key_pressed(KeyCode key)` | Is the key held down |
| `Platform::Input::is_mouse_button_pressed(MouseButton button)` | Is the button held down |
| `Platform::Input::get_mouse_position()` | Cursor position in window pixels |
