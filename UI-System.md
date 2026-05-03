# UI System

**Location**: `Include/Aquila/UI/`

The UI system is a retained-mode 2D layout engine with a CSS-inspired styling model. Everything renders through `QuadBatcher`. You build a tree of `View` nodes, set their style properties, and the system handles layout, event propagation, and batching automatically.

![](Images/ui-system.png)

---

## Layering

Views are split into layers with a fixed render order:

```cpp
enum class UILayer { World, Screen, Overlay };
```

`ViewSystem` owns one `Canvas` per layer, processed in order from World to Overlay. Use World for things attached to in-game objects (floating health bars, nametags), Screen for full-screen menus and HUD, and Overlay for debug info and tooling.

---

## ViewSystem

Singleton. Drives all canvases each frame.

```cpp
class ViewSystem : public Singleton<ViewSystem> {
    Canvas& GetLayer(UILayer);
    void OnEvent(Events::Event&);
    void Update(f32 deltaTime);
    void Render(GfxCommandList&);
    void Resize(uint32 w, uint32 h);
};
```

Initialize with `ViewSystem::Init(...)` and shut down with `ViewSystem::Shutdown()`, following the standard singleton lifecycle. Access it with `ViewSystem::Get()`.

`GetLayer()` gives you direct access to a canvas so you can add views to it. `OnEvent()` routes input events into the view tree for hit-testing and focus management.

---

## Canvas and View hierarchy

`Canvas` holds a tree of `View` nodes. Layout is computed in a CSS flexbox style, supporting both pixel and percentage sizes. Views can be absolutely positioned or flow inside a flex container.

---

## Rendering integration

`ViewRenderingSystem` plugs the UI into the render graph. It adds a pass that walks the `DrawList` produced by the canvas tree and submits all draw commands through `QuadBatcher`. The pass runs after the 3D composite, so UI always renders on top.

Since it goes through `QuadBatcher`, the same batching rules apply: quads with the same texture and blend state within the same layer batch together.

---

## Style system

`StyleProperties` holds the visual properties for a view: color, background, border, font, dimensions, margin, padding, and positioning. The property names and semantics mirror CSS.

`StyleSheet` maps selectors to `StyleProperties` rules. Apply a stylesheet to a canvas and it cascades down the view tree, with more specific selectors winning over less specific ones.

`ComputedStyle` is the fully resolved style for a given view after inheritance and cascade. Rendering reads from `ComputedStyle`, not from `StyleProperties` directly.
