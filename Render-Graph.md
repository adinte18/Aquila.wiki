# Render Graph

Namespace `Aquila::Graphics::RG`, headers in `Aquila/Graphics/RenderGraph/`.

Every frame, each rendering system adds passes to the graph. A pass says which textures and buffers it reads and writes. The graph orders the passes, inserts the barriers, allocates temporary textures and shares their memory when their lifetimes don't overlap. You never write a barrier by hand.

![](Images/render-graph.png)

The render pipeline compiles, executes and resets the graph for you. You only write `add_passes`. For a step by step walkthrough see [Adding a Render Pass](Guide-Render-Pass), for what the graph does internally see [How the Render Graph Works](Render-Graph-Internals).

## A pass

```cpp
void MySystem::add_passes(RG::RenderGraph &graph, FrameContext &ctx) {
	graph.add_pass(
		"MyPass",
		[&ctx](RG::RGPassBuilder &builder) {
			ctx.h_scene_color = builder.set_color_attachment(0, ctx.h_scene_color, RG::AttachmentLoadOp::Load);
			builder.set_depth_attachment(ctx.h_depth, RG::AttachmentLoadOp::Load, RG::AttachmentStoreOp::Store,
										 RG::AttachmentLoadOp::DontCare, RG::AttachmentStoreOp::DontCare, true);
		},
		[this](GFX::GfxCommandList &cmd, RG::RGRegistry &) {
			cmd.bind_pipeline(m_pipeline->get());
			cmd.draw(3);
		});
}
```

`add_pass` takes two functions:

- Setup runs right away. Declare what the pass reads and writes. No GPU work here.
- Execute runs later, while the frame is recorded. Record commands here. Capture what you need by value, because the setup scope is gone by then.

## The one rule

Every write returns a new handle. Always store it:

```cpp
ctx.h_scene_color = builder.set_color_attachment(0, ctx.h_scene_color, RG::AttachmentLoadOp::Load);
```

That's how the graph knows your pass comes after the one that wrote the texture before you. If you keep the old handle, later passes read the wrong version and the order breaks. Reads, and depth attachments with `read_only = true`, don't create a new handle.

## A full system

```cpp
#include "Aquila/Rendering/Systems/RenderingSystemBase.h"
#include "Aquila/Graphics/Shader/ReloadablePipeline.h"

class FogSystem final : public Aquila::Rendering::RenderingSystemBase {
  public:
	void on_init(GFX::GfxContext &ctx) override;
	void add_passes(RG::RenderGraph &graph, FrameContext &ctx) override;

  private:
	Ref<Graphics::Shader::ReloadablePipeline> m_pipeline;
};
```

```cpp
void FogSystem::on_init(GFX::GfxContext &ctx) {
	RenderingSystemBase::on_init(ctx);

	const std::string shader = SharedConstants::SHADERS_DIR + "Fog.slang";
	m_pipeline = Graphics::Shader::ReloadablePipeline::create(ctx, shader, [shader](GFX::GfxContext &build_ctx) {
		std::vector<RHI::VulkanCompiledStage> stages;
		std::string error;
		if (!RHI::VulkanShaderCompiler::compile_file(shader, stages, error)) {
			AQUILA_LOG_ERROR("Fog shader: {}", error);
			return Ref<GFX::GfxPipeline>{};
		}

		RHI::GraphicsPipelineDesc desc{};
		for (auto &stage : stages) {
			RHI::ShaderStageDesc stage_desc{ .spirv = stage.spirv, .entry_point = stage.entry_point_name };
			if (stage.stage == VK_SHADER_STAGE_VERTEX_BIT) {
				stage_desc.stage = RHI::ShaderStageFlags::Vertex;
				desc.vertex_shader = stage_desc;
			} else {
				stage_desc.stage = RHI::ShaderStageFlags::Fragment;
				desc.fragment_shader = stage_desc;
			}
		}
		desc.no_vertex_input = true;
		desc.raster.cull_mode = RHI::CullMode::None;
		desc.color_formats = { RHI::TextureFormat::RGBA16F };
		desc.depth_format = RHI::TextureFormat::Depth32;
		return build_ctx.create_graphics_pipeline(desc);
	});
}
```

`ReloadablePipeline` rebuilds the pipeline when the shader file changes, in debug builds. Add the system with `engine.get_renderer().add_system<FogSystem>()`.

## Temporary textures

Declare them in `add_passes`. The graph creates and frees them.

```cpp
RG::RGTextureHandle half = graph.declare_texture({
	.width = ctx.width / 2,
	.height = ctx.height / 2,
	.format = RHI::TextureFormat::RGBA16F,
	.debug_name = "HalfRes",
});

graph.add_pass(
	"Downsample",
	[&](RG::RGPassBuilder &builder) {
		builder.read_texture(ctx.h_scene_color);
		half = builder.set_color_attachment(0, half, RG::AttachmentLoadOp::DontCare);
	},
	[this, source = ctx.h_scene_color, slot = ctx.frame_slot](GFX::GfxCommandList &cmd, RG::RGRegistry &registry) {
		GFX::GfxDescriptorSet &set = *m_sets[slot];
		set.set_texture(0, registry.get_texture(source)).flush();
		cmd.bind_pipeline(m_downsample->get());
		cmd.bind_descriptor_set(0, set);
		cmd.draw(3);
	});
```

