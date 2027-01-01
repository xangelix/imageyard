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
| [`arch/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fbase) | `latest`, `2027-01-01` | `sha256:9e7422f78d9c` | 162.3 MiB | 2027-01-01 |
| [`cachyos/v3/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fbase) | `latest`, `2027-01-01` | `sha256:7aef69e4ac9d` | 256.7 MiB | 2027-01-01 |
| [`cachyos/v4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fbase) | `latest`, `2027-01-01` | `sha256:e4be4a6917b3` | 255.8 MiB | 2027-01-01 |
| [`cachyos/znver4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fbase) | `latest`, `2027-01-01` | `sha256:0780d46e7737` | 254.0 MiB | 2027-01-01 |

### Linux — Vulkan & Inference

Minimal headless Vulkan runtimes and compile-once inference images (`llama.cpp`, `whisper.cpp`, `transcribe.cpp`, and batch job runner).

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan) | `latest`, `2027-01-01` | `sha256:80213b43e394` | 236.7 MiB | 2027-01-01 |
| [`cachyos/v3/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan) | `latest`, `2027-01-01` | `sha256:52a7762119e5` | 334.2 MiB | 2027-01-01 |
| [`cachyos/v4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan) | `latest`, `2027-01-01` | `sha256:47d7e19c7f4c` | 356.1 MiB | 2027-01-01 |
| [`cachyos/znver4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan) | `latest`, `2027-01-01` | `sha256:2a01009e270a` | 354.1 MiB | 2027-01-01 |
| [`arch/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fllamacpp) | `latest`, `2027-01-01-2836c22`, `2027-01-01`, `2836c22` | `sha256:bef6be671593` | 263.3 MiB | 2027-01-01 |
| [`cachyos/v3/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fllamacpp) | `latest`, `2027-01-01-2836c22`, `2027-01-01`, `2836c22` | `sha256:2951d5026883` | 360.8 MiB | 2027-01-01 |
| [`cachyos/v4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fllamacpp) | `latest`, `2027-01-01-2836c22`, `2027-01-01`, `2836c22` | `sha256:8566766bc5c8` | 382.7 MiB | 2027-01-01 |
| [`cachyos/znver4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fllamacpp) | `latest`, `2027-01-01-2836c22`, `2027-01-01`, `2836c22` | `sha256:ee744949e410` | 380.7 MiB | 2027-01-01 |
| [`arch/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fwhispercpp) | `latest`, `2027-01-01-c331e9c`, `2027-01-01`, `c331e9c` | `sha256:57357d093e2e` | 259.5 MiB | 2027-01-01 |
| [`cachyos/v3/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fwhispercpp) | `latest`, `2027-01-01-c331e9c`, `2027-01-01`, `c331e9c` | `sha256:fb0ff57b4bde` | 357.0 MiB | 2027-01-01 |
| [`cachyos/v4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fwhispercpp) | `latest`, `2027-01-01-c331e9c`, `2027-01-01`, `c331e9c` | `sha256:7a61f98e2779` | 379.0 MiB | 2027-01-01 |
| [`cachyos/znver4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fwhispercpp) | `latest`, `2027-01-01-c331e9c`, `2027-01-01`, `c331e9c` | `sha256:c7ecab9e1376` | 376.9 MiB | 2027-01-01 |
| [`arch/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp) | `latest`, `2027-01-01-fcdf11c`, `2027-01-01`, `fcdf11c` | `sha256:95aefb5a2321` | 260.9 MiB | 2027-01-01 |
| [`cachyos/v3/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp) | `latest`, `2027-01-01-fcdf11c`, `2027-01-01`, `fcdf11c` | `sha256:ebab38aaef8a` | 358.4 MiB | 2027-01-01 |
| [`cachyos/v4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp) | `latest`, `2027-01-01-fcdf11c`, `2027-01-01`, `fcdf11c` | `sha256:ba4ac6b4872e` | 380.4 MiB | 2027-01-01 |
| [`cachyos/znver4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp) | `latest`, `2027-01-01-fcdf11c`, `2027-01-01`, `fcdf11c` | `sha256:fcf3125ffdb9` | 378.3 MiB | 2027-01-01 |
| [`arch/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2027-01-01-34b41b2`, `2027-01-01`, `34b41b2` | `sha256:a5d74f129b9a` | 425.7 MiB | 2027-01-01 |
| [`cachyos/v3/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2027-01-01-34b41b2`, `2027-01-01`, `34b41b2` | `sha256:289c97450422` | 542.7 MiB | 2027-01-01 |
| [`cachyos/v4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2027-01-01-34b41b2`, `2027-01-01`, `34b41b2` | `sha256:8ac685250add` | 719.6 MiB | 2027-01-01 |
| [`cachyos/znver4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2027-01-01-34b41b2`, `2027-01-01`, `34b41b2` | `sha256:76bead5f1d6c` | 714.0 MiB | 2027-01-01 |

### Linux — Dev, ROCm, Rust & IDE

Interactive development environments (`tux` user, `base-devel`, Chaotic-AUR, `paru`), AMD ROCm + PyTorch, Rust toolchains, and `code-server`.

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev) | `latest`, `2027-01-01` | `sha256:043e5f5b32cd` | 360.7 MiB | 2027-01-01 |
| [`cachyos/v3/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev) | `latest`, `2027-01-01` | `sha256:599216f8afac` | 468.6 MiB | 2027-01-01 |
| [`cachyos/v4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev) | `latest`, `2027-01-01` | `sha256:f24dcf3d9e3b` | 658.3 MiB | 2027-01-01 |
| [`cachyos/znver4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev) | `latest`, `2027-01-01` | `sha256:d03979738979` | 654.9 MiB | 2027-01-01 |
| [`arch/rocm`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Frocm) | `latest`, `2027-01-01` | `sha256:fba76c58b3e0` | 12.09 GiB | 2027-01-01 |
| [`arch/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust) | `latest`, `2027-01-01` | `sha256:060e8bb12e06` | 1.28 GiB | 2027-01-01 |
| [`cachyos/v3/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust) | `latest`, `2027-01-01` | `sha256:07b1df51024b` | 1.39 GiB | 2027-01-01 |
| [`cachyos/v4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust) | `latest`, `2027-01-01` | `sha256:fa6a6e2d4a22` | 1.57 GiB | 2027-01-01 |
| [`cachyos/znver4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust) | `latest`, `2027-01-01` | `sha256:c7a0803c8169` | 1.57 GiB | 2027-01-01 |
| [`arch/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common) | `latest`, `2027-01-01` | `sha256:b6dc4dcdd5fa` | 2.15 GiB | 2027-01-01 |
| [`cachyos/v3/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common) | `latest`, `2027-01-01` | `sha256:0245e8df65cc` | 2.27 GiB | 2027-01-01 |
| [`cachyos/v4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common) | `latest`, `2027-01-01` | `sha256:891f51d3690f` | 2.83 GiB | 2027-01-01 |
| [`cachyos/znver4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common) | `latest`, `2027-01-01` | `sha256:9111d07a4fd6` | 2.82 GiB | 2027-01-01 |
| [`arch/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2027-01-01` | `sha256:a7c4b8b217cf` | 2.78 GiB | 2027-01-01 |
| [`cachyos/v3/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2027-01-01` | `sha256:7ff8440132da` | 2.90 GiB | 2027-01-01 |
| [`cachyos/v4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2027-01-01` | `sha256:e67d45395be0` | 3.47 GiB | 2027-01-01 |
| [`cachyos/znver4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2027-01-01` | `sha256:c550ba1de3df` | 3.48 GiB | 2027-01-01 |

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
| [`macos-rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fmacos-rust) | `latest`, `2027-01-01-73a7b7c`, `2027-01-01` | `sha256:de99d7720de6` | 26.92 GiB | 2027-01-01 |

<details>
<summary>Full pinned digests (SHA-256)</summary>

```text
ghcr.io/xangelix/imageyard/arch/base@sha256:9e7422f78d9cd2aed45bc460e51bdcd40aab7215bdfde530f47206c130d9df64
ghcr.io/xangelix/imageyard/cachyos/v3/base@sha256:7aef69e4ac9d35a96b5d4adbaa5e53c11cacff404c2ec83ab613c4d3ea8347a8
ghcr.io/xangelix/imageyard/cachyos/v4/base@sha256:e4be4a6917b381e0923a6e53f67d6d439d99862246cc1cca19c4a5fcfb662ca2
ghcr.io/xangelix/imageyard/cachyos/znver4/base@sha256:0780d46e77371e122e46e79a846e1698f6de0a01c530843e1a512571a7939f9a
ghcr.io/xangelix/imageyard/arch/vulkan@sha256:80213b43e394655224ad413650489872112b9eb97725e6231556b004eee98525
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan@sha256:52a7762119e5faee113ea00025ff3614f46633e50cd75796c5262a0aacf78cb7
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan@sha256:47d7e19c7f4cbc6f556dbacbee48ce5be6dc0d912f64c46cbcb745aa5682d5f2
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan@sha256:2a01009e270ac7ba5e4771a8af53d5f80a6b4d9ba35bcf1177747d350ad2bb58
ghcr.io/xangelix/imageyard/arch/vulkan/llamacpp@sha256:bef6be6715936581b44e81acbeb2d2d0a8ee0a6953779cb46ca9d2bd93bb8a51
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/llamacpp@sha256:2951d5026883e6de061172821feed168fbf0566f5352ccf522e105a4ddccadce
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/llamacpp@sha256:8566766bc5c80c16e94338a3877fb668e7a9fa2116ad00f38805bb84f76b0727
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/llamacpp@sha256:ee744949e4103b4b7d147809908734f56c12e4879cf88d4819d1bae532ecaf6d
ghcr.io/xangelix/imageyard/arch/vulkan/whispercpp@sha256:57357d093e2e556afef3b75ff44d7f89d2ecf2113e9cbc45829835cf336213eb
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/whispercpp@sha256:fb0ff57b4bde1a957312a06078b0d9e80ec43512d3f6425affc73a0e0ff05d59
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/whispercpp@sha256:7a61f98e2779d047a73486a5a4c6d46b49988358c11d1a110214288549fe8984
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/whispercpp@sha256:c7ecab9e1376918e13b49a315e196dc9efc77de828b4766e76331b87920a04d3
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp@sha256:95aefb5a2321897d85a119a21db83cfef578aba066c043c641f696449167a7ca
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp@sha256:ebab38aaef8adf9e1ee923743828c89435157ff0ab38593ff8bd53a6385d3564
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp@sha256:ba4ac6b4872ef5fe9e2c4589b0c13ba51be8a2f34694f71549d7839a7fbb5719
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp@sha256:fcf3125ffdb96d73148e7c6264c6aaa330206e646e08163984d9ff77f0879bab
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp/jobs@sha256:a5d74f129b9a42e5cf1890128490f2a656548c4fbeee25627d83bf53d997cff3
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp/jobs@sha256:289c9745042238ed9545b7f1a4be308a5b1a278ef567a59bc9b05003d6efc470
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp/jobs@sha256:8ac685250addad393e8e90106670e73c38a038bce51153550b800e1e0b9f23b9
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp/jobs@sha256:76bead5f1d6c1561cd58c0c6dfbbec2c833bcaa34f14c41578c5a2ab3b6cde31
ghcr.io/xangelix/imageyard/arch/dev@sha256:043e5f5b32cdf695e98ed5a25b31923c4a4131bd22c5981c0ddfc41741cf01cb
ghcr.io/xangelix/imageyard/cachyos/v3/dev@sha256:599216f8afac028819ba17308158498a67984322c1d08c44f2c6e23e3b836d4e
ghcr.io/xangelix/imageyard/cachyos/v4/dev@sha256:f24dcf3d9e3ba35e27b5dd65aaa17e2834240d459aaa206355f1902d992f3eb6
ghcr.io/xangelix/imageyard/cachyos/znver4/dev@sha256:d03979738979e32df5de1462943cbea6c3608cf91cfeef0cf847372ab39adffb
ghcr.io/xangelix/imageyard/arch/rocm@sha256:fba76c58b3e013e3c87ab4b34d365f0f52cdade005fb9d177aefefd6c3e6680b
ghcr.io/xangelix/imageyard/arch/dev/rust@sha256:060e8bb12e0607c1ee1ebaf75342f11015bde30e1b45e507b629100616fea6d9
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust@sha256:07b1df51024bbd7952fe183502ab9b4f3dfc6cdcd759ed16de800fd6a4e73e17
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust@sha256:fa6a6e2d4a22402cb937bd191536e5da047404c397437e200407cb7762715208
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust@sha256:c7a0803c8169ca012251a8f7331b568ddc93de54f5b32c9163f20d6d317e9648
ghcr.io/xangelix/imageyard/arch/dev/rust-common@sha256:b6dc4dcdd5fa70574c087289b6598b06348bf3879e436b61b5609b8fb8ad7141
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common@sha256:0245e8df65cca0623efdeb9cb360d0f64de20f0036122566dbd8324206121c55
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common@sha256:891f51d3690f90943aca8d97a8449cb5c8089623344c9a11d101e0dd05fe092d
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common@sha256:9111d07a4fd6fdb9d676e9762826a8fbc7d8d5a72ef41578464af690bb78d749
ghcr.io/xangelix/imageyard/arch/dev/rust-common/code-server@sha256:a7c4b8b217cf50a64e49bd0d7e09ee92f3028b47b060a73790ed2acc39c76a92
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common/code-server@sha256:7ff8440132da8fc82f42bd01a1e2de6d0d78aa553711b2d4ce12b01724c773ca
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common/code-server@sha256:e67d45395be00ed51607b206dd313ce9daa04f42503214908436410d70ca1f2e
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common/code-server@sha256:c550ba1de3dfe6bd21ce086dfbf38dc7f59f1b94a9e27ae410d5c47658e48b48
ghcr.io/xangelix/imageyard/windows/base@sha256:b2f3c92608bbc8fa7592974bc9d73b4aa6b958a420a9eb85710a894524812ae6
ghcr.io/xangelix/imageyard/windows/msvc@sha256:be9a96e655a5698781518850a48c486478e71f0c42baf2cfc58109769f4644e7
ghcr.io/xangelix/imageyard/windows/msvc/rust@sha256:83968a2ecc20926bc2503cd784538fd67e72857356be8584695707b9d73b867e
ghcr.io/xangelix/imageyard/windows/msvc/rust/common@sha256:9f9b3bc74869dd2ecd5990977e4c4efc3bafe0800c53eedea89a95e78bb3ed89
ghcr.io/xangelix/imageyard/macos-rust@sha256:de99d7720de6bda9f766924c9e21446d54052cdf453c4388b538eb4a60a4341f
```

</details>
<!-- CATALOG:END -->

## License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
