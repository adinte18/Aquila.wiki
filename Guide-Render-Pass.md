# Adding a Render Pass

To draw something new you write a rendering system. A system owns its pipelines and GPU resources, and every frame it adds one or more passes to the [Render Graph](Render-Graph). You register it from a module.

This page builds a vignette effect from start to finish, then covers the variations. Read [How the Render Graph Works](Render-Graph-Internals) when a pass doesn't run or runs in the wrong order.

## What you can draw into

| Target | Handle | Format | Can you sample it |
|--------|--------|--------|-------------------|
| Scene color | `ctx.h_scene_color` | `RGBA16F`, 1 sample | Yes, from a later pass |
| Scene depth | `ctx.h_depth` | `Depth32`, 1 sample | Yes, from a pass that doesn't also use it as its depth attachment |
| Object picking | `ctx.h_object_picking` | `R32UI` | No |
| Your own textures | `graph.declare_texture(...)` or `graph.import_texture(...)` | Anything | Yes |

Your pipeline's `color_formats`, `depth_format` and `sample_count` must match the attachments you bind, or Vulkan validation fails.

## 1. The shader

Put it in `Engine/Shaders/`. One `.slang` file holds both stages, each named `main`.

```slang
import "Utils.slang";

struct VignetteConstants {
	float4 color;
	float strength;
};

[[vk::push_constant]]
VignetteConstants push;

struct VSOutput {
	float4 position : SV_Position;
	float2 uv : TEXCOORD0;
};

[shader("vertex")]
VSOutput main(uint vertex_index : SV_VertexID) {
	VSOutput o;
	o.position = FullscreenVertexPosition(vertex_index);
	o.uv = FullscreenTexCoord(vertex_index);
	return o;
}

[shader("fragment")]
float4 main(VSOutput input) : SV_Target {
	float2 d = input.uv - 0.5;
	return float4(push.color.rgb, saturate(dot(d, d) * push.strength));
}
```

What the shader can use:

| Need | How |
|------|-----|
| Camera and time | `import Utility.FrameData;` gives `frameData` at set 0, binding 0: `frameData.mainCamera.viewProjection`, `frameData.time`, `frameData.screenResolution`, and `WorldToClip(position)`. Bind `ctx.frame_data->get_descriptor_set(ctx.frame_slot)` at set 0. |
| Your own textures and buffers | `[[vk::binding(binding, set)]]`. Use set 1 and up if you also use frame data. |
| Small per-draw values | `[[vk::push_constant]]`, 128 bytes at most |
| Mesh vertices | `[[vk::location(n)]]`: 0 position, 1 color, 2 normal, 3 tangent, 4 uv |
| A fullscreen triangle | `FullscreenVertexPosition(id)` and `FullscreenTexCoord(id)` from `Utils.slang`, no vertex buffer |

## 2. The system

