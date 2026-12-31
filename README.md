# nextbsd-mesa

libglvnd, Mesa and libGLU that NextBSD ships in base, built from pinned
upstream release tarballs into **`/usr/X11`**. It is the second of the three X
repos in E23
([plan](https://github.com/nextbsd/nextbsd-userland/wiki/E23-Display-Server-Graphics-Stack-Plan),
epic nextbsd/nextbsd#561), built by hand in this order:

```
nextbsd-toolchain   clang/lld 19.1.7 (+ the tiny static LLVM for llvmpipe)
        │
nextbsd-displayserver-support   libdrm, expat, ... in /usr (E25)
        │
nextbsd-xlibs       the X client libraries
        │
nextbsd-mesa        Mesa + libglvnd (+ libGLU)                <- this repo
        │
nextbsd-xlibre      the XLibre server, drivers, input stack, xkb, tools
```

It follows the
[source repo conventions](https://github.com/nextbsd/nextbsd-userland/wiki/Source-Repo-Conventions)
(the nextbsd-xlibs layout).

## Rules

1. **Pinned upstream sources only.** Every component is a release tarball
   listed in `sources.lock` with its version, URL and SHA-256. Not FreeBSD
   packages, not the ports tree or ports tools. Those, and FreeBSD's port
   patches, may be read as references.
2. **Upstream build systems as they are** (meson), driven with NextBSD's
   options and cross files. Never rewritten as hand-made makefiles.
3. **NextBSD's changes are patch files** in `patches/<component>/`, never
   edits to an unpacked tree, each with its provenance.
4. **Everything installs under `/usr/X11`** (E23 D4) with **upstream sonames**
   (`libGL.so.1`, `libEGL.so.1`, `libgbm.so.1`). Mesa's DRI, GBM and GLVND
   paths are absolute under `/usr/X11`, so a FreeBSD Mesa in `/usr/local` can
   never mix in. Nothing goes in `/usr/local`, and nothing here ships `/etc`.
5. **Inputs:** compat's `continuous` base, nextbsd-displayserver-support's
   and nextbsd-xlibs' `continuous` artifacts and nextbsd-toolchain's static
   LLVM; never `nextbsd-userland`.
   Build tools come from the toolchain image and never ship.
6. **pkgconf, never freedesktop's GPL pkg-config.** No D-Bus, Avahi or
   Wayland; nothing here links libudev.

## Layout

```
build-mesa.sh                cross-build driver: every component, or some by name
sources.lock                 name, version, SHA-256, URL of every upstream tarball
patches/<name>/series        the patches for <name>, in the order applied
patches/<name>/*.patch       one change each, with an Origin: header
cross/meson/<arch>.ini       meson cross files (host_machine system = 'freebsd', llvm-config)
.github/workflows/build.yml  CI: build both arches, publish `continuous`
NOTICE.md                    per-component provenance and licence
```

Nothing upstream is committed. `build-mesa.sh` downloads into `.build/dl/`,
unpacks into `.build/src/` and builds out of tree under `.build/`.

## Build model

`build-mesa.sh` runs inside the `nextbsd-toolchain` container (the
pinned clang/lld 19.1.7, meson, ninja, pkgconf, bison, flex, Python with mako
and yaml). CI stages the sysroot and the LLVM first:

| Input | From | Where |
|---|---|---|
| NextBSD base | `nextbsd-freebsd-compat` release `continuous`, `nextbsd-base-<arch>.tar.gz` | `$SYSROOT` |
| libdrm, expat, pixman, freetype, fontconfig, libxkbcommon, xkeyboard-config, epoll-shim, libudev, libevdev, mtdev, libinput, linux-input-shim | `nextbsd-displayserver-support` release `continuous`, `nextbsd-displayserver-support-<arch>.tar.gz` | `$SYSROOT/usr` (`.pc` files in `/usr/libdata/pkgconfig`) |
| X client libraries, `libxshmfence` | `nextbsd-xlibs` release `continuous`, `nextbsd-xlibs-<arch>.tar.gz` | `$SYSROOT/usr/X11` |
| static LLVM 19.1.7 | `nextbsd-toolchain` release `llvm-static-19.1.7`, `nextbsd-llvm-static-19.1.7-<arch>.tar.xz`, checked against its `.sha256` | `$LLVM_STATIC` (`/opt/llvm-19-nextbsd-<arch>`) |

| Variable | Meaning |
|---|---|
| `T` | target: `amd64` or `arm64` |
| `TA` | FreeBSD `TARGET_ARCH`: `amd64` or `aarch64` |
| `SYSROOT` | the staged base with nextbsd-displayserver-support in `/usr` and nextbsd-xlibs in `/usr/X11`; scratch, since each component is installed into it |
| `LLVM_STATIC` | the unpacked static LLVM; its `bin/llvm-config` is a build-host program that answers for the target |
| `CROSS_BINDIR` | the toolchain's clang, lld and LLVM binutils (set by the container image) |
| `DESTDIR` | where to stage the core artifact; default `/stage` |
| `DESTDIR_X11` | where to stage the X artifact; default `/stage-x11` |
| `INTEL_DRIVERS` | `on` (default), `auto` or `off`; see [Intel](#intel-iris-and-crocus) |

For each component, in `COMPONENTS` order, it downloads and checks the
tarball, applies `patches/<name>/series`, runs meson with two cross files (one
generated per run with the sysroot, clang and `llvm-config` paths, then
`cross/meson/<arch>.ini`), installs with `DESTDIR`, then checks and stages the
install exactly as nextbsd-xlibs does: all of it under `/usr/X11`; nothing
that would replace a file of the base or of nextbsd-xlibs; no `.la` files or
docs; `.pc` files in `lib/pkgconfig`, none naming `/usr/local` or a build
path; no absolute symlinks. Then it checks sonames, `DT_NEEDED` entries
(`llvm-readelf -d`), compiled-in paths and `.pc` resolution through pkgconf.

The three inputs are unpacked in that order: base, displayserver-support,
xlibs (E25 plan, migration step 2). Until nextbsd-xlibs#9, nextbsd-xlibs
still ships its own `/usr/X11` copies of libdrm, expat, pixman, freetype,
fontconfig and libxkbcommon (the same versions). The cross files put
`/usr/libdata/pkgconfig` before `/usr/X11/lib/pkgconfig` on pkgconf's path,
so Mesa takes libdrm and expat from `/usr`; the base and `/usr/X11` have no
`.pc` file in common, so nothing else moves. `build-mesa.sh` checks that
`libdrm.pc` and `expat.pc` (and on amd64 `libdrm_amdgpu.pc` and
`libdrm_radeon.pc`) resolve to `/usr/libdata/pkgconfig`, and that none of
the arguments meson recorded for those dependencies points into `/usr/X11`.
`DT_NEEDED` names only sonames, so the result runs the same against either
copy. The overwrite check covers all three inputs: every file in the sysroot
before this repo's first component is on its list.

```
./build-mesa.sh                 # every component
./build-mesa.sh mesa            # one component; its dependencies must already
                                # be in $SYSROOT/usr/X11
```

## Components

| Component | Version | Installs | Ticket |
|---|---|---|---|
| `libglvnd` | 1.7.0 | core: `libOpenGL.so.0`, `libEGL.so.1`, `libGLESv1_CM.so.1`, `libGLESv2.so.2`, `libGLdispatch.so.0`; GL, GLES, EGL and KHR headers. X: `libGL.so.1`, `libGLX.so.0`, `GL/glx.h`, `GL/glxext.h`, `glvnd/libglxabi.h`, `gl.pc`, `glx.pc` | nextbsd/nextbsd-mesa#1, #10 |
| `mesa` | 26.2.5 | core build: `libgallium-26.2.5.so`, `libEGL_mesa_core.so.0` + `share/glvnd/egl_vendor.d/50_mesa_core.json`, `libgbm.so.1` + `lib/gbm/dri_gbm.so`, `lib/dri/*_dri.so` (links to `libdril_dri.so`), `share/drirc.d`. X build: `libGLX_mesa.so.0` (+ `libGLX_indirect.so.0` link), `libEGL_mesa.so.0` + `share/glvnd/egl_vendor.d/50_mesa.json` | nextbsd/nextbsd-mesa#1, #10 |
| `glu` | 9.0.3 | `libGLU.so.1`, `GL/glu.h` (E24: Gershwin's ItemFlow and Player, libs-quartzcore) | nextbsd/nextbsd-mesa#1 |

Installed size (CI, with iris and crocus on amd64; nextbsd/nextbsd-mesa#6, #10):

| Arch | core `/usr/X11` | of which `libgallium-26.2.5.so` (LLVM inside) | core `.tar.gz` | X `/usr/X11` | X `.tar.gz` |
|---|---|---|---|---|---|
| amd64 | 94 MiB | 89 MiB | 30 MiB | 2.0 MiB | 0.5 MiB |
| arm64 | 74 MiB | 68 MiB | 23 MiB | 2.6 MiB | 0.5 MiB |

The two Mesa builds take a CI job about 20 minutes on amd64 (12 before the
split) and 10 on arm64 (4).

Licences are per component; see `NOTICE.md`. The top-level `LICENSE` (BSD-2)
covers only this repo's harness. freeglut is not built: nothing calls GLUT.

### Mesa configuration (E23 D5–D8, D15; E25 D8)

Mesa is built twice per arch from the same patched tree (nextbsd/nextbsd-mesa#10,
[E25 audit 4](https://github.com/nextbsd/nextbsd-userland/wiki/E25-Audit-4-Mesa-Without-X)
option C). Both builds share these options:

```
-Degl=enabled -Dgbm=enabled -Dglvnd=enabled -Dxlib-lease=disabled
-Dllvm=enabled -Dshared-llvm=disabled -Damd-use-llvm=false -Dvulkan-drivers=
-Dopengl=true -Dgles1=disabled -Dgles2=enabled
-Ddri-drivers-path=/usr/X11/lib/dri -Dgbm-backends-path=/usr/X11/lib/gbm
```

| Build | Own options | GLVND vendor | Kept |
|---|---|---|---|
| core | `-Dplatforms= -Dglx=disabled` | `mesa_core` | everything: libgallium, `libEGL_mesa_core.so.0` + `50_mesa_core.json`, libgbm, `dri_gbm.so`, `drirc.d`, `gbm.h`, `dri.pc`, `gbm.pc` |
| X | `-Dplatforms=x11 -Dglx=dri -Dglx-direct=true` (as before the split) | `mesa` | for the X artifact, only `libGLX_mesa.so.0`, `libGLX_indirect.so.0`, `libEGL_mesa.so.0`, `50_mesa.json`; for the core artifact, `dri/libdril_dri.so` and the `dri/*_dri.so` links; its libgallium, libgbm, `dri_gbm.so` and the rest are discarded |

libdril (the shim the X server's GLX and older loaders open as
`dri/<driver>_dri.so`) comes from the X build because upstream builds it only
with GLX or the x11 platform. It links only `libgbm.so.1` (no X library,
checked), so it ships in the core artifact.

The X frontends run against the core build's libgallium.
`patches/mesa/0010` makes that possible: it builds `loader_dri3_helper.c`
(the DRI3/Present swap code, the only source of libgallium's 54 xcb and
xshmfence imports) into `libGLX_mesa` and `libEGL_mesa` instead of into
libgallium, so the core libgallium links no X library and both builds'
libgallium export the same symbols.

| Arch | Gallium drivers | DRI names |
|---|---|---|
| amd64 | `iris`, `crocus`, `radeonsi` (ACO only), `r600`, `virgl`, `llvmpipe`, `softpipe` | `iris`, `crocus`, `radeonsi`, `r600`, `virtio_gpu`, `swrast`, `kms_swrast` |
| arm64 | `v3d`, `vc4`, `lima`, `virgl`, `llvmpipe`, `softpipe` | `v3d`, `vc4`, `lima` and the kmsro display names (`sun4i-drm` for the Allwinner A64), `virtio_gpu`, `swrast`, `kms_swrast` |

- **LLVM** is linked statically into `libgallium` only (D3); no `libLLVM`
  ships, and `libgbm.so.1` (all NVIDIA uses) links neither LLVM nor
  `libgallium`. `patches/mesa/0002` stops meson demanding LLVM's `amdgpu`
  component when radeonsi uses ACO (D8).
- **GLVND:** Mesa is two EGL vendors: `mesa_core` (core artifact) and `mesa`
  (X artifact). libglvnd looks for EGL vendor JSONs in
  `/usr/X11/etc/glvnd/egl_vendor.d`, then `/usr/X11/share/glvnd/egl_vendor.d`,
  and reads each directory in `strcmp` order. With the core alone,
  `50_mesa_core.json` is the only Mesa vendor (EGL on GBM, surfaceless,
  device). With the X artifact too, `50_mesa.json` sorts first (`.` < `_`),
  so the X vendor answers first, as before the split; both use the one
  libgallium. NVIDIA's `10_nvidia.json` still sorts before both. `libGLX_indirect.so.0` points at `libGLX_mesa.so.0`
  for servers that name no vendor, as FreeBSD does with libmap.
- **GBM backends** are looked up in `/usr/X11/lib/gbm`: Mesa's `dri_gbm.so`,
  and NVIDIA's `nvidia-drm_gbm.so` once `nvidia-activate.sh` links into
  `/usr/X11` instead of `/usr/local` (D15,
  nextbsd/nextbsd-kernel-extensions-nvidia#2). `GBM_BACKENDS_PATH` still
  overrides it.
- **EGL platforms** (E25 D8, revised by audit 4): the core build has no
  platform option at all. Mesa's meson adds **`surfaceless`** whenever EGL is
  built and **`drm`** (EGL on GBM) whenever GBM is too, so
  `libEGL_mesa_core.so.0` gives a display server without X what it needs:
  `EGL_KHR_platform_gbm` / `EGL_MESA_platform_gbm`,
  `EGL_MESA_platform_surfaceless`, `EGL_EXT_platform_device` and GLES2, and
  links no X library. The X build's `libEGL_mesa.so.0` has those plus x11;
  it links the X client libraries but connects to no X server unless a
  client asks for it. `build-mesa.sh` checks the platforms each build
  compiles (and that the core compiles no x11 platform and no DRI3 helper),
  the extension strings in both vendor libraries, that both link
  `libgbm.so.1`, and that libglvnd's `libEGL.so.1` (what an EGL-only client
  links) has no `libX11` or `libxcb` in `DT_NEEDED`; it prints the
  `DT_NEEDED` of each.
- **Off:** Vulkan, lavapipe, zink (phase 2, nextbsd/nextbsd-mesa#2), Wayland,
  VA, rusticl, valgrind, libunwind, lm_sensors, zstd (base's is private),
  tools, tests and docs. meson finds displayserver-support's `libudev`, but
  only Vulkan's WSI uses it, so nothing here links it (checked on
  `libgallium`). zlib and libelf come from the base, libdrm and expat from
  nextbsd-displayserver-support.

### Intel (iris and crocus)

iris and crocus compile Intel's internal shaders while Mesa builds, with
`mesa_clc` and `vtn_bindgen2`, two build-host programs that link clang, LLVM,
SPIRV-LLVM-Translator and SPIRV-Tools (D7). nextbsd-toolchain#11 puts those
host libraries in the toolchain image at `/opt/mesa-clc`.

On amd64, `build-mesa.sh` builds `mesa_clc` and `vtn_bindgen2` natively,
against `/opt/mesa-clc` and from the same patched Mesa tree (no drivers or
platforms). It then cross-builds Mesa with `-Dmesa-clc=system` and `iris,crocus`
added to the drivers. The two tools and the host libraries are build input only.
The build checks that:

- iris and crocus are in the build (both Mesa builds use the same driver
  list; the checks run on the core build, whose libgallium ships), and the cross build runs the build-host
  `mesa_clc` instead of compiling its own;
- nothing of that toolchain is staged in either artifact: no `mesa_clc`, no `vtn_bindgen2`, no
  libLLVM, libclang or SPIRV library, and no `/opt/mesa-clc` path in any file;
- every `DT_NEEDED` of every installed library resolves to the base,
  nextbsd-displayserver-support, nextbsd-xlibs or this repo.

`INTEL_DRIVERS=on` (the default) makes a missing `/opt/mesa-clc` an error.
`auto` skips iris and crocus in that case, and Intel GPUs then fall back to
llvmpipe. `off` never builds them. arm64 builds neither. The Intel patches
(`0006`, `0007`) are compiled with the drivers.

### Patches

`patches/mesa/`, in `series` order. The nextbsd-ports ones are its
`graphics/mesa-dri/files` (E23 D11), converted to `-p1`:

| Patch | Origin | Why |
|---|---|---|
| `0001-meson-nextbsd-os-name` | nextbsd-ports | `nextbsd` treated as `freebsd` in meson.build; inert here, where the cross files say `freebsd` (D12), and kept for native builds |
| `0002-meson-radeonsi-no-amdgpu-llvm-component` | NextBSD | D8 |
| `0003`–`0005` v3d | nextbsd-ports | fail a BO map instead of `abort()` (nextbsd/nextbsd#451), and its NULL check; no `texture_barrier` on a tiler |
| `0006-intel-userptr-unsynchronized-fallback` | nextbsd-ports (FreeBSD) | drm-kmod's i915 has no MMU-notifier userptr |
| `0007-intel-xe-clock-boottime-alias` | nextbsd-ports (FreeBSD) | `CLOCK_BOOTTIME == CLOCK_MONOTONIC` |
| `0008-renderdoc-app-cc-freebsd` | nextbsd-ports (FreeBSD) | build fix |
| `0009-gbm-dri-xcb-headers` | NextBSD | build fix: `dri_gbm.so` includes the loader's xcb headers when the X11 platform is built, but its meson target lists no xcb dependency; it built only while libdrm's `-I/usr/X11/include` happened to cover them. Adds the xcb, xcb-dri3 and xcb-present compile flags only, so it links no libxcb (E25). Only the X build uses it now; its `dri_gbm.so` is discarded |
| `0010-dri3-helper-out-of-libgallium` | NextBSD | E25 audit 4 option C (nextbsd/nextbsd-mesa#10): builds `loader_dri3_helper.c` as a static library linked into `libGLX_mesa` and `libEGL_mesa` instead of into libgallium (the layout before upstream `8cc95baf`, Mesa 24.3), and drops `loader_dri3*` from `dri.sym.in`. meson and symbol-file lines only; the source file isn't moved. Not valid with zink (`kopper.c` calls the helper from libgallium), which CI check 5 guards |
| `0011-v3d-context-priority` | NextBSD | nextbsd/apps-windowserver#74: v3d honours context priority on the v3d kernel driver's NextBSD per-fd priority UAPI (`DRM_IOCTL_V3D_SET_PRIORITY`, `DRM_V3D_PARAM_ALLOWED_PRIORITIES`, nextbsd-kernel-extensions-graphics). The kernel's mask becomes `context_priority_mask`, so EGL advertises `EGL_IMG_context_priority` and grants HIGH only when the kernel would (root, DRM master, or an fd root opened); the fd runs at the highest priority any live context on the screen asked for. A kernel without the extension leaves the mask 0, as before |
| `0012-lima-ppir-keep-source-of-pipelined-load` | NextBSD | lima shader compiler: two uniform loads to registers in one instruction both got the first one's value, so glamor drew gradients flat on a Mali-400 |
| `0013-lima-report-fragment-highp-precision` | NextBSD | lima: `glGetShaderPrecisionFormat` reports the 10 bits that a Mali-400 fragment shader has, also for highp, instead of 23 |

Dropped: the POWER8 meson hunk and the llvmpipe altivec patch (PowerPC), the
panfrost clock patch (panfrost isn't built), the Wayland WSI patch (no
Wayland), and the `kwin_x11` driconf file.

## CI, artifacts, package

The workflow builds both arches on every pull request. On a push to `main`, or
a manual run from `main`, it also publishes two artifacts per arch to the
`continuous` release, both rooted at `/` and both under `/usr/X11`:

| Artifact | Holds | Needs at run time |
|---|---|---|
| `nextbsd-mesa-<arch>.tar.gz` (core) | libglvnd's EGL, GLES, OpenGL and dispatch libraries; Mesa's core build (libgallium, `libEGL_mesa_core`, libgbm, `dri_gbm.so`, libdril and the DRI links, `drirc.d`); libGLU; the GL (not GLX), EGL, GLES, KHR, gbm and glvnd headers; `egl`, `gbm`, `dri`, `glesv1_cm`, `glesv2`, `opengl`, `glu` and `libglvnd` `.pc` files | the base and nextbsd-displayserver-support only: no X library |
| `nextbsd-mesa-x11-<arch>.tar.gz` (X) | `libGLX_mesa.so.0`, `libGLX_indirect.so.0`, `libEGL_mesa.so.0` + `50_mesa.json`; libglvnd's `libGL.so.1` and `libGLX.so.0`; `GL/glx.h`, `GL/glxext.h`, `glvnd/libglxabi.h`, `gl.pc`, `glx.pc` | the core artifact and nextbsd-xlibs |

No path is in both. `nextbsd-xlibre` stages both into its sysroot (glamor
needs `gbm` and `egl`, GLX needs `dri.pc` and `libGL`). Splitting runtime
from development files is `nextbsd-pkg`'s job (E23 D13): the core becomes
`NextBSD-mesa`, the X artifact `NextBSD-mesa-x11` (nextbsd/nextbsd-pkg#34).

Besides the per-library checks, `build-mesa.sh` checks the split
(E25 audit 4 §2 C):

1. every `DT_NEEDED` of the core artifact resolves to the base,
   nextbsd-displayserver-support or the core itself, without nextbsd-xlibs
   (and the X artifact's resolves with xlibs and the core);
2. libgallium, `libEGL_mesa_core`, `dri_gbm.so` and libdril have no
   `libX11`, `libxcb` or `libxshmfence` in `DT_NEEDED`, and libgallium has no
   undefined `xcb_*`, `xshmfence_*` or `loader_dri3_*` symbol;
3. every undefined symbol of the X build's `libGLX_mesa` and `libEGL_mesa`
   that libgallium provides is exported by the core libgallium, none is a
   `loader_dri3_*` import, and all of them resolve in the frontends'
   `DT_NEEDED` closure (with the core libgallium);
4. the X build's discarded libgallium exports exactly the core's symbols;
5. neither build defines `VK_USE_PLATFORM_XCB_KHR` (zink, nextbsd/nextbsd-mesa#2,
   would change `struct dri_drawable` between the builds);

plus the GLVND vendor layout (core: only `50_mesa_core.json`; X:
`50_mesa.json`, which sorts first) and that no path is in both artifacts.

Nothing is dispatched from here, and nothing dispatches here. `nextbsd-xlibre`
and `nextbsd-pkg` are run by hand once this build is known good. There is no
boot lane: CI proves the cross build, and hardware checks are manual.

## Adding a component

1. Pin it in `sources.lock`: name, version, SHA-256, URL of the upstream
   release tarball (check the hash against the release announcement or a
   second source).
2. Write `build_<name>()` in `build-mesa.sh`: `fresh_dirs`, `fetch`,
   `meson_build` with NextBSD's options, `stage`, then checks (`so_check`,
   `lib_needs`, `pc_check`). Append `<name>` to `COMPONENTS` in build order.
3. If it needs changes, add `patches/<name>/series` and the `.patch` files,
   each with a DEP-3-style `Description:` and `Origin:` header.
   `build-mesa.sh` refuses a patch without `Origin:` or missing from `series`.
4. A row in `NOTICE.md` and in the table above.