Get the real texture with `registry.get_texture(handle)` inside execute, never earlier, and bind it every frame. The graph may give a temporary texture different memory each frame.

`m_sets` holds one descriptor set per frame in flight (`std::array<Ref<GFX::GfxDescriptorSet>, SharedConstants::MAX_FRAMES_IN_FLIGHT>`). Two frames are on the GPU at once, so rewriting a single set would change it under the previous frame.

## Push constants

```cpp
struct FogConstants {
	Vec4 color;
	F32 density;
};

desc.push_constants = { { RHI::ShaderStageFlags::Fragment, 0, sizeof(FogConstants) } };

cmd.push_constants(FogConstants{ .color = m_color, .density = 0.02F }, RHI::ShaderStageFlags::Fragment);
```

## Drawing scene meshes

Collect draws in `add_passes`, move them into execute:

```cpp
struct Draw {
	Ref<GFX::GfxMesh> mesh;
	Mat4 mvp;
};

std::vector<Draw> draws;
ctx.scene->get_entity_manager()->for_each<TransformComponent, MeshComponent>(
	[&](TransformComponent &transform, MeshComponent &mesh) {
		if (mesh.is_valid()) {
			draws.push_back({ get_or_upload_mesh(mesh.data), ctx.view_projection * transform.get_world_matrix() });
		}
	});

graph.add_pass(
	"MyMeshes",
	[&ctx](RG::RGPassBuilder &builder) {
		ctx.h_scene_color = builder.set_color_attachment(0, ctx.h_scene_color, RG::AttachmentLoadOp::Load);
	},
	[this, draws = std::move(draws)](GFX::GfxCommandList &cmd, RG::RGRegistry &) {
		cmd.bind_pipeline(m_pipeline->get());
		for (const Draw &draw : draws) {
			cmd.push_constants(draw.mvp);
			cmd.bind_vertex_buffer(draw.mesh->get_vertex_buffer());
			cmd.bind_index_buffer(draw.mesh->get_index_buffer());
			cmd.draw_indexed(draw.mesh->get_index_count());
		}
	});
```

---

## RenderGraph

| Method | Description |
|--------|-------------|
| `add_pass(name, setup, execute)` | Adds a pass |
| `declare_texture(const RGTextureDesc &)` | Temporary texture for this frame |
| `declare_buffer(const RGBufferDesc &)` | Temporary buffer for this frame |
| `import_texture(GfxTexture *, name, initial_state)` | Makes a texture you own usable in passes |
| `import_buffer(GfxBuffer *, name, initial_state)` | Same for buffers |

## RGPassBuilder

| Method | Returns | Description |
|--------|---------|-------------|
| `read_texture(handle, state = ShaderRead)` | Same handle | Sampled or read in the pass |
| `write_texture(handle, state = ColorAttachment)` | New handle | Written in the pass |
| `read_buffer(handle, state = ShaderRead)` | Same handle | Read in the pass |
| `write_buffer(handle, state = UnorderedAccess)` | New handle | Written in the pass |
| `set_color_attachment(slot, handle, load = Clear, store = Store, clear = {})` | New handle | Render target at `slot` |
| `set_depth_attachment(handle, depth_load = Clear, depth_store = Store, stencil_load = DontCare, stencil_store = DontCare, read_only = false, clear = {})` | New handle, same if read only | Depth target |
| `mark_as_side_effect()` | | Keep the pass even if nothing reads its output |

The graph drops passes whose output nobody uses. Call `mark_as_side_effect()` when your pass writes something the graph can't see.

## RGRegistry

Passed to execute.

| Method | Description |
|--------|-------------|
| `get_texture(handle)` | The `GfxTexture` behind a handle |
| `get_buffer(handle)` | The `GfxBuffer` behind a handle |
| `get_texture_desc(handle)` | Its description |

## Types

`RGTextureDesc`: `width`, `height`, `mip_levels = 1`, `array_layers = 1`, `format = RGBA8`, `usage = ColorAttachment | Sampled`, `samples = X1`, `debug_name`.

`RGBufferDesc`: `size`, `usage`, `domain = GpuOnly`, `debug_name`.

`AttachmentLoadOp`: `Load` keeps what is there, `Clear` clears it, `DontCare` leaves it undefined.

`AttachmentStoreOp`: `Store` keeps the result, `DontCare` throws it away.

`ClearColor`: `color` (`Vec4`). `ClearDepth`: `depth = 1`, `stencil = 0`.
