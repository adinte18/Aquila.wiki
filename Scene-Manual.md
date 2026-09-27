# Scene Manual

How entities, components and the hierarchy behave, and what to watch for when you change them from code. The function list is on the [Scene](Scene) page, every built-in component on [Components](Components).

## The model

A scene is a set of entities. An entity is only an id. Everything it is comes from its components, plain structs stored per type. Aquila uses [EnTT](https://github.com/skypjack/entt) underneath, so iterating one component type is fast and adding a component to one entity is cheap.

```cpp
using namespace Aquila::SceneManagement;
using namespace Aquila::SceneManagement::Components;

EntityManager &entities = *engine.get_scene().get_entity_manager();

Entity lamp = entities.create_entity("Lamp");
lamp.add_component<LightComponent>(LightComponent::Type::Point, Vec3(1.F, 0.8F, 0.6F), 3.F);
lamp.get_component<TransformComponent>().set_local_position({ 0.F, 2.F, 0.F });
Foundation::FrameScheduler::get()->request_frame();
```

`create_entity` always adds three components: `MetadataComponent` (name, id, visibility), `SceneNodeComponent` (parent, children) and `TransformComponent`. Entities made any other way lack them, and most of the engine expects them. Always use `create_entity`.

## Entity handles

`Entity` is a small handle: an id and a pointer to the scene. Copy it freely, store it in members.

- A handle doesn't keep the entity alive. After the entity is destroyed, the handle is stale and `exists()` returns false, even if a new entity reuses the slot. Check `exists()` before using a handle you stored.
- Handles don't survive saving and loading. Store the `UUID` (`get_uuid()`) when you need to find the same entity again later, and look it up with `find_entity_by_uuid`.
- `get_component<T>()` asserts if the component is missing. Use `try_get_component<T>()` when you're not sure.
- A reference returned by `get_component` stays valid until a component of the same type is added to or removed from any entity. Don't keep it across frames.

## Changing things

### Transforms

`TransformComponent` is relative to the parent. Change it with the setters, never by writing the fields:

```cpp
auto &transform = entity.get_component<TransformComponent>();
transform.set_local_position({ 1.F, 0.F, 0.F });
transform.set_local_rotation_euler({ 0.F, 90.F, 0.F });
```

The setters mark the entity dirty. The render pipeline recomputes the world matrices of dirty entities and their children right before rendering.

| You want | Call | When |
|----------|------|------|
| The world matrix while rendering | `get_world_matrix()` | Inside rendering systems. It asserts if the matrix is out of date. |
| The world matrix anywhere else | `get_world_matrix_lazy()` | In `on_pre_render`, events, tools. Recomputes it first if needed. |
| The world position | `get_world_position()` | Only while rendering. Elsewhere it silently returns the position from the last frame. Use `Vec3(get_world_matrix_lazy()[3])`. |

So right after you move something in `on_pre_render`, `get_world_matrix()` asserts. Use the lazy version there.

### Other components

Components are plain data. Change fields directly, then request a frame:

```cpp
auto &light = lamp.get_component<LightComponent>();
light.set_intensity(5.F);
Foundation::FrameScheduler::get()->request_frame();
```

Rendering systems read the components every frame, so the next frame shows the change. Nothing is cached per entity except uploaded meshes, see the [Graphics Manual](Graphics-Manual).

Most components have a `Signal<void()> on_changed`. The inspector fires it after the user edits a field. If you want your own code to react to edits, connect to it. Changing a component from code doesn't fire it.

### Adding and removing components

```cpp
entity.add_component<OutlineComponent>();
entity.try_remove_component<OutlineComponent>();
```

- `add_component` on an entity that already has the component asserts. Use `get_or_emplace<T>()` or `add_or_replace_component<T>()` when you're not sure.
- Don't add or remove components of the type you are iterating. Collect the entities first, change them after.

## Iterating

```cpp
entities.for_each<TransformComponent, LightComponent>([](Entity entity, TransformComponent &transform, LightComponent &light) {
	light.set_intensity(light.get_intensity() * 0.99F);
});
```

The callback can take the entity, the components, or both. For more control use the registry directly, which is what the rendering systems do:

```cpp
auto &registry = engine.get_scene().get_registry();
for (auto [handle, transform, mesh] : registry.view<TransformComponent, MeshComponent>().each()) {
	...
}
```

- Hidden entities are still iterated. Skip them with `is_visible_in_hierarchy(registry, handle)` from `Aquila/Scene/Visibility.h`, which also checks the parents.
- Don't create or destroy entities while iterating. Collect them and do it after the loop.

## Hierarchy

```cpp
Entity wheel = entities.create_entity("Wheel");
entities.add_child(car, wheel);
```

- The child's transform becomes relative to the parent. The local values stay the same, so the child moves in the world. Set its local position after parenting.
- To move a child to another parent, remove it from the old one first. `add_child` doesn't, and the child would be listed under both.

```cpp
if (Option<Entity> old_parent = entities.get_parent(wheel)) {
	entities.remove_child(*old_parent, wheel);
}
entities.add_child(new_car, wheel);
```

- `is_descendant(parent, entity)` tells you whether parenting would create a loop. Check it before `add_child` when the user picks the parent.
- Hiding a parent (`MetadataComponent::set_visible(false)`) hides its children in rendering.

### Destroying

`destroy_entity(entity)` destroys the entity and unlinks it from its parent. Its children are not destroyed yet. Destroy a whole branch from the bottom up:

```cpp
void destroy_branch(EntityManager &entities, Entity entity) {
	for (Entity child : entities.get_children(entity)) {
		destroy_branch(entities, child);
	}
	entities.destroy_entity(entity);
}
```

- Clear handles you stored to it, see [Entity handles](#entity-handles).
- Inside the editor, clear the selection first with `EditorSelection::clear()` if the entity is selected, so no panel keeps showing it.
- If it was the active camera, set another one.

## Cameras

The scene renders from one view. It is chosen in this order:

1. A view set with `RenderPipeline::set_primary_view(view)`. The editor sets this every frame to its own camera.
2. The scene's active camera: `scene.set_active_camera(entity)`. The entity needs `CameraComponent` and `TransformComponent`.
3. Otherwise nothing is rendered from a meaningful point of view.

Without the editor, create a camera and make it active:

```cpp
Entity camera = SceneManagement::spawn_default_camera(engine.get_scene(), aspect_ratio);
```

Inside the editor, the viewport shows the editor camera, whatever the active camera is. "View Through" in the viewport's camera menu switches to a camera entity.

## Saving and loading

```cpp
engine.get_scene().serialize("/app/levels/level1.json");
engine.get_scene().deserialize("/app/levels/level1.json");
```

Paths are [virtual paths](Platform-Manual).

| Saved | Not saved |
|-------|-----------|
| Name, id, visibility | Components registered by plugins |
| Transform and hierarchy | `SkyLightComponent` (it loads, but saving drops it) |
| Mesh, by file path | Meshes made in code (`generate_cube`, `load_from_data`): they have no path |
| Material, light, camera | `OutlineComponent` |

`deserialize` replaces everything in the scene. Every stored `Entity` handle is stale afterwards.
