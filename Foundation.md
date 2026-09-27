# Foundation

Headers in `Aquila/Foundation/`. Everything else builds on this.

## Types

`#include "Aquila/Foundation/PrimitiveTypes.h"`

Use these instead of the raw C++ names.

| Alias | Is |
|-------|----|
| `Int8` `Int16` `Int32` `Int64` | Signed integers |
| `Uint8` `Uint16` `Uint32` `Uint64` | Unsigned integers |
| `F32`, `F64` | `float`, `double` |
| `Usize`, `Isize` | `size_t`, `ptrdiff_t` |
| `Byte` | `std::byte` |
| `Ref<T>` | `std::shared_ptr<T>`, shared ownership |
| `Unique<T>` | `std::unique_ptr<T>`, single owner |
| `WeakRef<T>` | `std::weak_ptr<T>` |
| `Option<T>` | `std::optional<T>` |
| `Variant<Ts...>` | `std::variant<Ts...>` |
| `Delegate<Sig>` | `std::function<Sig>` |

`DEFAULT_VALUE` converts to the zero or empty value of whatever it is assigned to. Use it for struct member defaults where zero is the meaning:

```cpp
struct Particle {
	Vec3 position = DEFAULT_VALUE;
	F32 age = DEFAULT_VALUE;
};
```

Vector and math types are on the [Math](Math) page.

## Signal

`#include "Aquila/Foundation/Signal.h"`

A list of callbacks.

```cpp
Signal<void(F32)> on_value_changed;

auto connection = on_value_changed.connect([](F32 value) { AQUILA_LOG_INFO("value {}", value); });
on_value_changed(0.5F);
on_value_changed.disconnect(connection);
```

| Method | Description |
|--------|-------------|
| `connect(slot)` | Adds a callback. Returns a `Connection`. |
| `disconnect(connection)` | Removes that callback |
| `set(slot)` | Removes every callback, then adds this one |
| `clear()` | Removes every callback |
| `operator()(args...)` | Calls every callback |

Disconnect before the object your callback captures is destroyed. Editor windows do this for you with `listen()`.

## Logging

`#include "Aquila/Foundation/Macros.h"`

`std::format` style.

```cpp
AQUILA_LOG_INFO("Loaded {} meshes", count);
AQUILA_LOG_ERROR("Shader failed: {}", error);
```

`AQUILA_LOG_TRACE`, `AQUILA_LOG_DEBUG`, `AQUILA_LOG_INFO`, `AQUILA_LOG_WARNING`, `AQUILA_LOG_ERROR`, `AQUILA_LOG_CRITICAL`.

Change the level with `Foundation::Logger::set_log_level(Foundation::LogLevel::Warning)`. The default is `Debug` in debug builds and `Info` otherwise. `Logger::set_sink(&stream)` redirects everything, see the [Foundation Manual](Foundation-Manual) before you use it.

## Macros

| Macro | Description |
|-------|-------------|
| `AQUILA_ASSERT(condition, message)` | Terminates the app when `condition` is false, in every build |
| `AQUILA_NONCOPYABLE(Type)` | Deletes copy |
| `AQUILA_NONMOVEABLE(Type)` | Deletes move |
| `BIT(n)` | `1 << n`, for flag enums |

## UUID

`#include "Aquila/Foundation/UUID.h"`, namespace `Aquila::Foundation`.

| Method | Description |
|--------|-------------|
| `UUID::generate()` | New random id |
| `UUID::from_filepath(path)` | Same id every time for the same path |
| `UUID::from_string(text)` | Parses `to_string()` output |
| `UUID::null()` | The empty id |
| `to_string()` | `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` |

Works as a key in `std::unordered_map`.

## FrameScheduler

`#include "Aquila/Foundation/FrameScheduler.h"`

Aquila only renders when a frame is requested.

```cpp
Foundation::FrameScheduler::get()->request_frame();
```

Call it when something changed on screen, or every frame while something animates.

## Singleton

`#include "Aquila/Foundation/Singleton.h"`

```cpp
class Registry : public Foundation::Singleton<Registry> { ... };

Registry::init();
Registry::get()->do_something();
Registry::shutdown();
```

The instance lives inside the engine library, so every module and executable sees the same one. Which engine singletons exist when is in the [Foundation Manual](Foundation-Manual).

## Strings

`#include "Aquila/Foundation/Text/StringUtils.h"`, namespace `Aquila::Foundation`.

| Function | Description |
|----------|-------------|
| `to_lower(text)` | Lowercase copy |
| `with_separators(Uint64 value)` | `1234567` becomes `"1,234,567"` |

`Aquila/Foundation/Text/Utf8.h` decodes UTF-8.
