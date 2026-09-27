# Components

Namespace `Aquila::SceneManagement::Components`, headers in `Aquila/Scene/Components/`.

Components are plain structs. Add them with `entity.add_component<T>()`. Most have a `Signal<void()> on_changed` that the inspector fires after it edits the component.

## TransformComponent

Position, rotation and scale relative to the parent. Every entity from `create_entity` has one.

```cpp
auto &transform = entity.get_component<TransformComponent>();
transform.set_local_position({ 0.F, 2.F, 0.F });
transform.set_local_rotation_euler({ 0.F, 45.F, 0.F });
Vec3 world = transform.get_world_position();
```

| Method | Description |
|--------|-------------|
| `set_local_position(Vec3)`, `get_local_position()` | Position in parent space |
| `set_local_rotation(Quaternion)`, `get_local_rotation()` | Rotation in parent space |
| `set_local_rotation_euler(Vec3)`, `get_local_rotation_euler()` | Rotation in degrees |
| `set_local_scale(Vec3)`, `get_local_scale()` | Scale |
| `get_local_transform_matrix()` | Local matrix |
| `get_world_matrix()` | World matrix. Asserts if it is out of date. |
| `get_world_matrix_lazy()` | World matrix, recomputed first if needed. Use outside rendering. |
| `get_world_position()`, `get_world_rotation()`, `get_world_scale()` | Parts of the world matrix |
| `get_normal_matrix()` | Inverse transpose of the world matrix |

## CameraComponent

A camera the scene can render from. Mark one as `primary` or pass it to `Scene::set_active_camera`.

| Member | Type | Default | Description |
|--------|------|---------|-------------|
| `fov` | `F32` | `80` | Vertical field of view in degrees |
| `near_plane` | `F32` | `0.1` | Near clip distance |
| `far_plane` | `F32` | `100` | Far clip distance |
| `aspect_ratio` | `F32` | `1.778` | Width over height |
| `is_orthographic` | `bool` | `false` | Orthographic instead of perspective |
| `ortho_left`, `ortho_right`, `ortho_top`, `ortho_bottom` | `F32` | `-1, 1, 1, -1` | Orthographic bounds |
| `primary` | `bool` | `false` | Picked by `Scene::find_primary_camera` |

| Method | Description |
|--------|-------------|
| `get_view_matrix(position, rotation)` | View matrix for a camera at this position and rotation |
| `get_projection_matrix()` | Projection matrix |
| `get_forward_direction(rotation)`, `get_right_direction(rotation)`, `get_up_direction(rotation)` | Camera axes |
| `set_fov(F32)` | Sets `fov`, clamped to 1..179 |
| `on_resize(width, height)` | Updates `aspect_ratio` |

## MeshComponent

Geometry to draw. Needs a `MaterialComponent` next to it to be lit.

```cpp
auto mesh = std::make_shared<Graphics::Resources::Mesh>("Sphere");
mesh->load_from_data(Graphics::Resources::Mesh::generate_sphere(0.5F, 32, 16));
entity.add_component<MeshComponent>().set_mesh(mesh);
```

| Member | Type | Default | Description |
|--------|------|---------|-------------|
| `data` | `Ref<Mesh>` | `nullptr` | The mesh. Change it through `set_mesh`. |
| `cast_shadows` | `bool` | `true` | Renders into shadow maps |
| `receive_shadows` | `bool` | `true` | Receives shadows |

| Method | Description |
|--------|-------------|
| `set_mesh(Ref<Mesh>)` | Sets the mesh and clears its materials |
| `set_material(material, submesh = 0)` | Material for a submesh |
| `get_material(submesh = 0)` | Material for a submesh, or `nullptr` |
| `get_render_material(submesh = 0, fallback = nullptr)` | Material to render with, or the fallback |
| `get_material_slot_count()` | Number of material slots |
| `is_valid()` | Has a mesh |

Built-in shapes: `Mesh::generate_cube(size)`, `generate_sphere(radius, segments, rings)`, `generate_cylinder(radius, height, segments)`, `generate_plane(width, height, width_segments, height_segments)`.

## MaterialComponent

Surface of a mesh.

| Member | Type | Description |
|--------|------|-------------|
| `material` | `Ref<Graphics::Material>` | The material. `make_default_material(ctx)` gives you a lit one. |
| `type` | `MaterialType` | `PBR`, `Lit`, `Unlit` or `Custom` |
| `surface_properties.albedo` | `Vec4` | Base color |
| `surface_properties.emissive` | `Vec4` | Emitted color |
| `surface_properties.metallic` | `F32` | 0 to 1 |
| `surface_properties.roughness` | `F32` | 0 to 1 |
| `surface_properties.normal_strength` | `F32` | Normal map strength |
| `surface_properties.ao_strength` | `F32` | Ambient occlusion strength |

## LightComponent

```cpp
entity.add_component<LightComponent>(LightComponent::Type::Point, Vec3(1.F, 0.4F, 0.1F), 2.F);
```

