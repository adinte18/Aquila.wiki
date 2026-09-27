# UI Layout and Styles

How views get their size and position, how stylesheets apply, and exactly which properties work. Part of the [UI Manual](UI-Manual).

## Layout in five rules

Layout works like a simplified flexbox.

1. Every view lays its children out in one line: a row or a column (`flex-direction`). Default is a row.
2. Each child's size on each axis is fixed, fit, grow, or a percent of the parent (see sizing below).
3. `gap` puts space between children. `padding` puts space inside the parent's edges.
4. `justify-content` places children along the line, `align-items` across it.
5. Children that don't fit overflow, unless the parent has `flex-wrap: wrap`. Use `overflow: hidden` to clip, `overflow: scroll` to scroll.

```css
.toolbar {
    flex-direction: row;
    align-items: center;
    gap: 6px;
    padding: 0px 8px;
    width: grow;
    height: 32px;
}
```

## Sizing

Set with `width` and `height`, limited by `min-width`, `max-width`, `min-height`, `max-height`.

| Value | Size |
|-------|------|
| `auto` (default) | Fits its content. For text, the text size. For a view with children, the children plus padding and gaps. |
| `120px` or `120` | Fixed pixels |
| `50%` | Half of the parent's inner size |
| `grow` (or `1fr`) | Takes the space left in the parent. Several `grow` siblings share it equally. |
| `10vw`, `10vh` | Percent of the canvas width or height |

- `flex-grow: 1` on a view whose size is `auto` makes it grow along its parent's direction, like `grow`. Every growing sibling gets an equal share: larger numbers don't weight it more.
- `min` and `max` set both axes at once.
- `aspect-ratio: 16/9` or `aspect-ratio: 1.5` keeps the ratio.
- `Label`, `Image`, `TextInput`, `Dropdown` and `SelectableTextView` report a natural size, used when their size is `auto`. Other widgets get their size from the stylesheet.

## Alignment

| Property | Values |
|----------|--------|
| `justify-content` | `start`, `center`, `end` |
| `align-items` | `start`, `center`, `end`, `stretch`. `stretch` makes children whose cross size is `auto` fill the parent. |

`row-reverse` and `column-reverse` lay the children out in reverse order, and swap what `start` and `end` mean.

## Wrapping

With `flex-wrap: wrap`, children that don't fit move to a new line. `gap` separates items and lines. `justify-content` and `align-items` apply inside each line, and lines stack from the start.

```css
.tags {
    flex-direction: row;
    flex-wrap: wrap;
    gap: 4px;
    width: 240px;
}
```

Line breaks use the children's sizes from the previous layout, and the layout reruns until they settle, at most three times per frame. Fixed pixel sizes work best.

## Positioning

| `position` | Effect |
|------------|--------|
| `static` (default) | Normal layout |
| `relative` | Laid out normally, then moved by `top`/`left` (or `bottom`/`right`). Its space stays where it was. |
| `absolute` | Taken out of the layout and placed inside its parent: `left` or `right` from the side, `top` or `bottom` from the top or bottom edge. `%` is a percentage of the parent's size. |

If both `left` and `right` are set, `left` wins. The same goes for `top` and `bottom`. `z-index` orders siblings.

```css
.badge {
    position: absolute;
    top: 4px;
    right: 4px;
}
```

## Floating views

Floating views are taken out of the layout and attached to a point of their parent or of the canvas. Popups, dropdowns, tooltips and overlays are floating. Use floating when you need centre attach points, attaching to the whole canvas, or a stacking order above everything else. For a corner of the parent, `position: absolute` is simpler.

In code:

```cpp
UI::FloatingConfig floating;
floating.attach_to = UI::FloatingAttachTo::Parent;
floating.element_point = UI::FloatingAttachPoint::LeftTop;
floating.parent_point = UI::FloatingAttachPoint::LeftBottom;
floating.offset = { 0.F, 4.F };
floating.z_index = 100;
view->set_floating(floating);
```

In a layout file: `float-attach="parent"`, `float-element="left-top"`, `float-parent="left-bottom"`, `float-offset="0 4"`, `float-z="100"`.

| Field | Meaning |
|-------|---------|
| `attach_to` | `Parent` or `Root` (the whole canvas) |
| `element_point` | Which point of the floating view is pinned |
| `parent_point` | Where on the parent it is pinned |
| `offset` | Extra shift in pixels |
| `z_index` | Stacking order among floating views |

Points: `left-top`, `left-center`, `left-bottom`, `center-top`, `center`, `center-bottom`, `right-top`, `right-center`, `right-bottom`.

## Drawing order

Children draw after their parent, in child order, so later children draw on top. `z-index` raises a view and everything under it relative to its siblings. Floating views draw above the normal flow, ordered by their `z_index`.

## Stylesheets

```css
:root {
    --accent: #4a9eff;
}

Button {
    border-radius: 4px;
}

.primary {
    background-color: var(--accent);
}

.primary:hover {
    background-color: #6bb1ff;
}

#save-button {
    width: 120px;
}
```

