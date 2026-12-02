# Mali-G52 Anland patches

Local patches for a Samsung Galaxy A13 4G (SM-A135F) desktop: Mali-G52 (Bifrost JM, arch v7), Linux 4.19.198, Fedora 44/45 aarch64 container under Droidspaces.

No binaries or build artifacts are stored here. Apply each patch to the tree and commit listed below.

Current KWin evidence is tied to Fedora 44 build `45646625561`; niri, Hyprland, and Denial remain recorded on the Fedora 45 stack.

## Patches

| Patch | Applies to | Purpose |
| --- | --- | --- |
| `patches/0001-anland-ion-staging-fallback.patch` | [NEURAX-FX/anland](https://github.com/NEURAX-FX/anland) `legacy`, at `d0e2769` | `allocate_slot()` falls back to `/dev/ion`; this kernel has no `/dev/dma_heap/system` |
| `patches/0002-panvk-jm-sync-file-export.patch` | [NEURAX-FX/panvk-kbase-android](https://github.com/NEURAX-FX/panvk-kbase-android) `main`, after the documented NEURAX patch stack | historical source patch for JM sync-file export; see the validated release below |
| `patches/0003-drm-vgem-render-node.patch` | Linux 4.19, `drivers/gpu/drm/vgem/vgem_drv.c` | adds `DRIVER_RENDER` so vgem creates `/dev/dri/renderD128` |
| `patches/0004-niri-noforce-gpu-staging.patch` | [NEURAX-FX/anland](https://github.com/NEURAX-FX/anland) `legacy`, `producers/niri/anland_backend/mod.rs` | always submits GPU-staging frames with `fd = -1` |

The armv7 ABI build tweaks for the Anland APK are device-specific and intentionally excluded. The ION change is the only functional APK change.

`0004` targets the real file `producers/niri/anland_backend/mod.rs`. In the Fedora build recipe it is reached through the symlink `producers/niri/Fedora44_v5/niri/mod.rs`.

`0002` is retained as source evidence. Do not reapply it on top of the validated PanVK release below; that release already contains the env-gated VGEM fence path.

## Validated runtime baseline

| Layer | Evidence |
| --- | --- |
| PanVK | [panvk-g52-vgem-worker-20261124](https://github.com/anZxKr/panvk-kbase-android/releases/tag/panvk-g52-vgem-worker-20261124), target `e801cb5d19c021f6e36d3e2d26eb9055602af982`, asset SHA256 `f95105aa7d4801913d25abfc40b3a490faabb30fff2a88224562fdcc7a72537b` |
| KWin | [anland-backends-builder run 45646625561](https://github.com/anZxKr/anland-backends-builder/actions/runs/45646625561), commit `1a97854`, launcher marker `KWIN_LAUNCHER=v8` |
| KWin GL path | `renderer="zink Vulkan 1.3(Mali-G52 MC1 (MESA_PANVK))"`, `checkSupported=true` |
| niri / Hyprland / Denial | Recorded hardware paths in the local G52 status notes; still WM-only |
| Not confirmed here | Mango, Gamescope, GNOME |

KWin presentation requires `PANVK_KBASE_JM_VGEM_FENCE=1`. The driver gate is default off; the launcher must set it. KWin build details and patch chronology are in [anland-backends-builder/patches/kwin/README-KWIN-PATCHES.md](https://github.com/anZxKr/anland-backends-builder/blob/master/patches/kwin/README-KWIN-PATCHES.md).

## Apply order

### 1. Kernel render node

Config: `CONFIG_DRM=y`, `CONFIG_DRM_VGEM=m`. Apply `0003`, build `vgem.ko`, and load it after boot:

```sh
insmod /data/local/tmp/vgem.ko
```

Build the module from the exact running kernel (`CONFIG_MODVERSIONS=y`). Do not compile vgem into the kernel: Samsung's `vendor.hwcomposer-2-2` crash-loops when the node exists at boot. The result is `/dev/dri/card0` and `/dev/dri/renderD128`.

### 2. PanVK ICD

For the validated runtime, install the `panvk-g52-vgem-worker-20261124` asset into `/opt/panvk-anland/`. To reproduce the older source work, clone `NEURAX-FX/panvk-kbase-android` `main`, place `0002` in a local patch directory, and build with the branch's `anland/build-g52.sh` (or apply it manually after the NEURAX patch stack). Install both output files into `/opt/panvk-anland/`.

`muic/0003` is CSF/G720-only and is skipped on G52.

### 3. Anland consumer APK

Clone `NEURAX-FX/anland` `legacy`, apply `0001`, and build the consumer APK. Set the ABI to `armeabi-v7a` separately if building for this arm32binder64 device.

### 4. niri-anland

Clone `NEURAX-FX/anland` `legacy`, apply `0004`, then build `producers/niri/Fedora45_v5/build.sh` in a Fedora 45 aarch64 container. On a fresh container, install the stock `niri` package first: it pulls runtime libraries such as `libwayland-server.so.0` that the Anland RPM does not declare. Without them niri panics with `NoWaylandLib`.

Source the container runtime environment before launching niri. If `/run/droidspaces.env` is not present in a new container, export `MESA_LOADER_DRIVER_OVERRIDE=zink` explicitly; `GALLIUM_DRIVER=zink` alone does not select the Mesa EGL/DRI driver.

## Runtime environment

```sh
ANLAND=1
ANLAND_PRESENT_BACKEND=legacy
ANLAND_SOCKET=/run/display.sock
ANLAND_DRM_DEVICE=/dev/dri/renderD128
ANLAND_PANVK_ICD=/opt/panvk-anland/libvulkan_panfrost.so
VK_DRIVER_FILES=/opt/panvk-anland/panvk-g52.json
PANVK_KBASE_DRM_NODE=/dev/dri/renderD128
PANVK_KBASE_JM_VGEM_FENCE=1
MESA_LOADER_DRIVER_OVERRIDE=zink
GALLIUM_DRIVER=zink
FD_FORCE_KGSL=0
XDG_RUNTIME_DIR=/run/user/1000
```

KWin launcher `v8` also sets:

```sh
ANLAND_SKIP_IMPLICIT_SYNC_WAIT=1
ANLAND_SCENE_INFLIGHT_MAX=1
PANVK_KBASE_ANLAND_STAGING=1
QT_QPA_PLATFORM=wayland
XWAYLAND_GBM_DEVICE=/dev/dri/renderD128
```

`ANLAND_SCENE_INFLIGHT_MAX=1` is mandatory for the current KWin staging path. `ANLAND_SKIP_IMPLICIT_SYNC_WAIT` and `ANLAND_SCENE_INFLIGHT_MAX` are KWin-side controls, not niri controls.

`ANLAND_PANVK_ICD` takes the `.so`; `VK_DRIVER_FILES` takes the JSON manifest. Swapping them makes the Vulkan loader report `Found no drivers!`.

`MESA_LOADER_DRIVER_OVERRIDE=zink` is not redundant with `GALLIUM_DRIVER=zink`. Without it, niri can fail EGL device display creation and log `DRI2: failed to create screen`; the working niri log shows `anland: created EGL display from a device`.

The recurring warning `GPU staging submit WITHOUT fence (noforce build)` is expected. Input needs Anland Touchpad Mode for the cursor.

### 5. KWin/Plasma

Build KWin only from [anland-backends-builder](https://github.com/anZxKr/anland-backends-builder) with Fedora 44 packages. Do not mix Fedora 45 Plasma packages. The validated build is `45646625561` at commit `1a97854`. Keep debuginfo and ccache enabled.

Use launcher marker `KWIN_LAUNCHER=v8`, set `PANVK_KBASE_JM_VGEM_FENCE=1`, and keep one frame in flight with `ANLAND_SCENE_INFLIGHT_MAX=1`. Full Plasma evaluation is still separate from the KWin hardware-compositing result.

## Credits

- [Mesa](https://gitlab.freedesktop.org/mesa/mesa) / PanVK - the driver being patched; exact commit is pinned in `sources.lock`.
- [zenithblue-oss/panvk-kbase-android](https://github.com/zenithblue-oss/panvk-kbase-android) - base patch stack through p0175.
- [NEURAX-FX/panvk-kbase-android](https://github.com/NEURAX-FX/panvk-kbase-android) - kbase/kmod, WSI debug, and Anland staging patches.
- [NEURAX-FX/anland](https://github.com/NEURAX-FX/anland) - Anland producer/consumer stack and the niri backend.
- [niri-wm/niri](https://github.com/niri-wm/niri), [Smithay](https://github.com/Smithay/smithay), [xwayland-satellite](https://github.com/Supreeeme/xwayland-satellite) - compositor components.
- [ravindu644/Droidspaces-OSS](https://github.com/ravindu644/Droidspaces-OSS) - container runtime on Android.
- [anZxKr/anland-backends-builder](https://github.com/anZxKr/anland-backends-builder) - Fedora 44/45 WM builds and the KWin patch chronology.
- [LukeValen/panvk-mali-g52](https://github.com/LukeValen/panvk-mali-g52) - JM/Bifrost reference.
