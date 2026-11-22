# Mali-G52 Anland patches

Local patches for a Samsung Galaxy A13 4G (SM-A135F) desktop: Mali-G52 (Bifrost JM, arch v7), Linux 4.19.198, Fedora 45 aarch64 container under Droidspaces.

No binaries or build artifacts are stored here. Apply each patch to the tree and commit listed below.

## Patches

| Patch | Applies to | Purpose |
| --- | --- | --- |
| `patches/0001-anland-ion-staging-fallback.patch` | [NEURAX-FX/anland](https://github.com/NEURAX-FX/anland) `legacy`, at `d0e2769` | `allocate_slot()` falls back to `/dev/ion`; this kernel has no `/dev/dma_heap/system` |
| `patches/0002-panvk-jm-sync-file-export.patch` | [NEURAX-FX/panvk-kbase-android](https://github.com/NEURAX-FX/panvk-kbase-android) `main`, after the documented NEURAX patch stack | exports a valid completion fence on JM, where kbase has no sync_file export |
| `patches/0003-drm-vgem-render-node.patch` | Linux 4.19, `drivers/gpu/drm/vgem/vgem_drv.c` | adds `DRIVER_RENDER` so vgem creates `/dev/dri/renderD128` |
| `patches/0004-niri-noforce-gpu-staging.patch` | [NEURAX-FX/anland](https://github.com/NEURAX-FX/anland) `legacy`, `producers/niri/anland_backend/mod.rs` | always submits GPU-staging frames with `fd = -1` |

The armv7 ABI build tweaks for the Anland APK are device-specific and intentionally excluded. The ION change is the only functional APK change.

`0004` targets the real file `producers/niri/anland_backend/mod.rs`. In the Fedora build recipe it is reached through the symlink `producers/niri/Fedora44_v5/niri/mod.rs`.

## Apply order

### 1. Kernel render node

Config: `CONFIG_DRM=y`, `CONFIG_DRM_VGEM=m`. Apply `0003`, build `vgem.ko`, and load it after boot:

```sh
insmod /data/local/tmp/vgem.ko
```

Build the module from the exact running kernel (`CONFIG_MODVERSIONS=y`). Do not compile vgem into the kernel: Samsung's `vendor.hwcomposer-2-2` crash-loops when the node exists at boot. The result is `/dev/dri/card0` and `/dev/dri/renderD128`.

### 2. PanVK ICD

Clone `NEURAX-FX/panvk-kbase-android` `main`, place `0002` in a local patch directory, and build with the branch's `anland/build-g52.sh` (or apply it manually after the NEURAX patch stack). Install both output files into `/opt/panvk-anland/`.

`muic/0003` is CSF/G720-only and is skipped on G52.

### 3. Anland consumer APK

Clone `NEURAX-FX/anland` `legacy`, apply `0001`, and build the consumer APK. Set the ABI to `armeabi-v7a` separately if building for this arm32binder64 device.

### 4. niri-anland

Clone `NEURAX-FX/anland` `legacy`, apply `0004`, then build `producers/niri/Fedora45_v5/build.sh` in a Fedora 45 aarch64 container. On a fresh container, install the stock `niri` package first: it pulls runtime libraries such as `libwayland-server.so.0` that the Anland RPM does not declare. Without them niri panics with `NoWaylandLib`.

## Runtime environment

```sh
ANLAND=1
ANLAND_PRESENT_BACKEND=legacy
ANLAND_SOCKET=/run/display.sock
ANLAND_DRM_DEVICE=/dev/dri/renderD128
ANLAND_PANVK_ICD=/opt/panvk-anland/libvulkan_panfrost.so
VK_DRIVER_FILES=/opt/panvk-anland/panvk-g52.json
PANVK_KBASE_DRM_NODE=/dev/dri/renderD128
MESA_LOADER_DRIVER_OVERRIDE=zink
GALLIUM_DRIVER=zink
FD_FORCE_KGSL=0
XDG_RUNTIME_DIR=/run/user/1000
```

`ANLAND_PANVK_ICD` takes the `.so`; `VK_DRIVER_FILES` takes the JSON manifest. Swapping them makes the Vulkan loader report `Found no drivers!`.

The recurring warning `GPU staging submit WITHOUT fence (noforce build)` is expected. Input needs Anland Touchpad Mode for the cursor.

## Credits

- [Mesa](https://gitlab.freedesktop.org/mesa/mesa) / PanVK - the driver being patched; exact commit is pinned in `sources.lock`.
- [zenithblue-oss/panvk-kbase-android](https://github.com/zenithblue-oss/panvk-kbase-android) - base patch stack through p0175.
- [NEURAX-FX/panvk-kbase-android](https://github.com/NEURAX-FX/panvk-kbase-android) - kbase/kmod, WSI debug, and Anland staging patches.
- [NEURAX-FX/anland](https://github.com/NEURAX-FX/anland) - Anland producer/consumer stack and the niri backend.
- [niri-wm/niri](https://github.com/niri-wm/niri), [Smithay](https://github.com/Smithay/smithay), [xwayland-satellite](https://github.com/Supreeeme/xwayland-satellite) - compositor components.
- [ravindu644/Droidspaces-OSS](https://github.com/ravindu644/Droidspaces-OSS) - container runtime on Android.
- [LukeValen/panvk-mali-g52](https://github.com/LukeValen/panvk-mali-g52) - JM/Bifrost reference.
