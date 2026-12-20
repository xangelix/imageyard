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
| [`arch/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fbase) | `latest`, `2026-12-20` | `sha256:54c9b433ede7` | 135.8 MiB | 2026-12-20 |
| [`cachyos/v3/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fbase) | `latest`, `2026-12-20` | `sha256:9fbe28a6600b` | 248.3 MiB | 2026-12-20 |
| [`cachyos/v4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fbase) | `latest`, `2026-12-20` | `sha256:926d4c8fbc17` | 247.6 MiB | 2026-12-20 |
| [`cachyos/znver4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fbase) | `latest`, `2026-12-20` | `sha256:51420235d698` | 243.6 MiB | 2026-12-20 |

### Linux — Vulkan & Inference

Minimal headless Vulkan runtimes and compile-once inference images (`llama.cpp`, `whisper.cpp`, `transcribe.cpp`, and batch job runner).

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan) | `latest`, `2026-12-20` | `sha256:92a9cd1390eb` | 210.1 MiB | 2026-12-20 |
| [`cachyos/v3/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan) | `latest`, `2026-12-20` | `sha256:e650b93e5c36` | 325.6 MiB | 2026-12-20 |
| [`cachyos/v4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan) | `latest`, `2026-12-20` | `sha256:690631b81810` | 344.8 MiB | 2026-12-20 |
| [`cachyos/znver4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan) | `latest`, `2026-12-20` | `sha256:373b7db57e84` | 343.8 MiB | 2026-12-20 |
| [`arch/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-20-80d05b1`, `2026-12-20`, `80d05b1` | `sha256:ab55b6586a1d` | 236.5 MiB | 2026-12-20 |
| [`cachyos/v3/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-20-80d05b1`, `2026-12-20`, `80d05b1` | `sha256:d4768e4fb183` | 352.0 MiB | 2026-12-20 |
| [`cachyos/v4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-20-80d05b1`, `2026-12-20`, `80d05b1` | `sha256:0d2c09d8b1e5` | 371.1 MiB | 2026-12-20 |
| [`cachyos/znver4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-20-80d05b1`, `2026-12-20`, `80d05b1` | `sha256:e83b2aa86793` | 370.1 MiB | 2026-12-20 |
| [`arch/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-20-c331e9c`, `2026-12-20`, `c331e9c` | `sha256:0a26ae43bec7` | 233.0 MiB | 2026-12-20 |
| [`cachyos/v3/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-20-c331e9c`, `2026-12-20`, `c331e9c` | `sha256:55a513b5c85a` | 348.5 MiB | 2026-12-20 |
| [`cachyos/v4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-20-c331e9c`, `2026-12-20`, `c331e9c` | `sha256:f01409c3f006` | 367.6 MiB | 2026-12-20 |
| [`cachyos/znver4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-20-c331e9c`, `2026-12-20`, `c331e9c` | `sha256:c4fc2f71f388` | 366.6 MiB | 2026-12-20 |
| [`arch/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-20-fcdf11c`, `2026-12-20`, `fcdf11c` | `sha256:e6bb5052c2f6` | 234.4 MiB | 2026-12-20 |
| [`cachyos/v3/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-20-fcdf11c`, `2026-12-20`, `fcdf11c` | `sha256:b662d54e73ef` | 349.9 MiB | 2026-12-20 |
| [`cachyos/v4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-20-fcdf11c`, `2026-12-20`, `fcdf11c` | `sha256:280ce800406a` | 369.0 MiB | 2026-12-20 |
| [`cachyos/znver4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-20-fcdf11c`, `2026-12-20`, `fcdf11c` | `sha256:c365d4cc8e85` | 368.1 MiB | 2026-12-20 |
| [`arch/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-20-34b41b2`, `2026-12-20`, `34b41b2` | `sha256:9c3b1f37e9a6` | 399.1 MiB | 2026-12-20 |
| [`cachyos/v3/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-20-34b41b2`, `2026-12-20`, `34b41b2` | `sha256:59050e202005` | 534.1 MiB | 2026-12-20 |
| [`cachyos/v4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-20-34b41b2`, `2026-12-20`, `34b41b2` | `sha256:00146575fb0c` | 700.8 MiB | 2026-12-20 |
| [`cachyos/znver4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-20-34b41b2`, `2026-12-20`, `34b41b2` | `sha256:9e6ca63f463b` | 703.0 MiB | 2026-12-20 |

### Linux — Dev, ROCm, Rust & IDE

Interactive development environments (`tux` user, `base-devel`, Chaotic-AUR, `paru`), AMD ROCm + PyTorch, Rust toolchains, and `code-server`.

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev) | `latest`, `2026-12-20` | `sha256:1b34f8002f8d` | 332.1 MiB | 2026-12-20 |
| [`cachyos/v3/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev) | `latest`, `2026-12-20` | `sha256:8251db495f06` | 457.9 MiB | 2026-12-20 |
| [`cachyos/v4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev) | `latest`, `2026-12-20` | `sha256:6c6ae36aa470` | 645.8 MiB | 2026-12-20 |
| [`cachyos/znver4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev) | `latest`, `2026-12-20` | `sha256:5a61afab5d31` | 642.2 MiB | 2026-12-20 |
| [`arch/rocm`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Frocm) | `latest`, `2026-12-20` | `sha256:a97a9840344b` | 11.68 GiB | 2026-12-20 |
| [`arch/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust) | `latest`, `2026-12-20` | `sha256:b292bcfc07a4` | 1.25 GiB | 2026-12-20 |
| [`cachyos/v3/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust) | `latest`, `2026-12-20` | `sha256:e959e52358b9` | 1.37 GiB | 2026-12-20 |
| [`cachyos/v4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust) | `latest`, `2026-12-20` | `sha256:63ebfd8f1dbd` | 1.56 GiB | 2026-12-20 |
| [`cachyos/znver4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust) | `latest`, `2026-12-20` | `sha256:6c2c7707bd71` | 1.55 GiB | 2026-12-20 |
| [`arch/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common) | `latest`, `2026-12-20` | `sha256:3e3c9e6dafae` | 2.11 GiB | 2026-12-20 |
| [`cachyos/v3/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common) | `latest`, `2026-12-20` | `sha256:ec454f9566b7` | 2.25 GiB | 2026-12-20 |
| [`cachyos/v4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common) | `latest`, `2026-12-20` | `sha256:2722aa35d166` | 2.81 GiB | 2026-12-20 |
| [`cachyos/znver4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common) | `latest`, `2026-12-20` | `sha256:c302fb80b417` | 2.80 GiB | 2026-12-20 |
| [`arch/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-20` | `sha256:257f22f7b7c9` | 2.74 GiB | 2026-12-20 |
| [`cachyos/v3/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-20` | `sha256:b50d3c4edea6` | 2.88 GiB | 2026-12-20 |
| [`cachyos/v4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-20` | `sha256:35658f8beafc` | 3.44 GiB | 2026-12-20 |
| [`cachyos/znver4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-20` | `sha256:c80b8fe8a6a3` | 3.44 GiB | 2026-12-20 |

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
ghcr.io/xangelix/imageyard/arch/base@sha256:54c9b433ede7168584a6a397fea9aaa73272294e54ab8fe8380e7127193b2cbe
ghcr.io/xangelix/imageyard/cachyos/v3/base@sha256:9fbe28a6600bed83c47032ec437f341286555340d4599c5ed5dbabf5b2f6d860
ghcr.io/xangelix/imageyard/cachyos/v4/base@sha256:926d4c8fbc1778ca26af1ddbbb4bca3ab7acbba8b11d9a2eb7c294b82df1a972
ghcr.io/xangelix/imageyard/cachyos/znver4/base@sha256:51420235d698d0eb4eb78a97571e83e06ca3a081d60a589db6dc4f53a6ea312b
ghcr.io/xangelix/imageyard/arch/vulkan@sha256:92a9cd1390ebb855a427d651bf7e4de0cefc094b9f887e5649a3fe956c197409
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan@sha256:e650b93e5c36867dd1d362d3b180e820f777f16f61c3e93681146a7ad56f131a
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan@sha256:690631b8181095476abfa6efcaa2295e2bf4bd5408d06deb095414975db657a2
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan@sha256:373b7db57e84e077a50a3935a834c2d9bf4be4c6daa5f41d028c4494165babba
ghcr.io/xangelix/imageyard/arch/vulkan/llamacpp@sha256:ab55b6586a1d8831c5d23b7c8ba167c65d27f7503c7932c3a07ddd546646b07b
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/llamacpp@sha256:d4768e4fb1832e41251fda184da8d56788ec9e1ac38023abe2907d13a818d40f
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/llamacpp@sha256:0d2c09d8b1e5de7ba360f2568cd4942db658851714d5c3825aec30092204345a
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/llamacpp@sha256:e83b2aa86793370748ca376ee87e80b13c995cdc056d536b17f3a9bd7904c710
ghcr.io/xangelix/imageyard/arch/vulkan/whispercpp@sha256:0a26ae43bec71f6a657d471d33e52ce273217368bb8f1bf35b84a6789ec89e31
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/whispercpp@sha256:55a513b5c85a4dfddefdc507f9aa5bf9a24be0f7d4dedb9a39e8c568b0a5f5e3
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/whispercpp@sha256:f01409c3f00679f091e9f93eca10cb29f44aace381644a013dc0d52185e7bd00
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/whispercpp@sha256:c4fc2f71f388dda99824c715ef0d312482c04da24bbe5caee50a27776898b87f
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp@sha256:e6bb5052c2f655be2d221483c5b6fd0d6a5435ce7cdc7f3d4457cf9c1becaf97
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp@sha256:b662d54e73efe8de32d21c51ef151e08258074874e983aa102a089c836eaf665
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp@sha256:280ce800406a5676635eb54f7a79b26eec477d90ae6087bd3606bd3b41d9b720
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp@sha256:c365d4cc8e85f7bd912798b4c7e6a6bd4b5d6b4243a2fb207f95f103bb5a06e3
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp/jobs@sha256:9c3b1f37e9a6edcf2dffc94b5270502783690c26a29c0b8cb28608ede2e1312d
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp/jobs@sha256:59050e202005027afcb1156e9b146f751ac15f5a45063c158cfe711d72fa625a
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp/jobs@sha256:00146575fb0ca178ec049ae80a5595c1ad10fda1ec1698222b9b0e8af3f1ee9e
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp/jobs@sha256:9e6ca63f463b64102f400ac86733c52a76ff8013a8fb4aedecd9a92122649816
ghcr.io/xangelix/imageyard/arch/dev@sha256:1b34f8002f8d8704b2b04be7822db2c17633c8b48942e44d38d1c12b2ae7778d
ghcr.io/xangelix/imageyard/cachyos/v3/dev@sha256:8251db495f068c71101d128cf61ba32f4cac1bd980d2119a3782f492ea560564
ghcr.io/xangelix/imageyard/cachyos/v4/dev@sha256:6c6ae36aa47009ca73f800f381a76f845b09bbba4691096e4250026a43356328
ghcr.io/xangelix/imageyard/cachyos/znver4/dev@sha256:5a61afab5d31bd51307d03bdd537a8b93f78de631c75d827a8c3821484b59fbd
ghcr.io/xangelix/imageyard/arch/rocm@sha256:a97a9840344b5254c6e98bdd36e00bdfbd1250235d983c036596cf2a35cbdbdc
ghcr.io/xangelix/imageyard/arch/dev/rust@sha256:b292bcfc07a4b2d72f10775fcd7b2325daf3b76d246a8511fcf71f96cb59378e
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust@sha256:e959e52358b93b603611ac3accf51044b6b6a07e4a8346e4c9c6f486f0371003
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust@sha256:63ebfd8f1dbd74a102a3ca3b947dc377e80b512fcefa2bf77fcba652e7e5f43f
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust@sha256:6c2c7707bd71bfec6e45d71e5219b0cab4e555bb5d8ed502ed68e3e5a6a118d5
ghcr.io/xangelix/imageyard/arch/dev/rust-common@sha256:3e3c9e6dafae0177b2c22c3482f76f104a5d9aaf9f821af54e49f61d2ba58b2d
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common@sha256:ec454f9566b792529c93f0c711e0aee5aaba2e5f97aede10ed29c75589433c68
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common@sha256:2722aa35d1669ff00b15e54cff55d36d416fbbfd22930278e11fe9351e51746d
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common@sha256:c302fb80b417c1f5e0a473df113fb8518cbdc504de167c0a339f71ab4cad645a
ghcr.io/xangelix/imageyard/arch/dev/rust-common/code-server@sha256:257f22f7b7c90d7af4c06816dc53d6095a79f9712c534116503327fea832a2c1
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common/code-server@sha256:b50d3c4edea699697ae141b5bfbb6c02043f89dba7f98edf6d01fea1d90271f4
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common/code-server@sha256:35658f8beafc42e709c473c05ba969cbec4a968456f91e34e38ee70c6c65e834
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common/code-server@sha256:c80b8fe8a6a314502f9ab32db8b5cc0c1b1687ec87840ac67bcdb6d2b98c9dca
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
