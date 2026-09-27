# Platform Manual

Files, input and events: the parts of Aquila that talk to the operating system. Namespace `Aquila::Platform`, headers in `Aquila/Platform/`.

## Files

Load and save through the virtual file system (VFS), not through `fopen` or `std::ifstream`. The VFS maps short virtual paths to real folders, so your code doesn't care where the app is installed.

```cpp
using namespace Aquila::Platform::Filesystem;

std::string text = VirtualFileSystem::get()->read_text_file("/app/settings.json");
VirtualFileSystem::get()->write_text_file("/app/settings.json", text);
```

### Mounts

The application mounts three folders before any module attaches:

| Virtual path | Real folder | Use it for |
|--------------|-------------|-----------|
| `/resources` | `Resources/` in the source tree | Engine and editor assets: fonts, icons, layouts, styles |
| `/shaders` | `Engine/Shaders/` | Slang shaders |
| `/app` | The folder the executable is in | Your own files next to the app |

Mount your own folder in `on_attach`:

```cpp
using namespace Aquila::Platform::Filesystem;

void TerrainModule::on_attach(Application::EngineContext &engine) {
	VirtualFileSystem::get()->mount("/terrain", std::make_shared<NativeFileSystem>("/data/terrain"));
}

void TerrainModule::on_detach() {
	VirtualFileSystem::get()->unmount("/terrain");
}
```

How a path is resolved:

- Backslashes become `/`, a missing leading `/` is added, a trailing `/` is dropped.
- The first mount whose path is a prefix of yours wins. Mounts are tried by `priority` (higher first), then longest path first. So `/app/levels` wins over `/app` for `/app/levels/a.json`.
- A mount matches whole folder names only: `/app` doesn't match `/application`.
- There is no fallback. If the winning mount doesn't have the file, the call fails, even if another mount would have it.
- Mounting a path that is already mounted fails and returns `false`. Unmount first.

`mount(path, file_system, priority, read_only)`: with `read_only = true`, every write through that mount fails.

### Reading and writing

| Call | Returns on failure |
|------|--------------------|
| `read_text_file(path)` | `""`, same as an empty file. Check `exists(path)` first if the difference matters. |
| `write_text_file(path, text)` | `false`. Creates or overwrites the file. |
| `open_file(path, access, mode)` | `nullptr` |
| `exists(path)`, `is_directory(path)` | `false` |
| `list_directory(path)` | Empty list |
| `get_file_size(path)`, `get_last_write_time(path)` | 0 or -1 |

Binary files go through `open_file`:

```cpp
auto file = VirtualFileSystem::get()->open_file("/app/heights.bin", AccessMode::Read, OpenMode::Binary);
if (!file) {
	AQUILA_LOG_ERROR("heights.bin is missing");
	return;
}
std::vector<F32> heights(static_cast<Usize>(file->size()) / sizeof(F32));
file->read(heights.data(), heights.size() * sizeof(F32));
```

- Always pass `OpenMode::Binary` for anything that isn't text. Text mode may change line endings.
- Combine modes with `|`: `OpenMode::Binary | OpenMode::Append`.
- The file closes when the `Unique` goes away.

### Engine loaders take virtual paths

Everything that loads a file by path goes through the VFS: textures, meshes, shaders, fonts, layout files, stylesheets, scenes. Give them virtual paths:

```cpp
layout_loader.load_file("/app/ui/my_panel.aqlayout");
Graphics::Texture::TextureLoader().load_from_vfs("/app/textures/rock.png");
```

A real path like `/home/me/rock.png` is also treated as a virtual path and fails, unless something is mounted at `/home`. Mount the folder, then use the virtual path.

### Real paths

For paths outside the VFS, the free functions in `Aquila/Platform/Filesystem/Filesystem.h` work on real paths: `path_join`, `path_normalize`, `path_extension`, `path_executable_dir()`, `file_exists`, `dir_list(path, recursive)`, `dir_create`, `file_remove`. Use them to decide what to mount, not to load assets.

### Your own file system

A mount is anything that implements `IFileSystem`: a zip archive, a network share, files in memory. Implement `file_open`, `file_exists`, the directory functions, `is_read_only` and `get_display_name`, then mount it like a folder. Paths you receive are relative to the mount point and always start with `/`.

## Input

There are two ways to read input. Pick by what you need.

| You want | Use |
|----------|-----|
| To react once when something happens: a key press, a click | Events, in `on_event` |
| To know whether something is held right now: WASD movement, a modifier | Polling with `Platform::Input` |

### Events

```cpp
using namespace Aquila::Platform::Events;

void ToolModule::on_event(Event &event) {
	if (event.handled) {
		return;
	}
	EventDispatcher dispatcher(event);
	dispatcher.dispatch<KeyPressedEvent>([this](KeyPressedEvent &key) {
		if (key.get_key_code() == KeyCode::F && key.get_repeat_count() == 0) {
			frame_selection();
			return true;
		}
		return false;
	});
}
```

- `dispatch<T>` calls your function only when the event is a `T`. Returning `true` marks it handled.
- Every module gets every event, in the order the modules were added, handled or not. Check `event.handled` yourself if you shouldn't react to events the UI or an earlier module already used.
- Held keys repeat. `get_repeat_count() > 0` means it is a repeat.
- `get_mods()` holds the modifiers, test them with `MODIFIER_CONTROL`, `MODIFIER_SHIFT`, `MODIFIER_ALT`.
- Text input comes as `KeyTypedEvent`, one per character, already with the keyboard layout applied. Use it for typing, not `KeyPressedEvent`.

| Event | Data |
|-------|------|
| `KeyPressedEvent`, `KeyReleasedEvent` | `get_key_code()`, `get_mods()`, `get_repeat_count()` |
| `KeyTypedEvent` | The typed character in `get_key_code()` |
| `MouseButtonPressedEvent`, `MouseButtonReleasedEvent` | `get_mouse_button()` |
| `MouseMovedEvent` | `get_x()`, `get_y()` in window pixels |
| `MouseScrolledEvent` | `get_x_offset()`, `get_y_offset()` |
| `WindowResizeEvent` | `get_width()`, `get_height()` |
| `WindowCloseEvent`, `WindowFocusEvent` | |

Only events of the main window reach modules. Extra windows opened through `IRenderWindowHost` deliver their events to their own content.

### Polling

```cpp
void FlyModule::on_pre_render(F32 delta_time) {
	Vec3 move(0.F);
	if (Platform::Input::is_key_pressed(Platform::KeyCode::W)) {
		move.z += 1.F;
	}
	if (Platform::Input::is_key_pressed(Platform::KeyCode::S)) {
		move.z -= 1.F;
	}
	if (move != Vec3(0.F)) {
		fly(Math::normalize(move) * m_speed * delta_time);
		Foundation::FrameScheduler::get()->request_frame();
	}
}
```

- `on_pre_render` only runs while frames are rendered. Holding a key produces repeat events, which request frames, so held movement keeps going. To keep moving without new events, request a frame yourself as above.
- The state belongs to the window that had the last input. If the user is typing in a floating window, `is_key_pressed` answers for that window.
- `get_mouse_position()` is in window pixels, the same space as UI coordinates on the main window.

## Cursor

The mouse cursor comes from the UI style of the view under the mouse:

```css
.my-handle {
    cursor: ew-resize;
}
```

Values: `text`, `pointer`, `crosshair`, `ew-resize`, `ns-resize`, `nwse-resize`, `nesw-resize`, `move`, `not-allowed`. Anything else is the arrow. Without the UI there is no cursor API, and the cursor stays an arrow.
