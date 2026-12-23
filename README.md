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
| [`arch/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fbase) | `latest`, `2026-12-23` | `sha256:569d65ffd5d8` | 156.5 MiB | 2026-12-23 |
| [`cachyos/v3/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fbase) | `latest`, `2026-12-23` | `sha256:f5448c606c74` | 269.1 MiB | 2026-12-23 |
| [`cachyos/v4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fbase) | `latest`, `2026-12-23` | `sha256:2a3cb9e25f68` | 268.5 MiB | 2026-12-23 |
| [`cachyos/znver4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fbase) | `latest`, `2026-12-23` | `sha256:12f6ec7e4d96` | 266.1 MiB | 2026-12-23 |

### Linux — Vulkan & Inference

Minimal headless Vulkan runtimes and compile-once inference images (`llama.cpp`, `whisper.cpp`, `transcribe.cpp`, and batch job runner).

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan) | `latest`, `2026-12-23` | `sha256:fc3427add9f0` | 230.9 MiB | 2026-12-23 |
| [`cachyos/v3/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan) | `latest`, `2026-12-23` | `sha256:ed09a55d072c` | 346.7 MiB | 2026-12-23 |
| [`cachyos/v4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan) | `latest`, `2026-12-23` | `sha256:fc5832baa8cf` | 368.8 MiB | 2026-12-23 |
| [`cachyos/znver4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan) | `latest`, `2026-12-23` | `sha256:85cca23f7102` | 366.3 MiB | 2026-12-23 |
| [`arch/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-23-4ad6576`, `2026-12-23`, `4ad6576` | `sha256:0c5424fd21f4` | 257.3 MiB | 2026-12-23 |
| [`cachyos/v3/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-23-4ad6576`, `2026-12-23`, `4ad6576` | `sha256:08690fb3b2c5` | 373.1 MiB | 2026-12-23 |
| [`cachyos/v4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-23-4ad6576`, `2026-12-23`, `4ad6576` | `sha256:a7b122e04a45` | 395.2 MiB | 2026-12-23 |
| [`cachyos/znver4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-23-4ad6576`, `2026-12-23`, `4ad6576` | `sha256:36155faa89bb` | 392.7 MiB | 2026-12-23 |
| [`arch/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-23-c331e9c`, `2026-12-23`, `c331e9c` | `sha256:409480fc3af1` | 253.7 MiB | 2026-12-23 |
| [`cachyos/v3/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-23-c331e9c`, `2026-12-23`, `c331e9c` | `sha256:660d567c0af6` | 369.5 MiB | 2026-12-23 |
| [`cachyos/v4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-23-c331e9c`, `2026-12-23`, `c331e9c` | `sha256:cfc4ae300e91` | 391.7 MiB | 2026-12-23 |
| [`cachyos/znver4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-23-c331e9c`, `2026-12-23`, `c331e9c` | `sha256:0031c40f3cd0` | 389.1 MiB | 2026-12-23 |
| [`arch/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-23-fcdf11c`, `2026-12-23`, `fcdf11c` | `sha256:4e2dcd1da8e0` | 255.1 MiB | 2026-12-23 |
| [`cachyos/v3/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-23-fcdf11c`, `2026-12-23`, `fcdf11c` | `sha256:0bd31af0f775` | 370.9 MiB | 2026-12-23 |
| [`cachyos/v4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-23-fcdf11c`, `2026-12-23`, `fcdf11c` | `sha256:d9db7a55b033` | 393.1 MiB | 2026-12-23 |
| [`cachyos/znver4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-23-fcdf11c`, `2026-12-23`, `fcdf11c` | `sha256:bdd0c137bae8` | 390.5 MiB | 2026-12-23 |
| [`arch/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-23-34b41b2`, `2026-12-23`, `34b41b2` | `sha256:6a8d9f1a6db8` | 419.8 MiB | 2026-12-23 |
| [`cachyos/v3/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-23-34b41b2`, `2026-12-23`, `34b41b2` | `sha256:3740085f0f7f` | 555.0 MiB | 2026-12-23 |
| [`cachyos/v4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-23-34b41b2`, `2026-12-23`, `34b41b2` | `sha256:3265fd5757f4` | 732.0 MiB | 2026-12-23 |
| [`cachyos/znver4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-23-34b41b2`, `2026-12-23`, `34b41b2` | `sha256:fc9fae7f1f80` | 727.1 MiB | 2026-12-23 |

### Linux — Dev, ROCm, Rust & IDE

Interactive development environments (`tux` user, `base-devel`, Chaotic-AUR, `paru`), AMD ROCm + PyTorch, Rust toolchains, and `code-server`.

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev) | `latest`, `2026-12-23` | `sha256:94af3b5f2581` | 352.9 MiB | 2026-12-23 |
| [`cachyos/v3/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev) | `latest`, `2026-12-23` | `sha256:1bb3418f7379` | 478.9 MiB | 2026-12-23 |
| [`cachyos/v4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev) | `latest`, `2026-12-23` | `sha256:13d4dfca929f` | 665.6 MiB | 2026-12-23 |
| [`cachyos/znver4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev) | `latest`, `2026-12-23` | `sha256:b2816ddee53b` | 663.0 MiB | 2026-12-23 |
| [`arch/rocm`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Frocm) | `latest`, `2026-12-23` | `sha256:b570499a10ad` | 12.08 GiB | 2026-12-23 |
| [`arch/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust) | `latest`, `2026-12-23` | `sha256:4c7eacef3a55` | 1.27 GiB | 2026-12-23 |
| [`cachyos/v3/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust) | `latest`, `2026-12-23` | `sha256:5584686be5a3` | 1.39 GiB | 2026-12-23 |
| [`cachyos/v4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust) | `latest`, `2026-12-23` | `sha256:6d6c702932d2` | 1.58 GiB | 2026-12-23 |
| [`cachyos/znver4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust) | `latest`, `2026-12-23` | `sha256:bf92c9bc84d1` | 1.57 GiB | 2026-12-23 |
| [`arch/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common) | `latest`, `2026-12-23` | `sha256:da17d7a20d00` | 2.14 GiB | 2026-12-23 |
| [`cachyos/v3/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common) | `latest`, `2026-12-23` | `sha256:bca5ac3c0706` | 2.27 GiB | 2026-12-23 |
| [`cachyos/v4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common) | `latest`, `2026-12-23` | `sha256:698277884f8c` | 2.84 GiB | 2026-12-23 |
| [`cachyos/znver4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common) | `latest`, `2026-12-23` | `sha256:8dc2232b6866` | 2.85 GiB | 2026-12-23 |
| [`arch/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-23` | `sha256:90bc62a2c839` | 2.77 GiB | 2026-12-23 |
| [`cachyos/v3/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-23` | `sha256:b93f3f1b3617` | 2.90 GiB | 2026-12-23 |
| [`cachyos/v4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-23` | `sha256:2dc528c97cf4` | 3.47 GiB | 2026-12-23 |
| [`cachyos/znver4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-23` | `sha256:8dfcb5143d13` | 3.49 GiB | 2026-12-23 |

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
ghcr.io/xangelix/imageyard/arch/base@sha256:569d65ffd5d8c33cb7087eff45a9793328eb5331e02758c464c7e26817c105db
ghcr.io/xangelix/imageyard/cachyos/v3/base@sha256:f5448c606c74b58e58d8cc6c8f7773382df83215507c571453f562b1e9e49121
ghcr.io/xangelix/imageyard/cachyos/v4/base@sha256:2a3cb9e25f684c82a5ed59b4363d41d34131a24ba644118563ac9d09d288ff18
ghcr.io/xangelix/imageyard/cachyos/znver4/base@sha256:12f6ec7e4d967aafac67a9f97cfad554094dab9197c713db3084bc2694aa5ad1
ghcr.io/xangelix/imageyard/arch/vulkan@sha256:fc3427add9f0b9049451a5b90a7e4adb397a242f19a28d73ac27b375fc159135
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan@sha256:ed09a55d072cc0a8580e406e25b9e7afbcbd00b7312aac8c9103eba6456d5154
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan@sha256:fc5832baa8cf089c3af8283806ff04c9019804274e9a623851eb41f3539117fa
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan@sha256:85cca23f710231aa3959832c563e064bebacc90e3ecbe5a12c3b59bdb8741d70
ghcr.io/xangelix/imageyard/arch/vulkan/llamacpp@sha256:0c5424fd21f4ebf22de1400722d1b288211aee97e9a33e5d477672dfb2b02d65
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/llamacpp@sha256:08690fb3b2c5300b61f75de6450f3305920bbed65c5a7fe47c9bc046788e01a3
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/llamacpp@sha256:a7b122e04a45bcd7e07521d9f2c18b3ad981b0df0818e2301daed307e9f4324c
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/llamacpp@sha256:36155faa89bb1b3d3cd2f34bf0213d40e119ffd304e8d046e7bdae29234ab50b
ghcr.io/xangelix/imageyard/arch/vulkan/whispercpp@sha256:409480fc3af15a5f8532346669e5b5b410a753366f75a2c66686089f1572ffcc
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/whispercpp@sha256:660d567c0af6d95b04b062e4706b286227b71abfbad0195bb117ac5b94a99fd0
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/whispercpp@sha256:cfc4ae300e91dd82a54c3632c3453c706bdc3288d07fd39cb148cc75eab0042f
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/whispercpp@sha256:0031c40f3cd0e4dd8f09ef09889ee8d4c36daeddb31edf24bed00a974f00d7f3
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp@sha256:4e2dcd1da8e0ddbf9563fbb22097ea586878ce01790753fb4839c9b938a129a7
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp@sha256:0bd31af0f775e4e670060a649cdc06e668653e933413e51180d4552ade43be4c
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp@sha256:d9db7a55b033db80dc485ef3957bea3e9e783e96725d1a9a443d94f87a044462
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp@sha256:bdd0c137bae8ec6cafa02a646e9753dd08831d29d9e852da781f5487261ff43a
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp/jobs@sha256:6a8d9f1a6db84b7b9bffb49041874a56b2f8eec87cadbc1f9b1872b236dee8fd
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp/jobs@sha256:3740085f0f7fa31b7716aac119a8672bc088508d1a14fa4ec1e3e8df611aef20
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp/jobs@sha256:3265fd5757f4bf4cd1aefda0bf85364279494c28207bea9cda78b21d9fd37738
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp/jobs@sha256:fc9fae7f1f80d5168d1fa6f7eca4f9e92540d2587d18c0c646e52e23cb12858a
ghcr.io/xangelix/imageyard/arch/dev@sha256:94af3b5f2581a674d2197ae1d0967569e49f43de79733f6f37dd5d416d994d6a
ghcr.io/xangelix/imageyard/cachyos/v3/dev@sha256:1bb3418f7379ba675574ddb421a1c1aa29c6571f6d98b4d551ae981174aa149a
ghcr.io/xangelix/imageyard/cachyos/v4/dev@sha256:13d4dfca929f5d06ecace3f8a0d0dfceb01cfb6aba0c740bd01a067528f8a843
ghcr.io/xangelix/imageyard/cachyos/znver4/dev@sha256:b2816ddee53bf6d37576c61d0227cfe9404b95ba194c3ae212f7ee29608db04c
ghcr.io/xangelix/imageyard/arch/rocm@sha256:b570499a10ad4512c2c3341434f5f42c256700f33270c6726a6057cb0a1d92f6
ghcr.io/xangelix/imageyard/arch/dev/rust@sha256:4c7eacef3a5584a59258359d84d7b797a6e8632277854cc5423bb967c291545a
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust@sha256:5584686be5a356af3dc78bad2dd075a3799edd9477b0fca896a3d33819849ca2
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust@sha256:6d6c702932d2893ec4aad3f8c0eca0d5971ab72055066f2b3e0c1bb41684e495
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust@sha256:bf92c9bc84d1b59bf97e05a36c70cf1b0aa30a11e2ec93c51273bc9403d42e25
ghcr.io/xangelix/imageyard/arch/dev/rust-common@sha256:da17d7a20d006d329c09af1f3bba382c11486191674b076fbff9d578110cdba9
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common@sha256:bca5ac3c07061972b294942a868a8a308eb50814eec2f32740b732126df45f21
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common@sha256:698277884f8c9aa047cdb0cd4a5a7b6c6b1f5a936c2f5d0c9b25d14e502094e8
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common@sha256:8dc2232b6866daa1b2c3c3009140f5fd18ddf147bf3b59c917b627e19b1cb5bd
ghcr.io/xangelix/imageyard/arch/dev/rust-common/code-server@sha256:90bc62a2c83912a5e00ec1b4cddd49fcb3ec7cd1e13de4fed9c83a3a66e2f755
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common/code-server@sha256:b93f3f1b36173d3aeb3a31626abe032b39a342ce4e6ea91167fb8b6478f28d3f
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common/code-server@sha256:2dc528c97cf4af54d94849d90cbbc88f910bcc9ee8b5fcb3b05f84925974cdc9
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common/code-server@sha256:8dfcb5143d131ea192cb99e07284e8b20a526abc6896135b0a5c2316b668fe18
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
