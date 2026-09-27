# UI Manual

How the UI works, where your UI should live, and how to build it without surprises. The widget and class reference is on the [UI](UI) page.

Related pages:
- [UI Layout and Styles](UI-Layout-and-Styles): sizing, alignment, every style property and what doesn't work
- [UI Layout Files](UI-Layout-Files): building UI from `.aqlayout` XML
- [UI Custom Widgets](UI-Custom-Widgets): writing your own widget

## How it works

The UI is a tree of `View` objects that stays alive between frames. You create views once and change them. You never redraw anything by hand.

When you change something, the view marks itself dirty, and the next frame runs only the steps that are needed:

```
change -> style -> layout -> draw -> screen
```

| Step | What happens | Triggered by |
|------|--------------|--------------|
| Style | Matches stylesheet rules against each view and computes its final style | `add_class`, `remove_class`, `set_style`, `set_enabled`, hover, press, focus, new children |
| Layout | Computes position and size of every view, like flexbox | A style change that affects size, `set_text`, adding or removing views, resizing the window |
| Draw | Rebuilds the draw commands of the views that changed | Any of the above, or `queue_redraw()` |

Every one of these requests a frame for you. Changing UI from code never needs `request_frame()`.

## Canvases and layers

A canvas is one UI tree with its own stylesheet. There are four, drawn in this order:

| Layer | Drawn | Use it for |
|-------|-------|------------|
| `WorldSpace` | Into the scene image, before the final blit | UI tied to objects in the scene |
| `ScreenCamera` | Into the scene image, on top of `WorldSpace` | HUD that should look like part of the render |
| `Editor` | On the window, over the rendered image | The editor |
| `ScreenOverlay` | On the window, over everything, including the editor | Your tools, menus and overlays |

Input goes the other way: `ScreenOverlay` first, down to `WorldSpace`. The first canvas that uses an event marks it handled and the lower ones don't see it. Clicks on an empty part of a canvas go through to the canvas below.

Each canvas has its own stylesheet. The editor loads its stylesheets into all four canvases. Without the editor, every canvas starts empty until you load styles into it.

## Where your UI should go

| You are | Put your UI | Because |
|---------|-------------|---------|
| A module running inside the editor | The `ScreenOverlay` canvas for overlays, or an [editor window](Editor) for a docked panel | `ScreenOverlay` draws above the editor and gets input first. The editor has already loaded its styles into it. |
| A standalone app without the editor | The `ScreenOverlay` canvas, through your own `UIHost` | It draws crisp over the final image and gets input first |

### Inside the editor

The editor already runs the UI. Get the overlay canvas and add a floating panel:

```cpp
using namespace Aquila::UI;
using namespace Aquila::UI::Core;

Canvas &canvas = CanvasManager::get()->get_layer(UILayer::ScreenOverlay);

auto panel = std::make_unique<View>();
panel->add_class("my-panel");
FloatingConfig floating;
floating.attach_to = FloatingAttachTo::Root;
floating.element_point = FloatingAttachPoint::RightTop;
floating.parent_point = FloatingAttachPoint::RightTop;
floating.offset = { -16.F, 48.F };
floating.z_index = 20;
panel->set_floating(floating);

m_panel = canvas.get_root()->add_child(std::move(panel));
```

Add your style rules with `UI::StyleParser::LoadString(css, canvas.get_style_sheet(), false)` followed by `canvas.reload_styles()`. The `false` keeps the editor's rules. F6 reloads the editor stylesheets into every canvas and drops rules added this way, so add them again if you rely on F6.

### Standalone

You set up three things the editor normally does for you: fonts, the UI host, and a stylesheet.

```cpp
#include "Aquila/UI/Core/FontManager.h"
#include "Aquila/UI/Core/UIHost.h"
#include "Aquila/UI/Style/StyleParser.h"

void HudModule::on_attach(Application::EngineContext &engine) {
	UI::Core::FontManager::get().initialize(engine.get_context(), {});

	m_ui = std::make_unique<UI::Core::UIHost>(UI::Core::UIHostDesc{
		.overlay_renderer = engine.get_overlay_renderer(),
		.width = engine.get_window().get_width(),
		.height = engine.get_window().get_height(),
	});

	UI::Core::Canvas &canvas = m_ui->get_canvas(UI::Core::UILayer::ScreenOverlay);
	UI::StyleParser::load_files(std::array<std::string, 2>{ "/resources/Engine/UI/tokens.aqstyle",
															  "/resources/Engine/UI/widgets.aqstyle" },
								canvas.get_style_sheet());
	UI::StyleParser::load_file("/app/hud.aqstyle", canvas.get_style_sheet());
	build(canvas.get_root());
}

void HudModule::on_pre_render(F32 delta_time) {
	m_ui->update(delta_time);
}

void HudModule::on_event(Platform::Events::Event &event) {
	m_ui->on_event(event);
}

void HudModule::on_detach() {
	m_ui.reset();
}
```

- `load_files` clears the stylesheet first, then loads every file. `load_file` adds to it. Load the base files first.
- `tokens.aqstyle` and `widgets.aqstyle` give you the editor look, the `.hidden` rule and a font on every widget. Without them, text doesn't draw: a widget draws text only when its style sets `font-family` or you call `set_font` on it.
- There can be only one `UIHost` per application. It owns the canvases. The editor creates one, so don't create another when the editor is loaded.

