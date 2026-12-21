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
| [`arch/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fbase) | `latest`, `2026-12-21` | `sha256:4e483b9361ab` | 154.0 MiB | 2026-12-21 |
| [`cachyos/v3/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fbase) | `latest`, `2026-12-21` | `sha256:bb89f5145b6d` | 266.6 MiB | 2026-12-21 |
| [`cachyos/v4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fbase) | `latest`, `2026-12-21` | `sha256:a71afdec5f7e` | 266.0 MiB | 2026-12-21 |
| [`cachyos/znver4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fbase) | `latest`, `2026-12-21` | `sha256:51d70b6b80d2` | 263.5 MiB | 2026-12-21 |

### Linux — Vulkan & Inference

Minimal headless Vulkan runtimes and compile-once inference images (`llama.cpp`, `whisper.cpp`, `transcribe.cpp`, and batch job runner).

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan) | `latest`, `2026-12-21` | `sha256:550c9c623357` | 228.5 MiB | 2026-12-21 |
| [`cachyos/v3/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan) | `latest`, `2026-12-21` | `sha256:e363670d0c91` | 344.2 MiB | 2026-12-21 |
| [`cachyos/v4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan) | `latest`, `2026-12-21` | `sha256:34abb6de0d12` | 366.4 MiB | 2026-12-21 |
| [`cachyos/znver4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan) | `latest`, `2026-12-21` | `sha256:8aba1864e7bc` | 363.8 MiB | 2026-12-21 |
| [`arch/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-21-d106dbe`, `2026-12-21`, `d106dbe` | `sha256:59269916e4d1` | 254.8 MiB | 2026-12-21 |
| [`cachyos/v3/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-21-d106dbe`, `2026-12-21`, `d106dbe` | `sha256:3b417823447a` | 370.5 MiB | 2026-12-21 |
| [`cachyos/v4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-21-d106dbe`, `2026-12-21`, `d106dbe` | `sha256:9813c77d57de` | 392.8 MiB | 2026-12-21 |
| [`cachyos/znver4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-21-d106dbe`, `2026-12-21`, `d106dbe` | `sha256:191c0d87aff4` | 390.1 MiB | 2026-12-21 |
| [`arch/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-21-c331e9c`, `2026-12-21`, `c331e9c` | `sha256:9e5fa9c4f9fe` | 251.3 MiB | 2026-12-21 |
| [`cachyos/v3/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-21-c331e9c`, `2026-12-21`, `c331e9c` | `sha256:79117824f536` | 367.0 MiB | 2026-12-21 |
| [`cachyos/v4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-21-c331e9c`, `2026-12-21`, `c331e9c` | `sha256:58fd67f85f5b` | 389.2 MiB | 2026-12-21 |
| [`cachyos/znver4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-21-c331e9c`, `2026-12-21`, `c331e9c` | `sha256:4384ee23512a` | 386.6 MiB | 2026-12-21 |
| [`arch/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-21-fcdf11c`, `2026-12-21`, `fcdf11c` | `sha256:c3c8e8b8b306` | 252.7 MiB | 2026-12-21 |
| [`cachyos/v3/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-21-fcdf11c`, `2026-12-21`, `fcdf11c` | `sha256:af8b4b577eb0` | 368.4 MiB | 2026-12-21 |
| [`cachyos/v4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-21-fcdf11c`, `2026-12-21`, `fcdf11c` | `sha256:161553ac4a2c` | 390.7 MiB | 2026-12-21 |
| [`cachyos/znver4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-21-fcdf11c`, `2026-12-21`, `fcdf11c` | `sha256:46348be9a524` | 388.0 MiB | 2026-12-21 |
| [`arch/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-21-34b41b2`, `2026-12-21`, `34b41b2` | `sha256:dcb91df49c63` | 417.4 MiB | 2026-12-21 |
| [`cachyos/v3/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-21-34b41b2`, `2026-12-21`, `34b41b2` | `sha256:f8302a0639d7` | 552.7 MiB | 2026-12-21 |
| [`cachyos/v4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-21-34b41b2`, `2026-12-21`, `34b41b2` | `sha256:1d0a8107939d` | 726.6 MiB | 2026-12-21 |
| [`cachyos/znver4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-21-34b41b2`, `2026-12-21`, `34b41b2` | `sha256:9fd18154f0c8` | 721.2 MiB | 2026-12-21 |

### Linux — Dev, ROCm, Rust & IDE

Interactive development environments (`tux` user, `base-devel`, Chaotic-AUR, `paru`), AMD ROCm + PyTorch, Rust toolchains, and `code-server`.

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev) | `latest`, `2026-12-21` | `sha256:6c003819b913` | 350.4 MiB | 2026-12-21 |
| [`cachyos/v3/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev) | `latest`, `2026-12-21` | `sha256:950e55c87220` | 476.2 MiB | 2026-12-21 |
| [`cachyos/v4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev) | `latest`, `2026-12-21` | `sha256:7da892cfe443` | 663.0 MiB | 2026-12-21 |
| [`cachyos/znver4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev) | `latest`, `2026-12-21` | `sha256:bf9f8b7924a5` | 658.9 MiB | 2026-12-21 |
| [`arch/rocm`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Frocm) | `latest`, `2026-12-21` | `sha256:aefe75a4bee2` | 12.07 GiB | 2026-12-21 |
| [`arch/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust) | `latest`, `2026-12-21` | `sha256:bcde98db54cd` | 1.27 GiB | 2026-12-21 |
| [`cachyos/v3/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust) | `latest`, `2026-12-21` | `sha256:d9c6e1683f9d` | 1.39 GiB | 2026-12-21 |
| [`cachyos/v4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust) | `latest`, `2026-12-21` | `sha256:dccf4a3f47d5` | 1.58 GiB | 2026-12-21 |
| [`cachyos/znver4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust) | `latest`, `2026-12-21` | `sha256:cf4ee11a750d` | 1.57 GiB | 2026-12-21 |
| [`arch/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common) | `latest`, `2026-12-21` | `sha256:309a1fcd2931` | 2.13 GiB | 2026-12-21 |
| [`cachyos/v3/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common) | `latest`, `2026-12-21` | `sha256:5b7c1c5e0bfe` | 2.27 GiB | 2026-12-21 |
| [`cachyos/v4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common) | `latest`, `2026-12-21` | `sha256:1caaab034898` | 2.83 GiB | 2026-12-21 |
| [`cachyos/znver4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common) | `latest`, `2026-12-21` | `sha256:57f810989afd` | 2.85 GiB | 2026-12-21 |
| [`arch/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-21` | `sha256:67371369c364` | 2.76 GiB | 2026-12-21 |
| [`cachyos/v3/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-21` | `sha256:87ce49b4f686` | 2.90 GiB | 2026-12-21 |
| [`cachyos/v4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-21` | `sha256:ba1d1a5c95ee` | 3.47 GiB | 2026-12-21 |
| [`cachyos/znver4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-21` | `sha256:025c3556c0c6` | 3.48 GiB | 2026-12-21 |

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
ghcr.io/xangelix/imageyard/arch/base@sha256:4e483b9361ab119c46ad3754eca7a8bc2e23624be0ed8f00de82e300337c30e9
ghcr.io/xangelix/imageyard/cachyos/v3/base@sha256:bb89f5145b6d1e2abea75b6eb7801c3e4fdedaaa30430686b55cc2af87651de9
ghcr.io/xangelix/imageyard/cachyos/v4/base@sha256:a71afdec5f7ef0e1d709fa48f784e7e1dc9df678b74a9a24c5c7352db37c1049
ghcr.io/xangelix/imageyard/cachyos/znver4/base@sha256:51d70b6b80d2bcd7327d43eba0602deaef874626d534c509492dd5ba043ecb90
ghcr.io/xangelix/imageyard/arch/vulkan@sha256:550c9c623357457a5e033e6953b79f66980d1f52b2c3f8747aa033c9f11ec424
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan@sha256:e363670d0c91ed0c29abb238decba6a738f221daa7df325ab85c0901bc1c2056
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan@sha256:34abb6de0d122d4dbb12dba812f2aa17424571906622684ebada2f28bcbe51c9
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan@sha256:8aba1864e7bca3486b5510d4de74b95ff125839c4caf2cf9db2692a834071fbb
ghcr.io/xangelix/imageyard/arch/vulkan/llamacpp@sha256:59269916e4d17821b104e629cf811a7848fe84a08913076c9b62b849d2535846
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/llamacpp@sha256:3b417823447a986df0ab6ec8c81f09af2789a3d9f8e7e68603f2ddb0230c5462
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/llamacpp@sha256:9813c77d57de5e14289216d2d050fdee0d7198d9bd1a9f09032642c7c7447323
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/llamacpp@sha256:191c0d87aff432f54d60389e0edc1395c4c2b230c108ed88cd0a08fec91bc1ee
ghcr.io/xangelix/imageyard/arch/vulkan/whispercpp@sha256:9e5fa9c4f9fe6e68769913d699ad34019aa5ae7e2169b88fb04cb78431fbf551
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/whispercpp@sha256:79117824f536ca12fb28211188079ee2b870773369129cdf4a50917cd87d6cbd
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/whispercpp@sha256:58fd67f85f5b4c11033c1ea23c7087b6ae7a5a4fba10278462f759cf395928cf
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/whispercpp@sha256:4384ee23512a6e7ad0e1740eaefa8b70ccb439b83af6e229708cc6f21907677a
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp@sha256:c3c8e8b8b306d8ce7a7d294f02e9801d88da461e010b4d0c9d870d572dbcf30b
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp@sha256:af8b4b577eb0eea1c09df8198172c0ccf0adc832d6cb027dfc05dc2cc8821a54
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp@sha256:161553ac4a2ccaefd3f6cb1e3a19bd5a01fa59871f2dadc7ca273f967c72c021
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp@sha256:46348be9a5246db9a54246d2a22d564f85be8b2d99f40ca09b20009d5d799267
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp/jobs@sha256:dcb91df49c6352f46879629fbae35999fe344668505d48e4688983bdfd99b966
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp/jobs@sha256:f8302a0639d7e34dc3da6e9ad136d9509da11ddabb66b9cafbfb7a1ce6d45225
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp/jobs@sha256:1d0a8107939d19b18740aeedf1eec27505ad59dae8ce9b120471fc77edbf5a0f
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp/jobs@sha256:9fd18154f0c87d2d7adaee2a1b0fb30e9c62f2f7deead327f861ae8dfe2444ed
ghcr.io/xangelix/imageyard/arch/dev@sha256:6c003819b913c67e0ae7cdcf5707e5c0cc912de2bc207d3b94669914a194ceba
ghcr.io/xangelix/imageyard/cachyos/v3/dev@sha256:950e55c87220784e307ffea22fe2a100a4332a0d79eb4434324975bb5f2b280a
ghcr.io/xangelix/imageyard/cachyos/v4/dev@sha256:7da892cfe4438b7a4dc373084a0e8b31f1365ad9b4cd2184c75bfa2cc0a03566
ghcr.io/xangelix/imageyard/cachyos/znver4/dev@sha256:bf9f8b7924a50b381acfe0876ea8b90359cf4f05eff673c44b49366450efb79a
ghcr.io/xangelix/imageyard/arch/rocm@sha256:aefe75a4bee23e9d54cd442d7373f01619bdd19c62ae721a31f690cdd8bd5287
ghcr.io/xangelix/imageyard/arch/dev/rust@sha256:bcde98db54cdbed9d1c2b3584fcf3cbf363f68560e14a7e7f454d099ed892f21
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust@sha256:d9c6e1683f9df19edb4d1c98b3bf831f393d45a6ae7e12ae8e9f63047cba73aa
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust@sha256:dccf4a3f47d59f4a513b8498db624073b368e5c72141c926c34d2682835e4676
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust@sha256:cf4ee11a750d8017263a7ebfb07bf8ff150a88f3ca8221137cbb625d13873193
ghcr.io/xangelix/imageyard/arch/dev/rust-common@sha256:309a1fcd2931dda4a30153abfb9ae612887ca1cb9d20b61875387a4b6bd0c218
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common@sha256:5b7c1c5e0bfe5d3a4cc14136912e46c3abd39ee5e2ad8ade7d60e3e22ba97555
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common@sha256:1caaab034898742a3c4d6485ef49bf87c12067a1065b77186a12fb34ebb9ef08
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common@sha256:57f810989afd6963a39e94012f1385f3bb28b519f16819104dee6f2a56903076
ghcr.io/xangelix/imageyard/arch/dev/rust-common/code-server@sha256:67371369c3648ba201dfcc4594c95389b2cbd7bb5a0bc1d018378f6b675736df
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common/code-server@sha256:87ce49b4f686a05af9cf28a0f71bb7e4268cf98ad22b80d56862b72681272b5c
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common/code-server@sha256:ba1d1a5c95eefd68b4bb72d3d83c7b6ecca4649d6efb45d97ae56d721fe4e735
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common/code-server@sha256:025c3556c0c651741e1e10552a6812e046e54797e789bb9efd321aafad46eb03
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