```cpp
#include "Aquila/Foundation/SharedConstants.h"
#include "Aquila/GFX/GfxCommandList.h"
#include "Aquila/GFX/GfxContext.h"
#include "Aquila/Graphics/RenderGraph/RGGraph.h"
#include "Aquila/Graphics/RenderGraph/RGPassBuilder.h"
#include "Aquila/Graphics/Shader/ReloadablePipeline.h"
#include "Aquila/RHI/Vulkan/VulkanShaderCompiler.h"
#include "Aquila/Rendering/FrameContext.h"
#include "Aquila/Rendering/Systems/RenderingSystemBase.h"

using namespace Aquila;
namespace RG = Aquila::Graphics::RG;

struct VignetteConstants {
	Vec4 color = Vec4(0.F, 0.F, 0.F, 1.F);
	F32 strength = 1.5F;
};

class VignetteSystem final : public Rendering::RenderingSystemBase {
  public:
	VignetteConstants settings;

	void on_init(GFX::GfxContext &ctx) override {
		RenderingSystemBase::on_init(ctx);
		const std::string shader = SharedConstants::SHADERS_DIR + "Vignette.slang";
		m_pipeline = Graphics::Shader::ReloadablePipeline::create(ctx, shader, [shader](GFX::GfxContext &gpu) {
			std::vector<RHI::VulkanCompiledStage> stages;
			std::string error;
			if (!RHI::VulkanShaderCompiler::compile_file(shader, stages, error)) {
				AQUILA_LOG_ERROR("Vignette: {}", error);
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
			desc.depth_stencil.depth_test = false;
			desc.depth_stencil.depth_write = false;
			desc.blend_attachments = { RHI::BlendAttachmentDesc{
				.enable = true,
				.src_color = RHI::BlendFactor::SrcAlpha,
				.dst_color = RHI::BlendFactor::OneMinusSrcAlpha,
				.color_op = RHI::BlendOp::Add,
				.src_alpha = RHI::BlendFactor::One,
				.dst_alpha = RHI::BlendFactor::OneMinusSrcAlpha,
				.alpha_op = RHI::BlendOp::Add,
			} };
			desc.color_formats = { RHI::TextureFormat::RGBA16F };
			desc.depth_format = RHI::TextureFormat::None;
			desc.push_constants = { { RHI::ShaderStageFlags::Fragment, 0, sizeof(VignetteConstants) } };
			return gpu.create_graphics_pipeline(desc);
		});
	}

	void add_passes(RG::RenderGraph &graph, Rendering::FrameContext &ctx) override {
		if (!m_pipeline || !m_pipeline->is_valid()) {
			return;
		}
		graph.add_pass(
			"Vignette",
			[&ctx](RG::RGPassBuilder &builder) {
				ctx.h_scene_color = builder.set_color_attachment(0, ctx.h_scene_color, RG::AttachmentLoadOp::Load);
			},
			[this, constants = settings](GFX::GfxCommandList &cmd, RG::RGRegistry &) {
				cmd.bind_pipeline(m_pipeline->get());
				cmd.push_constants(constants, RHI::ShaderStageFlags::Fragment);
				cmd.draw(3);
			});
	}

  private:
	Ref<Graphics::Shader::ReloadablePipeline> m_pipeline;
};
```

## 3. Register it

```cpp
void MyModule::on_attach(Application::EngineContext &engine) {
	m_vignette = &engine.get_renderer().add_system<VignetteSystem>();
}
```

Keep the returned pointer to change `m_vignette->settings` later, then request a frame.

## 4. Check it runs

- In the editor, Show, Overlays, GPU Timings lists every pass that ran, with its time. If yours is missing, it was culled or the pipeline failed to build.
- The log shows shader compile errors. In debug builds, saving the `.slang` file rebuilds the pipeline.
- `cmd.push_debug_group("name")` / `pop_debug_group()` labels your draws in RenderDoc.

---

## Variation: drawing scene meshes

Draw on top of the lit scene and test against the depth the geometry wrote:

```cpp
graph.add_pass(
	"Highlights",
	[&ctx](RG::RGPassBuilder &builder) {
		ctx.h_scene_color = builder.set_color_attachment(0, ctx.h_scene_color, RG::AttachmentLoadOp::Load);
		builder.set_depth_attachment(ctx.h_depth, RG::AttachmentLoadOp::Load, RG::AttachmentStoreOp::Store,
									 RG::AttachmentLoadOp::DontCare, RG::AttachmentStoreOp::DontCare, true);
	},
	[this, draws = std::move(draws), frame_set = &ctx.frame_data->get_descriptor_set(ctx.frame_slot)](
		GFX::GfxCommandList &cmd, RG::RGRegistry &) {
		cmd.bind_pipeline(m_pipeline->get());
		cmd.bind_descriptor_set(0, *frame_set);
		for (const Draw &draw : draws) {
			cmd.push_constants(draw.model);
			cmd.bind_vertex_buffer(draw.mesh->get_vertex_buffer());
			cmd.bind_index_buffer(draw.mesh->get_index_buffer());
			cmd.draw_indexed(draw.mesh->get_index_count());
		}
	});
```

