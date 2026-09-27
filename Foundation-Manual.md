# Foundation Manual

How the basic building blocks behave: ownership, signals, frames, logging, singletons, timing and reflection. Everything in Aquila uses them, so the rules here apply everywhere. The function list is on the [Foundation](Foundation) page, vectors and matrices on [Math](Math).

Foundation has no GPU, no window and no files. If your code needs none of those, it belongs here or next to it.

## Who owns what

Aquila uses three kinds of pointers, and each one says something about ownership.

| You see | It means | Example |
|---------|----------|---------|
| `Unique<T>` | You own it. It dies with you. | A module's `Unique<UIHost>` |
| `Ref<T>` | Shared. It dies with the last `Ref`. | Every GPU object, meshes, materials |
| `T *` or `T &` | Someone else owns it. Don't delete it. | `add_child` returns `View *`, `EngineContext` returns references |

Rules:

- Anything `EngineContext` gives you lives as long as the application. You can keep the reference from `on_attach` until `on_detach`.
- A raw pointer you got from someone else can dangle. For views, keep a `ViewRef` instead, see the [UI Manual](UI-Manual).
- GPU objects are `Ref` because the GPU may still be using them after you drop them. Dropping your `Ref` is always safe, the object is destroyed once the GPU is done.
- Release what you own in `on_detach`, in reverse order of creation. The GPU is idle at that point.

## Signals

A `Signal` is a list of callbacks. Widgets, components and the editor use them for everything that "happens".

```cpp
struct Health {
	F32 value = 100.F;
	Signal<void(F32)> on_changed;

	void damage(F32 amount) {
		value -= amount;
		on_changed(value);
	}
};

Health health;
auto connection = health.on_changed.connect([](F32 value) { AQUILA_LOG_INFO("health {}", value); });
health.damage(10.F);
health.on_changed.disconnect(connection);
```

`Signal` is in the global namespace, include `Aquila/Foundation/Signal.h`.

### Connection lifetime

A callback lives until you disconnect it or the signal is destroyed. If the callback captures `this` and you are destroyed first, the next emit calls into freed memory.

```cpp
class HealthBar {
  public:
	explicit HealthBar(Health &health) : m_health(health) {
		m_connection = m_health.on_changed.connect([this](F32 value) { set_fill(value / 100.F); });
	}

	~HealthBar() { m_health.on_changed.disconnect(m_connection); }

  private:
	Health &m_health;
	Signal<void(F32)>::Connection m_connection;
};
```

Editor windows do this for you: `listen(signal, slot)` disconnects when the window closes. See [Editor](Editor).

### What you can't do

| Don't | Because | Instead |
|-------|---------|---------|
| Connect to or disconnect from a signal inside one of its own callbacks | The list is changed while it is being walked | Set a flag and do it after the emit, or in the next `on_pre_render` |
| Copy an object that has a signal and expect a clean copy | The copy has the same callbacks | Clear the copy's signal, or don't copy |
| Emit before your object is consistent | Listeners read you back from inside the callback | Change all state first, emit last |

`set(slot)` replaces every callback with one. Use it only for signals that are meant to have one listener.

## Frames

Aquila doesn't render in a loop. It sleeps until something asks for a frame, so an idle editor uses no CPU or GPU.

```cpp
Foundation::FrameScheduler::get()->request_frame();
```

What happens:

1. The loop checks whether a frame was requested. If not, it sleeps until the next window event.
2. Events are dispatched to modules (`on_event`).
3. If a frame was requested, every module gets `on_pre_render(delta_time)`, then the scene renders and is presented.

So `on_pre_render` only runs when a frame is rendered. It is not a tick.

| Something changed because of | Do you need `request_frame()`? |
|------------------------------|-------------------------------|
| A key press or mouse click | No, those request a frame themselves |
| Mouse movement or scrolling | Yes, if it changes what is drawn. The UI and camera controller do it for you. |
| UI changes from code | No, the UI requests it |
| Changing a component, a light, a material | Yes |
| An animation, a simulation, anything that moves by itself | Yes, every frame in `on_pre_render` while it runs |
| A background thread finished | Yes, but from the main thread |

