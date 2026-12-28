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
| [`arch/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fbase) | `latest`, `2026-12-28` | `sha256:8c2c6af2c9fe` | 133.3 MiB | 2026-12-28 |
| [`cachyos/v3/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fbase) | `latest`, `2026-12-28` | `sha256:ffd05c74784d` | 240.6 MiB | 2026-12-28 |
| [`cachyos/v4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fbase) | `latest`, `2026-12-28` | `sha256:347745fe01f5` | 238.7 MiB | 2026-12-28 |
| [`cachyos/znver4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fbase) | `latest`, `2026-12-28` | `sha256:14712afa437f` | 237.8 MiB | 2026-12-28 |

### Linux — Vulkan & Inference

Minimal headless Vulkan runtimes and compile-once inference images (`llama.cpp`, `whisper.cpp`, `transcribe.cpp`, and batch job runner).

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan) | `latest`, `2026-12-28` | `sha256:0e4850fe90d2` | 207.7 MiB | 2026-12-28 |
| [`cachyos/v3/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan) | `latest`, `2026-12-28` | `sha256:b29624c529af` | 318.1 MiB | 2026-12-28 |
| [`cachyos/v4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan) | `latest`, `2026-12-28` | `sha256:4841eeddee83` | 340.2 MiB | 2026-12-28 |
| [`cachyos/znver4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan) | `latest`, `2026-12-28` | `sha256:1d1d70977e23` | 336.5 MiB | 2026-12-28 |
| [`arch/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-28-7635c1f`, `2026-12-28`, `7635c1f` | `sha256:3493ee0fca27` | 234.1 MiB | 2026-12-28 |
| [`cachyos/v3/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-28-7635c1f`, `2026-12-28`, `7635c1f` | `sha256:32b567cb61c6` | 344.6 MiB | 2026-12-28 |
| [`cachyos/v4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-28-7635c1f`, `2026-12-28`, `7635c1f` | `sha256:64234feded6e` | 366.6 MiB | 2026-12-28 |
| [`cachyos/znver4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-28-7635c1f`, `2026-12-28`, `7635c1f` | `sha256:29cd24cfa11a` | 362.9 MiB | 2026-12-28 |
| [`arch/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-28-c331e9c`, `2026-12-28`, `c331e9c` | `sha256:846d78a96937` | 230.5 MiB | 2026-12-28 |
| [`cachyos/v3/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-28-c331e9c`, `2026-12-28`, `c331e9c` | `sha256:8d47603ad501` | 341.0 MiB | 2026-12-28 |
| [`cachyos/v4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-28-c331e9c`, `2026-12-28`, `c331e9c` | `sha256:ef1b70a62f64` | 363.0 MiB | 2026-12-28 |
| [`cachyos/znver4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-28-c331e9c`, `2026-12-28`, `c331e9c` | `sha256:f58bfc750f74` | 359.3 MiB | 2026-12-28 |
| [`arch/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-28-fcdf11c`, `2026-12-28`, `fcdf11c` | `sha256:046f572a09dd` | 231.9 MiB | 2026-12-28 |
| [`cachyos/v3/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-28-fcdf11c`, `2026-12-28`, `fcdf11c` | `sha256:96bbe09b05bb` | 342.4 MiB | 2026-12-28 |
| [`cachyos/v4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-28-fcdf11c`, `2026-12-28`, `fcdf11c` | `sha256:e68b7d326b4c` | 364.4 MiB | 2026-12-28 |
| [`cachyos/znver4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-28-fcdf11c`, `2026-12-28`, `fcdf11c` | `sha256:fdfef63ad004` | 360.7 MiB | 2026-12-28 |
| [`arch/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-28-34b41b2`, `2026-12-28`, `34b41b2` | `sha256:c97830d3e7a1` | 396.7 MiB | 2026-12-28 |
| [`cachyos/v3/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-28-34b41b2`, `2026-12-28`, `34b41b2` | `sha256:19643cd2ee8f` | 526.5 MiB | 2026-12-28 |
| [`cachyos/v4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-28-34b41b2`, `2026-12-28`, `34b41b2` | `sha256:4205b2de6323` | 703.7 MiB | 2026-12-28 |
| [`cachyos/znver4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-28-34b41b2`, `2026-12-28`, `34b41b2` | `sha256:03d33e38027a` | 699.0 MiB | 2026-12-28 |

### Linux — Dev, ROCm, Rust & IDE

Interactive development environments (`tux` user, `base-devel`, Chaotic-AUR, `paru`), AMD ROCm + PyTorch, Rust toolchains, and `code-server`.

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev) | `latest`, `2026-12-28` | `sha256:f0e45de6114e` | 331.7 MiB | 2026-12-28 |
| [`cachyos/v3/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev) | `latest`, `2026-12-28` | `sha256:495bcb715778` | 452.5 MiB | 2026-12-28 |
| [`cachyos/v4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev) | `latest`, `2026-12-28` | `sha256:4d5ef456b553` | 642.4 MiB | 2026-12-28 |
| [`cachyos/znver4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev) | `latest`, `2026-12-28` | `sha256:e8455b45f62f` | 638.9 MiB | 2026-12-28 |
| [`arch/rocm`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Frocm) | `latest`, `2026-12-28` | `sha256:802d9821b86f` | 12.06 GiB | 2026-12-28 |
| [`arch/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust) | `latest`, `2026-12-28` | `sha256:fd49e8414328` | 1.25 GiB | 2026-12-28 |
| [`cachyos/v3/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust) | `latest`, `2026-12-28` | `sha256:be4202c5c2fb` | 1.37 GiB | 2026-12-28 |
| [`cachyos/v4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust) | `latest`, `2026-12-28` | `sha256:a14df8bf7ddf` | 1.56 GiB | 2026-12-28 |
| [`cachyos/znver4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust) | `latest`, `2026-12-28` | `sha256:6b035eee767b` | 1.55 GiB | 2026-12-28 |
| [`arch/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common) | `latest`, `2026-12-28` | `sha256:a4181cc9fea4` | 2.12 GiB | 2026-12-28 |
| [`cachyos/v3/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common) | `latest`, `2026-12-28` | `sha256:5adfd3d4193f` | 2.25 GiB | 2026-12-28 |
| [`cachyos/v4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common) | `latest`, `2026-12-28` | `sha256:1519b7ef3886` | 2.81 GiB | 2026-12-28 |
| [`cachyos/znver4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common) | `latest`, `2026-12-28` | `sha256:dc1cc235854d` | 2.83 GiB | 2026-12-28 |
| [`arch/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-28` | `sha256:d5a3a792e568` | 2.75 GiB | 2026-12-28 |
| [`cachyos/v3/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-28` | `sha256:f7198dc63799` | 2.88 GiB | 2026-12-28 |
| [`cachyos/v4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-28` | `sha256:2845c870e88d` | 3.45 GiB | 2026-12-28 |
| [`cachyos/znver4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-28` | `sha256:2a270052594a` | 3.46 GiB | 2026-12-28 |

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
ghcr.io/xangelix/imageyard/arch/base@sha256:8c2c6af2c9fe5612bfbbe4e5f75fcb26e59d2da89d874a30515c8a2486d6b0e1
ghcr.io/xangelix/imageyard/cachyos/v3/base@sha256:ffd05c74784d6caf1041b3ec484bc0d7780d6ebfe3734960bcbc7b29f02643dc
ghcr.io/xangelix/imageyard/cachyos/v4/base@sha256:347745fe01f5619988a13af7c79af80c07c81dfe5f0471a463156af6af0f0fdf
ghcr.io/xangelix/imageyard/cachyos/znver4/base@sha256:14712afa437f28e631b194eee8ef1a65b6d69a09a9e65036f1ca3de105b0a8fa
ghcr.io/xangelix/imageyard/arch/vulkan@sha256:0e4850fe90d24cb33228a1de19a89304a0c0b4d614ec665ecedf12ca8457ea3a
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan@sha256:b29624c529afc78a0cdaf1783f7db4ebb3eec8a4033515fb0eb080673bcc0ba2
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan@sha256:4841eeddee834ea6c77c19c2fa967dfc84d58d5baea82d7930d8b3348be49c74
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan@sha256:1d1d70977e239c78bbad34ac0e0ff83a3d89827eb558e283fbbed215973a7cfe
ghcr.io/xangelix/imageyard/arch/vulkan/llamacpp@sha256:3493ee0fca277c196e49591d2cd0aba5529302de0d9f59f27a49552824cd64c3
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/llamacpp@sha256:32b567cb61c6093e68ae96b738305db655573a3cbd0deab246bbcb960747a75d
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/llamacpp@sha256:64234feded6e3cf63c76c7b5c53d02b193219804fe5dad7e0b213600d888a57e
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/llamacpp@sha256:29cd24cfa11abdb07ddcc16e6d5096666b448c41ed3599121d0f961983b3cf33
ghcr.io/xangelix/imageyard/arch/vulkan/whispercpp@sha256:846d78a96937be5895969d6d93ea1cb16cc53da313d3bf97bef7067e699e406f
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/whispercpp@sha256:8d47603ad50189fa1a7255ebdf905ecb705c0bfbfd46da45a7761e1881738e15
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/whispercpp@sha256:ef1b70a62f648eb0f89d843f37ffbfc09c304b2b6ca99eb3a6003b319372b2df
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/whispercpp@sha256:f58bfc750f74dec70c2c4465b4711ed2dcbfbdf10d9be8bd225533df5ac2670d
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp@sha256:046f572a09dda84cba8506cb9a65a63e2968086f4e38ffd7fd3b7efa4865aab7
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp@sha256:96bbe09b05bb4ec951bbb5b88a3c6e6234193e9bdf0d678494ba190314cda47c
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp@sha256:e68b7d326b4c92bed0ae35b92e35be38c4c46ee45dbdf7d84563d1c45c38d0cc
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp@sha256:fdfef63ad0040c480d2dbeb7d44984f2187871cb99307cf274d4bb4a35348978
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp/jobs@sha256:c97830d3e7a19776030ade1b82142d4424a51c926fa8e5379ef164caef525fdf
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp/jobs@sha256:19643cd2ee8fe659f27eb1e4a7a70fc2d770296f02ea4428ff7b1a60516cef03
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp/jobs@sha256:4205b2de63238b1390c2eab13db3c98d13dd570afaa66575751b72422f5210db
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp/jobs@sha256:03d33e38027a857e4821e0794e9c9ce08e6446f490ac88cdd8fdf9d8df64a2f5
ghcr.io/xangelix/imageyard/arch/dev@sha256:f0e45de6114ed4f8cfab06e51646e776bf34e527f4f3a34657bfe06fda759aae
ghcr.io/xangelix/imageyard/cachyos/v3/dev@sha256:495bcb715778a17bbcf40e8bb04892f6e4669104a355037e5ada61b106afd2a4
ghcr.io/xangelix/imageyard/cachyos/v4/dev@sha256:4d5ef456b553517e7d379250834989be6383fe321afb46199b3d8fa74d5b64a8
ghcr.io/xangelix/imageyard/cachyos/znver4/dev@sha256:e8455b45f62f90185b594193a8f3cb3feeb167c23c84d6f3f58aa753652c5255
ghcr.io/xangelix/imageyard/arch/rocm@sha256:802d9821b86fe39ede6e041d7bd01801585954e8d2b21a8c4052da9e74cfa89f
ghcr.io/xangelix/imageyard/arch/dev/rust@sha256:fd49e8414328bb86d7db30ceac2ea72db8054ee8e53384c4ca74f5e4cd6804ee
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust@sha256:be4202c5c2fb6e3197a8196ff4ed2bacdc0b69197f9a1b1af6bc1dba17c220e1
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust@sha256:a14df8bf7ddf095d11a5d4ba8dcf949908b07be47e2c3fb9ed4ef2367263a734
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust@sha256:6b035eee767bcd17b0f1dd47c1a86916ad25d9ea4f69a635b63fd1a53181bde9
ghcr.io/xangelix/imageyard/arch/dev/rust-common@sha256:a4181cc9fea4cfe3ecf3983bd68d2107d93184818b5471134ec4937deba1f391
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common@sha256:5adfd3d4193f9e8b49a054a5a0f85ca5b3801f7e0b8a1d869e22e22cc80b63ae
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common@sha256:1519b7ef388673fe8582dc3240185d468eef69100b10c27e4dc2e851fcc856f2
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common@sha256:dc1cc235854deccdf40c68eed566ff8b72b0477eb8030559ea9802510d835553
ghcr.io/xangelix/imageyard/arch/dev/rust-common/code-server@sha256:d5a3a792e56848694917631188b1098029ffc502499bc66fe7bb936a5a7b7b9e
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common/code-server@sha256:f7198dc6379957e7fcdc425c530cf616f9457c8e2f41a276aed0ccf556172eac
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common/code-server@sha256:2845c870e88d7f3093aa7b7749b7db67195b4731605650ef417b3dfc48c9fcda
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common/code-server@sha256:2a270052594adb98f87be8e1c0ec5ca3ebe12688a8060744881c7daab37bc33d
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
