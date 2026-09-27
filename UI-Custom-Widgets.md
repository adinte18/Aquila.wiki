# UI Custom Widgets

When no existing widget fits, derive your own. A widget is a `View` that draws itself, reacts to input and keeps some state. Part of the [UI Manual](UI-Manual).

## Pick a base class

| Base | Gives you | Use for |
|------|-----------|---------|
| `View` | Background, border, shadow, children, input hooks | Containers, displays |
| `Control` | `View` plus keyboard focus settings | Interactive widgets |
| `BaseField<T>` | `Control` plus a value: `get_value`, `set_value`, `set_value_without_notify`, `on_changed(T)` | Anything that edits one value |

## A complete widget

A horizontal meter from 0 to 1. Click or drag to set it.

```cpp
#include "Aquila/Foundation/Math/Math.h"
#include "Aquila/UI/Rendering/DrawList.h"
#include "Aquila/UI/Widgets/BaseField.h"

class Meter final : public Aquila::UI::Core::BaseField<F32> {
  public:
	Meter() {
		set_input_leaf(true);
		add_class("meter");
	}

	[[nodiscard]] std::string_view get_type_name() const override { return "Meter"; }

	[[nodiscard]] Vec2 get_intrinsic_size() const override { return { 160.F, 12.F }; }

	void on_mouse_press(Aquila::Platform::MouseButton button, Vec2 position) override {
		BaseField::on_mouse_press(button, position);
		if (button == Aquila::Platform::MouseButton::Left) {
			set_from(position);
		}
	}

	void on_mouse_move(Vec2 position) override {
		if (is_pressed()) {
			set_from(position);
		}
	}

	void on_draw_self(Aquila::UI::Rendering::DrawList &draw_list) override {
		BaseField::on_draw_self(draw_list);
		const Rect rect = get_absolute_rect();
		const auto &style = get_display_style();
		const Rect fill = { .position = rect.position, .size = { rect.size.x * get_value(), rect.size.y } };
		draw_list.draw_rect(fill, style.effective_accent_color(), style.border_radius, 0.F, Vec4(0.F), 2);
	}

  protected:
	void on_value_updated() override { queue_redraw(); }

	[[nodiscard]] F32 coerce(const F32 &value) const override { return Aquila::Math::clamp(value, 0.F, 1.F); }

  private:
	void set_from(Vec2 position) {
		const Rect rect = get_absolute_rect();
		set_value((position.x - rect.position.x) / Aquila::Math::max(rect.size.x, 1.F));
	}
};
```

```css
.meter {
    background-color: #2d2d2d;
    border-radius: 3px;
    accent-color: #4a9eff;
}

.meter:hover {
    background-color: #353535;
}
```

```cpp
auto *meter = panel->add_child<Meter>();
meter->on_changed.connect([](const F32 &value) { AQUILA_LOG_INFO("meter {}", value); });
```

## The pieces

### Construction

- `add_class("my-widget")` so the stylesheet can style it.
- `set_input_leaf(true)` if it has children or should receive clicks as one unit.
- Override `get_type_name()` so `Meter { }` works as a selector and the UI inspector shows a real name.
- Size comes from the stylesheet. If the widget has a natural size, return it from `get_intrinsic_size()`. It is used when `width` or `height` is `auto`.

### Drawing

Override `on_draw_self(DrawList &draw_list)` and call the base first: it draws the background, border and shadow from the style.

| Call | Draws |
|------|-------|
| `draw_rect(rect, color, radius, border_width, border_color, z)` | Filled, rounded, bordered rectangle |
| `draw_line(from, to, width, color, z)` | Line |
| `draw_point(position, size, color, z)` | Round dot, `size` pixels wide |
| `draw_image(rect, texture, tint, uv_min, uv_max, z)` | Texture |
| `draw_text(bounds, text, font, color, font_size, align, z, wrap)` | Text. Use `get_resolved_font()` and `get_display_style().font_size`. |
| `draw_shadow(rect, offset, blur, spread, color, radius, z)` | Soft shadow |
| `push_clip(rect)` / `pop_clip()` | Clip everything between them |

