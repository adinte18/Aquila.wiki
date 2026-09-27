# Editor

Namespace `Editor`, code in `Editor/`.

The editor is a module, `EditorModule`. Everything in it is a panel called an editor window, placed in a docking layout. Workspaces are saved layouts you switch between.

## Editor windows

A window builds its UI once and can update every frame.

```cpp
#include "Core/EditorWindow.h"

class StatsWindow final : public Editor::EditorWindow {
  public:
	using EditorWindow::EditorWindow;

	void build(Aquila::UI::Core::View &content) override {
		m_label = content.add_child<Aquila::UI::Core::Label>();
		listen(context().selection.on_changed, [this](Aquila::SceneManagement::Entity entity) {
			m_label->set_text(entity.exists() ? entity.get_name() : "Nothing selected");
		});
	}

  private:
	Aquila::UI::Core::Label *m_label = nullptr;
};
```

Register it from your module. Keep the editor module that `add_module` returns and hand it to yours:

```cpp
auto &editor = app.add_module<Editor::EditorModule>();
app.add_module<StatsModule>(editor);
```

```cpp
void StatsModule::on_attach(Aquila::Application::EngineContext &engine) {
	m_editor.add_window<StatsWindow>({ .id = "stats", .title = "Stats", .icon = "info", .group = "Diagnostics" });
}
```

It now shows up in the editor switcher of every panel. Registering before the editor has opened a project is fine: the window is added as soon as the editor UI exists. Icons are [Lucide](https://lucide.dev/icons) SVGs. Drop a new one into `Resources/Engine/UI/Icons` to use it.

## EditorWindow

`#include "Core/EditorWindow.h"`

| Method | Description |
|--------|-------------|
| `build(View &content)` | Build your UI into `content`. Called once. |
| `update(F32 delta_time)` | Called every frame while the window is open |
| `context()` | The `EditorContext` |
| `listen(signal, slot)` | Connects to a signal and disconnects when the window closes |
| `load_layout(file_name)` | Loads an `.aqlayout` from the editor layout folder |
| `overlay_root()` | Parent for popups. They are removed with the window. |

## EditorWindowType

| Member | Default | Description |
|--------|---------|-------------|
| `id` | | Unique id, also used in workspace layouts |
| `title` | | Tab title |
| `icon` | `"square"` | Icon file name without `.svg`, from `Resources/Engine/UI/Icons` |
| `group` | `"General"` | Section in the editor switcher |
| `single_instance` | `true` | Only one can be open |

## EditorContext

`#include "Core/EditorContext.h"`

| Member | Description |
|--------|-------------|
| `engine()` | The [EngineContext](Application) |
| `selection` | `EditorSelection`, see below |
| `tools` | Active transform tool, space and snapping |
| `camera()` | The viewport `CameraController` |
| `icon(name)` | Icon texture from `Resources/Engine/UI/Icons` |
| `load_layout(file_name)` | Loads an `.aqlayout` |
| `canvas()`, `layouts()`, `textures()` | The editor canvas, layout loader and texture cache |

## EditorSelection

| Method or signal | Description |
|------------------|-------------|
| `select(entity)`, `clear()` | Changes the selection |
| `get()`, `has()` | Current selection |
| `on_changed(Entity)` | Selection changed |
| `on_entity_created(Entity)` | An entity was created from the editor |
| `on_entity_modified(Entity)` | An edit finished, for example a gizmo drag was released |
| `on_entity_transformed(Entity)` | The transform is changing, every frame of a drag |
| `on_scene_replaced()` | A different scene was loaded |

## EditorModule

`#include "Core/EditorModule.h"`

| Method | Description |
|--------|-------------|
| `add_window<T>(EditorWindowType)` | Registers a window type |
| `add_window_type(EditorWindowType)` | Same, with your own `create` function |
| `add_workspace(name, layout)` | Registers a workspace and adds its tab |

## Workspaces

Named layouts. Built-in ones are registered in `EditorModule::register_workspaces()`, yours with `add_workspace`.

```cpp
using namespace Aquila::UI::Core::DockLayout;

m_workspaces->add("Scene", layout(row({
	{ 0.18F, tabs({ "hierarchy" }) },
	{ 0.60F, column({ { 0.74F, tabs({ "viewport" }) }, { 0.26F, tabs({ "console" }) } }) },
	{ 0.22F, tabs({ "inspector" }) },
})));
```

| Function | Description |
|----------|-------------|
| `row({ { size, node }, ... })` | Side by side. Sizes are fractions. |
| `column({ { size, node }, ... })` | Stacked |
| `tabs({ "id", ... }, active = 0)` | Windows as tabs, by id |
| `layout(root)` | Wraps the root node |

Switching workspace keeps the changes you made to the previous one. Resetting returns to the registered layout.
