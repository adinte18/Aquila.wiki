# Asset System

**Location**: `Include/Aquila/Assets/`

WARNING: THIS IS A LEGACY SYSTEM, IT IS NOT YET WORKING AS INTENDED

The asset system is partially implemented. The design below describes the intended architecture, but significant portions are still stubbed out. Where something is working it is noted.

---

## AssetManager

Central asset registry, intended to be a singleton.

- Loads assets by UUID (derived deterministically from filepath via `UUID::FromFilepath`) or by explicit path
- Async loading through `JobHandle`-based futures
- Handles these types: `Mesh`, `Texture2D`, `Material`, `Shader`, `Scene`, `Model`, `Audio`
- Cache: maps `UUID -> Ref<Asset>` so the same asset is only in memory once regardless of how many components reference it
- Hot-reload: file timestamp tracking with reload callbacks
- Thread safety: deferred descriptor updates are pushed to the main-thread queue

`MeshComponent` stores asset paths as strings. On deserialization they are resolved through `AssetManager` to `Ref<Mesh>`.

---

## AssetLoaderBase

Per-type loader interface. Each asset type has a concrete loader that reads that format from disk and produces a `Ref<Asset>`. Not all loaders are implemented yet.

---

## Mesh

CPU-side geometry. Stores vertex and index buffer data, submesh boundaries, and the material slot count.

`RenderingSystemBase::GetOrUploadMesh()` takes a `Mesh*`, uploads the vertex and index data to the GPU on first use, and caches the resulting `GfxBuffer` handles. Subsequent frames reuse the cached buffers. Re-upload is triggered when `MeshComponent::version` increments.

---

## Texture2D

CPU-side image. Stores pixel data and optional GPU upload state.

`Upload()` creates a `GfxTexture` and transfers the pixel data via a staging buffer. After upload, the CPU-side pixel buffer can be released if you no longer need CPU access to the data.

---

## Current state

Most of the above is designed and partially coded. If you need asset loading right now, the safe path is to load assets manually and pass `Ref<Mesh>` or `Ref<Material>` directly to the relevant components. That bypasses `AssetManager` entirely and works fine for small projects. The manager becomes important once you need async streaming, hot-reload, or UUID-based scene serialization.
