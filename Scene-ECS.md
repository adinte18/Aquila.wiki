# Scene and ECS

**Location**: `Include/Aquila/Scene/`, `Source/Aquila/Scene/`

Aquila uses [EnTT](https://github.com/skypjack/entt) for entity-component storage. Entities are plain integer handles, components are plain data structs, and what most engines call "systems" are in Aquila's case rendering systems that live entirely outside the ECS registry.

---

## Scene

The scene owns the entity registry, the transform hierarchy, and the active camera. Rendering systems read from it each frame through `FrameContext`.

```cpp
class Scene {
    std::string GetSceneName();
    UUID GetUUID();
    entt::registry& GetRegistry();
    EntityManager& GetEntityManager();

    bool HasActiveCamera();
    Entity GetActiveCameraEntity();
    void SetActiveCamera(Entity);
    Entity FindPrimaryCamera();

    void UpdateTransformHierarchy(); // call once per frame before any render system reads transforms
    void OnStart();
    void Serialize(path);
    void Deserialize(path, AssetManager&);
};
```

`UpdateTransformHierarchy()` must be called once per frame before anything reads world positions. It walks the transform tree top-down and propagates dirty flags from parents to children. If you skip it, world matrices may be stale for that frame.

`FindPrimaryCamera()` does a linear scan of all entities with a `CameraComponent` and returns the first one with `isPrimary = true`. `GetActiveCameraEntity()` returns whatever was last passed to `SetActiveCamera()`. These are two different things: primary is a persistent data flag, active is runtime state managed by game code.

---

## Entity

Thin wrapper around `entt::entity`. All the useful operations go through component accessors:

```cpp
entity.HasAllComponents<A, B>();
entity.GetComponent<T>();
entity.AddComponent<T>(args...);
entity.RemoveComponent<T>();
```

Entities are created and destroyed through `EntityManager`, not directly through the raw registry. The registry itself is still accessible via `Scene::GetRegistry()` if you need raw EnTT views or queries.

---

## TransformComponent

```cpp
struct TransformComponent {
    vec3 localPosition;
    quat localRotation;
    vec3 localScale;

    mat4 GetWorldMatrix();      // returns cached world matrix, updates if dirty
    mat4 GetWorldMatrixLazy();  // single-node update, useful outside the render loop
    vec3 GetWorldPosition();
    vec3 GetWorldScale();
    quat GetWorldRotation();
    mat3 GetNormalMatrix();     // transpose(inverse(worldMatrix))
};
```

World matrices are cached. The dirty flag is set when the local transform changes or when any ancestor's world matrix changes. `UpdateTransformHierarchy()` on the scene propagates these top-down before the render.

`GetWorldMatrixLazy()` is for out-of-frame queries like physics, editor tools, or picking. It recomputes only the single node if dirty, without needing a full hierarchy walk first.

---

## MeshComponent

```cpp
struct MeshComponent {
    Ref<Mesh> data;
    uint32 version;       // incremented on mesh swap, used for GPU cache invalidation
    bool castShadows;
    bool receiveShadows;

    void SetMesh(Ref<Mesh>);
    void SetMaterial(uint32 slot, Ref<Material>);
    void SetMaterialAsset(uint32 slot, std::string assetPath);
    Ref<Material> GetRenderMaterial(uint32 slot); // returns slot material or default fallback
    uint32 GetMaterialSlotCount();
};
```

`version` is read by `RenderingSystemBase` to detect when the underlying mesh changed and the cached GPU vertex/index buffers need re-uploading. Calling `SetMesh()` increments it automatically.

`GetRenderMaterial()` returns the material assigned to the given slot, or the default material if none was set. Rendering systems should always go through this rather than reading the slot directly.

---

## CameraComponent

```cpp
struct CameraComponent {
    float fov, nearPlane, farPlane, aspectRatio;
    bool isPrimary;
    bool isOrthographic;

    mat4 GetViewMatrix(vec3 position, quat rotation);
    mat4 GetProjectionMatrix();
    mat4 GetViewProjectionMatrix(vec3 pos, quat rot);
    std::array<vec4, 8> GetFrustumCorners(mat4 viewProj);
};
```

`GetFrustumCorners()` returns the 8 world-space corners of the view frustum. `CascadedShadowMapsSystem` uses this to compute tight per-cascade projection matrices.

Only one camera should have `isPrimary = true` at a time. Nothing in the engine enforces this, so if two cameras are marked primary, `FindPrimaryCamera()` just returns whichever it finds first.

**WIP**