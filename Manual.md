# Manual

Find what you want to do, then follow the page. Each page tells you what to write, where it goes, what you can't do, and what breaks if you get it wrong. The reference pages ([Application](Application), [Scene](Scene), [GFX](GFX), ...) list every function once you know what you need.

## I want to...

| Task | Read |
|------|------|
| Add my own code to Aquila | [Creating a Module](Guide-Modules) |
| Show buttons, sliders or a panel | [UI Manual](UI-Manual) |
| Understand why my UI looks or sizes wrong | [UI Layout and Styles](UI-Layout-and-Styles) |
| Build UI from a file instead of code | [UI Layout Files](UI-Layout-Files) |
| Make a widget that doesn't exist yet | [UI Custom Widgets](UI-Custom-Widgets) |
| Draw something new in the 3D view | [Adding a Render Pass](Guide-Render-Pass) |
| Understand why a pass doesn't run or runs in the wrong order | [How the Render Graph Works](Render-Graph-Internals) |
| Store my own data on entities and edit it in the inspector | [Components](Components) |
| Add a panel to the editor | [Editor](Editor) |
| Understand ownership, signals, frames, logging and singletons | [Foundation Manual](Foundation-Manual) |
| Load and save files, read the keyboard and mouse | [Platform Manual](Platform-Manual) |
| Create, move and destroy entities without surprises | [Scene Manual](Scene-Manual) |
| Put data on the GPU, compute, read results back | [GFX Manual](GFX-Manual) |
| Use shaders, materials, meshes, textures and 2D drawing | [Graphics Manual](Graphics-Manual) |
| Know where rendering code goes, picking, resolution, extra windows | [Rendering Manual](Rendering-Manual) |
| Add a GPU feature or format to the engine itself | [RHI Manual](RHI-Manual) |

## How the pieces connect

```
Application
 +-- your modules              on_attach, on_event, on_pre_render
      |
      +-- Scene                entities and components
      +-- Renderer             your rendering systems add render graph passes
      +-- UI canvases          your views, drawn on top or into the scene
```

A module is where everything starts. From `on_attach` it reaches the scene, the renderer and the UI through `EngineContext`. There is no other entry point.
