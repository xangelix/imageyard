# imageyard

Automated, layered OCI container and Tart VM golden images built on GitHub Actions and published to GitHub Container Registry under `ghcr.io/xangelix/imageyard/`.

## Naming & Architecture

Images use `/` for hierarchy and `-` strictly for multi-word names:

- **Linux CPU tiers:**
  - `arch/*` — generic `x86-64` (runs anywhere)
  - `cachyos/v3/*` — `x86-64-v3` (AVX2 / BMI2)
  - `cachyos/v4/*` — `x86-64-v4` (AVX-512)
  - `cachyos/znver4/*` — AMD Zen 4 optimized (`x86-64-v4` + Zen 4 tuning)
- **Headless Vulkan inference** (`*/vulkan/*`) — minimal runtime bases without an interactive user or AUR helper; upstream inference binaries are compiled once with portable CPU/Vulkan backends and stamped onto all four tiers.
- **Interactive dev & toolchains** (`*/dev/*`, `arch/rocm`) — non-root `tux` user, `base-devel`, Chaotic-AUR, `paru`, Rust toolchains, AMD ROCm + PyTorch, and `code-server`.
- **Windows** (`windows/*`) — 4-tier Server Core LTSC 2025 stack (`base` → `msvc` → `msvc/rust` → `msvc/rust/common`).
- **macOS** (`macos-rust`) — offline-provisioned macOS 26 Apple Silicon Tart VM image pushed as an OCI artifact.

## Quick Start

```bash
# Linux (Podman or Docker)
podman run --rm -it ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust:latest

# Vulkan GPU passthrough (llama.cpp)
podman run --rm --device /dev/dri -p 8080:8080 \
  ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/llamacpp:latest --help

# Windows (Docker on Windows Server 2025 / Windows 11)
docker run --rm -it ghcr.io/xangelix/imageyard/windows/msvc/rust/common:latest

# macOS Apple Silicon (Tart)
tart clone ghcr.io/xangelix/imageyard/macos-rust:latest macos-rust
tart run macos-rust
```

For reproducible CI pipelines, pin images by their full `@sha256:...` digest from the catalog below.

## Portable Setup Scripts

Reusable Arch Linux provisioning scripts live under [`scripts/arch/`](scripts/arch/) and are integrity-checked against [`scripts/SHA256SUMS`](scripts/SHA256SUMS) on every build. See [`scripts/README.md`](scripts/README.md) for standalone usage.

## Build Schedules

| Workflow | Cadence (UTC) | Scope |
| --- | --- | --- |
| [`arch-images.yml`](.github/workflows/arch-images.yml) | Daily at `08:17` | All Arch & CachyOS Linux images |
| [`windows-images.yml`](.github/workflows/windows-images.yml) | Weekly (Sun `08:47`) | 4-tier Windows Server Core stack |
| [`macos-rust.yml`](.github/workflows/macos-rust.yml) | Monthly (1st `08:47`) | Apple Silicon Tart VM image |
| [`catalog.yml`](.github/workflows/catalog.yml) | Daily at `12:17` | Refreshes the live catalog below from GHCR |

## Image Catalog

<!-- CATALOG:START -->
> Auto-updated daily directly from GHCR manifests. Sizes reflect compressed OCI transfer sizes; **Release Tags** lists every tag pointing to the current `:latest` digest.

### Linux — Base Images

