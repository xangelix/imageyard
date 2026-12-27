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
| [`arch/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fbase) | `latest`, `2026-12-27` | `sha256:60e10226b6e8` | 133.3 MiB | 2026-12-27 |
| [`cachyos/v3/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fbase) | `latest`, `2026-12-27` | `sha256:f1141e08c4f3` | 240.6 MiB | 2026-12-27 |
| [`cachyos/v4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fbase) | `latest`, `2026-12-27` | `sha256:f276369f12a1` | 239.8 MiB | 2026-12-27 |
| [`cachyos/znver4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fbase) | `latest`, `2026-12-27` | `sha256:f6454358bdbc` | 237.8 MiB | 2026-12-27 |

### Linux — Vulkan & Inference

Minimal headless Vulkan runtimes and compile-once inference images (`llama.cpp`, `whisper.cpp`, `transcribe.cpp`, and batch job runner).

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan) | `latest`, `2026-12-27` | `sha256:8a250bdd0100` | 207.7 MiB | 2026-12-27 |
| [`cachyos/v3/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan) | `latest`, `2026-12-27` | `sha256:a904fc00f2bb` | 318.1 MiB | 2026-12-27 |
| [`cachyos/v4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan) | `latest`, `2026-12-27` | `sha256:f0663cc51843` | 340.2 MiB | 2026-12-27 |
| [`cachyos/znver4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan) | `latest`, `2026-12-27` | `sha256:99799097e850` | 337.9 MiB | 2026-12-27 |
| [`arch/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-27-a730967`, `2026-12-27`, `a730967` | `sha256:dacc40a85eb2` | 234.1 MiB | 2026-12-27 |
| [`cachyos/v3/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-27-a730967`, `2026-12-27`, `a730967` | `sha256:d09147473bda` | 344.6 MiB | 2026-12-27 |
| [`cachyos/v4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-27-a730967`, `2026-12-27`, `a730967` | `sha256:da1cf6a642db` | 366.6 MiB | 2026-12-27 |
| [`cachyos/znver4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-27-a730967`, `2026-12-27`, `a730967` | `sha256:4ecce6259d2c` | 364.3 MiB | 2026-12-27 |
| [`arch/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-27-c331e9c`, `2026-12-27`, `c331e9c` | `sha256:2475e67171ee` | 230.5 MiB | 2026-12-27 |
| [`cachyos/v3/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-27-c331e9c`, `2026-12-27`, `c331e9c` | `sha256:d694c6a2550a` | 341.0 MiB | 2026-12-27 |
| [`cachyos/v4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-27-c331e9c`, `2026-12-27`, `c331e9c` | `sha256:cb804fa0d4f5` | 363.0 MiB | 2026-12-27 |
| [`cachyos/znver4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-27-c331e9c`, `2026-12-27`, `c331e9c` | `sha256:49a91b6ad438` | 360.7 MiB | 2026-12-27 |
| [`arch/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-27-fcdf11c`, `2026-12-27`, `fcdf11c` | `sha256:ce8f108cb90a` | 231.9 MiB | 2026-12-27 |
| [`cachyos/v3/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-27-fcdf11c`, `2026-12-27`, `fcdf11c` | `sha256:3e913fa01820` | 342.4 MiB | 2026-12-27 |
| [`cachyos/v4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-27-fcdf11c`, `2026-12-27`, `fcdf11c` | `sha256:c895bb214a2e` | 364.4 MiB | 2026-12-27 |
| [`cachyos/znver4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-27-fcdf11c`, `2026-12-27`, `fcdf11c` | `sha256:350c1e6f2de4` | 362.1 MiB | 2026-12-27 |
| [`arch/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-27-34b41b2`, `2026-12-27`, `34b41b2` | `sha256:73cb33d075b8` | 396.8 MiB | 2026-12-27 |
| [`cachyos/v3/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-27-34b41b2`, `2026-12-27`, `34b41b2` | `sha256:07f6e5bd8cfc` | 526.6 MiB | 2026-12-27 |
| [`cachyos/v4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-27-34b41b2`, `2026-12-27`, `34b41b2` | `sha256:e82f98612a40` | 702.2 MiB | 2026-12-27 |
| [`cachyos/znver4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-27-34b41b2`, `2026-12-27`, `34b41b2` | `sha256:943482a6aa8a` | 699.1 MiB | 2026-12-27 |

### Linux — Dev, ROCm, Rust & IDE

Interactive development environments (`tux` user, `base-devel`, Chaotic-AUR, `paru`), AMD ROCm + PyTorch, Rust toolchains, and `code-server`.

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev) | `latest`, `2026-12-27` | `sha256:a0e91dd0f80a` | 331.7 MiB | 2026-12-27 |
| [`cachyos/v3/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev) | `latest`, `2026-12-27` | `sha256:6ff378f45349` | 452.5 MiB | 2026-12-27 |
| [`cachyos/v4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev) | `latest`, `2026-12-27` | `sha256:1f222efa1c35` | 642.4 MiB | 2026-12-27 |
| [`cachyos/znver4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev) | `latest`, `2026-12-27` | `sha256:a94180db5840` | 639.0 MiB | 2026-12-27 |
| [`arch/rocm`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Frocm) | `latest`, `2026-12-27` | `sha256:b712dc00d475` | 12.06 GiB | 2026-12-27 |
| [`arch/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust) | `latest`, `2026-12-27` | `sha256:2ff9e15e86e6` | 1.25 GiB | 2026-12-27 |
| [`cachyos/v3/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust) | `latest`, `2026-12-27` | `sha256:c7d52f40ee01` | 1.37 GiB | 2026-12-27 |
| [`cachyos/v4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust) | `latest`, `2026-12-27` | `sha256:29c87261dea0` | 1.56 GiB | 2026-12-27 |
| [`cachyos/znver4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust) | `latest`, `2026-12-27` | `sha256:e74d692ae292` | 1.55 GiB | 2026-12-27 |
| [`arch/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common) | `latest`, `2026-12-27` | `sha256:e428f07e606f` | 2.12 GiB | 2026-12-27 |
| [`cachyos/v3/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common) | `latest`, `2026-12-27` | `sha256:98e98fd1c57f` | 2.25 GiB | 2026-12-27 |
| [`cachyos/v4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common) | `latest`, `2026-12-27` | `sha256:b98f238f3376` | 2.79 GiB | 2026-12-27 |
| [`cachyos/znver4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common) | `latest`, `2026-12-27` | `sha256:f18c593548fa` | 2.80 GiB | 2026-12-27 |
| [`arch/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-27` | `sha256:dfc115ec63e4` | 2.75 GiB | 2026-12-27 |
| [`cachyos/v3/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-27` | `sha256:aec7b474b73e` | 2.88 GiB | 2026-12-27 |
| [`cachyos/v4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-27` | `sha256:3a250639c283` | 3.45 GiB | 2026-12-27 |
| [`cachyos/znver4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-27` | `sha256:cf1988567416` | 3.46 GiB | 2026-12-27 |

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
ghcr.io/xangelix/imageyard/arch/base@sha256:60e10226b6e8b726f0869e0f3c0472114692ac73505c6dc2dd982e0b1ac9067c
ghcr.io/xangelix/imageyard/cachyos/v3/base@sha256:f1141e08c4f37136d7f5ca67f6a47d42d88f218b4ea531cf6bb0c497d5c0a0ef
ghcr.io/xangelix/imageyard/cachyos/v4/base@sha256:f276369f12a1be282c69605143c9518708de658a3a572b988d0a37356c237024
ghcr.io/xangelix/imageyard/cachyos/znver4/base@sha256:f6454358bdbc8488630a25867c25f7d1fc5add14749eb0f1a702ed9e10313ead
ghcr.io/xangelix/imageyard/arch/vulkan@sha256:8a250bdd0100e6510be49f7bd88c02e6a11875fa90364ad38df60407d879f10d
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan@sha256:a904fc00f2bb0688e69326be33a72d0b9795e0f416133ba3d8c848639ae47f21
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan@sha256:f0663cc518432a47591760a1995ce3525c994cf260ee18b6c65600942b5f56c3
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan@sha256:99799097e850dfca84a3ab62eca9b85c0dea6c9c53b7de6432c31caad4370442
ghcr.io/xangelix/imageyard/arch/vulkan/llamacpp@sha256:dacc40a85eb2a4bba1584e1f95c4cfded8f9d5d537ed2076846be6050e1c085e
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/llamacpp@sha256:d09147473bda44d4637acee3c2eeff3857a13248e7cb0128cc3f132ddc0ff80d
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/llamacpp@sha256:da1cf6a642db850acfdb0954fcea44a4986ecc61161017623e7f742a1ddb82cd
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/llamacpp@sha256:4ecce6259d2c2e34204f8a4d84c778d7bda043837816fc5df38c5ecca3be3044
ghcr.io/xangelix/imageyard/arch/vulkan/whispercpp@sha256:2475e67171ee75b4bf4a4c43860d10f5554c487db97e0b24da1e9a5e279db373
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/whispercpp@sha256:d694c6a2550af7df4d6df0601878a541d908f3e9992c8ef5661c4fadd8303289
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/whispercpp@sha256:cb804fa0d4f5bf001ecccc3779dfd58772cdc7d884e965187e7087b80ca5a55f
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/whispercpp@sha256:49a91b6ad438c87a04a2e833565818dea96fbe4fd5e181267942da48eae3c119
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp@sha256:ce8f108cb90a114e0a0b80a2aa04ab3797bdf213327914e15e032c7fadfb0942
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp@sha256:3e913fa01820d0af260208604c78d6c029e28422596710bcd5a8078eac3d7a08
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp@sha256:c895bb214a2e7f913acd55fb0d0a8b42c04b04852a98a97b0d5acc5edf4e3cce
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp@sha256:350c1e6f2de40718ebde8e72f2dac002f0db47e41e2d6e5ec696dff719522ec1
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp/jobs@sha256:73cb33d075b8fa125b0f8f7d040a77eab772311a2d6bcfb13c096b538330c964
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp/jobs@sha256:07f6e5bd8cfc939ce10e358984da84ce76f95e83ecb0b92fecb3033a45e57bc3
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp/jobs@sha256:e82f98612a40611a9f4a27f8b2867491882a7a5e6c8aa985ed5a2b36dc3979be
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp/jobs@sha256:943482a6aa8a667fc1de038fa3da1adf511bcd4353bc2e52541172af3fe60ce4
ghcr.io/xangelix/imageyard/arch/dev@sha256:a0e91dd0f80a29e1bf5e99be8e0367ec968e771da744273b1ec0d81ba2dfd98d
ghcr.io/xangelix/imageyard/cachyos/v3/dev@sha256:6ff378f453493b61cefe73a11b028c38ebedf3be6e527eb1ee2631b23cb37712
ghcr.io/xangelix/imageyard/cachyos/v4/dev@sha256:1f222efa1c353256850cdd8f0b16b740fbca96649a2315a141e63084dd15ab92
ghcr.io/xangelix/imageyard/cachyos/znver4/dev@sha256:a94180db58403a6e37a233fac9f4ceabee7f2bd5f9f47f2ffabeb46a9c75fc1e
ghcr.io/xangelix/imageyard/arch/rocm@sha256:b712dc00d4753abdff91b02ac6d30bbfb48ef91cfc853839f14616357af2b19a
ghcr.io/xangelix/imageyard/arch/dev/rust@sha256:2ff9e15e86e64dfc90c0489a7bac60b2ebe7686ca8b249de13ed74a87693ddf0
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust@sha256:c7d52f40ee017d6f67cb82325e32b7d68b6692b4908b29b9c5916588d63ccf4a
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust@sha256:29c87261dea05e8fc97b789c258307db0416a675000bb76c59f0df49b79bc565
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust@sha256:e74d692ae29239f823765fef54202aa0af7c61dc2cacf0120063b5945a2cfb49
ghcr.io/xangelix/imageyard/arch/dev/rust-common@sha256:e428f07e606f09a99d77fc96e4c7c86e9ba679a8ce9705b630cb90a38c16213d
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common@sha256:98e98fd1c57fd275d6d5f612ec46a39a96069fe712bc6bc01fe41f1e37e845e1
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common@sha256:b98f238f33769a667fe26a5eb7428cabb6793f9331291277661a9fff6d02cd81
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common@sha256:f18c593548fa374f6edd9b7b6afc0db094d9bbca9119db3ca03a411ae2d4a453
ghcr.io/xangelix/imageyard/arch/dev/rust-common/code-server@sha256:dfc115ec63e4204a2b77c7af2071111d6566119038017843eda9049413eccd53
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common/code-server@sha256:aec7b474b73eeee49c16ec3d80823d2616d5376fe7d7269101ebe28c2ceaa428
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common/code-server@sha256:3a250639c283db2b8da45eef7975eb0802a523577984997c396ecaadf1cea619
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common/code-server@sha256:cf1988567416a1fa7781618838dd9ff4ba2fb51a31beb056e99da9df41e87889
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
