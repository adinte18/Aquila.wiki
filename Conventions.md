# Conventions

## Naming

| What | Style | Example |
|------|-------|---------|
| Types | `PascalCase` | `RenderPipeline` |
| Interfaces | `I` + `PascalCase` | `IRenderingSystem` |
| Functions, methods, locals, parameters | `snake_case` | `add_system`, `delta_time` |
| Members | `m_snake_case` | `m_pipeline` |
| Constants | `SCREAMING_SNAKE_CASE`, or `k_snake_case` inside a `.cpp` | `MAX_FRAMES_IN_FLIGHT` |
| Enum values | `PascalCase` | `TextureFormat::RGBA16F` |
| Booleans | Read as a question | `is_valid()`, `has_component()` |

## Types

Use the engine aliases: `Uint32`, `F32`, `Usize`, `Ref<T>`, `Unique<T>`, `Option<T>`, `Delegate<T>`, `Vec3`, `Mat4`. See [Foundation](Foundation).

Use `Aquila::Math` for math, not glm or `<cmath>`. See [Math](Math).

Give every struct member a default (`{}`, a value, or `DEFAULT_VALUE`). In engine modules a missing designated initializer is a build error.

## Files

- Tabs, 120 columns. Run `clang-format` with the `.clang-format` at the root.
- Header guards: `#ifndef AQUILA_<AREA>_<FILE>_H`.
- In a `.cpp`, include its own header first.
- Sources are globbed. Re-run `cmake --preset ...` after adding a file.

## Namespaces

`Aquila::<Module>`, with two exceptions: the scene is `Aquila::SceneManagement` and the UI is `Aquila::UI::Core`. The editor is `Editor`.

## Comments

None. Names should say what the code does. Explanations go in the commit, the pull request or this wiki.

## Classes

- `AQUILA_NONCOPYABLE(Type)` and `AQUILA_NONMOVEABLE(Type)` for anything that owns GPU or OS resources.
- `[[nodiscard]]` on getters and factories.
- `static_cast` for downcasts, never C casts.

## Commits

Subject line only, one change per commit:

```
feature: add a fog rendering system
fix: stop the gizmo from jittering while dragging
refactor: build camera matrices through Aquila math
chore: remove unused legacy code
```
