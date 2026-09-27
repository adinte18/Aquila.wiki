# GFX Manual

How to put data on the GPU, get it back, and keep it alive for exactly as long as the GPU needs it. The function list is on the [GFX](GFX) page. Drawing inside the frame is covered in [Adding a Render Pass](Guide-Render-Pass), this page covers everything around it.

GFX is the layer you use. It wraps the RHI, which talks to Vulkan. You never create Vulkan objects yourself.

## Where you get the context

```cpp
GFX::GfxContext &gpu = engine.get_context();
```

In a rendering system, `on_init(GfxContext &ctx)` hands it to you. There is one context for the whole application.

## Choosing memory

Every buffer lives in one memory domain. Pick it by who writes the data and how often.

| Domain | CPU can write | CPU can read | GPU speed | Use it for |
|--------|---------------|--------------|-----------|-----------|
| `GpuOnly` | No | No | Fastest | Meshes, big static data, anything the GPU writes and reads |
| `CpuToGpu` | Yes | Slow | Good | Data you change often: uniforms, per-frame instance data, dynamic vertices |
| `GpuToCpu` | Slow | Yes | Good | Reading results back: compute output, picking, screenshots |
| `CpuOnly` | Yes | Yes | Slow | Staging buffers for uploads |

`CpuToGpu`, `GpuToCpu` and `CpuOnly` buffers are mapped for their whole life. `write()` copies straight in. `GpuOnly` buffers can't be written from the CPU: `write()` asserts. Upload through a staging buffer instead.

## Uploading a buffer

Data that changes often, write it directly:

```cpp
m_params = gpu.create_buffer({
	.size = sizeof(WaterParams),
	.usage = RHI::BufferUsage::UniformBuffer,
	.domain = RHI::MemoryDomain::CpuToGpu,
	.debug_name = "WaterParams",
});
m_params->write(&params, sizeof(WaterParams));
```

Static data, once, into fast memory:

```cpp
const Uint64 size = sizeof(Vec4) * points.size();

Ref<GFX::GfxBuffer> staging = gpu.create_buffer({
	.size = size,
	.usage = RHI::BufferUsage::TransferSrc,
	.domain = RHI::MemoryDomain::CpuOnly,
	.debug_name = "PointsStaging",
});
staging->write(points.data(), size);

m_points = gpu.create_buffer({
	.size = size,
	.usage = RHI::BufferUsage::StorageBuffer | RHI::BufferUsage::TransferDst,
	.domain = RHI::MemoryDomain::GpuOnly,
	.debug_name = "Points",
});
gpu.copy_buffer(*staging, *m_points, size);
```

- `copy_buffer` waits until the copy is done. It is for loading, not for every frame.
- The destination needs `TransferDst` in its usage, the source `TransferSrc`.
- `write(data)` without a size copies the whole buffer, so `data` must be at least that big.
- Call `flush()` after writing mapped memory. On most GPUs it does nothing, on some it is required for the GPU to see your data.

## Textures

```cpp
m_heightmap = gpu.create_texture({
	.width = 512,
	.height = 512,
	.format = RHI::TextureFormat::R32F,
	.usage = RHI::TextureUsage::Sampled | RHI::TextureUsage::TransferDst,
	.sampler = RHI::SamplerDesc::texture2_d(),
	.debug_name = "Heightmap",
});
gpu.upload_texture_data(*m_heightmap, heights.data(), heights.size() * sizeof(F32));
```

- `upload_texture_data` fills mip 0 of layer 0, then waits until it is done. For a full mip chain use `upload_texture_mips(texture, levels)`, one byte vector per level.
- After an upload the texture is ready to sample. `is_ready()` tells you.
- To load an image file, use `Graphics::Texture::TextureLoader`, see the [Graphics Manual](Graphics-Manual).

### Formats

| You store | Format |
|-----------|--------|
| Colors from an image file | `RGBA8`, or `RgbA8Srgb` if the file is sRGB and you want the GPU to linearize it |
| HDR color, render targets | `RGBA16F` |
| One float per pixel: heights, masks, distances | `R32F`, or `R16F` if precision allows |
| Ids | `R32UI` |
| Depth | `Depth32` |

Your pixel data must match the format byte for byte: `RGBA8` is 4 bytes per pixel, `R32F` 4, `RGBA16F` 8, `RGBA32F` 16.

### Samplers

The sampler belongs to the texture. It is set in `TextureDesc::sampler` and used whenever the texture is bound.

| Want | Sampler |
|------|---------|
| A regular repeating texture with mips | `SamplerDesc::texture2_d()` |
| No filtering, exact texels (ids, lookup tables) | `min_filter = Nearest`, `mag_filter = Nearest` |
| No repeat at the edges | `address_u = ClampToEdge`, `address_v = ClampToEdge` (the default) |

