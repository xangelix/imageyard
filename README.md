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
| [`arch/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fbase) | `latest`, `2026-12-24` | `sha256:2fc1f7d63714` | 163.6 MiB | 2026-12-24 |
| [`cachyos/v3/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fbase) | `latest`, `2026-12-24` | `sha256:19262eca2a09` | 276.4 MiB | 2026-12-24 |
| [`cachyos/v4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fbase) | `latest`, `2026-12-24` | `sha256:4b402df3c191` | 275.6 MiB | 2026-12-24 |
| [`cachyos/znver4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fbase) | `latest`, `2026-12-24` | `sha256:e5f5312a700e` | 273.2 MiB | 2026-12-24 |

### Linux — Vulkan & Inference

Minimal headless Vulkan runtimes and compile-once inference images (`llama.cpp`, `whisper.cpp`, `transcribe.cpp`, and batch job runner).

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan) | `latest`, `2026-12-24` | `sha256:b926cf2c86df` | 238.0 MiB | 2026-12-24 |
| [`cachyos/v3/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan) | `latest`, `2026-12-24` | `sha256:0e35eda45fa4` | 353.9 MiB | 2026-12-24 |
| [`cachyos/v4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan) | `latest`, `2026-12-24` | `sha256:1f27e470c54b` | 375.9 MiB | 2026-12-24 |
| [`cachyos/znver4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan) | `latest`, `2026-12-24` | `sha256:f208fd3b02f8` | 371.9 MiB | 2026-12-24 |
| [`arch/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-24-d5805a3`, `2026-12-24`, `d5805a3` | `sha256:50dcc026ab6a` | 264.5 MiB | 2026-12-24 |
| [`cachyos/v3/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-24-d5805a3`, `2026-12-24`, `d5805a3` | `sha256:32926c874e45` | 380.3 MiB | 2026-12-24 |
| [`cachyos/v4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-24-d5805a3`, `2026-12-24`, `d5805a3` | `sha256:34f424300d96` | 402.3 MiB | 2026-12-24 |
| [`cachyos/znver4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-24-d5805a3`, `2026-12-24`, `d5805a3` | `sha256:64717055c4d8` | 398.3 MiB | 2026-12-24 |
| [`arch/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-24-c331e9c`, `2026-12-24`, `c331e9c` | `sha256:eaf15fa41a45` | 260.9 MiB | 2026-12-24 |
| [`cachyos/v3/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-24-c331e9c`, `2026-12-24`, `c331e9c` | `sha256:4a8f8bb62f15` | 376.7 MiB | 2026-12-24 |
| [`cachyos/v4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-24-c331e9c`, `2026-12-24`, `c331e9c` | `sha256:921b7285a47b` | 398.8 MiB | 2026-12-24 |
| [`cachyos/znver4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-24-c331e9c`, `2026-12-24`, `c331e9c` | `sha256:db3a0ed507e9` | 394.7 MiB | 2026-12-24 |
| [`arch/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-24-fcdf11c`, `2026-12-24`, `fcdf11c` | `sha256:8dc70d999849` | 262.3 MiB | 2026-12-24 |
| [`cachyos/v3/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-24-fcdf11c`, `2026-12-24`, `fcdf11c` | `sha256:6665c1cd9218` | 378.1 MiB | 2026-12-24 |
| [`cachyos/v4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-24-fcdf11c`, `2026-12-24`, `fcdf11c` | `sha256:7c24c3696a34` | 400.2 MiB | 2026-12-24 |
| [`cachyos/znver4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-24-fcdf11c`, `2026-12-24`, `fcdf11c` | `sha256:fdc44ee68fbb` | 396.1 MiB | 2026-12-24 |
| [`arch/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-24-34b41b2`, `2026-12-24`, `34b41b2` | `sha256:f1c273106508` | 427.0 MiB | 2026-12-24 |
| [`cachyos/v3/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-24-34b41b2`, `2026-12-24`, `34b41b2` | `sha256:7d632c4da56c` | 562.1 MiB | 2026-12-24 |
| [`cachyos/v4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-24-34b41b2`, `2026-12-24`, `34b41b2` | `sha256:426506733038` | 739.2 MiB | 2026-12-24 |
| [`cachyos/znver4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-24-34b41b2`, `2026-12-24`, `34b41b2` | `sha256:16856d348cd7` | 733.9 MiB | 2026-12-24 |

### Linux — Dev, ROCm, Rust & IDE

Interactive development environments (`tux` user, `base-devel`, Chaotic-AUR, `paru`), AMD ROCm + PyTorch, Rust toolchains, and `code-server`.

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev) | `latest`, `2026-12-24` | `sha256:64da09f7d237` | 360.0 MiB | 2026-12-24 |
| [`cachyos/v3/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev) | `latest`, `2026-12-24` | `sha256:94b43280fe22` | 486.2 MiB | 2026-12-24 |
| [`cachyos/v4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev) | `latest`, `2026-12-24` | `sha256:66bf5d86cc43` | 673.8 MiB | 2026-12-24 |
| [`cachyos/znver4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev) | `latest`, `2026-12-24` | `sha256:bbf3eff685eb` | 670.3 MiB | 2026-12-24 |
| [`arch/rocm`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Frocm) | `latest`, `2026-12-24` | `sha256:397c8cfa190f` | 12.09 GiB | 2026-12-24 |
| [`arch/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust) | `latest`, `2026-12-24` | `sha256:fd322e5f3453` | 1.28 GiB | 2026-12-24 |
| [`cachyos/v3/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust) | `latest`, `2026-12-24` | `sha256:b20d197eb578` | 1.40 GiB | 2026-12-24 |
| [`cachyos/v4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust) | `latest`, `2026-12-24` | `sha256:f6d5a4328193` | 1.59 GiB | 2026-12-24 |
| [`cachyos/znver4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust) | `latest`, `2026-12-24` | `sha256:a0fc5a6d3c51` | 1.58 GiB | 2026-12-24 |
| [`arch/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common) | `latest`, `2026-12-24` | `sha256:6945527d715b` | 2.14 GiB | 2026-12-24 |
| [`cachyos/v3/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common) | `latest`, `2026-12-24` | `sha256:a34243494a23` | 2.28 GiB | 2026-12-24 |
| [`cachyos/v4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common) | `latest`, `2026-12-24` | `sha256:6ffc70ba01e8` | 2.84 GiB | 2026-12-24 |
| [`cachyos/znver4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common) | `latest`, `2026-12-24` | `sha256:3ee366a4155f` | 2.83 GiB | 2026-12-24 |
| [`arch/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-24` | `sha256:af5d35121d77` | 2.77 GiB | 2026-12-24 |
| [`cachyos/v3/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-24` | `sha256:ecb360e11544` | 2.91 GiB | 2026-12-24 |
| [`cachyos/v4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-24` | `sha256:44eaedc47c4e` | 3.48 GiB | 2026-12-24 |
| [`cachyos/znver4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-24` | `sha256:5bbfa1b8e66d` | 3.50 GiB | 2026-12-24 |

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
ghcr.io/xangelix/imageyard/arch/base@sha256:2fc1f7d63714b832a4d5bfbcaa60967808fddeb44f39d2ce03782bc40ecf3da9
ghcr.io/xangelix/imageyard/cachyos/v3/base@sha256:19262eca2a095c9a41c8a04aeb004aef18994689b1f2090ec9d6b8ec94120a0b
ghcr.io/xangelix/imageyard/cachyos/v4/base@sha256:4b402df3c19145684b5ce27ef79e4d8b77d692a550869da2978a92dca0f96447
ghcr.io/xangelix/imageyard/cachyos/znver4/base@sha256:e5f5312a700ea0748f9b6f35255be59364db321e39cee2a0138e10cd95a3ea2e
ghcr.io/xangelix/imageyard/arch/vulkan@sha256:b926cf2c86df4397051f5f08c981c8aa7e894cd78b641f1ca601f55c333e87f5
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan@sha256:0e35eda45fa49ae1988dce53b69d497ba04f290075fe3ff9aa45325211684de2
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan@sha256:1f27e470c54be7911c175a11127870f1380603ab6db6fb632c0378e1e2da9bd1
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan@sha256:f208fd3b02f8756071349db3d191212b0d1e39d7d339d72517fd0ef4ec18a2e3
ghcr.io/xangelix/imageyard/arch/vulkan/llamacpp@sha256:50dcc026ab6a0fe94b9f509c1338f421f6caa2006bea951cf7422b9369f4d27a
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/llamacpp@sha256:32926c874e459ff12a68220714d993264ffa1aac4c65ff46ea149aee4acec7b2
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/llamacpp@sha256:34f424300d9652824f24a6464634f69e4502d0934ba74170f7bac8d98bf3080d
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/llamacpp@sha256:64717055c4d85690dc719d11d8777077507b27caeb9a92105c149a34a75ca879
ghcr.io/xangelix/imageyard/arch/vulkan/whispercpp@sha256:eaf15fa41a45a29ed8fd0972abfbc7f737ab1a3e27d71d43f4a2e0a4ffdd75fe
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/whispercpp@sha256:4a8f8bb62f1527c30344f283c90185d45af769077ae308bb92a898523e552fce
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/whispercpp@sha256:921b7285a47b3d7d8bf9c123917bea385e4363f0911cb1982165ed649a95c5c6
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/whispercpp@sha256:db3a0ed507e9e0f52d7aea03115a6c95814f602a33a14f07f82c02edb80129b8
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp@sha256:8dc70d999849970f6d8586824218e06f99e56020a65252cd82245f2da4b09bb7
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp@sha256:6665c1cd92186ce9f6c9e3ed5af0a588bfeb62a1b9aeeffc92819b5b61a2f119
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp@sha256:7c24c3696a34e789f1bf1739bf070c925d09a5887753d5a1574425255d6ad708
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp@sha256:fdc44ee68fbb2fe9c07420498005b86ff4cb19869f17f90c2e8a28d87b13d166
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp/jobs@sha256:f1c273106508b6708387844710ad43836dda4f761a0cafe74c977227cfb9a09f
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp/jobs@sha256:7d632c4da56cc0c665ad043ce820224307e3cf2a4ce01b1a40f444a4e4d3cd0b
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp/jobs@sha256:4265067330387bf8e9bbdbf6793905674b2895fcaf88462012b0b9d7ce74fd79
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp/jobs@sha256:16856d348cd7c3af49e96672a29d7cf9ad6e7b789cbf089db80bd9f1668b0cae
ghcr.io/xangelix/imageyard/arch/dev@sha256:64da09f7d23770d217ddfc64ffe6cbf2881e2976d73bb49d028ecd209b78c344
ghcr.io/xangelix/imageyard/cachyos/v3/dev@sha256:94b43280fe22c4360cb798817ec5a28c7865134208c5b2b4305762c506b445dc
ghcr.io/xangelix/imageyard/cachyos/v4/dev@sha256:66bf5d86cc4394997eb2647caed7657b2d5d789e1e3c4ed9609db415521fcf79
ghcr.io/xangelix/imageyard/cachyos/znver4/dev@sha256:bbf3eff685ebe966ca56405947f5c9a34cbcda4cd3cdfb37dfc972cb74b4c012
ghcr.io/xangelix/imageyard/arch/rocm@sha256:397c8cfa190f6f39462d1e6ee68a34f96df3551a9b04c07bf8d9519c224894b2
ghcr.io/xangelix/imageyard/arch/dev/rust@sha256:fd322e5f3453375be705e2708ab3b1a1c1ab380a177d677bb5e8324bb928515c
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust@sha256:b20d197eb5785d49bac6e13809331e1f21e0d5094776e2cfd3dbeb663aa18372
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust@sha256:f6d5a4328193b944b6ee9f74f4cf26810b3a34b97dbbd26235ac4d3c26f21cdb
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust@sha256:a0fc5a6d3c516658c3b6e3bd87dcbfa4773e4b9a9e40ce9154972a7d6274a24e
ghcr.io/xangelix/imageyard/arch/dev/rust-common@sha256:6945527d715becd9bcf1d4955b488e1f2b8a7c7743f271887c8a0f3bd40b0f9f
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common@sha256:a34243494a23851f02ac776397838cf4245d44fe1045870ba8d4908e0ce529b0
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common@sha256:6ffc70ba01e87376130699631279cac222922dec5339c47d284c1cc8635266e1
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common@sha256:3ee366a4155fff8d01fed890d3d4ba35f293991765d74fd34810597588676691
ghcr.io/xangelix/imageyard/arch/dev/rust-common/code-server@sha256:af5d35121d77f89ea0e51c03f9167e8d1f2372425e461eda1c4692090e1891bb
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common/code-server@sha256:ecb360e11544e56e68f42f5fbd10c27239e22255d0683e639fd0ce570386e244
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common/code-server@sha256:44eaedc47c4ec85046b12349a89f14aade4d9836198e5aa7e84afb928987f0ab
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common/code-server@sha256:5bbfa1b8e66d484543a60e80e269d2df197a003b2a9d4800831ae7c4fe85fc6f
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
