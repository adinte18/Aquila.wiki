# Getting Started

## Requirements

- CMake 3.26+, Ninja, clang
- The LunarG Vulkan SDK (it ships the Slang shader compiler). On Linux, configure offers to download it.

## Build

```sh
cmake --preset editor-debug
cmake --build build/editor-debug
```

| Preset | Builds |
|--------|--------|
| `editor-debug`, `editor-release`, `editor-relwithdebinfo` | Engine, editor and tests |
| `engine-debug`, `engine-release`, `engine-relwithdebinfo` | Engine only |

The default build target also runs every test suite.

| Target | What it is |
|--------|------------|
| `AquilaEngine` | A bare application with an empty scene |
| `AquilaEditor` | The application plus the editor module ("Aquila Studio") |

## Your first module

Everything you add to Aquila is a module. A module gets callbacks from the main loop and access to the engine through `EngineContext`.

```cpp
#include "Aquila/Application/ApplicationNew.h"
#include "Aquila/Application/EngineContext.h"
#include "Aquila/Foundation/FrameScheduler.h"
#include "Aquila/Scene/DefaultScenes.h"

using namespace Aquila;

class HelloModule final : public Application::IModule {
  public:
	void on_attach(Application::EngineContext &engine) override {
		SceneManagement::populate_demo_scene(engine.get_scene(), engine.get_context(), 16.F / 9.F);
	}

	void on_pre_render(F32 delta_time) override {
		m_time += delta_time;
		Foundation::FrameScheduler::get()->request_frame();
	}

  private:
	F32 m_time = 0.F;
};

int main() {
	ApplicationSpec spec;
	spec.name = "Hello Aquila";

	Application::Application app(spec);
	app.add_module<HelloModule>();
	app.run();
}
```

Aquila only renders a frame when something asks for one, so the window sits idle until input arrives. Requesting a frame from `on_pre_render` keeps it running every frame, which is what you want for anything animated.

Link it against the engine:

```cmake
add_executable(Hello main.cpp)
aquila_link_engine(Hello)
```

Next: the [Manual](Manual) walks through modules, UI and render passes. [Application](Application) lists every hook, [Scene](Scene) shows how to create entities.