The default `SamplerDesc{}` clamps, filters linearly and has `max_lod = 0`, so it only ever reads mip 0. Use `texture2_d()` if you uploaded mips.

### Render targets

A texture you draw into needs `ColorAttachment` or `DepthAttachment` in its usage, and `Sampled` if a later pass reads it. Its format and sample count must match the pipeline that draws into it.

Recreate targets when the size changes. Drop the old one first, otherwise both are alive until the old one is freed:

```cpp
void BloomSystem::on_resize(Uint32 width, Uint32 height) {
	m_bright.reset();
	m_bright = gpu.create_texture({ .width = width / 2, .height = height / 2, ... });
}
```

## Binding resources

A shader reads buffers and textures through descriptor sets. The layout describes the slots, the set fills them.

```cpp
m_layout = gpu.create_descriptor_set_layout({
	.bindings = {
		{ .binding = 0, .type = RHI::DescriptorType::UniformBuffer, .stages = RHI::ShaderStageFlags::Fragment },
		{ .binding = 1, .type = RHI::DescriptorType::CombinedImageSampler, .stages = RHI::ShaderStageFlags::Fragment },
	},
});

for (Usize slot = 0; slot < SharedConstants::MAX_FRAMES_IN_FLIGHT; ++slot) {
	m_sets[slot] = gpu.allocate_descriptor_set(*m_layout);
	m_sets[slot]->set_buffer(0, *m_params[slot]).set_texture(1, *m_heightmap).flush();
}
```

```slang
[[vk::binding(0, 1)]] ConstantBuffer<WaterParams> params;
[[vk::binding(1, 1)]] Sampler2D heightmap;
```

- The shader's `[[vk::binding(binding, set)]]` must match the layout and the index you pass to `bind_descriptor_set(set, ...)`.
- The pipeline needs the layout too: `desc.set_layouts = { ..., &m_layout->get_rhi() }`, in set order.
- Nothing changes until `flush()`.
- `set_texture` binds a sampled texture. Storage images (`RWTexture2D`) can't be bound yet. Write results to a storage buffer instead.
- Set 0 is usually the frame data (camera, time, lights), so put your own resources in set 1 and up. See [Adding a Render Pass](Guide-Render-Pass).

### Push constants

For small data that changes per draw: a model matrix, a color, an index.

```cpp
struct DrawConstants {
	Mat4 model;
	Vec4 tint;
};
cmd.push_constants(DrawConstants{ model, tint }, RHI::ShaderStageFlags::Vertex | RHI::ShaderStageFlags::Fragment);
```

- 128 bytes at most, for all stages together.
- The pipeline declares the range: `desc.push_constants = { { stages, 0, sizeof(DrawConstants) } }`. Stages and size must match what you push.
- Keep the C++ struct laid out like the shader struct: `Vec4` before `F32`, and pad to 16 bytes when in doubt.

## Frames in flight

The CPU records frame N+1 while the GPU still draws frame N. `SharedConstants::MAX_FRAMES_IN_FLIGHT` (2) frames can be in flight at once.

Anything you rewrite every frame needs one copy per frame in flight: uniform buffers, instance buffers, descriptor sets that point at them. Pick the copy with the frame slot:

```cpp
std::array<Ref<GFX::GfxBuffer>, SharedConstants::MAX_FRAMES_IN_FLIGHT> m_params;

void WaterSystem::add_passes(RG::RenderGraph &graph, Rendering::FrameContext &ctx) {
	m_params[ctx.frame_slot]->write(&m_settings, sizeof(WaterParams));
	...
}
```

With a single buffer, you overwrite data the GPU is still reading. That shows up as flicker, values from the wrong frame, or a crash.

Data you write once and never change needs only one copy.

## Lifetimes

GPU objects are `Ref`. When the last `Ref` goes away the object isn't freed right away: it waits until every frame that could still use it has finished. So:

- Dropping a `Ref` is always safe, even in the middle of a frame.
- Memory comes back a frame or two later, not immediately. Reset the old `Ref` before creating a large replacement.
- `destroy_immediate()` frees now. Only use it when you know the GPU isn't using the object, for example right after `gpu.wait_idle()`.
- Free everything in `on_detach` or `on_shutdown`. The context is destroyed after the modules, so objects that outlive it crash on exit.

## Compute

Compute runs inside the render graph like any other pass, with a compute pipeline and `dispatch`:

