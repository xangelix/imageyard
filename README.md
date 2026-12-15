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
| [`arch/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fbase) | `latest`, `2026-12-15` | `sha256:614cf07cf99a` | 135.6 MiB | 2026-12-15 |
| [`cachyos/v3/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fbase) | `latest`, `2026-12-15` | `sha256:6440e2f541ef` | 248.2 MiB | 2026-12-15 |
| [`cachyos/v4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fbase) | `latest`, `2026-12-15` | `sha256:678a27c598fa` | 247.4 MiB | 2026-12-15 |
| [`cachyos/znver4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fbase) | `latest`, `2026-12-15` | `sha256:b71a32395cbd` | 241.6 MiB | 2026-12-15 |

### Linux — Vulkan & Inference

Minimal headless Vulkan runtimes and compile-once inference images (`llama.cpp`, `whisper.cpp`, `transcribe.cpp`, and batch job runner).

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan) | `latest`, `2026-12-15` | `sha256:5d462ce4a201` | 217.8 MiB | 2026-12-15 |
| [`cachyos/v3/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan) | `latest`, `2026-12-15` | `sha256:d227b7443365` | 325.5 MiB | 2026-12-15 |
| [`cachyos/v4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan) | `latest`, `2026-12-15` | `sha256:0be19b280725` | 403.4 MiB | 2026-12-15 |
| [`cachyos/znver4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan) | `latest`, `2026-12-15` | `sha256:0ade96c13778` | 403.4 MiB | 2026-12-15 |
| [`arch/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-15-a16e31e`, `2026-12-15`, `a16e31e` | `sha256:8880db473a13` | 243.5 MiB | 2026-12-15 |
| [`cachyos/v3/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-15-a16e31e`, `2026-12-15`, `a16e31e` | `sha256:26808b29632d` | 351.1 MiB | 2026-12-15 |
| [`cachyos/v4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-15-a16e31e`, `2026-12-15`, `a16e31e` | `sha256:f746c323aa7b` | 429.1 MiB | 2026-12-15 |
| [`cachyos/znver4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-15-a16e31e`, `2026-12-15`, `a16e31e` | `sha256:c9fea3a34d56` | 429.0 MiB | 2026-12-15 |
| [`arch/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-15-c331e9c`, `2026-12-15`, `c331e9c` | `sha256:1ea30a70a5ed` | 240.7 MiB | 2026-12-15 |
| [`cachyos/v3/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-15-c331e9c`, `2026-12-15`, `c331e9c` | `sha256:3dbfe5b0aa4b` | 348.3 MiB | 2026-12-15 |
| [`cachyos/v4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-15-c331e9c`, `2026-12-15`, `c331e9c` | `sha256:f1feaae75eba` | 426.2 MiB | 2026-12-15 |
| [`cachyos/znver4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-15-c331e9c`, `2026-12-15`, `c331e9c` | `sha256:bd06ca87113c` | 426.2 MiB | 2026-12-15 |
| [`arch/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-15-fcdf11c`, `2026-12-15`, `fcdf11c` | `sha256:9f63a0eb963f` | 242.1 MiB | 2026-12-15 |
| [`cachyos/v3/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-15-fcdf11c`, `2026-12-15`, `fcdf11c` | `sha256:89c76903f9b8` | 349.7 MiB | 2026-12-15 |
| [`cachyos/v4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-15-fcdf11c`, `2026-12-15`, `fcdf11c` | `sha256:ccb63c74e381` | 427.6 MiB | 2026-12-15 |
| [`cachyos/znver4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-15-fcdf11c`, `2026-12-15`, `fcdf11c` | `sha256:c3f6a4262330` | 427.6 MiB | 2026-12-15 |
| [`arch/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-15-69bd848`, `2026-12-15`, `69bd848` | `sha256:fa8fb9bb9c1e` | 406.6 MiB | 2026-12-15 |
| [`cachyos/v3/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-15-69bd848`, `2026-12-15`, `69bd848` | `sha256:1110197f2128` | 533.6 MiB | 2026-12-15 |
| [`cachyos/v4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-15-69bd848`, `2026-12-15`, `69bd848` | `sha256:117717baaff5` | 757.5 MiB | 2026-12-15 |
| [`cachyos/znver4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-15-69bd848`, `2026-12-15`, `69bd848` | `sha256:875b96341d33` | 760.2 MiB | 2026-12-15 |

### Linux — Dev, ROCm, Rust & IDE

Interactive development environments (`tux` user, `base-devel`, Chaotic-AUR, `paru`), AMD ROCm + PyTorch, Rust toolchains, and `code-server`.

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev) | `latest`, `2026-12-15` | `sha256:5edf3a85e4ec` | 332.1 MiB | 2026-12-15 |
| [`cachyos/v3/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev) | `latest`, `2026-12-15` | `sha256:822719091dfa` | 457.7 MiB | 2026-12-15 |
| [`cachyos/v4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev) | `latest`, `2026-12-15` | `sha256:ef9808b118ad` | 645.9 MiB | 2026-12-15 |
| [`cachyos/znver4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev) | `latest`, `2026-12-15` | `sha256:7813f94d06cc` | 638.6 MiB | 2026-12-15 |
| [`arch/rocm`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Frocm) | `latest`, `2026-12-15` | `sha256:1e4a7f7ac337` | 11.69 GiB | 2026-12-15 |
| [`arch/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust) | `latest`, `2026-12-15` | `sha256:6b09e67d5ab3` | 1.25 GiB | 2026-12-15 |
| [`cachyos/v3/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust) | `latest`, `2026-12-15` | `sha256:29998266e67a` | 1.37 GiB | 2026-12-15 |
| [`cachyos/v4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust) | `latest`, `2026-12-15` | `sha256:89aa2c9a74ad` | 1.56 GiB | 2026-12-15 |
| [`cachyos/znver4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust) | `latest`, `2026-12-15` | `sha256:8d05d4d9b2fb` | 1.55 GiB | 2026-12-15 |
| [`arch/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common) | `latest`, `2026-12-15` | `sha256:3aee34db5081` | 2.13 GiB | 2026-12-15 |
| [`cachyos/v3/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common) | `latest`, `2026-12-15` | `sha256:ebf5ac106f2b` | 2.25 GiB | 2026-12-15 |
| [`cachyos/v4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common) | `latest`, `2026-12-15` | `sha256:785698c7e530` | 2.99 GiB | 2026-12-15 |
| [`cachyos/znver4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common) | `latest`, `2026-12-15` | `sha256:ab6163689f6b` | 2.99 GiB | 2026-12-15 |
| [`arch/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-15` | `sha256:10f1e8d2073b` | 2.74 GiB | 2026-12-15 |
| [`cachyos/v3/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-15` | `sha256:74fe29254d3d` | 2.86 GiB | 2026-12-15 |
| [`cachyos/v4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-15` | `sha256:f1ccd37347e6` | 3.61 GiB | 2026-12-15 |
| [`cachyos/znver4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-15` | `sha256:5630c7644ae1` | 3.59 GiB | 2026-12-15 |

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
ghcr.io/xangelix/imageyard/arch/base@sha256:614cf07cf99a7ad491806d467fc42dbea87b36776af122ba0649ae4ff3b9d8f3
ghcr.io/xangelix/imageyard/cachyos/v3/base@sha256:6440e2f541efefc7e99c4d27b9e4a489008ed7a1ae08f0dab6233b301fcd511d
ghcr.io/xangelix/imageyard/cachyos/v4/base@sha256:678a27c598faab34e07008ca4dbd2e4a8137b5653490ed8d66aa751a2a99af66
ghcr.io/xangelix/imageyard/cachyos/znver4/base@sha256:b71a32395cbd9d6652520c11892aea21b923b98649eb56349f0d67c847fca9c4
ghcr.io/xangelix/imageyard/arch/vulkan@sha256:5d462ce4a2010ecf6f78d5c60a5197a094a9a815bbf89990cc354f5e707ab1af
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan@sha256:d227b7443365e5764ca93a7f6c73bfeae38dc83957c7e78a7c49d6e8283c3d7d
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan@sha256:0be19b28072500f0bed31138691d1a44e89ff6ffc61bcf651b26482ffbdf29e7
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan@sha256:0ade96c13778e18037d25f95f504285d1472c4f1f2b53afb8d772dbc3e60c246
ghcr.io/xangelix/imageyard/arch/vulkan/llamacpp@sha256:8880db473a1389478136ec801e792c80531d48979580e30edd4fcf0786ce8a74
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/llamacpp@sha256:26808b29632dd4e5cd8ffa17540bf5ef431e1f14678889d979f1ce04d209c352
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/llamacpp@sha256:f746c323aa7bad562bd527ff25f136751a4edba9526802472c4b1d4ae1989420
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/llamacpp@sha256:c9fea3a34d5671b37433b80e0dff90b5b510a13db7799006ee907afc853f55d5
ghcr.io/xangelix/imageyard/arch/vulkan/whispercpp@sha256:1ea30a70a5ed99b651440d6755b8c7a7509bc3ada1c0e07c4aa9c57ede34e035
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/whispercpp@sha256:3dbfe5b0aa4b371861181f0965899a6768a4c3d7f2c25527b6c6c64e06c317db
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/whispercpp@sha256:f1feaae75ebab7afe2d24b07f7a443798314b1a1ae8af4c1dbf28dca36d350b8
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/whispercpp@sha256:bd06ca87113c819fd42e957ed9e75718558ee1f4e426e594707da16d6808539e
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp@sha256:9f63a0eb963f87949641b2045950d85442a9715b0add77b4c4b585deb85d3e7b
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp@sha256:89c76903f9b81b321071ff4c9c4aca41a73ef1efc79c78f3d70624ad8d5330d3
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp@sha256:ccb63c74e3816de1104c22aabb043da70ff826449a53dccfd818b4d0b102a5ec
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp@sha256:c3f6a4262330a73a32897a849178b951254140845c4a9478915b8dd68fed3cfb
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp/jobs@sha256:fa8fb9bb9c1e3b66b8e347a13ab2d73b8ffdf0cea62eb90af64af9082734afc6
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp/jobs@sha256:1110197f21282419385825e8a2620e4ce967765070cdf77619fb623ca8c64b90
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp/jobs@sha256:117717baaff5ae9dc95e06b33a37b8a7c1a1e46ad702ecc6a89817f16b5414cd
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp/jobs@sha256:875b96341d33136e060e53b7c14b86cde39dba242c580adace5a73ba03feafce
ghcr.io/xangelix/imageyard/arch/dev@sha256:5edf3a85e4ec35283be80d44eb47214cc41f13ca232d8d6d6ffc131447a8b106
ghcr.io/xangelix/imageyard/cachyos/v3/dev@sha256:822719091dfab275ccb563f2e9671cca50145ec941382db46025055262704c2e
ghcr.io/xangelix/imageyard/cachyos/v4/dev@sha256:ef9808b118adb8a96c25d2baf4aa668aec31a8e8fe566a9905a78ea2ba8de25b
ghcr.io/xangelix/imageyard/cachyos/znver4/dev@sha256:7813f94d06cc04b729bc0b6174f481e28d74bb7ec307010305680650b677859b
ghcr.io/xangelix/imageyard/arch/rocm@sha256:1e4a7f7ac337f7863724e4967b9047d929a69617354f50425f95da487452e13d
ghcr.io/xangelix/imageyard/arch/dev/rust@sha256:6b09e67d5ab3ca8ed9ea1b069a2e1b963c4d1c866a994c8ac5006c7321e8e3ff
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust@sha256:29998266e67a91a2ab43ea94ffecbdda04cbc8ed515464f9b25d41378f6dab61
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust@sha256:89aa2c9a74ad089fce4444cc440ad6876c42ed5ef01b931d99d48317995b4e67
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust@sha256:8d05d4d9b2fb136bc88b8400e9416491bdaf2ea5384e0074c8581fa0aa3f8ad0
ghcr.io/xangelix/imageyard/arch/dev/rust-common@sha256:3aee34db508152a0760a19a6b0f27faa7c3471b0453c2599ae5fba58e23427a1
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common@sha256:ebf5ac106f2bbc7e5ae17d9026d9ed6a970d0d5d7a3f0e8874094886acdb8202
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common@sha256:785698c7e53037e9eda95dd37fd1b8a8dd177813a4a21bcd5b656ad641d3a2ed
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common@sha256:ab6163689f6bf6b81213ec5817c3e05ce30c8f7d316cdba0c080d1f9a922ad07
ghcr.io/xangelix/imageyard/arch/dev/rust-common/code-server@sha256:10f1e8d2073bb39b14f40768b7a5b733346dafd82bba93bfdb58aa9d9c0c63a1
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common/code-server@sha256:74fe29254d3dd36a6698534cd6067b1dfefa7a8bef5604c7c496ac951892b479
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common/code-server@sha256:f1ccd37347e68e6b9f6d0332e6372f7e5eae00daef8babb4fbec076972c1d0bb
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common/code-server@sha256:5630c7644ae1b42fbb8ff180f100d6c6102be65038d6e6126bcdf90427ff43c7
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