## A complete example

A small panel that shows the entity count and lets you toggle the grid. It runs inside the editor.

```cpp
class StatsModule final : public Aquila::Application::IModule {
  public:
	void on_attach(Aquila::Application::EngineContext &engine) override {
		using namespace Aquila::UI;
		using namespace Aquila::UI::Core;
		m_engine = &engine;
		Canvas &canvas = CanvasManager::get()->get_layer(UILayer::ScreenOverlay);

		Aquila::UI::StyleParser::LoadString(R"(
			.stats { flex-direction: column; gap: 6px; padding: 10px; width: 180px;
			         background-color: var(--bg-panel); border-radius: 6px; }
		)", canvas.get_style_sheet(), false);
		canvas.reload_styles();

		auto panel = std::make_unique<View>();
		panel->add_class("stats");
		FloatingConfig floating;
		floating.attach_to = FloatingAttachTo::Root;
		floating.element_point = FloatingAttachPoint::RightBottom;
		floating.parent_point = FloatingAttachPoint::RightBottom;
		floating.offset = { -16.F, -48.F };
		panel->set_floating(floating);

		m_count = panel->add_child<Label>();

		auto *grid = panel->add_child<Checkbox>();
		grid->set_value(engine.get_render_pipeline().get_settings().show_grid);
		grid->on_changed.connect([this](const bool &on) {
			m_engine->get_render_pipeline().get_settings().show_grid = on;
			Aquila::Foundation::FrameScheduler::get()->request_frame();
		});

		m_panel = canvas.get_root()->add_child(std::move(panel));
	}

	void on_pre_render(F32) override {
		const auto count = m_engine->get_scene().get_entity_manager()->get_all_with<TransformComponent>().size();
		m_count->set_text("Entities: " + std::to_string(count));
	}

	void on_detach() override {
		auto &canvas = Aquila::UI::Core::CanvasManager::get()->get_layer(Aquila::UI::Core::UILayer::ScreenOverlay);
		canvas.get_root()->remove_child(m_panel);
	}

  private:
	Aquila::Application::EngineContext *m_engine = nullptr;
	Aquila::UI::Core::View *m_panel = nullptr;
	Aquila::UI::Core::Label *m_count = nullptr;
};
```

Things to notice:
- `set_text` with the same text does nothing, so calling it every frame is fine.
- Changing render settings is not a UI change, so the checkbox requests a frame itself.
- The panel is removed in `on_detach`, because the canvas outlives the module.

## Ownership and lifetime

- A parent owns its children. `add_child` returns a raw pointer that stays valid until the view is removed or its parent is destroyed.
- `remove_child(view)` destroys the view and everything under it. `detach_child(view)` removes it and hands it back as a `Unique<View>`, so you can re-add it elsewhere.
- If you keep a pointer to a view someone else might remove, store a `ViewRef` instead. `ViewRef::get()` returns `nullptr` once the view is gone.
- Never remove a view from inside its own signal, for example a button removing itself in `on_click`. Set a flag and remove it in `on_pre_render`.
- Views you add to a canvas outlive your module unless you remove them. Remove them in `on_detach`, and don't leave signals connected that capture `this`.
- Everything is on the main thread.

## Input

| What | Rule |
|------|------|
| Mouse press | Goes to the deepest view under the cursor, which also takes keyboard focus. Presses don't bubble to parents. |
| A widget with children | Call `set_input_leaf(true)` on it to receive presses on its children as well. |
| Views that must not block the mouse | `set_skip_hit_test(true)` |
| Hover | `on_mouse_enter` / `on_mouse_leave`, and the `:hover` style. Moves without a button held are not delivered. |
| Dragging | While the left button is held, the pressed view gets `on_mouse_move`. |
| Keys and typed text | Go to the focused view. When a view is focused, keys are marked handled, so modules after the UI don't see them. |
| Scroll | Goes to the view under the cursor, then up its parents until one returns `true` from `on_scroll`. Otherwise it scrolls the nearest `overflow: scroll` container. |
| Click outside a popup | Closes it |

Your module still receives every event. Check `event.handled` first so you don't react to clicks meant for the UI.

## Show, hide, disable

| Call | Effect |
|------|--------|
| `set_hidden(true)` | Adds the class `hidden`. It only hides the view if your stylesheet has `.hidden { display: none; }`. `tokens.aqstyle` has it. |
| `display: none` in a style | Removes the view from layout and drawing |
| `set_enabled(false)` | Ignores input and matches `:disabled` |

## Debugging

- Window, UI inspector: pick any view on screen and see its tree, classes, computed style and rectangle.
- Window, Widget gallery: every widget with its default style.
- F6 reloads the editor stylesheets, F5 the editor layout.
- Unknown XML attributes and bad style values are logged.

## What you can't do

- Use descendant or compound selectors (`.panel .title`, `Button.primary`). One selector per rule. See [UI Layout and Styles](UI-Layout-and-Styles).
- Space items apart with `justify-content: space-between`, or weight growing siblings differently.
- Share a stylesheet between canvases. Load it into each one.
- Create a second `UIHost`.
- Get mouse moves on a view without a button held.
