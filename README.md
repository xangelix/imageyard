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
| [`arch/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fbase) | `latest`, `2026-12-14` | `sha256:7f6da40f04c2` | 135.6 MiB | 2026-12-14 |
| [`cachyos/v3/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fbase) | `latest`, `2026-12-14` | `sha256:308503322b25` | 248.2 MiB | 2026-12-14 |
| [`cachyos/v4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fbase) | `latest`, `2026-12-14` | `sha256:ea494cafc0ab` | 246.2 MiB | 2026-12-14 |
| [`cachyos/znver4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fbase) | `latest`, `2026-12-14` | `sha256:bafd2b416599` | 243.4 MiB | 2026-12-14 |

### Linux — Vulkan & Inference

Minimal headless Vulkan runtimes and compile-once inference images (`llama.cpp`, `whisper.cpp`, `transcribe.cpp`, and batch job runner).

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan) | `latest`, `2026-12-14` | `sha256:33e0ef18980a` | 217.8 MiB | 2026-12-14 |
| [`cachyos/v3/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan) | `latest`, `2026-12-14` | `sha256:d7b9eb84a8d9` | 325.5 MiB | 2026-12-14 |
| [`cachyos/v4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan) | `latest`, `2026-12-14` | `sha256:af44ddf2ddb1` | 402.3 MiB | 2026-12-14 |
| [`cachyos/znver4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan) | `latest`, `2026-12-14` | `sha256:705e10f39ba3` | 403.4 MiB | 2026-12-14 |
| [`arch/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-14-d9494f9`, `2026-12-14`, `d9494f9` | `sha256:93ce44ec6aad` | 243.4 MiB | 2026-12-14 |
| [`cachyos/v3/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-14-d9494f9`, `2026-12-14`, `d9494f9` | `sha256:80dde9ae92a9` | 351.1 MiB | 2026-12-14 |
| [`cachyos/v4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-14-d9494f9`, `2026-12-14`, `d9494f9` | `sha256:c501e06f24e5` | 427.9 MiB | 2026-12-14 |
| [`cachyos/znver4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-14-d9494f9`, `2026-12-14`, `d9494f9` | `sha256:7a3a5209f03e` | 429.0 MiB | 2026-12-14 |
| [`arch/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-14-c331e9c`, `2026-12-14`, `c331e9c` | `sha256:c5f6df831b61` | 240.7 MiB | 2026-12-14 |
| [`cachyos/v3/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-14-c331e9c`, `2026-12-14`, `c331e9c` | `sha256:d98900292d12` | 348.3 MiB | 2026-12-14 |
| [`cachyos/v4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-14-c331e9c`, `2026-12-14`, `c331e9c` | `sha256:10bfa36eff16` | 425.2 MiB | 2026-12-14 |
| [`cachyos/znver4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-14-c331e9c`, `2026-12-14`, `c331e9c` | `sha256:6c02a15d50f1` | 426.2 MiB | 2026-12-14 |
| [`arch/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-14-fcdf11c`, `2026-12-14`, `fcdf11c` | `sha256:637a610e1732` | 242.1 MiB | 2026-12-14 |
| [`cachyos/v3/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-14-fcdf11c`, `2026-12-14`, `fcdf11c` | `sha256:30cccc9f83f3` | 349.7 MiB | 2026-12-14 |
| [`cachyos/v4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-14-fcdf11c`, `2026-12-14`, `fcdf11c` | `sha256:12568d48c66b` | 426.6 MiB | 2026-12-14 |
| [`cachyos/znver4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-14-fcdf11c`, `2026-12-14`, `fcdf11c` | `sha256:8531009e05f3` | 427.6 MiB | 2026-12-14 |
| [`arch/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-14-dd94c43`, `2026-12-14`, `dd94c43` | `sha256:909eb5916206` | 406.6 MiB | 2026-12-14 |
| [`cachyos/v3/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-14-dd94c43`, `2026-12-14`, `dd94c43` | `sha256:dc8ae8283598` | 533.5 MiB | 2026-12-14 |
| [`cachyos/v4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-14-dd94c43`, `2026-12-14`, `dd94c43` | `sha256:b2f6a14cba05` | 757.4 MiB | 2026-12-14 |
| [`cachyos/znver4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-14-dd94c43`, `2026-12-14`, `dd94c43` | `sha256:c5a26b80fe9b` | 757.7 MiB | 2026-12-14 |

### Linux — Dev, ROCm, Rust & IDE

Interactive development environments (`tux` user, `base-devel`, Chaotic-AUR, `paru`), AMD ROCm + PyTorch, Rust toolchains, and `code-server`.

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev) | `latest`, `2026-12-14` | `sha256:85d5d56e0d84` | 332.1 MiB | 2026-12-14 |
| [`cachyos/v3/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev) | `latest`, `2026-12-14` | `sha256:0d54e588eec4` | 457.7 MiB | 2026-12-14 |
| [`cachyos/v4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev) | `latest`, `2026-12-14` | `sha256:0b8eae429502` | 644.7 MiB | 2026-12-14 |
| [`cachyos/znver4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev) | `latest`, `2026-12-14` | `sha256:4ffc779fd505` | 640.4 MiB | 2026-12-14 |
| [`arch/rocm`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Frocm) | `latest`, `2026-12-14` | `sha256:0c82fd7d737e` | 11.69 GiB | 2026-12-14 |
| [`arch/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust) | `latest`, `2026-12-14` | `sha256:794694d2444b` | 1.25 GiB | 2026-12-14 |
| [`cachyos/v3/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust) | `latest`, `2026-12-14` | `sha256:75d13f921b58` | 1.37 GiB | 2026-12-14 |
| [`cachyos/v4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust) | `latest`, `2026-12-14` | `sha256:059545664c9f` | 1.56 GiB | 2026-12-14 |
| [`cachyos/znver4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust) | `latest`, `2026-12-14` | `sha256:ec3c039d1ae8` | 1.55 GiB | 2026-12-14 |
| [`arch/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common) | `latest`, `2026-12-14` | `sha256:9ffa753ba8da` | 2.13 GiB | 2026-12-14 |
| [`cachyos/v3/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common) | `latest`, `2026-12-14` | `sha256:23cc230aeb1e` | 2.25 GiB | 2026-12-14 |
| [`cachyos/v4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common) | `latest`, `2026-12-14` | `sha256:fa4bdf582af1` | 2.99 GiB | 2026-12-14 |
| [`cachyos/znver4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common) | `latest`, `2026-12-14` | `sha256:0876e5839e14` | 2.99 GiB | 2026-12-14 |
| [`arch/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-14` | `sha256:458f392450fd` | 2.74 GiB | 2026-12-14 |
| [`cachyos/v3/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-14` | `sha256:8936f53b5eeb` | 2.86 GiB | 2026-12-14 |
| [`cachyos/v4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-14` | `sha256:2c47f817bb8d` | 3.58 GiB | 2026-12-14 |
| [`cachyos/znver4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-14` | `sha256:18f22b658bb9` | 3.58 GiB | 2026-12-14 |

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
ghcr.io/xangelix/imageyard/arch/base@sha256:7f6da40f04c2476cec80fbb8488abfc28ec2d4e972f3328c9c3dd9fd082db6b8
ghcr.io/xangelix/imageyard/cachyos/v3/base@sha256:308503322b254b76920d7ef55b36c3bafed4c77c847b762dff93b5921fc19968
ghcr.io/xangelix/imageyard/cachyos/v4/base@sha256:ea494cafc0ab0e9435ffba597ff6cb996505095ef55d3f62ede955f95c91095a
ghcr.io/xangelix/imageyard/cachyos/znver4/base@sha256:bafd2b4165992e0a6ecc34d68fec16c8d53f91e285f64ffc76c22e3781791462
ghcr.io/xangelix/imageyard/arch/vulkan@sha256:33e0ef18980a576407d69aa4e110943cfc44298bf5fd7223bd789f31385edbdf
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan@sha256:d7b9eb84a8d99b80eb52a3ab653a62349f12a72ad50cbfa08760e7827416e1d4
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan@sha256:af44ddf2ddb1742fe79e78a7a437595a68ab6c5cc58ddc997071436aad4f9255
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan@sha256:705e10f39ba355d272462cc8680c4bff61bb2883ca02af7f3e97aa036094fcf2
ghcr.io/xangelix/imageyard/arch/vulkan/llamacpp@sha256:93ce44ec6aad98bced2c1a1ee8c15d8139d1e082439c17a95eb98d658058d2b4
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/llamacpp@sha256:80dde9ae92a9d2b1581dba43c2b1fc9654f17cca5433589a5ac6cee5213ec6ce
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/llamacpp@sha256:c501e06f24e5b1c3df4174c1ff23354e4c0f056eb28189d962a20f43f1c2dce8
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/llamacpp@sha256:7a3a5209f03e5190800b9e97b6cafd45cbb8c025271a997d7334dd4912c9d289
ghcr.io/xangelix/imageyard/arch/vulkan/whispercpp@sha256:c5f6df831b611616bac4c56317462f5e73c0a7256418df756c7c30b380e4681a
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/whispercpp@sha256:d98900292d129d1926acd16739f01215fcd9d67cc1b5dc23c2f5dfb3b5148cc5
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/whispercpp@sha256:10bfa36eff163e00b3ab508d44665638377f5885f1fcd2a528acd6ad8aa173b2
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/whispercpp@sha256:6c02a15d50f165bb700c0f76c486b135d308f7105c5a8985b0cc898fa09d85a1
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp@sha256:637a610e1732abffcc76397fbe7225839b7d039ac21f249882c48cf2d212c02e
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp@sha256:30cccc9f83f39dd30aa1bcaa13ec51d0dd48dc24509e7d5467a2d48926b84b4c
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp@sha256:12568d48c66bfda58d6a33640f3a8cf02461735991ad880110feb219ea974a99
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp@sha256:8531009e05f398334098a5220c52f9145f379227a0f5fc41ac3e2233098cb58d
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp/jobs@sha256:909eb59162068a7622e5bca17142937346c884feec49a5181c93f2b0cefaa9b2
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp/jobs@sha256:dc8ae82835989d692326628b18c91f5957ceea07d6273919c8edf4d0e8a0d404
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp/jobs@sha256:b2f6a14cba0501d0c1d5dace7cd696e0e5f83ca16910c52a748a8897c553c627
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp/jobs@sha256:c5a26b80fe9b099d984ea693b2a2ba6f18511cc586c3603851171403bf915041
ghcr.io/xangelix/imageyard/arch/dev@sha256:85d5d56e0d84c07063651e1162b1f82b157208db7c1f2cdaa865c1138d354fae
ghcr.io/xangelix/imageyard/cachyos/v3/dev@sha256:0d54e588eec4f737b99456b788acad46f746638ea8dcefb883417ae381b00acd
ghcr.io/xangelix/imageyard/cachyos/v4/dev@sha256:0b8eae4295023f6001163629ae91a03b94b67a44b16fc29539a1ff46f04cd86a
ghcr.io/xangelix/imageyard/cachyos/znver4/dev@sha256:4ffc779fd505ecac44a7119ba9662a4e93efc876e22fe373e45dbf043071af30
ghcr.io/xangelix/imageyard/arch/rocm@sha256:0c82fd7d737e52f4afa3b039f02448433297a4909f65bde6124a1c729c25df68
ghcr.io/xangelix/imageyard/arch/dev/rust@sha256:794694d2444b7c905f997eb2bb0eb80aecf326ad594965eb994e7d2b30e3f195
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust@sha256:75d13f921b584b523ef55082b38acc2442b9bb83ad3c62ca38eb9cf1aeaffd48
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust@sha256:059545664c9f89f14dc44abc84daf5f6bcacb3d1e578e77025827d678332b5b3
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust@sha256:ec3c039d1ae8d09796dd3d622a86433bc94d9a43242ef4c82fc9b77083ee7bbb
ghcr.io/xangelix/imageyard/arch/dev/rust-common@sha256:9ffa753ba8daef53c5f6e62820bde3c1914abdd81cf4dd61e019dfee3de763d8
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common@sha256:23cc230aeb1e21fa5f3f5fbed1707dedf24b82dfb1c06f5b2253bc9c77ee8768
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common@sha256:fa4bdf582af149048e987644934a84b6e5bf55e464a983241d71f507af81f417
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common@sha256:0876e5839e147fb31d10942c1d76f66d9f1cc2a096f45e88600441bd4563ff96
ghcr.io/xangelix/imageyard/arch/dev/rust-common/code-server@sha256:458f392450fdd90d60b2f1f967e31d5ca229279c22a669243997f2a094dff926
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common/code-server@sha256:8936f53b5eeb5c554ee8951ab0a99b27c7b4caf4a6a3936a91ed84ccb52035c6
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common/code-server@sha256:2c47f817bb8d673529b56f5837e38915a774370880e178f7b4e937ed0c5d6255
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common/code-server@sha256:18f22b658bb9206c64b30bcc9dbbd3937086282f5dabc364d024f54d6f4e6e20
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
