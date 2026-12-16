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
| [`arch/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fbase) | `latest`, `2026-12-16` | `sha256:9b01f6461ba8` | 139.6 MiB | 2026-12-16 |
| [`cachyos/v3/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fbase) | `latest`, `2026-12-16` | `sha256:417e5a7be77f` | 249.8 MiB | 2026-12-16 |
| [`cachyos/v4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fbase) | `latest`, `2026-12-16` | `sha256:673a5b7aa06c` | 248.8 MiB | 2026-12-16 |
| [`cachyos/znver4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fbase) | `latest`, `2026-12-16` | `sha256:11ab61cbb61c` | 246.5 MiB | 2026-12-16 |

### Linux — Vulkan & Inference

Minimal headless Vulkan runtimes and compile-once inference images (`llama.cpp`, `whisper.cpp`, `transcribe.cpp`, and batch job runner).

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan) | `latest`, `2026-12-16` | `sha256:0bf4d2f71299` | 221.9 MiB | 2026-12-16 |
| [`cachyos/v3/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan) | `latest`, `2026-12-16` | `sha256:02c465ab36f0` | 327.1 MiB | 2026-12-16 |
| [`cachyos/v4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan) | `latest`, `2026-12-16` | `sha256:ce65bc5e2e16` | 404.8 MiB | 2026-12-16 |
| [`cachyos/znver4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan) | `latest`, `2026-12-16` | `sha256:5c2564bd75a1` | 406.6 MiB | 2026-12-16 |
| [`arch/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-16-3f4c934`, `2026-12-16`, `3f4c934` | `sha256:94dbb2a34d3a` | 247.7 MiB | 2026-12-16 |
| [`cachyos/v3/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-16-3f4c934`, `2026-12-16`, `3f4c934` | `sha256:08d97b1a2d0c` | 352.9 MiB | 2026-12-16 |
| [`cachyos/v4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-16-3f4c934`, `2026-12-16`, `3f4c934` | `sha256:e18b9a695c00` | 430.7 MiB | 2026-12-16 |
| [`cachyos/znver4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-16-3f4c934`, `2026-12-16`, `3f4c934` | `sha256:250e6a1f697c` | 432.5 MiB | 2026-12-16 |
| [`arch/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-16-c331e9c`, `2026-12-16`, `c331e9c` | `sha256:d783172f4c42` | 244.7 MiB | 2026-12-16 |
| [`cachyos/v3/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-16-c331e9c`, `2026-12-16`, `c331e9c` | `sha256:d53fe2f8ee69` | 349.9 MiB | 2026-12-16 |
| [`cachyos/v4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-16-c331e9c`, `2026-12-16`, `c331e9c` | `sha256:67707a07e642` | 427.7 MiB | 2026-12-16 |
| [`cachyos/znver4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-16-c331e9c`, `2026-12-16`, `c331e9c` | `sha256:1c4bfeb7db57` | 429.4 MiB | 2026-12-16 |
| [`arch/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-16-fcdf11c`, `2026-12-16`, `fcdf11c` | `sha256:962b2df12393` | 246.1 MiB | 2026-12-16 |
| [`cachyos/v3/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-16-fcdf11c`, `2026-12-16`, `fcdf11c` | `sha256:3e744d0d09b6` | 351.3 MiB | 2026-12-16 |
| [`cachyos/v4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-16-fcdf11c`, `2026-12-16`, `fcdf11c` | `sha256:7774eda8954f` | 429.1 MiB | 2026-12-16 |
| [`cachyos/znver4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-16-fcdf11c`, `2026-12-16`, `fcdf11c` | `sha256:7d5ed09705f6` | 430.8 MiB | 2026-12-16 |
| [`arch/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-16-35690db`, `2026-12-16`, `35690db` | `sha256:0e6b356fb1f7` | 410.9 MiB | 2026-12-16 |
| [`cachyos/v3/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-16-35690db`, `2026-12-16`, `35690db` | `sha256:669e97f0918d` | 535.7 MiB | 2026-12-16 |
| [`cachyos/v4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-16-35690db`, `2026-12-16`, `35690db` | `sha256:acdc33067c9a` | 761.4 MiB | 2026-12-16 |
| [`cachyos/znver4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-16-35690db`, `2026-12-16`, `35690db` | `sha256:04065d772e45` | 764.4 MiB | 2026-12-16 |

### Linux — Dev, ROCm, Rust & IDE

Interactive development environments (`tux` user, `base-devel`, Chaotic-AUR, `paru`), AMD ROCm + PyTorch, Rust toolchains, and `code-server`.

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev) | `latest`, `2026-12-16` | `sha256:bbbbdee89266` | 336.2 MiB | 2026-12-16 |
| [`cachyos/v3/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev) | `latest`, `2026-12-16` | `sha256:db4678691781` | 459.3 MiB | 2026-12-16 |
| [`cachyos/v4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev) | `latest`, `2026-12-16` | `sha256:ef9ea7ee196e` | 647.4 MiB | 2026-12-16 |
| [`cachyos/znver4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev) | `latest`, `2026-12-16` | `sha256:d44898c122ad` | 642.0 MiB | 2026-12-16 |
| [`arch/rocm`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Frocm) | `latest`, `2026-12-16` | `sha256:24fbbb8f8295` | 11.69 GiB | 2026-12-16 |
| [`arch/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust) | `latest`, `2026-12-16` | `sha256:059219f7b48b` | 1.26 GiB | 2026-12-16 |
| [`cachyos/v3/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust) | `latest`, `2026-12-16` | `sha256:2950c3d359c4` | 1.38 GiB | 2026-12-16 |
| [`cachyos/v4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust) | `latest`, `2026-12-16` | `sha256:1e50d3b14e25` | 1.56 GiB | 2026-12-16 |
| [`cachyos/znver4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust) | `latest`, `2026-12-16` | `sha256:08b729ace76b` | 1.56 GiB | 2026-12-16 |
| [`arch/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common) | `latest`, `2026-12-16` | `sha256:dadb431274d6` | 2.13 GiB | 2026-12-16 |
| [`cachyos/v3/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common) | `latest`, `2026-12-16` | `sha256:91cd47d2ae62` | 2.25 GiB | 2026-12-16 |
| [`cachyos/v4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common) | `latest`, `2026-12-16` | `sha256:2dff0b4fbbfd` | 2.99 GiB | 2026-12-16 |
| [`cachyos/znver4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common) | `latest`, `2026-12-16` | `sha256:6e93644540d7` | 2.99 GiB | 2026-12-16 |
| [`arch/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-16` | `sha256:847f6b74ff00` | 2.75 GiB | 2026-12-16 |
| [`cachyos/v3/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-16` | `sha256:5551be1390b3` | 2.87 GiB | 2026-12-16 |
| [`cachyos/v4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-16` | `sha256:edde04ed8ec9` | 3.59 GiB | 2026-12-16 |
| [`cachyos/znver4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-16` | `sha256:d346cdfbbe32` | 3.61 GiB | 2026-12-16 |

### Windows — MSVC & Rust (Server Core LTSC 2025)

Layered Windows Server Core LTSC 2025 containers built on `windows-2025`.

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`windows/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fwindows%2Fbase) | `latest`, `2026-12-13-dae4c19`, `2026-12-13` | `sha256:0d4721df0fa8` | 2.59 GiB | 2026-12-13 |
| [`windows/msvc`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fwindows%2Fmsvc) | `latest`, `2026-12-13-dae4c19`, `2026-12-13` | `sha256:399f941d7487` | 8.87 GiB | 2026-12-13 |
| [`windows/msvc/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fwindows%2Fmsvc%2Frust) | `latest`, `2026-12-13-dae4c19`, `2026-12-13` | `sha256:7e844ba62b6d` | 9.80 GiB | 2026-12-13 |
| [`windows/msvc/rust/common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fwindows%2Fmsvc%2Frust%2Fcommon) | `latest`, `2026-12-13-dae4c19`, `2026-12-13` | `sha256:8871a6f2f89a` | 11.16 GiB | 2026-12-13 |

### macOS — Tart VM Images (Apple Silicon)

Offline-provisioned macOS 26 Tart VM images pushed as OCI artifacts (pull with `tart clone`).

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`macos-rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fmacos-rust) | `latest`, `2026-12-12-c6ce190`, `2026-12-12` | `sha256:99a87a2bc615` | 26.91 GiB | 2026-12-12 |

<details>
<summary>Full pinned digests (SHA-256)</summary>

```text
ghcr.io/xangelix/imageyard/arch/base@sha256:9b01f6461ba8fe8e785d249b8241d97f2de2f299dff153cc7307e283c8becca4
ghcr.io/xangelix/imageyard/cachyos/v3/base@sha256:417e5a7be77f88acaf9f2537607071f6c81fc6fc6f47bd16789cc2100bc24509
ghcr.io/xangelix/imageyard/cachyos/v4/base@sha256:673a5b7aa06ccad6bfffe7a35c8231d7a7318285a68755391dff092326bb1593
ghcr.io/xangelix/imageyard/cachyos/znver4/base@sha256:11ab61cbb61ce6a0ccbdcc364be2d3718635976ea4615809142796d360399823
ghcr.io/xangelix/imageyard/arch/vulkan@sha256:0bf4d2f712996b434fe0d03fa4999c11702cfedd191eea52c39bbd83b9f32f09
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan@sha256:02c465ab36f0c4ef397658fecb538058b3c0f8733b0e0b7811ba48dfaa4f7786
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan@sha256:ce65bc5e2e16d1c2f820a1c61313ea418d6097db0311ad9abb10a93ddd1d5a4d
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan@sha256:5c2564bd75a181ea69e26eeeef8f43c0c5cdfd1ed546bba99f54541eef5b54d8
ghcr.io/xangelix/imageyard/arch/vulkan/llamacpp@sha256:94dbb2a34d3a2eeb7b979e524d63161e9e61568b8a6edaa89ac10ec1d24d2557
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/llamacpp@sha256:08d97b1a2d0c9fe9561f594deab5f2525c28f73e2bd94eb83b176f01588f6dd6
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/llamacpp@sha256:e18b9a695c006e41acc1fcbc12012963a4ff309ac0741e3f78b8f1194490473f
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/llamacpp@sha256:250e6a1f697c287c0534032b17301c820e0aa7448edcd23c7da2b00fb9354a41
ghcr.io/xangelix/imageyard/arch/vulkan/whispercpp@sha256:d783172f4c4284b5ef78655b7ad132059f7c926c1058b42aeabfeb8c111fadbf
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/whispercpp@sha256:d53fe2f8ee69bf50f598e8a55a0a078440bb2a107d051373098e07ff7926b256
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/whispercpp@sha256:67707a07e6425f56f55762abce94dda758f4ac446965a44480d9daa862eb00af
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/whispercpp@sha256:1c4bfeb7db574f47b3c8c341d85a0edcdab86ca534b17cada0e001f460bd7276
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp@sha256:962b2df123932e09716e158b976368d6f26a5b30a700ea9e9e2077a0d5589ebc
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp@sha256:3e744d0d09b63e87de03b9dac94ad9de259083735fc684b384071ab4e5ba59f9
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp@sha256:7774eda8954ffa76667a8fde087d0beb1fc569c752cd18f0a2421bdfda21adc7
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp@sha256:7d5ed09705f66209affed5e4fd82a1bcaceefec083d8403ff692822deea70b4f
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp/jobs@sha256:0e6b356fb1f774cb4f4bbf18d8babea33cededa2d4179379e80b5bb3d9a96422
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp/jobs@sha256:669e97f0918dc74c4407c05d69ee1c424f6f5816f73d7f5e1db933f6752cf598
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp/jobs@sha256:acdc33067c9ae19e0d1467caeabbbd6614847f7cd87cb6e2b81d73f73b0a31b3
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp/jobs@sha256:04065d772e45fef5b5599ca1d95642b8326a828f87c4cca2a45cfb0e5d657c0f
ghcr.io/xangelix/imageyard/arch/dev@sha256:bbbbdee8926676d0ca83d56ed68e85dffec43a47afaba6690a7fe3dd809156ff
ghcr.io/xangelix/imageyard/cachyos/v3/dev@sha256:db4678691781c4a8e5b43e575c39cc17eedbd8b1058c88e933415abfc54d5aa8
ghcr.io/xangelix/imageyard/cachyos/v4/dev@sha256:ef9ea7ee196e42e16fed97477f8cf5a57b1aacfdb3e44da32fdd9e76cd3853a5
ghcr.io/xangelix/imageyard/cachyos/znver4/dev@sha256:d44898c122ad8c5b955dfa6453e5b1152bbfaa3c4c2d86d41a405c217a757623
ghcr.io/xangelix/imageyard/arch/rocm@sha256:24fbbb8f8295009d7ee5748cd4595ecf598e3674593218ae46cfa3eeaf7d51fe
ghcr.io/xangelix/imageyard/arch/dev/rust@sha256:059219f7b48b7c5990f671c90ac194cff0ca83d93be8326addca11e658555057
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust@sha256:2950c3d359c441d142e8f5c95a198f13a6c979826071128d2c72f4783fe0cd78
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust@sha256:1e50d3b14e25cc42a49074956cad03f335b5596b139871877e3203ad80a47d90
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust@sha256:08b729ace76b774bad0680b1c89d5033ad2d820dd7d24a69846e66363cf57e3b
ghcr.io/xangelix/imageyard/arch/dev/rust-common@sha256:dadb431274d66b2c7850d3db10a73cb16a375e1433a8ac1803650b9135ef261a
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common@sha256:91cd47d2ae62a5185a0ba180b409f76450c0008983dce70be7d9df7d9e8e2207
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common@sha256:2dff0b4fbbfd470defcae9b481cb87243781674ae19861af9468cffaf169bda9
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common@sha256:6e93644540d76b4b0857b7b2d9844118ffbd632d277f4a4d381446584927deca
ghcr.io/xangelix/imageyard/arch/dev/rust-common/code-server@sha256:847f6b74ff00895dd0cd4deaec8dd0cf69c988393797d2d677077918278ef523
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common/code-server@sha256:5551be1390b3490e5e4fe0269852653fe1101e901083784873797038683c6640
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common/code-server@sha256:edde04ed8ec961e85f785c517c3357fd319b62c69de9d653b7b9d19ba2477be2
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common/code-server@sha256:d346cdfbbe32ba4a422f6bbac12f45739af23c0c4a068b25ad30db316f1b9cd5
ghcr.io/xangelix/imageyard/windows/base@sha256:0d4721df0fa89de36c42282f1e8e31600c4ed87c651999ffa6eac6a40cad22fd
ghcr.io/xangelix/imageyard/windows/msvc@sha256:399f941d7487c974d7dce91944e3f4715421b61f778601a08a68fbd92ecdcb80
ghcr.io/xangelix/imageyard/windows/msvc/rust@sha256:7e844ba62b6dd65fa354962d748f801315a28ec1416196601b792d561650a882
ghcr.io/xangelix/imageyard/windows/msvc/rust/common@sha256:8871a6f2f89a654d9bbab7ba143606414cf5d94e5b5c8a9d8e78e880c15c5f76
ghcr.io/xangelix/imageyard/macos-rust@sha256:99a87a2bc615ceafb4c4bf942c2cc838fc43b300f8153b82c6eab9f7a810618c
```

</details>
<!-- CATALOG:END -->

## License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