```cpp
m_pipeline = Graphics::Shader::ReloadablePipeline::create(ctx, shader, [this, shader](GFX::GfxContext &gpu) {
	std::vector<RHI::VulkanCompiledStage> stages;
	std::string error;
	if (!RHI::VulkanShaderCompiler::compile_file(shader, stages, error)) {
		AQUILA_LOG_ERROR("Particles: {}", error);
		return Ref<GFX::GfxPipeline>{};
	}
	RHI::ComputePipelineDesc desc{};
	desc.compute_shader = { .stage = RHI::ShaderStageFlags::Compute,
							.spirv = stages[0].spirv,
							.entry_point = stages[0].entry_point_name };
	desc.set_layouts = { &m_layout->get_rhi() };
	desc.debug_name = "Particles";
	return gpu.create_compute_pipeline(desc);
});
```

```cpp
RG::RGBufferHandle particles = graph.import_buffer(m_particles.get(), "Particles", RG::ResourceState::UnorderedAccess);

graph.add_pass(
	"SimulateParticles",
	[&particles](RG::RGPassBuilder &builder) {
		particles = builder.write_buffer(particles);
		builder.mark_as_side_effect();
	},
	[this, count = m_count](GFX::GfxCommandList &cmd, RG::RGRegistry &) {
		cmd.bind_pipeline(m_pipeline->get());
		cmd.bind_descriptor_set(0, *m_set);
		cmd.dispatch((count + 63) / 64, 1, 1);
	});
```

```slang
[[vk::binding(0, 0)]] RWStructuredBuffer<Particle> particles;

[shader("compute")]
[numthreads(64, 1, 1)]
void main(uint3 id : SV_DispatchThreadID) {
	...
}
```

- Group counts are in groups, not threads: divide by `numthreads` and round up.
- Declare what you write with `write_buffer`. A later pass that reads the buffer then runs after yours.
- A compute pass that only writes your own buffer is culled unless something reads the buffer or you call `mark_as_side_effect()`.
- The descriptor type for `RWStructuredBuffer` is `StorageBuffer`, and the buffer needs `BufferUsage::StorageBuffer`.

## Reading results back

The GPU runs behind the CPU. To read something it wrote, wait until the frame that wrote it has finished.

For a one-off read, record the work, wait, then read:

```cpp
Ref<GFX::GfxBuffer> readback = gpu.create_buffer({
	.size = byte_size,
	.usage = RHI::BufferUsage::TransferDst,
	.domain = RHI::MemoryDomain::GpuToCpu,
	.debug_name = "Readback",
});

gpu.execute_immediate(RHI::CommandListType::Graphics, [&](GFX::GfxCommandList &cmd) {
	cmd.transition_texture(*texture, RHI::ResourceState::ShaderRead, RHI::ResourceState::TransferSrc);
	cmd.copy_texture_to_buffer(*texture, *readback, width, height);
	cmd.transition_texture(*texture, RHI::ResourceState::TransferSrc, RHI::ResourceState::ShaderRead);
});

readback->invalidate();
const auto *pixels = static_cast<const Uint8 *>(readback->map());
```

- `execute_immediate` records your function, submits and waits. It stalls the GPU, so only use it outside the per-frame path.
- The copy doesn't change the texture's state for you. Move it to `TransferSrc` before and back after, as above. The first state is the one it is in now: `ShaderRead` after an upload or a pass that sampled it, `ColorAttachment` right after a pass drew into it.
- The texture needs `TextureUsage::TransferSrc`. Only color textures can be copied, not depth.
- Call `invalidate()` before reading mapped `GpuToCpu` memory.

Reading every frame without stalling: keep one readback buffer per frame in flight, copy in frame N, and read that copy when its slot comes around again, two frames later. The picking system and the GPU timings work this way.

## GPU timings

```cpp
Unique<RHI::IRHIQueryPool> pool = gpu.create_timestamp_pool(2);

cmd.reset_queries(*pool, 0, 2);
cmd.write_timestamp(*pool, 0);
do_work(cmd);
cmd.write_timestamp(*pool, 1);

std::array<Uint64, 2> ticks{};
if (pool->read_timestamps(0, ticks)) {
	const F64 ms = static_cast<F64>(ticks[1] - ticks[0]) * pool->get_nanoseconds_per_tick() / 1.0e6;
}
```

`read_timestamps` doesn't wait. It returns `false` while the GPU hasn't reached them, so read the pool of an earlier frame. For render passes this is already done for you, see the GPU timings on the [Rendering](Rendering) page.

## Debugging

- Give everything a `debug_name`. It shows up in validation messages and RenderDoc.
- Debug builds enable the Vulkan validation layers. Their messages are logged as errors, with the `VUID` that tells you which rule you broke. Search the VUID in the Vulkan spec.
- `cmd.push_debug_group("Water")` / `pop_debug_group()` group your commands in RenderDoc.
- A black or missing result is almost always one of: a pipeline format that doesn't match the target, a descriptor set not flushed, a pass that was culled, or a buffer written while the GPU was reading it.
