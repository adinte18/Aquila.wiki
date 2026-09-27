# Scene

`#include "Aquila/Scene/Scene.h"`

A scene holds entities. Entities hold components. Components are plain structs. Aquila uses [EnTT](https://github.com/skypjack/entt) underneath.

```cpp
using namespace Aquila::SceneManagement;
using namespace Aquila::SceneManagement::Components;

Scene &scene = engine.get_scene();
EntityManager *entities = scene.get_entity_manager();

Entity cube = entities->create_entity("Cube");

auto mesh = std::make_shared<Aquila::Graphics::Resources::Mesh>("Cube");
mesh->load_from_data(Aquila::Graphics::Resources::Mesh::generate_cube(0.5F));
cube.add_component<MeshComponent>().set_mesh(mesh);
cube.add_component<MaterialComponent>(make_default_material(engine.get_context()));

cube.get_component<TransformComponent>().set_local_position({ 0.F, 1.F, 0.F });
```

## Scene

| Method | Description |
|--------|-------------|
| `get_entity_manager()` | The `EntityManager`, used to create and find entities |
| `get_registry()` | The raw `entt::registry` |
| `get_scene_name()` | Scene name |
| `get_handle()` | Scene `UUID` |
| `set_active_camera(Entity camera)` | The camera the scene renders from |
| `get_active_camera_entity()` | The active camera |
| `has_active_camera()` | Is an active camera set |
| `find_primary_camera()` | First entity whose `CameraComponent::primary` is true |
| `update_transform_hierarchy()` | Recomputes world matrices. The engine calls it before rendering. |
| `clear()` | Removes every entity |

## Entity

`#include "Aquila/Scene/Entity.h"`

A small handle. Copy it freely.

| Method | Description |
|--------|-------------|
| `add_component<T>(args...)` | Adds a component and returns it |
| `get_component<T>()` | Returns a component. Asserts if missing. |
| `try_get_component<T>()` | Returns a pointer, or `nullptr` if missing |
| `get_or_emplace<T>(args...)` | Returns the component, adding it first if needed |
| `add_or_replace_component<T>(args...)` | Adds or overwrites a component |
| `has_component<T>()` | Has this component |
| `has_all_components<A, B...>()` | Has every listed component |
| `has_any_component<A, B...>()` | Has at least one listed component |
| `remove_component<T>()` | Removes a component. Asserts if missing. |
| `try_remove_component<T>()` | Removes a component if present |
| `get_name()`, `set_name(name)` | Entity name |
| `get_uuid()` | Stable id, saved with the scene |
| `exists()` | Is the entity still alive |
| `kill()` | Destroys the entity without touching parent and child links. Prefer `EntityManager::destroy_entity`. |
| `Entity::null()` | An empty handle |

## EntityManager

`#include "Aquila/Scene/EntityManager.h"`

| Method | Description |
|--------|-------------|
| `create_entity(name)` | New entity with `MetadataComponent`, `SceneNodeComponent` and `TransformComponent`. Duplicate names get a number. |
| `apply_preset(entity, preset)` | Turns an entity into a cube, light, camera and so on. See `EntityPreset`. |
| `destroy_entity(entity)` | Destroys now |
| `queue_for_kill(entity)` | Destroys at the next `flush_deletion_queue()`. Use this while iterating. |
| `for_each<A, B...>(func)` | Calls `func` for every entity that has all components |
| `get_all_with<A, B...>()` | Every entity that has all components |
| `get_first_entity_with<A, B...>()` | The first such entity, or a null entity |
| `find_first<A, B...>(predicate)` | The first entity the predicate accepts |
| `count<A, B...>()` | How many entities have all components |
| `find_entity_by_name(name)` | `Option<Entity>` |
| `find_entity_by_uuid(uuid)` | `Option<Entity>` |
| `add_child(parent, child)` | Parents `child` to `parent` |
| `remove_child(parent, child)` | Unparents `child` |
| `get_children(parent)` | Direct children |
| `get_parent(child)` | `Option<Entity>` |
| `is_descendant(parent, entity)` | Is `entity` anywhere below `parent` |

`for_each` accepts three kinds of callbacks:

```cpp
entities->for_each<TransformComponent>([](Entity entity) {});
entities->for_each<TransformComponent>([](TransformComponent &transform) {});
entities->for_each<TransformComponent>([](Entity entity, TransformComponent &transform) {});
```

## EntityPreset

`Empty`, `Cube`, `Sphere`, `Cylinder`, `Plane`, `PointLight`, `DirectionalLight`, `SpotLight`, `EnvLight`, `OrthographicCamera`, `PerspectiveCamera`, `SkyLight`

## Helpers

`#include "Aquila/Scene/DefaultScenes.h"`

| Function | Description |
|----------|-------------|
| `spawn_default_camera(scene, aspect_ratio)` | Adds a primary camera and makes it active |
| `populate_demo_scene(scene, ctx, aspect_ratio)` | Camera, two cubes, a floor, a sun, two point lights and a sky |
| `make_default_material(ctx)` | A lit material to start from |