### Selectors

| Selector | Matches | Weight |
|----------|---------|--------|
| `Button` | Views whose type name is `Button` | 1 |
| `.primary` | Views with the class `primary` | 10 |
| `#save-button` | The view with id `save-button` | 100 |
| any of the above plus `:hover`, `:pressed`, `:focus`, `:disabled` | Only in that state | +10 |

A rule has exactly one selector. `.panel .title`, `Button.primary` and `.a > .b` don't work. Comma lists do: `.a, .b { }` makes one rule per selector. To style something inside a panel, give it its own class.

### Which rule wins

For each view, in this order, later wins:

1. Inherited values from the parent: `color`, `font-size`, `font-family`, `white-space`.
2. Every matching rule, lightest weight first. Equal weight: the rule loaded later wins.
3. Matching rules inside `@media` blocks.
4. Matching rules inside `@container` blocks.
5. The view's own style from `set_style`, `merge_style` or layout file attributes.

### Variables

`--name: value;` anywhere in a file defines a variable. `var(--name)` is replaced by its text when the file is parsed. Variables are kept in the canvas stylesheet, so a file can use variables from any file loaded before it. Load the file that defines them first.

### Media and container queries

```css
@media (max-width: 900) {
    .sidebar { width: 180px; }
}

@container (width < 300) {
    .toolbar-label { display: none; }
}
```

`@media` checks the canvas size. `@container` checks the size of the view's parent. Conditions: `min-width`, `max-width`, `min-height`, `max-height`, `width`, `height` with a colon, or `width < 300`, `<=`, `>`, `>=`. Several conditions must all be true.

### Transitions

```css
.card {
    background-color: #202020;
    transition: 120ms ease-out;
}

.card:hover {
    background-color: #2a2a2a;
}
```

Only `background-color`, `border-color`, `border-width`, `border-radius`, `color` and `opacity` animate. Easings: `linear`, `ease`, `ease-in`, `ease-out`, `ease-in-out`.

### UI scale

Pixel sizes in stylesheets are multiplied by the UI scale (a preference in the editor). Sizes set from code with `set_style` are not, except `font-size`.

## Every property

| Property | Values | Notes |
|----------|--------|-------|
| `width`, `height` | `auto`, `px`, `%`, `grow`, `vw`, `vh` | |
| `min-width`, `max-width`, `min-height`, `max-height` | Same | |
| `min`, `max` | Same | Both axes |
| `aspect-ratio` | `16/9` or a number | |
| `flex-direction` | `row`, `column`, `row-reverse`, `column-reverse` | |
| `flex-wrap` | `nowrap`, `wrap` | |
| `justify-content` | `start`, `center`, `end` | No `space-between` |
| `align-items` | `start`, `center`, `end`, `stretch` | |
| `gap` | `px` | |
| `padding` | 1, 2 or 4 values in `px` | `%` is ignored |
| `padding-left`, `-right`, `-top`, `-bottom` | `px` | |
| `flex-grow` | Number | Above 0, an `auto` view grows along its parent's direction |
| `position` | `static`, `relative`, `absolute` | |
| `top`, `right`, `bottom`, `left` | `px`, `%`, `vw`, `vh` | With `relative` or `absolute` |
| `opacity` | 0 to 1 | Applies to the view and everything inside it |
| `overflow` | `visible`, `hidden`, `scroll` | |
| `display` | `flex`, `none` | |
| `z-index` | Integer | Drawing order among siblings |
| `background-color` (or `background`) | `#rrggbb`, `#rrggbbaa`, `rgb()`, `rgba()`, `transparent` | |
| `border-width` | Number | |
| `border-color` | Color | |
| `border-radius` | 1 or 4 values in `px` | |
| `border-style` | `solid`, `dashed`, `dotted` | |
| `box-shadow` | `x y blur spread color`, `inset`, comma list, `none` | |
| `color` | Color | Text and icon color, inherited |
| `accent-color` | Color | Used by widgets such as toggles and sliders |
| `selection-color`, `placeholder-color` | Color | Text inputs |
| `font-family` | `regular`, `mono`, `medium`, `bold` | Inherited. `medium` and `bold` are currently the regular font. |
| `font-size` | Pixels or `Tiny`, `XSmall`, `Small`, `Body`, `BodyLarge`, `Subtitle`, `Heading`, `HeadingLarge`, `Title`, `TitleLarge`, `Display`, `DisplayLarge` | Inherited |
| `text-align` | `left`, `center`, `right` | |
| `white-space` | `normal`, `nowrap` | `normal` wraps words. Inherited. |
| `cursor` | `pointer`, `text`, `crosshair`, `move`, `not-allowed`, `ew-resize`, `ns-resize`, `nwse-resize`, `nesw-resize` | |
| `transition` | `120ms ease-out` | Also `transition-duration`, `transition-easing` |
