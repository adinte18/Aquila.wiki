# UI Layout Files

Build a view tree from an `.aqlayout` XML file instead of code. The structure lives in the file, the looks in a stylesheet, the behaviour in C++. Part of the [UI Manual](UI-Manual).

```xml
<View id="exposure-panel" class="panel">
    <Label class="panel-title">Exposure</Label>
    <DragFloat id="exposure"/>
    <View class="panel-row">
        <Button class="primary" on-click="exposure.reset">Reset</Button>
        <Button on-click="exposure.close" tooltip="Close the panel">Close</Button>
    </View>
</View>
```

```cpp
UI::Core::LayoutLoader loader;
loader.register_font("regular", UI::Core::FontManager::get().get_font("regular"));
loader.register_command("exposure.reset", [this] { m_exposure->set_value(1.F); });
loader.register_command("exposure.close", [this] { m_close_requested = true; });

Unique<UI::Core::View> panel = loader.load_file("/resources/MyTool/exposure.aqlayout");
m_exposure = panel->find_by_id<UI::Core::DragFloat>("exposure");
canvas.get_root()->add_child(std::move(panel));
```

## Loading

| Step | Why |
|------|-----|
| Register fonts before loading | Text elements get their font while loading |
| Register commands before loading | `on-click` is resolved while loading. An unknown command does nothing. |
| `load_file(path)` | Returns the root view, or `nullptr` on a parse error (logged) |
| `find_by_id<T>(id)` after loading | Get the widgets you need to talk to |
| `add_child` into a canvas | Nothing shows until the tree is in a canvas |

The file must have exactly one root element.

## Paths

Paths go through the virtual file system:

| Prefix | Folder |
|--------|--------|
| `/resources/` | The `Resources` folder of the repository |
| `/app/` | The folder of the running executable |
| `/shaders/` | `Engine/Shaders` |

A path without a leading `/` is relative to the file that is being loaded, so includes can use short names.

## Elements

`View`, `Label`, `Button`, `Image`, `IconLabel`, `Checkbox`, `Toggle`, `Slider`, `DragFloat`, `DragInt`, `NumberInput`, `TextInput`, `Dropdown`, `ScrollView`, `TabView`, `Collapsible`, `PropertyGrid`, `TreeView`, `Separator`, `ProgressBar`, `Popup`, `PopupMenu`, `Tooltip`.

Plus `Include`:

```xml
<View class="sidebar">
    <Include src="toolbar.aqlayout"/>
</View>
```

Anything else is an error, unless you register it (see below).

## Attributes

| Attribute | On | Effect |
|-----------|----|--------|
| `id` | Any | `set_id`. Must be unique inside the canvas. |
| `class` | Any | Space separated classes |
| `style` | Any | Inline declarations: `style="width: 200px; gap: 4px"` |
| `font` | Any | A registered font name for this element and its text |
| `tooltip` | Any | Hover text |
| `float-attach`, `float-element`, `float-parent`, `float-offset`, `float-z` | Any | Makes it floating, see [UI Layout and Styles](UI-Layout-and-Styles) |
| any style property | Any | `width="200px"` is the same as `style="width: 200px"` |
| `on-click` | `Button` | Calls a registered command |
| `src`, `uv`, `tint` | `Image`, `Button`, `Collapsible`, `Dropdown` | Image path, UV rectangle, tint color |
| `placeholder`, `variant`, `chevron` | `Dropdown` | |
| `variant`, `collapsible`, `reorderable` | `Collapsible` | |
| `value` | `ProgressBar` | |
| `vertical` | `Separator` | |

Text between tags becomes the element's text: `<Label>Exposure</Label>`, `<Button>Reset</Button>`.

Inline styles and attribute styles are the view's own style, so they beat every stylesheet rule. Prefer classes and keep inline styles for one-off tweaks.

## Your own elements

```cpp
loader.register_widget("Graph", [](std::string_view text, UI::Text::FontAtlas *font) -> Unique<UI::Core::View> {
	return std::make_unique<GraphView>();
});
```

After that `<Graph id="fps-graph" class="graph"/>` works. Standard attributes (`id`, `class`, styles, floating) apply automatically. For your own attributes, override `apply_xml_attribute(name, value, resolver)` in the widget and call the base for everything you don't handle. See [UI Custom Widgets](UI-Custom-Widgets).

## Rules

- Load, then look up by id, then keep the pointers. Don't search the tree every frame.
- Ids must be unique per canvas. Layout uses them internally, and duplicates confuse sizing and scrolling.
- In the editor, F5 reloads the editor's own layout only. Your files are loaded once, when your code loads them.
