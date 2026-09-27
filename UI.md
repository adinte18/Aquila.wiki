# UI

Namespace `Aquila::UI::Core`, headers in `Aquila/UI/`.

This is the reference. For how it all works and what to watch out for, start with the [UI Manual](UI-Manual).

The UI is a tree of views. You build it in code or load it from an `.aqlayout` XML file, style it with `.aqstyle` files that look like CSS, and it lays itself out like flexbox. It only redraws what changed.

```cpp
using namespace Aquila::UI::Core;

View *root = canvas.get_root();
auto *panel = root->add_child<View>();
panel->add_class("panel");

auto *label = panel->add_child<Label>();
label->set_text("Exposure");

auto *exposure = panel->add_child<DragFloat>();
exposure->set_range(0.F, 10.F);
exposure->on_changed.connect([](float value) { AQUILA_LOG_INFO("exposure {}", value); });

auto *reset = panel->add_child<Button>();
reset->set_text("Reset");
reset->on_click.connect([exposure] { exposure->set_value(1.F); });
```

## Setup

Where your UI goes and how to set it up depends on whether the editor is loaded. Read [UI Manual](UI-Manual) first. In short:

- Inside the editor, add views to `CanvasManager::get()->get_layer(UILayer::ScreenOverlay)`. It draws above the editor and the editor has loaded its styles into it.
- Standalone, initialize `FontManager`, create one `UIHost`, load stylesheets into your canvas, and call `update` and `on_event` from your module.

## Layers

Each layer is a separate `Canvas` with its own tree and stylesheet. Get one with `ui_host.get_canvas(layer)` or `CanvasManager::get()->get_layer(layer)`.

| Layer | Drawn |
|-------|-------|
| `UILayer::WorldSpace` | Into the scene image, for UI attached to objects |
| `UILayer::ScreenCamera` | Into the scene image, on top of it |
| `UILayer::Editor` | The editor itself |
| `UILayer::ScreenOverlay` | Over everything, including the editor |

## Canvas

| Method | Description |
|--------|-------------|
| `get_root()` | Root view. Add your views to it. |
| `get_style_sheet()` | The stylesheet for this canvas |
| `reload_styles()` | Re-applies styles after the stylesheet changed |
| `scroll_into_view(view)` | Scrolls the nearest scroll view to show `view` |

## Layout files

```xml
<View id="tools">
    <Label>Exposure</Label>
    <DragFloat id="exposure"/>
    <Button class="primary" on-click="exposure.reset">Reset</Button>
</View>
```

```cpp
LayoutLoader loader;
loader.register_font("regular", font);
loader.register_command("exposure.reset", [this] { reset_exposure(); });

Unique<View> tools = loader.load_file("tools.aqlayout");
DragFloat *exposure = tools->find_by_id<DragFloat>("exposure");
canvas.get_root()->add_child(std::move(tools));
```

Elements use widget class names. `id` and `class` work as in HTML. `on-click` calls a registered command.

| LayoutLoader method | Description |
|---------------------|-------------|
| `load_file(path)` | Builds a view tree from a file |
| `register_command(name, func)` | Makes `name` usable in `on-click` |
| `register_widget(type, factory)` | Makes your own widget usable as an element |
| `register_font(name, font)`, `set_default_font(font)` | Fonts for text |
| `register_texture_cache(cache)` | Lets layouts reference images |

## Style files

```css
:root {
    --accent: #4a9eff;
}

#tools {
    flex-direction: column;
    gap: 6px;
    padding: 8px;
}

.primary {
    background-color: var(--accent);
    border-radius: 4px;
    transition: 80ms ease-out;
}

.primary:hover {
    background-color: #6bb1ff;
}
```

Load them with `UI::StyleParser::load_file(path, canvas.get_style_sheet())`, then `canvas.reload_styles()`.

Selectors: element type, `#id`, `.class`. Pseudo classes: `:hover`, `:pressed`, `:focus`, `:disabled`. Variables with `--name` and `var(--name)`. Sizes in `px`, `%` or `grow`.

## View

`#include "Aquila/UI/Core/View.h"`

Base of every widget.

| Method | Description |
|--------|-------------|
| `add_child<T>(args...)` | Creates a child and returns it |
| `add_child(Unique<View>)` | Adds an existing view |
| `remove_child(child)` | Destroys a child |
| `detach_child(child)` | Removes a child and gives it back to you |
| `find_by_id<T>(id)` | Searches the subtree |
| `get_parent()`, `get_children()` | Tree access |
| `set_id(id)`, `add_class(name)`, `remove_class(name)`, `set_class(name, enabled)` | Style hooks |
| `set_hidden(bool)`, `is_visible()` | Show or hide |
| `set_enabled(bool)`, `is_enabled()` | Disabled views ignore input and match `:disabled` |
| `set_tooltip(text)` | Hover tooltip |
| `request_focus()`, `is_focused()` | Keyboard focus |
| `is_hovered()`, `is_pressed()` | Input state |
| `get_absolute_rect()` | Position and size on screen |

| Signal | Fired |
|--------|-------|
| `on_pressed(Vec2)` | Mouse press |
| `on_context_menu(Vec2)` | Right click |
| `on_mouse_entered()`, `on_mouse_left()` | Hover starts or ends |

For your own widget, derive from `View` and override `on_draw_self`, `on_mouse_press`, `on_key_press`, `on_update` and the other `on_` hooks you need.

## Widgets

Headers in `Aquila/UI/Widgets/`.

| Widget | Main API |
|--------|----------|
| `Label` | `set_text` |
| `Button` | `set_text`, `set_icon`, `set_shortcut`, signal `on_click()` |
| `Checkbox` | `set_value`, `get_value`, signal `on_changed(bool)` |
| `Toggle` | `set_value`, `get_value`, signal `on_changed(bool)` |
| `DragFloat` | `set_value`, `set_range`, `set_speed`, `set_precision`, `set_suffix`, `set_slider`, signal `on_changed(float)` |
| `DragInt` | Same as `DragFloat`, rounded |
| `Slider` | `set_value`, `set_range`, `set_step`, signal `on_changed(float)` |
| `NumberInput` | `set_value`, `get_value`, signal `on_value_changed(F64)` |
| `VecField` | Edits a `Vec2`, `Vec3` or `Vec4`, signal `on_changed(value)` |
| `TextInput` | `set_text`, `set_placeholder`, signals `on_changed(text)`, `on_submit(text)` |
| `Dropdown` | `add_option(value, label, icon)`, `set_value`, signal `on_changed(value)` |
| `ColorPicker` | `set_value(Vec4)`, `get_value`, signal `on_changed(Vec4)` |
| `Image` | `set_texture`, `set_tint`, `set_uv_region` |
| `ProgressBar` | `set_value` from 0 to 1 |
| `Separator` | `set_vertical` |
| `ScrollView` | Scrolls its children |
| `TabView` | `set_active_tab`, signal `on_tab_changed(int)` |
| `Collapsible` | `set_title`, `set_expanded`, signal `on_toggled(bool)` |
| `TreeView` | Hierarchical list |
| `ListBox` | Selectable list |
| `Popup`, `PopupMenu`, `Tooltip` | Floating views |
| `Menubar` | Application menu bar |
| `PropertyGrid` | Label and value rows, `set_split(true)` for aligned columns |
| `ReflectedPropertyGrid` | Builds a `PropertyGrid` from reflected properties, see [Components](Components) |
| `OverlayToolbar` | Toolbar that docks to the nearest edge of its parent |
| `DockSpace`, `DockPanel` | Docking layout used by the editor |
