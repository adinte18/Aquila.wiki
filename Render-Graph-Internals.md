# How the Render Graph Works

What happens between your `add_pass` call and the GPU, and the rules that follow from it. For the API see [Render Graph](Render-Graph). For a walkthrough see [Adding a Render Pass](Guide-Render-Pass).

## One frame

The graph is rebuilt from scratch every frame.

1. `RenderPipeline::render` updates transforms and the scene frame data (camera, lights).
2. It imports the persistent targets (scene color, depth, object picking) into the graph and puts their handles in `FrameContext`.
3. Every renderer calls `add_passes` on its systems: first the 3D `Renderer`, then `OverlayRenderer`.
4. Every renderer calls `blit_to_swapchain`. Passes that draw on the final window image go here.
5. `compile` orders, culls and prepares the passes.
6. `execute` records them into the command list.
7. `reset` drops every pass and releases the temporary resources.

Only step 3 and 4 are yours.

## Handles and versions

A handle is a resource slot plus a version. Declaring or importing a texture gives version 0. Every write gives back the same slot with the next version.

```
h0 = import_texture(scene_color)
h1 = pass A: set_color_attachment(h0)    A writes version 1
h2 = pass B: set_color_attachment(h1)    B writes version 2
     pass C: read_texture(h1)            C reads version 1
```

The graph never looks at your code. Versions are the only thing it knows about order, so the handle you pass decides what your pass depends on.

## Dependencies

From the versions the graph builds edges between passes:

| Case | Edge | Why |
|------|------|-----|
| B reads what A wrote | A before B | Read after write |
| B writes the next version after A | A before B | Write after write |
| C reads version 1, B writes version 2 | C before B | C must read before B overwrites |

In the example: A, then C, then B. Every edge points from an earlier added pass to a later one, so in practice passes run in the order they were added.

## Culling

After sorting, the graph keeps only passes that matter. A pass survives when:

- it calls `mark_as_side_effect()`,
- or it writes an imported resource (scene color, depth, anything you imported),
- or a surviving pass depends on it.

Everything else is dropped without a warning. A pass that reads an invalid handle (`RGTextureHandle{}`) is marked unsatisfied and is always dropped.

## Temporary resources

For every declared texture or buffer the graph finds the first and last pass that uses it. Temporaries whose lifetimes don't overlap share memory when their descriptions match exactly: same width, height, mips, layers, format, usage and samples for textures, and same size, usage and memory domain for buffers.

Temporaries are created during `compile` and released in `reset`, every frame. Imported resources are never touched.

## Barriers

The graph tracks each resource's state (color attachment, shader read, depth write, ...). Before each pass it records a transition for every resource whose state changes. Imported resources start in the `initial_state` you gave `import_texture`, `Undefined` by default.

That's why the state you pass to `read_texture` and `write_texture` matters: it is what the resource is transitioned to.

| You want to | Use |
|-------------|-----|
| Sample in a shader | `read_texture(h, ShaderRead)` |
| Read a storage image or buffer in compute | `read_texture(h, StorageRead)` / `read_buffer(h, StorageRead)` |
| Write in compute | `write_texture(h, UnorderedAccess)` / `write_buffer(h, UnorderedAccess)` |
| Render into | `set_color_attachment` / `set_depth_attachment` |
| Copy from or to | `TransferSrc` / `TransferDst` |

## Render passes

A pass with color or depth attachments becomes a render pass: it begins before your execute function and ends after it. Load and store ops decide what happens to the contents. A pass without attachments (compute, copies) runs with no render pass around it.

## Execute

For each surviving pass, in order: write a GPU timestamp, record its barriers, begin the render pass, call your execute function, end the render pass, write a timestamp. The timestamps are what the GPU Timings overlay shows.

## Rules that follow

- Store the handle a write returns. Using an older one puts your pass in the wrong place, or gets it culled.
- Don't read and write the same texture in one pass. Write to a temporary and copy back in a second pass.
- A pass needs a reason to exist. Write something imported, feed a pass that does, or mark it as a side effect.
- Resources resolve only inside execute. `registry.get_texture(h)` fails anywhere else.
- Rebind temporaries every frame. The memory behind a handle can change from one frame to the next.
- Setup runs immediately, execute runs later. Anything execute uses must be captured by value or live longer than the frame.
- Nothing persists between frames. Handles from last frame are meaningless. Re-import and re-declare every frame.
- A cycle is fatal. It can only happen by passing handles around in unusual ways. The log names the passes involved and `execute` asserts.
