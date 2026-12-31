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
| [`arch/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fbase) | `latest`, `2026-12-31` | `sha256:137e73aa194f` | 145.1 MiB | 2026-12-31 |
| [`cachyos/v3/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fbase) | `latest`, `2026-12-31` | `sha256:5b5c957e0d59` | 239.3 MiB | 2026-12-31 |
| [`cachyos/v4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fbase) | `latest`, `2026-12-31` | `sha256:3b30525ff55a` | 238.6 MiB | 2026-12-31 |
| [`cachyos/znver4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fbase) | `latest`, `2026-12-31` | `sha256:3c45a2d025ca` | 236.6 MiB | 2026-12-31 |

### Linux — Vulkan & Inference

Minimal headless Vulkan runtimes and compile-once inference images (`llama.cpp`, `whisper.cpp`, `transcribe.cpp`, and batch job runner).

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan) | `latest`, `2026-12-31` | `sha256:8c4988b17127` | 219.5 MiB | 2026-12-31 |
| [`cachyos/v3/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan) | `latest`, `2026-12-31` | `sha256:b48f6f5da165` | 316.9 MiB | 2026-12-31 |
| [`cachyos/v4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan) | `latest`, `2026-12-31` | `sha256:37fc2a522d9b` | 339.0 MiB | 2026-12-31 |
| [`cachyos/znver4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan) | `latest`, `2026-12-31` | `sha256:471b5e12026c` | 336.7 MiB | 2026-12-31 |
| [`arch/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-31-9bee005`, `2026-12-31`, `9bee005` | `sha256:d223d10998e4` | 246.0 MiB | 2026-12-31 |
| [`cachyos/v3/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-31-9bee005`, `2026-12-31`, `9bee005` | `sha256:d847abe40664` | 343.4 MiB | 2026-12-31 |
| [`cachyos/v4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-31-9bee005`, `2026-12-31`, `9bee005` | `sha256:74739aad2316` | 365.5 MiB | 2026-12-31 |
| [`cachyos/znver4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-31-9bee005`, `2026-12-31`, `9bee005` | `sha256:43ce4f917cb0` | 363.3 MiB | 2026-12-31 |
| [`arch/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-31-c331e9c`, `2026-12-31`, `c331e9c` | `sha256:0301394492eb` | 242.3 MiB | 2026-12-31 |
| [`cachyos/v3/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-31-c331e9c`, `2026-12-31`, `c331e9c` | `sha256:493fb329aaff` | 339.7 MiB | 2026-12-31 |
| [`cachyos/v4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-31-c331e9c`, `2026-12-31`, `c331e9c` | `sha256:13ea7fdcae4f` | 361.8 MiB | 2026-12-31 |
| [`cachyos/znver4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-31-c331e9c`, `2026-12-31`, `c331e9c` | `sha256:3742adc70093` | 359.6 MiB | 2026-12-31 |
| [`arch/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-31-fcdf11c`, `2026-12-31`, `fcdf11c` | `sha256:1c1140443889` | 243.7 MiB | 2026-12-31 |
| [`cachyos/v3/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-31-fcdf11c`, `2026-12-31`, `fcdf11c` | `sha256:fded07a3ae4a` | 341.1 MiB | 2026-12-31 |
| [`cachyos/v4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-31-fcdf11c`, `2026-12-31`, `fcdf11c` | `sha256:9d239fff802e` | 363.2 MiB | 2026-12-31 |
| [`cachyos/znver4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-31-fcdf11c`, `2026-12-31`, `fcdf11c` | `sha256:9ed0494be8c3` | 361.0 MiB | 2026-12-31 |
| [`arch/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-31-34b41b2`, `2026-12-31`, `34b41b2` | `sha256:1f1e0801a120` | 408.5 MiB | 2026-12-31 |
| [`cachyos/v3/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-31-34b41b2`, `2026-12-31`, `34b41b2` | `sha256:02c52093a53c` | 525.4 MiB | 2026-12-31 |
| [`cachyos/v4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-31-34b41b2`, `2026-12-31`, `34b41b2` | `sha256:150657abef59` | 702.5 MiB | 2026-12-31 |
| [`cachyos/znver4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-31-34b41b2`, `2026-12-31`, `34b41b2` | `sha256:a9268f5941d0` | 696.8 MiB | 2026-12-31 |

### Linux — Dev, ROCm, Rust & IDE

Interactive development environments (`tux` user, `base-devel`, Chaotic-AUR, `paru`), AMD ROCm + PyTorch, Rust toolchains, and `code-server`.

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev) | `latest`, `2026-12-31` | `sha256:0f85a74d57c0` | 343.5 MiB | 2026-12-31 |
| [`cachyos/v3/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev) | `latest`, `2026-12-31` | `sha256:b80f7774945a` | 451.3 MiB | 2026-12-31 |
| [`cachyos/v4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev) | `latest`, `2026-12-31` | `sha256:5e017c06a98e` | 641.1 MiB | 2026-12-31 |
| [`cachyos/znver4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev) | `latest`, `2026-12-31` | `sha256:7859bdab4a5b` | 637.7 MiB | 2026-12-31 |
| [`arch/rocm`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Frocm) | `latest`, `2026-12-31` | `sha256:f6643de48f8c` | 12.07 GiB | 2026-12-31 |
| [`arch/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust) | `latest`, `2026-12-31` | `sha256:ff1d2573fdec` | 1.26 GiB | 2026-12-31 |
| [`cachyos/v3/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust) | `latest`, `2026-12-31` | `sha256:45a3681595a8` | 1.37 GiB | 2026-12-31 |
| [`cachyos/v4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust) | `latest`, `2026-12-31` | `sha256:803bb6725fbb` | 1.56 GiB | 2026-12-31 |
| [`cachyos/znver4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust) | `latest`, `2026-12-31` | `sha256:b9f2ebf453e0` | 1.55 GiB | 2026-12-31 |
| [`arch/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common) | `latest`, `2026-12-31` | `sha256:bd5934696c2f` | 2.13 GiB | 2026-12-31 |
| [`cachyos/v3/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common) | `latest`, `2026-12-31` | `sha256:91b3e8d96a8e` | 2.25 GiB | 2026-12-31 |
| [`cachyos/v4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common) | `latest`, `2026-12-31` | `sha256:1bfba07a1c19` | 2.81 GiB | 2026-12-31 |
| [`cachyos/znver4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common) | `latest`, `2026-12-31` | `sha256:d4338996bafd` | 2.82 GiB | 2026-12-31 |
| [`arch/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-31` | `sha256:8d21cc71b6c0` | 2.76 GiB | 2026-12-31 |
| [`cachyos/v3/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-31` | `sha256:8b34d2b04c3c` | 2.88 GiB | 2026-12-31 |
| [`cachyos/v4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-31` | `sha256:0d51e225f9f8` | 3.45 GiB | 2026-12-31 |
| [`cachyos/znver4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-31` | `sha256:9bbe8f372fff` | 3.46 GiB | 2026-12-31 |

### Windows — MSVC & Rust (Server Core LTSC 2025)

Layered Windows Server Core LTSC 2025 containers built on `windows-2025`.

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`windows/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fwindows%2Fbase) | `latest`, `2026-12-27-9697a65`, `2026-12-27` | `sha256:b2f3c92608bb` | 2.59 GiB | 2026-12-27 |
| [`windows/msvc`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fwindows%2Fmsvc) | `latest`, `2026-12-27-9697a65`, `2026-12-27` | `sha256:be9a96e655a5` | 8.87 GiB | 2026-12-27 |
| [`windows/msvc/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fwindows%2Fmsvc%2Frust) | `latest`, `2026-12-27-9697a65`, `2026-12-27` | `sha256:83968a2ecc20` | 9.80 GiB | 2026-12-27 |
| [`windows/msvc/rust/common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fwindows%2Fmsvc%2Frust%2Fcommon) | `latest`, `2026-12-27-9697a65`, `2026-12-27` | `sha256:9f9b3bc74869` | 11.16 GiB | 2026-12-27 |

### macOS — Tart VM Images (Apple Silicon)

Offline-provisioned macOS 26 Tart VM images pushed as OCI artifacts (pull with `tart clone`).

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`macos-rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fmacos-rust) | `latest`, `2026-12-12-c6ce190`, `2026-12-12` | `sha256:99a87a2bc615` | 26.91 GiB | 2026-12-12 |

<details>
<summary>Full pinned digests (SHA-256)</summary>

```text
ghcr.io/xangelix/imageyard/arch/base@sha256:137e73aa194fe3071b7a96c6da469ff9dc0e2e8ff447b4247a414bd154538cc8
ghcr.io/xangelix/imageyard/cachyos/v3/base@sha256:5b5c957e0d59b5af7e70ec6b83674fbc4dbced30bd0a90a267708244855c6b87
ghcr.io/xangelix/imageyard/cachyos/v4/base@sha256:3b30525ff55ae903c63d412e2eba9deaa1d8549dd5302979e5e5225502e44bbb
ghcr.io/xangelix/imageyard/cachyos/znver4/base@sha256:3c45a2d025ca8104a5a0415bb0ef1a666d669ef50b54c525b4e20d719bbb8e92
ghcr.io/xangelix/imageyard/arch/vulkan@sha256:8c4988b1712768709a6af1634dac1dc1f57d5bd1d0cbec9c7be8a7c3976d0938
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan@sha256:b48f6f5da165ddc7511070ca33cd140b4cb643dc5202c430d1254da0c4fec5ae
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan@sha256:37fc2a522d9b55e3a4b12d9cb9f89c2a03955b9bb45bfa5a2bab8a7bcd60c10b
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan@sha256:471b5e12026c817db6fb12bc95a0388c9923df75758d8cef1cf94f0adadcb44e
ghcr.io/xangelix/imageyard/arch/vulkan/llamacpp@sha256:d223d10998e49cddd691ecc9277864f7be3e32510f8dfc08adbeaed656984f19
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/llamacpp@sha256:d847abe40664ea4fd03dfce48441fb18dbc437c7cebdabc7a956093373515222
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/llamacpp@sha256:74739aad2316e18229607f4bf2fd206d703e5e4964cbdd1054ee6996f1db27ce
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/llamacpp@sha256:43ce4f917cb012371f12ef9e1b36015df0444eb1b761a097f73f6f2f1c0ab549
ghcr.io/xangelix/imageyard/arch/vulkan/whispercpp@sha256:0301394492ebb9e322ff29802d6f476c0107dded5d34b84254f921e8475afc3d
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/whispercpp@sha256:493fb329aaff2dfdfcf680aea90938883678209303f90246e86e3f3dcb7da4a4
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/whispercpp@sha256:13ea7fdcae4f26cba255b45b4878061858f4d0d82028f139cf284cc90494b294
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/whispercpp@sha256:3742adc70093d8d77aa5f138372db28cc8ca08978d435f69eeb9b26f0ffe194a
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp@sha256:1c114044388975fb3b0644722af8c23939dd77ffdbc844815d33e2b0ce1c268b
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp@sha256:fded07a3ae4a6171c049e4ac14c182aa97987566a37ee6d4e57997e2630afc4d
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp@sha256:9d239fff802edcc71f0b96258706cd0ff0450d3266754dccfc9a28d13702c327
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp@sha256:9ed0494be8c35a6474b209868215dcefc80f22d7715f555efb77bc4431da7e9c
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp/jobs@sha256:1f1e0801a1206e17bcebe8479e0608ffa742fce8e43d8600d5d3f68167188e73
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp/jobs@sha256:02c52093a53cbf815849e1ccbfc95ee0abf257b991b2c9c2f1e003bcd5b93b96
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp/jobs@sha256:150657abef594b76bdf29d55d3ec18e85d2c0a4727c4fdec9e58c483f8545ea7
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp/jobs@sha256:a9268f5941d02563c98f1c29e4616fe757418562083cb00cccacadb052b65e0e
ghcr.io/xangelix/imageyard/arch/dev@sha256:0f85a74d57c03dd72d520e204912b6ecbf23eb496173f020d295f6535c902e41
ghcr.io/xangelix/imageyard/cachyos/v3/dev@sha256:b80f7774945ad699a1bcdeb24912db997ba2c57136f47f5da406993a85748ade
ghcr.io/xangelix/imageyard/cachyos/v4/dev@sha256:5e017c06a98e6ee1aab2889afb7f0f1ad4b413fd01a74f0ef233d9711b4ab2bd
ghcr.io/xangelix/imageyard/cachyos/znver4/dev@sha256:7859bdab4a5bd4f70bec233b0a4a99f374904d40ac9a7c4a0cdb2aef052fe5b3
ghcr.io/xangelix/imageyard/arch/rocm@sha256:f6643de48f8c6d7d622fe5edfd03438525ec52e831d2ae507ecfa5b1ad4dccfd
ghcr.io/xangelix/imageyard/arch/dev/rust@sha256:ff1d2573fdec88ceddcf96b56b6240ac3fc47873cbf636c00cdd90908b069ab6
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust@sha256:45a3681595a8c11ac0b47b9e9944d6cfeb02e7fec359e84e18d2467a5177fee1
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust@sha256:803bb6725fbb8a09d72f61e0e26e236cf66aaef8cbd9c4e5eca0996002a15bb0
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust@sha256:b9f2ebf453e06b20ed8a426c47043f407c68898ecf985dfdb87a8fb7c72c2b26
ghcr.io/xangelix/imageyard/arch/dev/rust-common@sha256:bd5934696c2fe2d3931003010260dbb3f799b841f2520ec81e86203143f976b2
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common@sha256:91b3e8d96a8e2f3fa4365a2d23dac84e71f091c5873a002813db7c3e35bb0209
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common@sha256:1bfba07a1c191351066a2cef3e7cbeae0bcdb03852db0c0c911b694089913708
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common@sha256:d4338996bafd5b4a9d0320c395e38705188cab96ca2dcd3c00c7de228f2ef8f2
ghcr.io/xangelix/imageyard/arch/dev/rust-common/code-server@sha256:8d21cc71b6c02a04b38fe72451112ef012ff2c89005cefb1d99b9af3e1de6689
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common/code-server@sha256:8b34d2b04c3cec11f81f94116bfaa71014f050eea9ddcbc6a76b505b44f55653
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common/code-server@sha256:0d51e225f9f82f4871d7c69926dd169e8adbd63a57ead6b410d07adf2f78bbf9
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common/code-server@sha256:9bbe8f372fffa056d6cce8ba06808f005c4bd2392256ed68a2b95a9eec01e3b6
ghcr.io/xangelix/imageyard/windows/base@sha256:b2f3c92608bbc8fa7592974bc9d73b4aa6b958a420a9eb85710a894524812ae6
ghcr.io/xangelix/imageyard/windows/msvc@sha256:be9a96e655a5698781518850a48c486478e71f0c42baf2cfc58109769f4644e7
ghcr.io/xangelix/imageyard/windows/msvc/rust@sha256:83968a2ecc20926bc2503cd784538fd67e72857356be8584695707b9d73b867e
ghcr.io/xangelix/imageyard/windows/msvc/rust/common@sha256:9f9b3bc74869dd2ecd5990977e4c4efc3bafe0800c53eedea89a95e78bb3ed89
ghcr.io/xangelix/imageyard/macos-rust@sha256:99a87a2bc615ceafb4c4bf942c2cc838fc43b300f8153b82c6eab9f7a810618c
```

</details>
<!-- CATALOG:END -->

## License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