A simulation that runs continuously:

```cpp
void SimulationModule::on_pre_render(F32 delta_time) {
	if (!m_running) {
		return;
	}
	step(delta_time);
	Foundation::FrameScheduler::get()->request_frame();
}
```

Stop requesting frames when you are done, otherwise the app renders flat out forever.

`delta_time` is the time since the last rendered frame. After the app sat idle it can be large. Clamp it if your code can't handle a big step, for example with `Math::min(delta_time, 1.F / 30.F)`.

## Logging

```cpp
AQUILA_LOG_INFO("Loaded {} meshes in {:.1f} ms", count, milliseconds);
AQUILA_LOG_WARNING("Texture {} is not a power of two", path);
AQUILA_LOG_ERROR("Shader failed: {}", error);
```

Include `Aquila/Foundation/Macros.h`. Formatting is `std::format`.

| Level | Use for | Shown by default |
|-------|---------|-----------------|
| Trace | Very noisy details | No |
| Debug | Developer details | Debug builds only |
| Info | Things the user may care about | Yes |
| Warning | Something is off, but it still works | Yes |
| Error | Something failed | Yes, on stderr |
| Critical | The app can't continue | Yes, on stderr |

- A format string that doesn't match its arguments throws `std::format_error` at run time. Check your `{}` count.
- Change the level with `Foundation::Logger::set_log_level(Foundation::LogLevel::Warning)`. It is global.
- Inside the editor, the console shows every line.

The log writes to one sink. Without one it writes to stdout and stderr. You can capture it, for example in a test:

```cpp
std::ostringstream captured;
Foundation::Logger::set_sink(&captured);
run_the_thing();
Foundation::Logger::set_sink(nullptr);
```

Only do this in tests and tools without the editor. The editor console is itself the sink: replacing it takes the lines away from the console, and setting it back to `nullptr` disconnects the console for good. Put the level back too if you changed it, it stays changed for everything that runs after you.

## Asserts

```cpp
AQUILA_ASSERT(index < m_items.size(), "Item index out of range");
```

An assert that fails prints the condition, message and file, then terminates the app. It is active in every build, Release included.

Use it for programmer mistakes: a broken invariant, a call in the wrong order, a null that can't happen. Never for things a user can cause, like a missing file or a bad shader. Log those and carry on.

## Singletons

A singleton is one global instance you reach with `Type::get()`. Aquila has a few:

| Singleton | Exists from | Until |
|-----------|-------------|-------|
| `Foundation::Profiler` | Application construction | Application destruction |
| `Platform::Filesystem::VirtualFileSystem` | Application construction | Application destruction |
| `Foundation::FrameScheduler` | `app.run()`, before any module attaches | After every module detached |
| `Graphics::MaterialFactory` | `app.run()`, before any module attaches | After every module detached |
| `Graphics::Shader::ShaderHotReload` | `app.run()`, before any module attaches | After every module detached |
| `UI::Core::CanvasManager` | When a `UIHost` is created | When the `UIHost` is destroyed |

All of them are safe to use between `on_attach` and `on_detach`. Before `app.run()`, only the first two exist.

Singletons live inside the engine library, so a module in another executable or library sees the same instance as the engine.

### Your own

Prefer passing references. A singleton is only worth it when many unrelated places need the same object and threading a reference through is worse.

```cpp
class MaterialLibrary : public Foundation::Singleton<MaterialLibrary> {
  public:
	Ref<Graphics::Material> find(std::string_view name);

  private:
	friend class Foundation::Singleton<MaterialLibrary>;
	MaterialLibrary() = default;
};

void MyModule::on_attach(Application::EngineContext &engine) {
	MaterialLibrary::init();
}

void MyModule::on_detach() {
	MaterialLibrary::shutdown();
}
```

