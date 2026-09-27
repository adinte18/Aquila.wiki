# Aquila

Aquila is a Vulkan rendering engine and real-time sandbox written in C++20. It is not a game engine. It is a small core with extension points: modules, components, rendering systems and editor windows. The editor itself is one of those modules.

New here? The [Manual](Manual) is organised by task: creating a module, building UI, adding a render pass.

## Pages

| Page | Covers |
|------|--------|
| [Getting Started](Getting-Started) | Build, run, write a first module |
| [Manual](Manual) | Task guides for every module: Foundation, Platform, Scene, GFX, Graphics, Rendering, RHI, UI, render passes |
| [Application](Application) | Application, modules, EngineContext, events, input |
| [Scene](Scene) | Scene, Entity, EntityManager |
| [Components](Components) | Built-in components, exposing your own to the inspector |
| [Rendering](Rendering) | RenderPipeline, renderers, rendering systems, cameras |
| [Render Graph](Render-Graph) | Writing render passes |
| [GFX](GFX) | Context, command lists, buffers, textures, pipelines |
| [Math](Math) | `Aquila::Math` |
| [Foundation](Foundation) | Types, signals, logging, UUID |
| [UI](UI) | Views, widgets, layouts, styles |
| [Editor](Editor) | Editor windows and workspaces |
| [Conventions](Conventions) | Code style |

## Modules

Every module is a static library and only depends on the modules listed next to it.

| Module | Library | Depends on | Contains |
|--------|---------|------------|----------|
| Foundation | `AquilaFoundation` | glm | Types, math, signals, logging, UUID, reflection |
| Platform | `AquilaPlatform` | Foundation | Filesystem, input, events |
| RHI | `AquilaRHI` | Foundation, Platform | GPU interfaces and the Vulkan backend |
| GFX | `AquilaGFX` | Foundation, RHI | The GPU objects you actually use |
| Graphics | `AquilaGraphics` | Foundation, Platform, RHI, GFX | Render graph, materials, shaders, meshes |
| Scene | `AquilaScene` | Foundation, Graphics | Entities and components |
| Rendering | `AquilaRendering` | Foundation, RHI, GFX, Graphics, Scene | Render pipeline, renderers, rendering systems |
| Application | `AquilaApplication` | Platform, Foundation, Scene, Rendering | Main loop, windows, modules |
| UI | `AquilaGUI` | Foundation, Platform, RHI, GFX, Graphics, Rendering | Views, widgets, layout, styles |

Public headers live in `Engine/Include/Aquila/<Module>/`.
