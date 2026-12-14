# Musl build instructions

The project is built on musl in a container. Two images are provided:

- `Dockerfile` (Alpine, musl via `apk`)
- `Dockerfile.void` (Void Linux musl)

Both images contain only the musl toolchain and the required system
libraries; the source is **mounted at runtime**, not copied into the image.

## Build (Alpine)

Build the image (installs the toolchain):

    podman build -t oiv-musl -f Dockerfile .

Run the build with the source mounted:

    podman run --rm -v "$PWD":/src oiv-musl sh -c "cd /src && cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DOIV_BUILD_RENDERER_GL=OFF -DOIV_VULKAN_INCLUDE_DIR=/usr/include -DOIV_GLSLC=/usr/bin/glslc && cmake --build build -j \$(nproc)"

## Build (Void)

Build the image:

    podman build -t oiv-musl -f Dockerfile.void .

Run the build with the source mounted (same command as above).

## GitHub Actions

`.github/workflows/musl-build.yml` is a single workflow with a `target`
input (`alpine` or `void`), defaulting to `void`. Select the target when
triggering it manually (`workflow_dispatch`).

Notes:

- The host repo must include `.git` (the version-revision check reads it).
- Files under `OIVLib/Renderers/OIVVKRenderer/Generated/` are
  `wayland-scanner` output and are ignored by git.