- Coordinates are canvas pixels. `get_absolute_rect()` is your box.
- `z` orders commands inside your widget. The base uses 0 for the shadow and 1 for the background, so draw at 2 and up.
- Take colors from `get_display_style()`, the style with transitions applied: `color`, `background_color`, `border_color`, `effective_accent_color()`. Then the widget follows the theme, `:hover` and transitions for free.
- Draw only inside your rectangle, or clip. Don't add children or change styles while drawing.
- Images: load them once with `TextureCache` (`load("/resources/...png")` or an `.svg`) and keep the pointer.

### Telling the UI what changed

| Something changed | Call |
|-------------------|------|
| Only how it looks, computed in `on_draw_self` | `queue_redraw()` |
| Its natural size, or its text | `invalidate_layout()` |
| A state the stylesheet should react to | `add_class`, `remove_class`, `set_class(name, on)`. Style, layout and redraw follow. |

Prefer classes over hard-coded colors: `set_class("meter-full", get_value() >= 1.F)` plus a `.meter-full` rule keeps the look in the stylesheet.

### Input

| Override | Called when | Remember |
|----------|-------------|----------|
| `on_mouse_press(button, position)` | Pressed on this widget | Call the base, it drives `:pressed` and the `on_pressed` signal |
| `on_mouse_release(button, position)` | Released | Call the base. A click is a release while `is_hovered()`. |
| `on_mouse_move(position)` | Mouse moves while this widget is pressed | Only during a press |
| `on_mouse_enter()`, `on_mouse_leave()` | Hover starts or ends | Call the base, it drives `:hover` |
| `on_key_press(key, mods)`, `on_key_release(key)` | A key while focused | A press focuses the widget. `request_focus()` to take focus from code. |
| `on_char_input(codepoint)` | Typed text while focused | |
| `on_scroll(delta)` | Wheel over the widget or its children | Return `true` to stop it bubbling |
| `on_focus_gained()`, `on_focus_lost()` | Focus changes | Call the base, it drives `:focus` |

### Every frame

A widget that animates on its own (a blinking cursor, a live graph) needs a tick:

```cpp
void on_focus_gained() override {
	Control::on_focus_gained();
	get_canvas()->register_tick(this);
}

void on_focus_lost() override {
	Control::on_focus_lost();
	get_canvas()->unregister_tick(this);
}

bool on_update(F32 delta_time) override {
	m_phase += delta_time;
	queue_redraw();
	return true;
}
```

Return `true` from `on_update` to get another frame. Unregister as soon as you don't need it, since a ticking widget keeps the app rendering every frame. Removing the widget unregisters it automatically.

### Drag and drop

- Source: set `m_is_draggable = true` in the constructor. Override `on_drag_start(DragState &state)` and fill `state.payload` (a `std::any`) and `state.label` (shown next to the cursor).
- Target: set `m_is_accepting_payload = true`. Override `on_drag_enter`, `on_drag_leave` and `on_drop(DragState &state)`, and read the payload with `std::any_cast<T>(&state.payload)`.
- A drag starts after the mouse moves 5 pixels with the button held. The target is the nearest parent of the hovered view that accepts payloads.

### Popups

Derive from `Popup` (or `FloatingOverlay`) for anything that opens over other UI: `open()`, `close()`, `toggle()`, `is_open()`. A click outside closes it. It floats below its parent by default, see floating views in [UI Layout and Styles](UI-Layout-and-Styles).

### Use it in layout files

```cpp
loader.register_widget("Meter", [](std::string_view, UI::Text::FontAtlas *) -> Unique<UI::Core::View> {
	return std::make_unique<Meter>();
});
```

For custom attributes, override `apply_xml_attribute(name, value, resolver)`, handle yours and pass the rest to the base. `apply_xml_text_content(text)` receives the text between the tags, and `on_xml_loaded()` runs once the element and its children are built.

## Rules

- Call the base class for every input and focus override. Hover, pressed and focus styles depend on it.
- Keep state in members and derive the look from it in `on_draw_self`. Don't cache draw results.
- Emit signals after your state is consistent. Listeners may read the widget back or even remove it later in the frame.
- Pointers to other views can dangle. Use `ViewRef` for views you don't own.
