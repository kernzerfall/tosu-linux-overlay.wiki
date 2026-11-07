# Linux In-Game Overlay

> **Status: experimental.** It works on my machine but expect rough edges.

This fork adds tosu's in-game overlay to Linux. Upstream only supports it on Windows. The overlay draws your tosu overlays directly inside osu!lazer's window. Press the keybind to configure them in game, the same way as on Windows.

## What works / what doesn't

| | State |
| --- | --- |
| osu!lazer, **Vulkan** renderer | ✅ Tested in the real game. |
| osu!lazer, **OpenGL** renderer | 🟡 Not tested in the real game, might work. |
| Configuration mode (keybind, mouse/keyboard input to the overlay) | ✅ Works in game. |
| tosu starting the overlay host by itself | ✅ Tested in the real game. |
| osu! stable (Wine) | ❌ Not supported. |
| Attaching to an already running game | ❌ Not possible. osu! has to be started through the launcher script (see below). |
| Windows builds of this fork | 🟡 Shared code was refactored and hasn't been retested on Windows. Use upstream on Windows. |
| Prebuilt releases / auto-update | ❌ None. You build it yourself. |

Known crashes that are **not** caused by the overlay:
- `libbassmix` crashes sometimes when switching mods
- MangoHud crashes sometimes in `wl_proxy_destroy` when the game exits

***Note:*** This has only been tested on **Arch Linux** with an AMD GPU and
- `hyprland 0.57.1-1.1` (wayland)
- `mesa-tkg-git 27.0.0_devel.233021.ea5d1b03fae-1`
- `linux-cachyos 7.3.1-1`

## Requirements