Minimal Arch Linux and CachyOS microarchitecture bases (`x86-64`, `x86-64-v3`, `x86-64-v4`, `znver4`).

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fbase) | `latest`, `2026-12-22` | `sha256:13b6ae065c41` | 156.2 MiB | 2026-12-22 |
| [`cachyos/v3/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fbase) | `latest`, `2026-12-22` | `sha256:b7a35baf77ef` | 268.7 MiB | 2026-12-22 |
| [`cachyos/v4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fbase) | `latest`, `2026-12-22` | `sha256:9331e5528091` | 268.1 MiB | 2026-12-22 |
| [`cachyos/znver4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fbase) | `latest`, `2026-12-22` | `sha256:e549557695f2` | 265.8 MiB | 2026-12-22 |

### Linux — Vulkan & Inference

Minimal headless Vulkan runtimes and compile-once inference images (`llama.cpp`, `whisper.cpp`, `transcribe.cpp`, and batch job runner).

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan) | `latest`, `2026-12-22` | `sha256:a1199a8b8e8c` | 230.6 MiB | 2026-12-22 |
| [`cachyos/v3/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan) | `latest`, `2026-12-22` | `sha256:8375dacafdd6` | 346.3 MiB | 2026-12-22 |
| [`cachyos/v4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan) | `latest`, `2026-12-22` | `sha256:95e226aa8afa` | 368.6 MiB | 2026-12-22 |
| [`cachyos/znver4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan) | `latest`, `2026-12-22` | `sha256:fcbdf698cf2f` | 364.4 MiB | 2026-12-22 |
| [`arch/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-22-06a0bf6`, `2026-12-22`, `06a0bf6` | `sha256:16d4c00028ca` | 256.9 MiB | 2026-12-22 |
| [`cachyos/v3/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-22-06a0bf6`, `2026-12-22`, `06a0bf6` | `sha256:110e2b156423` | 372.7 MiB | 2026-12-22 |
| [`cachyos/v4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-22-06a0bf6`, `2026-12-22`, `06a0bf6` | `sha256:802e3fe9c9e3` | 395.0 MiB | 2026-12-22 |
| [`cachyos/znver4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-22-06a0bf6`, `2026-12-22`, `06a0bf6` | `sha256:0648ed585c7f` | 390.8 MiB | 2026-12-22 |
| [`arch/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-22-c331e9c`, `2026-12-22`, `c331e9c` | `sha256:339e8ec32352` | 253.4 MiB | 2026-12-22 |
| [`cachyos/v3/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-22-c331e9c`, `2026-12-22`, `c331e9c` | `sha256:d92a7cf0a803` | 369.1 MiB | 2026-12-22 |
| [`cachyos/v4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-22-c331e9c`, `2026-12-22`, `c331e9c` | `sha256:736c89a1d6c8` | 391.5 MiB | 2026-12-22 |
| [`cachyos/znver4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-22-c331e9c`, `2026-12-22`, `c331e9c` | `sha256:31bcbdd52422` | 387.3 MiB | 2026-12-22 |
| [`arch/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-22-fcdf11c`, `2026-12-22`, `fcdf11c` | `sha256:014cb22b54d3` | 254.8 MiB | 2026-12-22 |
| [`cachyos/v3/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-22-fcdf11c`, `2026-12-22`, `fcdf11c` | `sha256:6d2dfd73d8dc` | 370.6 MiB | 2026-12-22 |
| [`cachyos/v4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-22-fcdf11c`, `2026-12-22`, `fcdf11c` | `sha256:3de1aaad0bc3` | 392.9 MiB | 2026-12-22 |
| [`cachyos/znver4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-22-fcdf11c`, `2026-12-22`, `fcdf11c` | `sha256:eea14894c2d9` | 388.7 MiB | 2026-12-22 |
| [`arch/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-22-34b41b2`, `2026-12-22`, `34b41b2` | `sha256:e4f328b0d8c0` | 419.8 MiB | 2026-12-22 |
| [`cachyos/v3/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-22-34b41b2`, `2026-12-22`, `34b41b2` | `sha256:c10a33e7893b` | 554.6 MiB | 2026-12-22 |
| [`cachyos/v4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-22-34b41b2`, `2026-12-22`, `34b41b2` | `sha256:1245b346e4b6` | 731.7 MiB | 2026-12-22 |
| [`cachyos/znver4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-22-34b41b2`, `2026-12-22`, `34b41b2` | `sha256:83e792ef9b52` | 726.8 MiB | 2026-12-22 |

### Linux — Dev, ROCm, Rust & IDE

Interactive development environments (`tux` user, `base-devel`, Chaotic-AUR, `paru`), AMD ROCm + PyTorch, Rust toolchains, and `code-server`.

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev) | `latest`, `2026-12-22` | `sha256:1d2c0e75a60e` | 352.5 MiB | 2026-12-22 |
| [`cachyos/v3/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev) | `latest`, `2026-12-22` | `sha256:3db97e8a8ca2` | 478.3 MiB | 2026-12-22 |
| [`cachyos/v4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev) | `latest`, `2026-12-22` | `sha256:a47482df56d1` | 666.3 MiB | 2026-12-22 |
| [`cachyos/znver4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev) | `latest`, `2026-12-22` | `sha256:93c6cb858ab7` | 662.5 MiB | 2026-12-22 |
| [`arch/rocm`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Frocm) | `latest`, `2026-12-22` | `sha256:15dd9ffca77b` | 12.08 GiB | 2026-12-22 |
| [`arch/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust) | `latest`, `2026-12-22` | `sha256:243f98a199f8` | 1.27 GiB | 2026-12-22 |
| [`cachyos/v3/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust) | `latest`, `2026-12-22` | `sha256:5a1efa1e9c2d` | 1.39 GiB | 2026-12-22 |
| [`cachyos/v4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust) | `latest`, `2026-12-22` | `sha256:f0393362e2f6` | 1.58 GiB | 2026-12-22 |
| [`cachyos/znver4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust) | `latest`, `2026-12-22` | `sha256:aa0f8925cc0a` | 1.57 GiB | 2026-12-22 |
| [`arch/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common) | `latest`, `2026-12-22` | `sha256:ff1ce93076a4` | 2.14 GiB | 2026-12-22 |
| [`cachyos/v3/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common) | `latest`, `2026-12-22` | `sha256:b32129afaf82` | 2.27 GiB | 2026-12-22 |
| [`cachyos/v4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common) | `latest`, `2026-12-22` | `sha256:bc5f659ad201` | 2.84 GiB | 2026-12-22 |
| [`cachyos/znver4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common) | `latest`, `2026-12-22` | `sha256:5ad76523a34d` | 2.85 GiB | 2026-12-22 |
| [`arch/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-22` | `sha256:27ba85e22a1c` | 2.77 GiB | 2026-12-22 |
| [`cachyos/v3/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-22` | `sha256:e9549708b680` | 2.90 GiB | 2026-12-22 |
| [`cachyos/v4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-22` | `sha256:625a844be8ee` | 3.45 GiB | 2026-12-22 |
| [`cachyos/znver4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-22` | `sha256:37128e2896f0` | 3.46 GiB | 2026-12-22 |

### Windows — MSVC & Rust (Server Core LTSC 2025)

Layered Windows Server Core LTSC 2025 containers built on `windows-2025`.

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`windows/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fwindows%2Fbase) | `latest`, `2026-12-20-428cb59`, `2026-12-20` | `sha256:22d40651a2f3` | 2.59 GiB | 2026-12-20 |
| [`windows/msvc`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fwindows%2Fmsvc) | `latest`, `2026-12-20-428cb59`, `2026-12-20` | `sha256:e4b9aa92d0a4` | 8.87 GiB | 2026-12-20 |
| [`windows/msvc/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fwindows%2Fmsvc%2Frust) | `latest`, `2026-12-20-428cb59`, `2026-12-20` | `sha256:df8c52c75f53` | 9.80 GiB | 2026-12-20 |
| [`windows/msvc/rust/common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fwindows%2Fmsvc%2Frust%2Fcommon) | `latest`, `2026-12-20-428cb59`, `2026-12-20` | `sha256:9dfc50ede612` | 11.16 GiB | 2026-12-20 |

### macOS — Tart VM Images (Apple Silicon)

Offline-provisioned macOS 26 Tart VM images pushed as OCI artifacts (pull with `tart clone`).

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`macos-rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fmacos-rust) | `latest`, `2026-12-12-c6ce190`, `2026-12-12` | `sha256:99a87a2bc615` | 26.91 GiB | 2026-12-12 |

<details>
<summary>Full pinned digests (SHA-256)</summary>

```text
ghcr.io/xangelix/imageyard/arch/base@sha256:13b6ae065c4109bb6d8829435e05444d2e87ff829eab08e96f51d5ced399e360
ghcr.io/xangelix/imageyard/cachyos/v3/base@sha256:b7a35baf77efe6fe8d7e8cb9a559c097aaa05208895e8f0f202ad5e955dd1ed2
ghcr.io/xangelix/imageyard/cachyos/v4/base@sha256:9331e5528091ec1ca778beaeb94f81a1b4da8894309305bd18374bffce08b375
ghcr.io/xangelix/imageyard/cachyos/znver4/base@sha256:e549557695f239ab6cb630689c85ea6dff18b1113fd201c0a7828aea42395feb
ghcr.io/xangelix/imageyard/arch/vulkan@sha256:a1199a8b8e8c783c4f54ec1bf9cd1b315f0a968bc40fa6b0432c1d38ed80a476
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan@sha256:8375dacafdd6edd3a362b4f24e4413a9dc3b814663251fb65bbaa59fa8945fd3
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan@sha256:95e226aa8afad23a0b47cef3dbbd6c488a122916f356067c36b7a82df0121b22
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan@sha256:fcbdf698cf2f1aa8cc3de0bcfef1bb8e2d0a84a606c441cac27b5832f689d1fd
ghcr.io/xangelix/imageyard/arch/vulkan/llamacpp@sha256:16d4c00028caaabf464ce54fb618439d13f557bf41874d6cb49e8668f05e253f
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/llamacpp@sha256:110e2b156423d89adcc67ee1c0b8e75acb38daa8cc467df4e125efb341a1c7f6
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/llamacpp@sha256:802e3fe9c9e312855bf363431d681778d95ed35002b0bc972ddf9bd4c7492fdb
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/llamacpp@sha256:0648ed585c7fa20162bf0131e8b52fc26b2ea03ed50508e2f1ae667090f8fbe4
ghcr.io/xangelix/imageyard/arch/vulkan/whispercpp@sha256:339e8ec32352d0066acec270e041b8feead7b3de8dc2a7b316316a3421c047d3
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/whispercpp@sha256:d92a7cf0a803bb2babf12c84102a025111bc23a888fdf36d0e29208a75fc5ec7
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/whispercpp@sha256:736c89a1d6c82d8e9618a46260f1f09019f5bc305d266f1e86b7b88e34f980b8
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/whispercpp@sha256:31bcbdd52422918a3e931562be7e40cb305e5d8a5fa4bdf84588913329edf4e6
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp@sha256:014cb22b54d3df9c05323c4e10aa034ea8d6ad9c1799651267e3170d232e6e50
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp@sha256:6d2dfd73d8dc4b5c891cdce1e47a6a7faeb992ea6831c88d4843fae05f8e559b
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp@sha256:3de1aaad0bc3c08cd014322a57e0529271937e3d871b25e053d0b41108792639
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp@sha256:eea14894c2d9dead5ccd85df5d12e6e33601e28494c8a1d1ca32873cc547e064
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp/jobs@sha256:e4f328b0d8c0db17a165626ff17fde3bc6a20ca703f0df11e71bc6f65ea89cc9
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp/jobs@sha256:c10a33e7893bf13eba6fa0c0e53fa8b114ad6a8eb97709be44b9f99217adf63b
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp/jobs@sha256:1245b346e4b69f7cd53d7504930bcb496834a7be6bc100360d2eceebe8773b8d
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp/jobs@sha256:83e792ef9b52ce2e6fd580275816eccd2d59610afbf5d767c7c66a475020f8c2
ghcr.io/xangelix/imageyard/arch/dev@sha256:1d2c0e75a60ec5922379fb300f79e21f98d13531316889776c36ea52568de983
ghcr.io/xangelix/imageyard/cachyos/v3/dev@sha256:3db97e8a8ca239d8e34f969a6b3959f01cf8a11799b47f64263a33760bf0f79a
ghcr.io/xangelix/imageyard/cachyos/v4/dev@sha256:a47482df56d163eb9a0e2f7e46b97bb97be08b588456123b0041f9b336d615d4
ghcr.io/xangelix/imageyard/cachyos/znver4/dev@sha256:93c6cb858ab7e2c2eda765ecd10add6eea198aab625ec0f63fefa468a48e50a7
ghcr.io/xangelix/imageyard/arch/rocm@sha256:15dd9ffca77b0c4481d397d6ec42fba716bd8035f1e073d74bc60758fe81c668
ghcr.io/xangelix/imageyard/arch/dev/rust@sha256:243f98a199f89297ca7b16a437fb72ed9ff78fc572bbea392b1ea35b068ab975
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust@sha256:5a1efa1e9c2d8db1b998cf909a93368fa53d8352a7a514a220de63c181ea81ee
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust@sha256:f0393362e2f67f318ed2d8ed546f842a0279043146d01bb38733360871a1a873
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust@sha256:aa0f8925cc0ad4fa70a39840ab54356fcb676e56dc82aa60bb414bf4c4fc60f7
ghcr.io/xangelix/imageyard/arch/dev/rust-common@sha256:ff1ce93076a4743974f0e545a72fdcef1ede6b3133ae6136242d0bdf97376304
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common@sha256:b32129afaf8220e18f17f674ece2d06f1b41028078cf180e7ec8211a63a98b56
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common@sha256:bc5f659ad201735f48822e995155aeffc9e48d41a74d79c6c07a08ca1959738e
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common@sha256:5ad76523a34d172225666f4c48e709ce7831f5ac725ba50778c877ffc0f729de
ghcr.io/xangelix/imageyard/arch/dev/rust-common/code-server@sha256:27ba85e22a1cbd66620bcdf13bdd121ad827973f95d14446bd44353cc0c371c2
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common/code-server@sha256:e9549708b680a87da2d1753651f969b3ef81df62456165b72b86a14d00f943a4
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common/code-server@sha256:625a844be8ee28dabc04ef4aa32fe0ae508a767f9c9ba996a329d2b2af55f314
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common/code-server@sha256:37128e2896f024a906ba8fb7f8a0f4486bb472a31f69db70e391554e57111b0f
ghcr.io/xangelix/imageyard/windows/base@sha256:22d40651a2f35d64665468d2f1807afdfbb85f36a121c096dbefdd03069cd6b6
ghcr.io/xangelix/imageyard/windows/msvc@sha256:e4b9aa92d0a47c3443b3c8c918a89cd19f4bb5319af7e2f141596a4f80f72eb6
ghcr.io/xangelix/imageyard/windows/msvc/rust@sha256:df8c52c75f53d18468eb8f20ad77162b7c4b0809865a2d15a6b362fb764c58be
ghcr.io/xangelix/imageyard/windows/msvc/rust/common@sha256:9dfc50ede61272d1974497031065d49389d8fabb2300eea230073492604a7676
ghcr.io/xangelix/imageyard/macos-rust@sha256:99a87a2bc615ceafb4c4bf942c2cc838fc43b300f8153b82c6eab9f7a810618c
```

</details>
<!-- CATALOG:END -->

## License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