- `init(args...)` forwards `args` to the constructor. Calling it twice asserts.
- `get()` before `init()` or after `shutdown()` asserts.
- Keep the constructor private and befriend `Singleton<T>`, so nobody makes a second one.

## Timing

```cpp
Foundation::Stopwatch stopwatch;
do_work();
AQUILA_LOG_INFO("took {:.2f} s", stopwatch.get_elapsed_time());
```

| Tool | Gives you |
|------|-----------|
| `Stopwatch` | `get_elapsed_time()` since `start()`, and `get_delta_time()` between `tick()` calls |
| `Foundation::now()` | A `TimePoint` |
| `elapsed_seconds(a, b)`, `elapsed_milliseconds(a, b)` | Time between two points |

For time per frame, use the `delta_time` you get in `on_pre_render` instead of your own stopwatch.

## Profiling

```cpp
void Terrain::rebuild() {
	PROFILE_SCOPE("Terrain::rebuild");
	...
}
```

The section is timed until the end of the enclosing block. The application opens and closes the frame for you.

- Only one `PROFILE_SCOPE` per block. Two in the same block don't compile. Open an inner `{ }` for the second one.
- `PROFILE_FUNCTION()` uses the function name.
- Read results with `Foundation::Profiler::get()->get_section_stats("Terrain::rebuild", entry)`. `entry` has `avg_duration`, `min_duration`, `max_duration` and the last 60 durations in `recent_durations`.

For GPU time per render pass, see the GPU timings in the [Rendering](Rendering) page.

## Reflection

Reflection describes the fields of a type so tools can show and edit them without knowing the type. The inspector uses it for components, see [Components](Components).

You can use it for any struct, for example settings of your own:

```cpp
struct WaterSettings {
	F32 wave_height = 0.5F;
	Vec3 color = { 0.1F, 0.3F, 0.5F };
	bool foam = true;
};

Reflection::TypeInfo water_type("Water");
Reflection::TypeBuilder<WaterSettings>(water_type)
	.property("Wave Height", &WaterSettings::wave_height, { .min = 0.F, .max = 4.F, .unit = "m" })
	.property("Color", &WaterSettings::color, { .color = true })
	.property("Foam", &WaterSettings::foam);
```

Then show it in the UI. A `ReflectedPropertyGrid` fills a `PropertyGrid` view with one row per property and keeps them in sync:

```cpp
auto *rows = panel->add_child<UI::Core::PropertyGrid>();
m_water_grid = std::make_unique<UI::Core::ReflectedPropertyGrid>(*rows, water_type, &engine.get_context());
m_water_grid->bind(&m_settings, [this] { apply_water(); });
```

- Supported field types are `bool`, integers, floats, `Vec2`, `Vec3`, `Vec4`, `std::string` and enums. An enum needs `.options({...})` right after its property to get names.
- The `TypeInfo` must outlive every grid that uses it. Keep it next to the data, or static.
- `bind` stores a raw pointer to your instance. Bind again, or remove the grid, before the instance goes away.
- Call `m_water_grid->refresh()` after you change the values from code.
- Destroy the `ReflectedPropertyGrid` before the `PropertyGrid` view it fills.

## Small helpers

| Helper | Use it for |
|--------|-----------|
| `UUID` | Stable ids for things you save. `UUID::from_filepath(path)` gives the same id for the same path every run. |
| `DirtySet<Key>` | Remembering which keys changed since the last update, in the order they changed |
| `ComputedCache<Key, Value>` | Caching an expensive result per key, with `invalidate(key)` cascading to keys that depend on it |
| `SharedConstants` | Engine limits: `MAX_FRAMES_IN_FLIGHT`, `MAX_LIGHTS`, `MAX_QUADS`, ... Check here before you wonder why the 257th light doesn't show. |

```cpp
Foundation::ComputedCache<std::string, Ref<Graphics::Material>> cache;
const Ref<Graphics::Material> &material = cache.get("water", [&] { return build_water_material(); });
cache.invalidate("water");
```
