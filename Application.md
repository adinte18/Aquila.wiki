# Application

**Location**: `Include/Aquila/Application/`, `Source/Aquila/Application/`

The `Application` class is the engine "entry point".

---

## Application class

```cpp
class Application {
    Application(const ApplicationSpec& spec); // name, width, height

    void Run();   // starts the main loop
    void Close(); // signals the loop to exit

protected:
    virtual void OnStart()    {}
    virtual void OnShutdown() {}
    virtual void SetupScene() {}

private:
    void OnUpdate(f32 deltaTime);
    void OnEvent(Events::Event&);
    void HandleResize();

    Unique<Window> m_Window;
    Unique<GfxContext> m_Ctx;
    Ref<GfxSwapchain> m_Swapchain;
    Unique<Scene> m_Scene;
    Unique<RenderPipeline> m_RenderPipeline;
    Ref<Renderer> m_Renderer;
    Ref<Renderer2D> m_Renderer2D;
    bool m_PendingResize = false;
};
```

---

## What to override

| Method | When it runs | What to do there |
|--------|-------------|-----------------|
| `SetupScene()` | Once, after GPU and scene are ready | Main entry point for game code. Add systems, load assets, spawn entities. |
| `OnUpdate(dt)` | Every frame | Per-frame game logic. Call `base::OnUpdate(dt)` to keep rendering running. |
| `OnEvent(event)` | Per OS event | Input and custom handling. Call `base::OnEvent(event)` to keep resize and close working. |
| `OnShutdown()` | Once, after the loop exits | Release anything you allocated. GPU is still alive here. |

`SetupScene()` is where you configure the renderer, load your initial scene file, and spawn starting entities. By the time it runs the GPU is fully initialized, so it is safe to create textures, pipelines, and descriptor sets.

If you override `OnEvent()` and forget to call the base, window close and resize will silently stop working.

---

## Lifecycle

**Construction**: the window is created and GLFW callbacks are wired up. No GPU work yet.

**`OnStart()`**: GPU is initialized, swapchain and render targets are created, and all renderers call their `OnInit`. The scene gets a default camera. Then `SetupScene()` is called.

**Main loop**: each iteration polls OS events, calls `OnUpdate(dt)`, runs the render pipeline, and presents. If a resize event arrived during the previous frame, it is processed at the top of the next frame before any GPU work.

**`OnShutdown()` and destruction**: GPU is drained, all resources are freed in dependency order. The deletion queue flushes during device destruction.

---

## Resize handling

Window resize events set `m_PendingResize = true`. The flag is checked at the top of `OnUpdate()` before anything else. `HandleResize()` runs in this order:

1. `m_Ctx->WaitIdle()`: GPU must be fully idle before touching the swapchain.
2. `m_Swapchain->Resize()`: recreates the swapchain and image views, queues old ones for deletion.
3. `m_RenderPipeline->Resize()`: calls `RebuildTargets()` which resets and recreates scene color and depth textures.
4. `m_Ctx->ProcessPendingDeletions()`: frees all queued resources immediately since the GPU is idle.

Step 4 matters because without it, old and new render targets both sit in VRAM at the same time until the next frame's fence fires. On a tight VRAM budget that can cause an out-of-memory failure.

---

## Window

GLFW wrapper.

```cpp
class Window {
    void PollEvents();
    bool ShouldClose();
    uint32 GetWidth();
    uint32 GetHeight();
    GLFWwindow* GetNativeWindow(); // used for Vulkan surface creation
    void SetEventCallback(Delegate<void(Events::Event&)>);
};
```

`SetEventCallback()` routes all GLFW callbacks (key, mouse, resize, close) into the engine event system. `Application` sets this up during construction.

---

## Events

`EventDispatcher` routes a typed event to a matching handler lambda:

```cpp
EventDispatcher dispatcher(event);
dispatcher.Dispatch<WindowResizeEvent>([](WindowResizeEvent& e) {
    // handle resize
    return true; // true marks the event as handled, stops further dispatch
});
```

`base::OnEvent()` handles `WindowResizeEvent` (sets `m_PendingResize`) and `WindowCloseEvent` (calls `Close()`).
