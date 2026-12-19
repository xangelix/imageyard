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
| [`arch/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fbase) | `latest`, `2026-12-19` | `sha256:fcc6484202c2` | 138.8 MiB | 2026-12-19 |
| [`cachyos/v3/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fbase) | `latest`, `2026-12-19` | `sha256:fcec2a34aa6a` | 251.4 MiB | 2026-12-19 |
| [`cachyos/v4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fbase) | `latest`, `2026-12-19` | `sha256:fad33ff9f6cb` | 249.7 MiB | 2026-12-19 |
| [`cachyos/znver4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fbase) | `latest`, `2026-12-19` | `sha256:81a3fb381c99` | 248.3 MiB | 2026-12-19 |

### Linux — Vulkan & Inference

Minimal headless Vulkan runtimes and compile-once inference images (`llama.cpp`, `whisper.cpp`, `transcribe.cpp`, and batch job runner).

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan) | `latest`, `2026-12-19` | `sha256:9301d8b99dbe` | 213.2 MiB | 2026-12-19 |
| [`cachyos/v3/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan) | `latest`, `2026-12-19` | `sha256:778aeef1625f` | 328.7 MiB | 2026-12-19 |
| [`cachyos/v4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan) | `latest`, `2026-12-19` | `sha256:f7051ff987c3` | 347.9 MiB | 2026-12-19 |
| [`cachyos/znver4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan) | `latest`, `2026-12-19` | `sha256:7e8871f832c7` | 348.6 MiB | 2026-12-19 |
| [`arch/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-19-76559a2`, `2026-12-19`, `76559a2` | `sha256:2ed6739801ee` | 239.5 MiB | 2026-12-19 |
| [`cachyos/v3/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-19-76559a2`, `2026-12-19`, `76559a2` | `sha256:fa62578f64d6` | 355.0 MiB | 2026-12-19 |
| [`cachyos/v4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-19-76559a2`, `2026-12-19`, `76559a2` | `sha256:efdde1802af5` | 374.1 MiB | 2026-12-19 |
| [`cachyos/znver4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-19-76559a2`, `2026-12-19`, `76559a2` | `sha256:6661c8fbfc5b` | 374.9 MiB | 2026-12-19 |
| [`arch/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-19-c331e9c`, `2026-12-19`, `c331e9c` | `sha256:4e87c144664e` | 236.0 MiB | 2026-12-19 |
| [`cachyos/v3/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-19-c331e9c`, `2026-12-19`, `c331e9c` | `sha256:7aec2051c609` | 351.5 MiB | 2026-12-19 |
| [`cachyos/v4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-19-c331e9c`, `2026-12-19`, `c331e9c` | `sha256:04403ca4ad92` | 370.7 MiB | 2026-12-19 |
| [`cachyos/znver4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-19-c331e9c`, `2026-12-19`, `c331e9c` | `sha256:8479f40562fb` | 371.4 MiB | 2026-12-19 |
| [`arch/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-19-fcdf11c`, `2026-12-19`, `fcdf11c` | `sha256:e09f0c913ce8` | 237.4 MiB | 2026-12-19 |
| [`cachyos/v3/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-19-fcdf11c`, `2026-12-19`, `fcdf11c` | `sha256:6bd9ea78bf35` | 352.9 MiB | 2026-12-19 |
| [`cachyos/v4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-19-fcdf11c`, `2026-12-19`, `fcdf11c` | `sha256:f735ebbde863` | 372.1 MiB | 2026-12-19 |
| [`cachyos/znver4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-19-fcdf11c`, `2026-12-19`, `fcdf11c` | `sha256:bc313a8c7a34` | 372.8 MiB | 2026-12-19 |
| [`arch/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-19-34b41b2`, `2026-12-19`, `34b41b2` | `sha256:68ae353748a4` | 402.2 MiB | 2026-12-19 |
| [`cachyos/v3/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-19-34b41b2`, `2026-12-19`, `34b41b2` | `sha256:3fa2f2088cd3` | 537.2 MiB | 2026-12-19 |
| [`cachyos/v4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-18-35690db`, `2026-12-18`, `35690db` | `sha256:18ed16737460` | 699.1 MiB | 2026-12-18 |
| [`cachyos/znver4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-18-35690db`, `2026-12-18`, `35690db` | `sha256:47a8b492f392` | 702.7 MiB | 2026-12-18 |

### Linux — Dev, ROCm, Rust & IDE

Interactive development environments (`tux` user, `base-devel`, Chaotic-AUR, `paru`), AMD ROCm + PyTorch, Rust toolchains, and `code-server`.

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev) | `latest`, `2026-12-19` | `sha256:7386dad02edd` | 335.2 MiB | 2026-12-19 |
| [`cachyos/v3/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev) | `latest`, `2026-12-19` | `sha256:a44b7bcbd604` | 459.5 MiB | 2026-12-19 |
| [`cachyos/v4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev) | `latest`, `2026-12-19` | `sha256:50aba70a41f4` | 637.0 MiB | 2026-12-19 |
| [`cachyos/znver4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev) | `latest`, `2026-12-19` | `sha256:2eea18086c60` | 643.6 MiB | 2026-12-19 |
| [`arch/rocm`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Frocm) | `latest`, `2026-12-19` | `sha256:33d356117b04` | 11.69 GiB | 2026-12-19 |
| [`arch/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust) | `latest`, `2026-12-19` | `sha256:3e5fb0a355e7` | 1.25 GiB | 2026-12-19 |
| [`cachyos/v3/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust) | `latest`, `2026-12-19` | `sha256:7edaec3a6e16` | 1.38 GiB | 2026-12-19 |
| [`cachyos/v4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust) | `latest`, `2026-12-19` | `sha256:701a3c28c616` | 1.55 GiB | 2026-12-19 |
| [`cachyos/znver4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust) | `latest`, `2026-12-19` | `sha256:588a4e974d46` | 1.56 GiB | 2026-12-19 |
| [`arch/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common) | `latest`, `2026-12-19` | `sha256:78759d80ec1f` | 2.12 GiB | 2026-12-19 |
| [`cachyos/v3/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common) | `latest`, `2026-12-19` | `sha256:ab14a9d9aaf2` | 2.25 GiB | 2026-12-19 |
| [`cachyos/v4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common) | `latest`, `2026-12-18` | `sha256:cf7aa8453d97` | 2.80 GiB | 2026-12-18 |
| [`cachyos/znver4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common) | `latest`, `2026-12-18` | `sha256:479d49ac1ad6` | 2.78 GiB | 2026-12-18 |
| [`arch/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-19` | `sha256:b35b70ffa372` | 2.75 GiB | 2026-12-19 |
| [`cachyos/v3/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-19` | `sha256:9dc1bbadee31` | 2.88 GiB | 2026-12-19 |
| [`cachyos/v4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-19` | `sha256:8b46222011b5` | 3.42 GiB | 2026-12-19 |
| [`cachyos/znver4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-19` | `sha256:20ecc9ddf1cc` | 3.44 GiB | 2026-12-19 |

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
ghcr.io/xangelix/imageyard/arch/base@sha256:fcc6484202c2021596b9a4bbbc252c72a430b4afd9b1632da148eef3f323ebac
ghcr.io/xangelix/imageyard/cachyos/v3/base@sha256:fcec2a34aa6a24eb9ce9d5d0707c4b296cdb9c0910c4baf0a0aff7fad5102af8
ghcr.io/xangelix/imageyard/cachyos/v4/base@sha256:fad33ff9f6cbe9c22c14c317bb9727a1fed57d32ea7e45c877782d1ac5c08cb2
ghcr.io/xangelix/imageyard/cachyos/znver4/base@sha256:81a3fb381c99c5aed4c5b321447b70abea65153edfac0579dafb1f1f50577524
ghcr.io/xangelix/imageyard/arch/vulkan@sha256:9301d8b99dbe309e88106b080d3f815bdc4a2ffa50c1fde7ba8f3ef80231318d
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan@sha256:778aeef1625f75b3c5d412e0b42095eadf517671e5ade9b9853f8949782c89f0
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan@sha256:f7051ff987c3a9723a491f30bdd8282e85f9429827346d3ade11576d36ff2b7a
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan@sha256:7e8871f832c767456d89aef5dbee3f4f7ce3cabc6f930a558596ae04aa229960
ghcr.io/xangelix/imageyard/arch/vulkan/llamacpp@sha256:2ed6739801ee2de7785a07ddabda1dff512b0184e8f0baa4b67c06c37a3f6d73
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/llamacpp@sha256:fa62578f64d6d60e2e05fde8aa2dab5d657911a645ebd550742b953c1316f9ea
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/llamacpp@sha256:efdde1802af57c21ca5babb62317b897337927b7120f2d0a00b9613b440d16f6
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/llamacpp@sha256:6661c8fbfc5b2ce99779536a970e72e344d15d48d456728d4c4773ddf0192231
ghcr.io/xangelix/imageyard/arch/vulkan/whispercpp@sha256:4e87c144664e8e441dec62826478163f5c7a0737e866dc6774efe538c28b7724
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/whispercpp@sha256:7aec2051c6095cf1548fc21b8c80666dc8d8c5432518f9b00efbb998469e99af
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/whispercpp@sha256:04403ca4ad92b2f64a8abd5d0cef661b6cb59d6347bf668c21e25dc490f8bd2d
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/whispercpp@sha256:8479f40562fb876f68ea3cd75ff94b9bdce625b45db1a4f2c2fe5ac64c7de6e9
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp@sha256:e09f0c913ce8c7cc272b687929f3a59b2f76420f7ec3f9b542b2e03459a6d52f
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp@sha256:6bd9ea78bf35b230160b469267f13adcbae10c718ed7ce103d0854c43c1f91af
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp@sha256:f735ebbde863a14c403eb0a9dcd2832edea61152fba1835866f72e40f58144c3
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp@sha256:bc313a8c7a341628f14a39e4e9e8b975ccc94fd9348e55ae672358277ecdb505
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp/jobs@sha256:68ae353748a4a979cb08b2653483b5341e375ea600228d85c3b13061ebbf072e
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp/jobs@sha256:3fa2f2088cd338ee6eba6a628a028eaf900b72d5f83611110191c50285bc206f
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp/jobs@sha256:18ed1673746098e6118b84dd2843ad80c6e4d41b6029425ead91efad40ba7bf4
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp/jobs@sha256:47a8b492f3922ead34c3707d6a1dcbd426250dcd753a413a4f37146468967eac
ghcr.io/xangelix/imageyard/arch/dev@sha256:7386dad02eddd903ec668df96a73ed5c185df6fb506a2e29d7d0482528163d1d
ghcr.io/xangelix/imageyard/cachyos/v3/dev@sha256:a44b7bcbd6043867dd08eeddd686e0b588576d86dc6ae45c44ecbaa0cc9e5438
ghcr.io/xangelix/imageyard/cachyos/v4/dev@sha256:50aba70a41f4880be5e52ac032d43ba292430dd3224d6202fc841914511cd3cf
ghcr.io/xangelix/imageyard/cachyos/znver4/dev@sha256:2eea18086c60e484fb38a945baab4d195a5af5e3889a1b4a1f106d315fce2448
ghcr.io/xangelix/imageyard/arch/rocm@sha256:33d356117b045068e26a26b29a1b94c61aba7bf3d9f159e96cdd90d4b7ce8619
ghcr.io/xangelix/imageyard/arch/dev/rust@sha256:3e5fb0a355e775681f5e0e31dfc5dfb4386658b25a9c6775cca6c3bb27aaabf3
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust@sha256:7edaec3a6e1621e1343cb09c7ff9560841de73c9ad0d59a201ccb7e62336cc4f
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust@sha256:701a3c28c616fc7aa9ae4bc20d577cfa4a7c79e59dbae4d963cca148c9272bdd
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust@sha256:588a4e974d4693024c6f9ad082a57afa9e01fb46c78bbff9a75449db8ea109eb
ghcr.io/xangelix/imageyard/arch/dev/rust-common@sha256:78759d80ec1fcf991742e84de1f61de324224eafe2f327d90fe10277b65b260d
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common@sha256:ab14a9d9aaf2d8c9f7c47ffabf1d3cc855649ef136fbf5c61a5f369f367ad046
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common@sha256:cf7aa8453d97b7da60833fa3f45d7c2e2df23b1283c08fb470cc7f9d310103af
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common@sha256:479d49ac1ad62999a4fa11c6f921d9da98cfb24de569c2be4111c1a1d53fab2d
ghcr.io/xangelix/imageyard/arch/dev/rust-common/code-server@sha256:b35b70ffa3722b4d58d3a703be70d0277207dc8f8ef89b6ae8b1905132aac15f
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common/code-server@sha256:9dc1bbadee310db9b60b387029e2a387d799f3adf04bbb4226105a0f6096980b
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common/code-server@sha256:8b46222011b5dbedf1c1fa3ac09126c9d9fc858cfe5a1544d8373ae260ba48c6
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common/code-server@sha256:20ecc9ddf1ccbd1c47f2946440973ccdec276cdf863b56228f6f23f0257c5f65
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
