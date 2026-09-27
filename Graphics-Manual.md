# Graphics Manual

Shaders, materials, meshes, textures and 2D drawing: the resources the renderer works with. Namespace `Aquila::Graphics`, headers in `Aquila/Graphics/`. How to write your own pass is in [Adding a Render Pass](Guide-Render-Pass), the render graph in [Render Graph](Render-Graph).

## Shaders

Shaders are [Slang](https://shader-slang.org) files in `Engine/Shaders/`, compiled to SPIR-V when the app runs. One file holds all stages of a program, and every entry point is called `main`:

```slang
[shader("vertex")]
VSOutput main(VSInput input) { ... }

[shader("fragment")]
float4 main(VSOutput input) : SV_Target { ... }
```

Compile one yourself with `RHI::VulkanShaderCompiler::compile_file(path, stages, error)`, or let a material or a `ReloadablePipeline` do it.

### What you can import

| Module | Gives you |
|--------|-----------|
| `import Utility.FrameData;` | `frameData` at set 0: camera matrices, time, screen size, `WorldToClip(position)` |
| `import Utility.LightData;` | The light list and light types |
| `import Utility.SurfaceData;` | `GetSurface(index)`: albedo, metallic, roughness, emissive of a material slot |
| `import Utility.ShadowData;` | Shadow maps and cascade lookup |
| `import "Utils.slang";` | `FullscreenVertexPosition`, `FullscreenTexCoord` and small helpers |

`Basic.slang` uses all of them and is the best example of a lit shader.

### Hot reload

Save a shader and the pipelines that use it rebuild while the app runs.

| Built through | Reloads |
|---------------|---------|
| `MaterialFactory::create` | In every build |
| `ReloadablePipeline` | In debug builds (`AQUILA_HOT_RELOAD_ALL_SHADERS`) |
| `VulkanShaderCompiler` directly | Never |

- Only the file you created the pipeline from is watched. Editing a file it imports doesn't reload anything, save the main file too.
- Files are checked when a frame renders. If the app is idle, move the mouse over the window or click once.
- A shader that fails to compile logs the error and keeps the last pipeline that worked.
- Reloading waits for the GPU to be idle, so expect a short hitch.

## Materials

A material is a pipeline plus the values its shader reads from set 1: colors, numbers, textures. Entities get one through their `MaterialComponent`.

### Using the default material

```cpp
Ref<Graphics::Material> material = SceneManagement::make_default_material(engine.get_context());
entity.add_component<MaterialComponent>().material = material;
```

It is the lit PBR shader (`Basic.slang`). Its color, metallic, roughness and emissive are not stored in the material, they come from `MaterialComponent::surface_properties` of each entity. So many entities can share one material and still have different colors.

### Your own shader

```cpp
Ref<Graphics::Material> toon = Graphics::MaterialFactory::get()->create(
	engine.get_context(), SharedConstants::SHADERS_DIR + "Toon.slang",
	{ .type = Graphics::MaterialType::Lit });
toon->set("bands", 3).set("rim_color", Vec4(1.F, 0.8F, 0.6F, 1.F));
```

The shader must follow the contract of the built-in geometry pass, because that pass draws it:

```slang
import Utility.FrameData;
import Utility.SurfaceData;

struct PushConstants {
	column_major float4x4 model;
	float4 color;
	uint materialIndex;
	uint receivesShadows;
};

[[vk::push_constant]]
PushConstants push;

struct ToonParams {
	int bands;
	float4 rim_color;
};

[[vk::binding(0, 1)]]
ConstantBuffer<ToonParams> params;
```

| Rule | Because |
|------|---------|
| `type = MaterialType::Lit` | The geometry pass only draws `Lit` materials. The default `MaterialCreateInfo` type is `PBR`, which nothing draws. |
| Push constants exactly as above | The geometry pass pushes this struct for every draw |
| Frame data at set 0 | The geometry pass binds it there |
| Your parameters at set 1 | Set 1 is read by reflection: every field of a uniform buffer becomes a parameter you can `set`, every texture a texture slot |
| Vertex inputs at locations 0 to 4 | Position, color, normal, tangent, uv, the mesh vertex layout |
| Color format `RGBA16F`, depth `Depth32` | The scene targets. These are the `MaterialCreateInfo` defaults. |

`surface_properties` of the entity are still available through `GetSurface(push.materialIndex)`.

### Setting values

```cpp
material->set("bands", 4);
material->set_albedo(Vec3(1.F, 0.F, 0.F));
material->set("noise", noise_texture);
Foundation::FrameScheduler::get()->request_frame();
```

- The name is the field name in the shader. An unknown name is ignored.
- Values are uploaded when the material is next drawn. Setting is cheap.
- Uniform fields follow std140 layout, which the material handles. You only pass values.
- Every entity with the same material gets the same values. For per-entity values, use `surface_properties` or a second material.

### What you can't do

- Create the same shader with different `MaterialCreateInfo` and expect hot reload to keep both. Every `create` builds its own pipeline, but a reload rebuilds all materials of that shader with the settings of the first `create`.
- Draw an `Unlit` or `Custom` material through the scene. Nothing draws those types yet. Draw them from your own rendering system with `material->bind(cmd, 1, frame_slot)` and `get_pipeline()`.
- Have more than `SharedConstants::MAX_MATERIALS` (4096) entities with a `MaterialComponent`. The ones past the limit don't get a slot and show the surface of whatever slot they had before.

## Meshes

A `Mesh` is vertices and indices on the CPU. Rendering systems upload it to the GPU the first time they draw it.

```cpp
auto cube = std::make_shared<Graphics::Resources::Mesh>("Crate");
cube->load_from_data(Graphics::Resources::Mesh::generate_cube(1.F));

auto statue = std::make_shared<Graphics::Resources::Mesh>("Statue");
statue->load("/app/models/statue.glb");

entity.add_component<MeshComponent>().set_mesh(cube);
```

| Source | Call |
|--------|------|
| Built-in shapes | `generate_cube(size)`, `generate_sphere(radius, segments, rings)`, `generate_cylinder(radius, height, segments)`, `generate_plane(width, height, width_segments, height_segments)` |
| A model file | `load(path)` with a [virtual path](Platform-Manual). Anything assimp reads: glTF, FBX, OBJ, ... |
| Your own data | `load_from_data(MeshData{ vertices, indices })` |

- `load` throws `std::runtime_error` when the file is missing or assimp can't read it. Catch it if the path comes from a user.
- Files are triangulated. For files under 5 MB, missing normals, tangents and uvs are generated. Bigger files must bring their own.
- A file with several meshes becomes one `Mesh` with one primitive per part. `MeshComponent` has one material slot per primitive.
- `center_mesh_at_origin()` moves the vertices so the bounds are centred on 0.

### Meshes are immutable once drawn

Each rendering system keeps the GPU copy of a mesh for as long as the system lives, keyed by the mesh object. So:

- Don't change a mesh after it has been drawn. The change never reaches the GPU. Build a new `Mesh` and `set_mesh` it instead.
- Keep a mesh alive while any entity uses it. The `Ref` in `MeshComponent` does that for you.
- Generating a new mesh every frame fills GPU memory. For geometry that changes every frame, write your own rendering system with its own vertex buffer, see the [GFX Manual](GFX-Manual).

### Vertex layout

| Location | Field | Type |
|----------|-------|------|
| 0 | `pos` | `Vec3` |
| 1 | `color` | `Vec3` |
| 2 | `normals` | `Vec3` |
| 3 | `tangent` | `Vec4`, `w` is the bitangent sign |
| 4 | `texcoord` | `Vec2` |

The C++ struct is `RHI::Vertex`. The field order in memory differs from the location order, so always go through the struct.

## Textures from files

```cpp
Graphics::Texture::TextureLoader loader;
auto image = loader.load_from_vfs("/app/textures/rock.png");
if (!image.is_valid()) {
	AQUILA_LOG_ERROR("rock.png failed to load");
	return;
}

Ref<GFX::GfxTexture> rock = gpu.create_texture({
	.width = image.width,
	.height = image.height,
	.format = RHI::TextureFormat::RgbA8Srgb,
	.usage = RHI::TextureUsage::Sampled | RHI::TextureUsage::TransferDst,
	.debug_name = "Rock",
});
gpu.upload_texture_data(*rock, image.pixels.get(), image.size_bytes());
material->set("albedo_map", rock);
```

- `load_from_vfs` always returns 4 channels of 8 bits, whatever the file has. `channels` tells you what the file had.
- Color images are usually sRGB: use `RgbA8Srgb`. Data images (normal maps, masks, roughness) are linear: use `RGBA8`.
- `load_hdr_from_file` loads `.hdr` as 32-bit floats, for `RGBA32F` textures and sky images.
- For icons and UI images, use the UI `TextureCache` instead. It caches by path and rasterizes SVGs at the exact size they are drawn.

## 2D drawing

There are two levels.

| You want | Use |
|----------|-----|
| 2D shapes in the editor or over the scene | A UI view and its `DrawList`, see [UI Custom Widgets](UI-Custom-Widgets). This is almost always the right one. |
| Full control, your own window or pass | `Graphics::Renderer2D` directly |

`Renderer2D` batches rectangles, rounded rectangles, sprites, shadows, glyphs and points into as few draws as it can. It draws in pixels with the origin at the top left.

```cpp
const Mat4 ortho = glm::ortho(0.F, width, height, 0.F, -1.F, 1.F);
renderer.begin(cmd, RHI::TextureFormat::RGBA16F, RHI::SampleCount::X1, ortho);
renderer.draw_rect({ .position = { 20.F, 20.F }, .size = { 200.F, 80.F }, .color = { 0.2F, 0.2F, 0.2F, 1.F },
					 .radius = Vec4(6.F) });
renderer.draw_point({ .position = { 120.F, 60.F }, .color = { 1.F, 0.3F, 0.3F, 1.F }, .size = 8.F });
renderer.end();
```

- Call it inside a render graph pass that has a color attachment. `color_format` and `sample_count` must match that attachment.
- Things draw in the order you call them. Later draws are on top.
- `end()` sends what is left. Nothing is visible before it.
- Create one `Renderer2D` per place you draw from and keep it. It owns its buffers and pipelines.
- About 10 000 shapes per `begin`/`end` (`SharedConstants::MAX_QUADS`). Past that, shapes are dropped.
- Windows opened with `Rendering::open_content_window` hand you a ready `Renderer2D` in their render callback.