- Node.js 22+ and pnpm
- A C/C++ toolchain (gcc, make), CMake and Ninja
- `glslc` (from shaderc) to compile the Vulkan shaders
- Vulkan headers (optional: CMake downloads them if they aren't installed)

Arch / CachyOS:

```sh
sudo pacman -S --needed base-devel cmake ninja shaderc vulkan-headers nodejs pnpm
```

## Building

```sh
git clone git@github.com:kernzerfall/tosu-linux-overlay.git
cd tosu-linux-overlay

pnpm install
pnpm build:linux           # tosu         -> packages/tosu/dist/tosu
pnpm build:overlay:linux   # overlay host -> packages/ingame-overlay/pack/linux-unpacked/
```

> If `pnpm install` fails while compiling `tsprocess`, your environment may be passing clang/LTO flags into the native build. Run it with a plain gcc build instead:
>
> ```sh
> env -u CFLAGS -u CXXFLAGS -u LDFLAGS -u CPPFLAGS CC=gcc CXX=g++ pnpm install
> ```

## Installing

Put the tosu binary and the overlay folder side by side. The folder **must** be named `game-overlay`:

```sh
mkdir -p ~/.local/share/tosu
cp packages/tosu/dist/tosu ~/.local/share/tosu/
rm -rf ~/.local/share/tosu/game-overlay
cp -r packages/ingame-overlay/pack/linux-unpacked ~/.local/share/tosu/game-overlay

# tosu needs this capability read osu!'s memory, which is blocked by default.
sudo setcap cap_sys_ptrace=eip ~/.local/share/tosu/tosu
```

The resulting layout:

```
~/.local/share/tosu/
├── tosu
└── game-overlay/
    ├── tosu-ingame-overlay        # Electron overlay host
    ├── version                    # must match tosu's version
    └── hook/
        ├── tosu-overlay-run       # launcher for osu!
        ├── libtosu-overlay.so     # runs inside osu!
        └── tosu_overlay.json      # Vulkan layer manifest
```

Rerun `setcap` every time you replace the `tosu` binary.

## Configuration

tosu reads its settings from `~/.config/tosu/tosu.env`, which is created on the first start. You can also change most of them from the dashboard.

| Variable | Set it to | Why |
| --- | --- | --- |
| `ENABLE_INGAME_OVERLAY` | `true` | Turns on the in-game overlay (default `false`). |
| `ENABLE_AUTOUPDATE` | **`false`** | **Important.** The self-updater checks *upstream* releases and would replace this build with stock tosu, which has no Linux overlay. |
| `INGAME_OVERLAY_KEYBIND` | e.g. `Control + Shift + Space` | Toggles configuration mode (that's the default). |
| `INGAME_OVERLAY_MAX_FPS` | e.g. `60` | Caps how often the overlay repaints (default `60`). |

Example:

```ini
ENABLE_AUTOUPDATE=false
ENABLE_INGAME_OVERLAY=true
INGAME_OVERLAY_KEYBIND=Control + Shift + Space
INGAME_OVERLAY_MAX_FPS=60
```

> The `version` file in `game-overlay/` has to match tosu's version. If they differ, tosu deletes the folder and tries to download the overlay from upstream, which has no Linux build. Always copy the tosu binary and `linux-unpacked` from the **same** build.

## Running

1. **Start tosu:**

   ```sh
   ~/.local/share/tosu/tosu
   ```

   tosu starts the overlay host (`game-overlay/tosu-ingame-overlay`) by itself.

2. **Start osu!lazer through the launcher:**

   ```sh
   ~/.local/share/tosu/game-overlay/hook/tosu-overlay-run /path/to/osu.AppImage
   ```

   It doesn't matter whether tosu or osu! starts first. The game picks up the overlay as soon as tosu attaches.

3. **In game**, press the keybind (default **Ctrl + Shift + Space**) to enter configuration mode. Mouse and keyboard then go to the overlay instead of osu!. Press it again to go back to the game.

> Start tosu before you configure anything in game. If the overlay host starts before tosu's server is up, the panel shows raw template text. Restarting tosu fixes it.

## Environment variables used by the launcher

`tosu-overlay-run` only sets these variables and then `exec`s the game. To launch some other way, set them yourself:

| Variable | Value | Purpose |
| --- | --- | --- |
| `LD_PRELOAD` | `…/hook/libtosu-overlay.so` | OpenGL rendering (EGL/GLX swap hooks) and input capture (SDL3). **Required for both renderers**, because input always goes through it. |
| `VK_ADD_LAYER_PATH` | `…/hook` | Lets the Vulkan loader find `tosu_overlay.json`. |
| `VK_INSTANCE_LAYERS` | `VK_LAYER_TOSU_overlay` | Turns on the Vulkan layer that draws the overlay before each present. |

The launcher keeps existing values: it adds to any `LD_PRELOAD`, `VK_ADD_LAYER_PATH` and `VK_INSTANCE_LAYERS` you already have, such as MangoHud's.

Manual equivalent:

```sh
hook=~/.local/share/tosu/game-overlay/hook
LD_PRELOAD="$hook/libtosu-overlay.so" \
VK_ADD_LAYER_PATH="$hook" \
VK_INSTANCE_LAYERS=VK_LAYER_TOSU_overlay \
  /path/to/osu.AppImage
```

### Debugging variables

| Variable | Purpose |
| --- | --- |
| `TOSU_OVERLAY_DEBUG=1` | Verbose logs from `libtosu-overlay.so` on the game's stderr. |
| `TOSU_OVERLAY_SHM=/path` | Overrides the shared memory file the game reads. The default is `/dev/shm/tosu-overlay-<osu pid>`. Only useful for testing with the stand-in host. |

## How it works (short version)

```
tosu ──ipc──▶ tosu-ingame-overlay (Electron, offscreen rendering)
                     │  BGRA frames, keybind          ▲ input events, game size
                     ▼                                │
             /dev/shm/tosu-overlay-<osu pid>  ◀───────┘
                     ▲
                     │ libtosu-overlay.so inside osu!
                     ├─ OpenGL: eglSwapBuffers / glXSwapBuffers hook
                     ├─ Vulkan: VK_LAYER_TOSU_overlay, draws before vkQueuePresentKHR
                     └─ SDL3: event filter / PeepEvents hooks for keybind and input capture
```

Overlay frames go through shared memory and are uploaded to the GPU only when the overlay repaints. For more detail, see [`packages/ingame-overlay/README.md`](https://github.com/kernzerfall/tosu-linux-overlay/blob/linux-overlay/packages/ingame-overlay/README.md#linux) on the `linux-overlay` branch.
