# RHI Manual

The RHI (render hardware interface) is the layer that talks to Vulkan. This page is for changing the engine: adding a GPU feature, a texture format, or supporting a new device capability. To use the GPU, read the [GFX Manual](GFX-Manual) instead. You should never need RHI types in a module except the descriptions (`BufferDesc`, `TextureDesc`, ...).

Namespace `Aquila::RHI`, interfaces in `Aquila/RHI/Backend/`, the Vulkan backend in `Aquila/RHI/Vulkan/`.

## The layers

```
Your code
  |
GFX          GfxContext, GfxBuffer, GfxTexture, GfxCommandList      Aquila/GFX
  |          owns RHI objects, adds convenience (uploads, execute_immediate)
RHI          IRHIDevice, IRHIBuffer, IRHICommandList, ...           Aquila/RHI/Backend
  |          pure interfaces and plain descriptions (RHITypes.h)
Vulkan       VulkanDevice, VulkanBuffer, VulkanCommandList, ...     Aquila/RHI/Vulkan
             the only code that includes Vulkan and VMA
```

Rules that keep it that way:

- Nothing above the RHI includes a Vulkan header or uses a `Vk` type. The Slang shader compiler is the one known exception, it still leaks `VkShaderStageFlagBits` through `VulkanCompiledStage`.
- Descriptions in `RHITypes.h` are plain structs and enums. They describe what you want, never how Vulkan does it.
- Every GFX object wraps exactly one RHI object and exposes it with `get_rhi()` for code that must reach down.
- The backend is created in one place, `RHI::create_vulkan_backend(window)`. A second backend would be another implementation of the same interfaces.

The headers directly in `Aquila/RHI/` (`Buffer.h`, `Texture2D.h`, ...) are old aliases of the interfaces. Don't use them in new code.

## Who owns the device

`GfxContext` owns the one `IRHIDevice`. The device owns:

| Part | Does |
|------|------|
| Instance, physical and logical device, queues | Set up once in the `VulkanDevice` constructor |
| VMA allocator | All buffer and image memory |
| Deletion queue | Frees Vulkan objects once no frame in flight can use them |
| Frame fences and semaphores | Synchronisation of the frames in flight |
| Samplers | Cached by `SamplerDesc`, shared by every texture with the same description |
| Pipeline cache | Loaded from and saved to `aquila_pipeline_cache.bin` next to the executable |

## Lifetime of Vulkan objects

Destructors never destroy Vulkan objects directly. They hand them to the deletion queue:

```cpp
VulkanBuffer::~VulkanBuffer() {
	unmap();
	m_device.get_deletion_queue().queue_deletion(
		RHI::Deletion::VmaBufferDeletion{ .buffer = m_buffer, .allocation = m_allocation });
}
```

The queue has one bucket per frame in flight. An object goes into the bucket of the current frame and is destroyed when that frame slot comes around again, after its fence has been waited on. That is why dropping a GFX object mid-frame is safe.

When you add a new kind of Vulkan object:

- Add its handle type to `Deletion::ResourceVariant` in `RHI/DeletionQueue.h` and handle it in `DeletionQueue::dispatch`.
- Queue it in the destructor, never `vkDestroy*` it there.
- `destroy_now` exists for objects you know are unused, like staging buffers after a waited upload.

## Adding a feature

Everything the GPU can do reaches your code through the same chain. Timestamp queries are a complete, small example of it:

| Step | File | What was added |
|------|------|----------------|
| 1. Interface | `RHI/Backend/IRHIQueryPool.h` | `IRHIQueryPool` with `read_timestamps`, `get_nanoseconds_per_tick` |
| 2. Device factory | `RHI/Backend/IRHIDevice.h` | `virtual Unique<IRHIQueryPool> create_timestamp_pool(Uint32 count) = 0` |
| 3. Commands | `RHI/Backend/IRHICommandList.h` | `reset_queries`, `write_timestamp` |
| 4. Vulkan object | `RHI/Vulkan/VulkanQueryPool.h/.cpp` | Wraps `VkQueryPool` |
| 5. Vulkan device and commands | `VulkanDevice`, `VulkanCommandList` | The overrides, calling `vkCmdWriteTimestamp` and friends |
| 6. GFX | `GfxContext::create_timestamp_pool`, `GfxCommandList::reset_queries/write_timestamp` | Thin forwards |
| 7. Use | `RenderGraph::set_timestamp_pool`, `RenderPipeline` | The feature itself |

Follow the same order for yours. Each step compiles on its own, so build after each.

Things to decide at step 1:

- Can it fail on some GPUs? Then the interface returns something the caller can check (`bool`, `Option`, `nullptr`), and the Vulkan side checks the device limit or feature first.
- Does it wait for the GPU? Say so in the name or make it non-blocking. `read_timestamps` returns `false` instead of waiting.
- Does it need a GFX wrapper? Only if users hold it. The query pool is used as `Unique<IRHIQueryPool>` directly, which is fine for something that small.

## Adding a texture format

1. Add the value to `TextureFormat` in `RHITypes.h`. Add it at the end if anything saves formats as numbers.
2. Map it in `to_vk_format` in `RHI/Vulkan/VulkanFormatUtils.h`.
3. Add it to `get_format_bytes_per_pixel` in `RHI/FormatUtils.h`, and to `is_depth_format` there if it is a depth format.
4. Check the GPU supports it for your usage. Not every format can be a render target or be sampled with filtering on every device.

## Device features

Vulkan features are off unless the device enables them. They are listed in `VulkanDevice::create_logical_device`:

```cpp
VkPhysicalDeviceFeatures device_features{};
device_features.samplerAnisotropy = VK_TRUE;
device_features.wideLines = VK_TRUE;
device_features.largePoints = VK_TRUE;
```

Using a feature that isn't enabled is a validation error, and undefined behaviour without validation. Before you enable one:

- Check it is supported by the device (`vkGetPhysicalDeviceFeatures`), and decide what happens on a GPU without it.
- Keep the list short. Every feature you require is a GPU that can't run Aquila.

## Descriptions and pipelines

`GraphicsPipelineDesc` turns into a `VkPipeline` in `VulkanDevice::create_graphics_pipeline`. When you add a field to the description:

- Give it a default that keeps the current behaviour, so existing pipelines don't change.
- Map it in the Vulkan side where the pipeline is built.
- If pipelines are cached by a key anywhere (the 2D renderer does), add the field to the key.

Pipelines use dynamic rendering: there are no render pass objects in the description, only `color_formats`, `depth_format` and `sample_count`. These must match the attachments at draw time.

## Validation

`ENABLE_VALIDATION_LAYERS` is defined in debug builds. The device then enables `VK_LAYER_KHRONOS_validation` and logs every message: errors as `AQUILA_LOG_ERROR("Vulkan: ...")`, warnings as warnings.

- The debug build fails to start if the Vulkan SDK's validation layer isn't installed.
- Treat every validation error as a bug, even if the picture looks right. The next driver may not forgive it.
- The message names a `VUID`. Search it in the Vulkan specification, it tells you exactly which rule you broke.
- Name your objects (`debug_name`) and group your commands (`push_debug_group`), the names show up in the messages and in RenderDoc.

## Shaders

Shaders are Slang, compiled to SPIR-V at run time by `RHI::VulkanShaderCompiler`, which uses the Slang compiler from the Vulkan SDK. `compile_file(path, stages, error)` returns one `VulkanCompiledStage` per entry point in the file. The graphics and compute pipelines take the SPIR-V from there.

The compiler is initialised by the application before anything is created, and shut down after the context is gone.