| Method | Description |
|--------|-------------|
| `set_type(Type)`, `get_type()` | `Point`, `Directional`, `Spot` or `Area` |
| `set_color(Vec3)`, `get_color()` | Light color |
| `set_intensity(F32)`, `get_intensity()` | Brightness |
| `set_range(F32)`, `get_range()` | Reach of point and spot lights, in meters |
| `set_direction(Vec3)`, `get_direction()` | Direction of directional and spot lights |
| `set_inner_cone_angle(F32)`, `set_outer_cone_angle(F32)` | Spot cone in degrees |
| `set_active(bool)`, `is_active()` | Turns the light on or off |
| `get_shadow_settings()` | `ShadowQualitySettings`: bias, PCF samples, cascade split |

## SkyLightComponent

Sky and ambient light. One per scene.

| Method | Description |
|--------|-------------|
| `set_source(SkySource)` | `Procedural` or `HdrImage` |
| `set_sun_elevation(F32)`, `set_sun_azimuth(F32)` | Sun position in degrees |
| `get_sun_direction()` | Direction computed from elevation and azimuth |
| `set_turbidity(F32)` | Haze of the procedural sky |
| `set_ground_albedo(Vec3)` | Ground color of the procedural sky |
| `set_intensity(F32)`, `set_tint(Vec3)` | Brightness and tint |
| `set_hdr_texture(Ref<GfxTexture>)` | Environment for `HdrImage` |
| `set_render_skybox(bool)` | Draw the sky behind geometry |
| `set_active(bool)` | Turns the sky light on or off |

## MetadataComponent

Name, id and visibility. Added by `create_entity`.

| Method | Description |
|--------|-------------|
| `get_name()`, `set_name(name)` | Display name |
| `get_id()` | `UUID` |
| `is_visible()`, `set_visible(bool)` | Hidden entities and their children are not drawn |

## SceneNodeComponent

Parent and children. Added by `create_entity`. Change it through `EntityManager::add_child` and `remove_child`, not directly.

| Member | Type |
|--------|------|
| `parent` | `Entity` |
| `children` | `std::vector<Entity>` |

## OutlineComponent

Draws an outline around the entity.

| Member | Type | Default |
|--------|------|---------|
| `color` | `Vec4` | Green |
| `thickness` | `F32` | `2` |

---

# Your own component

Any struct can be a component. To show it in the inspector, register it with `ComponentRegistry` and describe its fields.

```cpp
struct SpinComponent {
	F32 speed = 90.F;
	bool enabled = true;
	Signal<void()> on_changed;
};

using namespace Aquila::SceneManagement;
using Aquila::Reflection::PropertyHints;

ComponentRegistry::instance()
	.register_component<SpinComponent>("Spin")
	.property("Speed", &SpinComponent::speed, PropertyHints{ .min = 0.F, .max = 720.F, .unit = "°/s" })
	.property("Enabled", &SpinComponent::enabled);
```

The inspector shows it on every entity that has it, after the built-in components. If it is default constructible and removable, it is also listed under Other in the Add Component menu.

## ComponentRegistry

`#include "Aquila/Scene/ComponentRegistry.h"`

| Method | Description |
|--------|-------------|
| `ComponentRegistry::instance()` | The registry. Built-in components are already in it. |
| `register_component<T>(name, removable = true, category = General)` | Registers `T` and returns a `TypeBuilder<T>` |
| `find(name)` | The `ComponentDescriptor`, or `nullptr` |
| `get_all()` | Every descriptor |

`category` picks the inspector tab: `ComponentCategory::Object`, `General` or `Rendering`.

## TypeBuilder

`#include "Aquila/Foundation/Reflection/TypeInfo.h"`

Each call returns the builder, so calls chain.

| Method | Description |
|--------|-------------|
| `property(name, &T::member, hints = {})` | Editable field |
| `property(name, getter, setter, hints = {})` | Editable value through functions |
| `read_only(name, getter, hints = {})` | Shown but not editable |
| `options({ { .name, .value }, ... })` | Turns the previous `Int32` property into a dropdown |
| `visible_if(predicate)` | Shows the previous property only when `predicate(component)` is true |

Supported types: `bool`, `Int32`, `F32`, `Vec2`, `Vec3`, `Vec4`, `std::string`, and enums through `options`.

## PropertyHints

| Member | Default | Description |
|--------|---------|-------------|
| `min`, `max` | Unbounded | Allowed range |
| `speed` | `0.1` | Change per dragged pixel |
| `precision` | `2` | Decimals shown |
| `unit` | Empty | Suffix such as `"m"` or `"°"` |
| `slider` | `false` | Draws a fill bar |
| `color` | `false` | `Vec3` or `Vec4` edited as a color |
| `toggle` | `false` | `bool` drawn as a switch |
| `read_only` | `false` | Set by `read_only()` |