Collect `draws` in `add_passes` with `get_or_upload_mesh(mesh.data)`, see the [Render Graph](Render-Graph) page. The pipeline needs `depth_format = Depth32`, `depth_test = true`, `depth_write = false` and `set_layouts = { &Rendering::SceneFrameData::get()->get_layout().get_rhi() }`. Leave `no_vertex_input` false so it uses the mesh vertex layout.

## Variation: reading the scene image

A pass can't read and write the same texture. To post-process the scene color, write the result into a temporary texture, then copy it back in a second pass:

```cpp
RG::RGTextureHandle result = graph.declare_texture({
	.width = ctx.width,
	.height = ctx.height,
	.format = RHI::TextureFormat::RGBA16F,
	.debug_name = "BlurResult",
});

graph.add_pass(
	"Blur",
	[&](RG::RGPassBuilder &builder) {
		builder.read_texture(ctx.h_scene_color);
		result = builder.set_color_attachment(0, result, RG::AttachmentLoadOp::DontCare);
	},
	[this, source = ctx.h_scene_color, slot = ctx.frame_slot](GFX::GfxCommandList &cmd, RG::RGRegistry &registry) {
		GFX::GfxDescriptorSet &set = *m_blur_sets[slot];
		set.set_texture(0, registry.get_texture(source)).flush();
		cmd.bind_pipeline(m_blur->get());
		cmd.bind_descriptor_set(0, set);
		cmd.draw(3);
	});

graph.add_pass(
	"BlurCopyBack",
	[&](RG::RGPassBuilder &builder) {
		builder.read_texture(result);
		ctx.h_scene_color = builder.set_color_attachment(0, ctx.h_scene_color, RG::AttachmentLoadOp::DontCare);
	},
	[this, result, slot = ctx.frame_slot](GFX::GfxCommandList &cmd, RG::RGRegistry &registry) {
		GFX::GfxDescriptorSet &set = *m_copy_sets[slot];
		set.set_texture(0, registry.get_texture(result)).flush();
		cmd.bind_pipeline(m_copy->get());
		cmd.bind_descriptor_set(0, set);
		cmd.draw(3);
	});
```

## Precautions

- One descriptor set per frame in flight. Two frames are on the GPU at once. If you rewrite a set the previous frame still uses, you get flicker or a crash. Keep `std::array<Ref<GFX::GfxDescriptorSet>, SharedConstants::MAX_FRAMES_IN_FLIGHT>` and index it with `ctx.frame_slot`. The same goes for any buffer you write every frame.
- Bind graph textures inside execute, every frame. `registry.get_texture(handle)` only works there, and a temporary texture can get different memory each frame.
- Store every handle a write returns. Otherwise later passes read an older version and run in the wrong order.
- A pass nobody needs is dropped silently. It survives only if it writes the scene color or another imported texture, feeds a pass that does, or calls `builder.mark_as_side_effect()`.
- Capture by value in execute. Setup runs immediately. Execute runs later, after your local variables are gone.
- Don't write depth unless you mean to. Pass `read_only = true` to `set_depth_attachment` to test without writing.
- Check the pipeline before using it. A failed shader leaves `is_valid()` false, including after a hot reload.
- Temporary textures are allocated each frame. Fine for effects. For a large target you need every frame, create it yourself in `on_init` and `on_resize`, then `graph.import_texture(...)` it each frame.
- Resize. Override `on_resize(width, height)` to recreate textures you own. Reset the old `Ref` before creating the new one.
- Respect settings. Read `ctx.settings` (grid, sky, shadows, debug view) if your pass should follow the Show toggles.
- Order. Passes run in the order they are added, and your system adds its passes after every built-in one. You can't place a pass before the geometry.
