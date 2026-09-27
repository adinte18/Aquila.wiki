# GFX

Namespace `Aquila::GFX`, headers in `Aquila/GFX/`.

The GPU objects you work with. They sit on top of the RHI, the backend layer that talks to Vulkan. Use GFX, not RHI. Descriptions of what to create (`BufferDesc`, `TextureDesc`, ...) live in `Aquila/RHI/Backend/RHITypes.h`.

Everything is created through `GfxContext` and returned as a `Ref`. Dropping the last `Ref` is enough: the object is destroyed once the GPU has finished using it.

```cpp
GFX::GfxContext &gpu = engine.get_context();

Ref<GFX::GfxBuffer> buffer = gpu.create_buffer({
	.size = sizeof(Vec4) * 64,
	.usage = RHI::BufferUsage::UniformBuffer,
	.domain = RHI::MemoryDomain::CpuToGpu,
	.debug_name = "MyBuffer",
});
buffer->write(colors.data(), sizeof(Vec4) * colors.size());
```

## GfxContext

`#include "Aquila/GFX/GfxContext.h"`

| Method | Description |
|--------|-------------|
| `create_buffer(const BufferDesc &)` | New `GfxBuffer` |
| `create_texture(const TextureDesc &)` | New `GfxTexture` |
| `create_graphics_pipeline(const GraphicsPipelineDesc &)` | New `GfxPipeline` |
| `create_compute_pipeline(const ComputePipelineDesc &)` | New compute `GfxPipeline` |
| `create_descriptor_set_layout(const DescriptorSetLayoutDesc &)` | Describes what a descriptor set holds |
| `allocate_descriptor_set(GfxDescriptorSetLayout &)` | New `GfxDescriptorSet` |
| `create_command_list(type, name)` | New `GfxCommandList` |
| `upload_texture_data(texture, data, byte_size)` | Copies pixels into a texture |
| `upload_texture_mips(texture, levels)` | Copies every mip level |
| `copy_buffer(src, dst, size, src_offset, dst_offset)` | GPU copy between buffers |
| `execute_immediate(type, func)` | Records `func(cmd)`, submits and waits. For one-off uploads. |
| `wait_idle()` | Waits until the GPU is done with everything |

## GfxCommandList

`#include "Aquila/GFX/GfxCommandList.h"`

Inside a render graph pass you get one already recording.

| Method | Description |
|--------|-------------|
| `bind_pipeline(pipeline)` | Pipeline for the next draws |
| `bind_descriptor_set(set, descriptor_set)` | Resources at set index `set` |
| `push_constants(data, stages = Vertex, offset = 0)` | Small per-draw data. `data` can be any struct. |
| `bind_vertex_buffer(buffer, binding = 0, offset = 0)` | Vertex data |
| `bind_index_buffer(buffer, format = UInt32, offset = 0)` | Index data |
| `draw(vertex_count, instance_count = 1, first_vertex = 0, first_instance = 0)` | Draw |
| `draw_indexed(index_count, instance_count = 1, first_index = 0, vertex_offset = 0, first_instance = 0)` | Indexed draw |
| `draw_indirect(buffer, offset, draw_count, stride)`, `draw_indexed_indirect(...)` | Draw arguments from a buffer |
| `dispatch(x, y, z)` | Compute dispatch |
| `set_viewport(x, y, width, height, min_depth = 0, max_depth = 1)` | Viewport |
| `set_scissor(x, y, width, height)` | Scissor rectangle |
| `copy_buffer_to_texture(src, dst, width, height, layer = 0, mip = 0)` | Buffer to texture copy |
| `copy_texture_to_buffer(src, dst, width, height, ...)` | Texture to buffer copy |
| `fill_buffer(buffer, value = 0, offset = 0, size = WHOLE_SIZE)` | Fills a buffer |
| `push_debug_group(name)`, `pop_debug_group()` | Labels visible in RenderDoc |

## GfxBuffer

`#include "Aquila/GFX/GfxBuffer.h"`

| Method | Description |
|--------|-------------|
| `write(data, size = 0, offset = 0)` | Copies CPU data in. `size = 0` means the whole buffer. |
| `map()`, `unmap()` | Direct pointer to `CpuToGpu` memory |
| `flush(size = 0, offset = 0)` | Makes mapped writes visible to the GPU |
| `get_size()` | Size in bytes |
| `is_mapped()` | Is it mapped |

## GfxTexture

`#include "Aquila/GFX/GfxTexture.h"`

| Method | Description |
|--------|-------------|
| `get_width()`, `get_height()` | Size |
| `get_mip_levels()`, `get_array_layers()` | Mips and layers |
| `get_format()` | `TextureFormat` |
| `is_ready()` | Is the data uploaded |

When you recreate a texture of the same size, for example on resize, reset the old `Ref` first. Otherwise both sit in memory until the old one is freed.

```cpp
m_target.reset();
m_target = gpu.create_texture(desc);
```

## GfxDescriptorSet

`#include "Aquila/GFX/GfxDescriptorSet.h"`

Binds textures and buffers to a shader.

```cpp
m_layout = gpu.create_descriptor_set_layout({
	.bindings = { {
		.binding = 0,
		.type = RHI::DescriptorType::CombinedImageSampler,
		.stages = RHI::ShaderStageFlags::Fragment,
		.count = 1,
	} },
});
m_set = gpu.allocate_descriptor_set(*m_layout);
m_set->set_texture(0, texture).flush();
```

| Method | Description |
|--------|-------------|
| `set_texture(binding, texture)` | Sampled texture at `binding` |
| `set_buffer(binding, buffer, offset = 0, range = 0)` | Buffer at `binding` |
| `flush()` | Applies the changes. Call after setting bindings. |

Both setters return the set, so they chain.

## GfxMesh

`#include "Aquila/GFX/GfxMesh.h"`

Vertex and index buffers of one mesh. In a rendering system, get it from `get_or_upload_mesh`.

| Method | Description |
|--------|-------------|
| `GfxMesh::create(ctx, vertices, indices)` | Uploads a mesh |
| `get_vertex_buffer()`, `get_index_buffer()` | The buffers |
| `get_index_count()` | Indices to draw |

## Common descriptions

**BufferDesc**: `size`, `usage` (`VertexBuffer`, `IndexBuffer`, `UniformBuffer`, `StorageBuffer`, `IndirectBuffer`, `TransferSrc`, `TransferDst`), `domain` (`GpuOnly`, `CpuToGpu`, `GpuToCpu`, `CpuOnly`), `debug_name`.

**TextureDesc**: `width`, `height`, `format`, `usage` (`ColorAttachment`, `DepthAttachment`, `Sampled`, `Storage`, `TransferSrc`, `TransferDst`), `mip_levels`, `array_layers`, `samples`, `sampler`, `debug_name`.

**GraphicsPipelineDesc**: `vertex_shader`, `fragment_shader`, `topology`, `raster`, `depth_stencil`, `blend_attachments`, `color_formats`, `depth_format`, `sample_count`, `set_layouts`, `push_constants`, `no_vertex_input`.
