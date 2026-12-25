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
| [`arch/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fbase) | `latest`, `2026-12-25` | `sha256:89e760438e11` | 151.2 MiB | 2026-12-25 |
| [`cachyos/v3/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fbase) | `latest`, `2026-12-25` | `sha256:428da3d8f407` | 258.5 MiB | 2026-12-25 |
| [`cachyos/v4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fbase) | `latest`, `2026-12-25` | `sha256:e2f12a82f5f3` | 257.7 MiB | 2026-12-25 |
| [`cachyos/znver4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fbase) | `latest`, `2026-12-25` | `sha256:a0e7c547846e` | 255.6 MiB | 2026-12-25 |

### Linux — Vulkan & Inference

Minimal headless Vulkan runtimes and compile-once inference images (`llama.cpp`, `whisper.cpp`, `transcribe.cpp`, and batch job runner).

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan) | `latest`, `2026-12-25` | `sha256:d6f98f9b07b7` | 225.6 MiB | 2026-12-25 |
| [`cachyos/v3/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan) | `latest`, `2026-12-25` | `sha256:516223126f20` | 336.1 MiB | 2026-12-25 |
| [`cachyos/v4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan) | `latest`, `2026-12-25` | `sha256:fc280017a1cd` | 357.0 MiB | 2026-12-25 |
| [`cachyos/znver4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan) | `latest`, `2026-12-25` | `sha256:6a4e19dabf4e` | 354.3 MiB | 2026-12-25 |
| [`arch/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-25-5090ef2`, `2026-12-25`, `5090ef2` | `sha256:6ee9565b3836` | 252.0 MiB | 2026-12-25 |
| [`cachyos/v3/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-25-5090ef2`, `2026-12-25`, `5090ef2` | `sha256:d0ff8d639262` | 362.5 MiB | 2026-12-25 |
| [`cachyos/v4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-25-5090ef2`, `2026-12-25`, `5090ef2` | `sha256:096f152df275` | 383.5 MiB | 2026-12-25 |
| [`cachyos/znver4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-25-5090ef2`, `2026-12-25`, `5090ef2` | `sha256:cef3b6e45685` | 380.8 MiB | 2026-12-25 |
| [`arch/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-25-c331e9c`, `2026-12-25`, `c331e9c` | `sha256:205f7b2bf5d3` | 248.4 MiB | 2026-12-25 |
| [`cachyos/v3/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-25-c331e9c`, `2026-12-25`, `c331e9c` | `sha256:96df916bcd85` | 358.9 MiB | 2026-12-25 |
| [`cachyos/v4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-25-c331e9c`, `2026-12-25`, `c331e9c` | `sha256:cc2bf45955e2` | 379.9 MiB | 2026-12-25 |
| [`cachyos/znver4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-25-c331e9c`, `2026-12-25`, `c331e9c` | `sha256:5bc695cac086` | 377.2 MiB | 2026-12-25 |
| [`arch/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-25-fcdf11c`, `2026-12-25`, `fcdf11c` | `sha256:058714215c14` | 249.8 MiB | 2026-12-25 |
| [`cachyos/v3/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-25-fcdf11c`, `2026-12-25`, `fcdf11c` | `sha256:602d921fedfc` | 360.3 MiB | 2026-12-25 |
| [`cachyos/v4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-25-fcdf11c`, `2026-12-25`, `fcdf11c` | `sha256:18fa381eda9c` | 381.3 MiB | 2026-12-25 |
| [`cachyos/znver4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-25-fcdf11c`, `2026-12-25`, `fcdf11c` | `sha256:7cb47d771e75` | 378.6 MiB | 2026-12-25 |
| [`arch/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-25-34b41b2`, `2026-12-25`, `34b41b2` | `sha256:297193497a18` | 414.7 MiB | 2026-12-25 |
| [`cachyos/v3/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-25-34b41b2`, `2026-12-25`, `34b41b2` | `sha256:60bb8e5adb0f` | 544.6 MiB | 2026-12-25 |
| [`cachyos/v4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-25-34b41b2`, `2026-12-25`, `34b41b2` | `sha256:2a318eae81f2` | 721.8 MiB | 2026-12-25 |
| [`cachyos/znver4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-25-34b41b2`, `2026-12-25`, `34b41b2` | `sha256:573b547afd92` | 714.8 MiB | 2026-12-25 |

### Linux — Dev, ROCm, Rust & IDE

Interactive development environments (`tux` user, `base-devel`, Chaotic-AUR, `paru`), AMD ROCm + PyTorch, Rust toolchains, and `code-server`.

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev) | `latest`, `2026-12-25` | `sha256:e13bb90ad4d5` | 349.6 MiB | 2026-12-25 |
| [`cachyos/v3/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev) | `latest`, `2026-12-25` | `sha256:2dbf1e329e10` | 470.4 MiB | 2026-12-25 |
| [`cachyos/v4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev) | `latest`, `2026-12-25` | `sha256:95fddfccec44` | 660.3 MiB | 2026-12-25 |
| [`cachyos/znver4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev) | `latest`, `2026-12-25` | `sha256:57fa119df87f` | 656.8 MiB | 2026-12-25 |
| [`arch/rocm`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Frocm) | `latest`, `2026-12-25` | `sha256:86cea99cfb85` | 12.08 GiB | 2026-12-25 |
| [`arch/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust) | `latest`, `2026-12-25` | `sha256:a8aeb3e58bbe` | 1.27 GiB | 2026-12-25 |
| [`cachyos/v3/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust) | `latest`, `2026-12-25` | `sha256:8aa00ba9a8c3` | 1.39 GiB | 2026-12-25 |
| [`cachyos/v4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust) | `latest`, `2026-12-25` | `sha256:b5f928c97d27` | 1.57 GiB | 2026-12-25 |
| [`cachyos/znver4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust) | `latest`, `2026-12-25` | `sha256:4112e3310a25` | 1.57 GiB | 2026-12-25 |
| [`arch/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common) | `latest`, `2026-12-25` | `sha256:9173fb58815b` | 2.14 GiB | 2026-12-25 |
| [`cachyos/v3/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common) | `latest`, `2026-12-25` | `sha256:50501f219d27` | 2.27 GiB | 2026-12-25 |
| [`cachyos/v4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common) | `latest`, `2026-12-25` | `sha256:328d0c3f39ba` | 2.83 GiB | 2026-12-25 |
| [`cachyos/znver4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common) | `latest`, `2026-12-25` | `sha256:ce0c1f9188fb` | 2.82 GiB | 2026-12-25 |
| [`arch/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-25` | `sha256:2fa0e33161a2` | 2.77 GiB | 2026-12-25 |
| [`cachyos/v3/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-25` | `sha256:bff1df7d9db0` | 2.90 GiB | 2026-12-25 |
| [`cachyos/v4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-25` | `sha256:bcc469dc778e` | 3.47 GiB | 2026-12-25 |
| [`cachyos/znver4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-25` | `sha256:f73dc9829e36` | 3.46 GiB | 2026-12-25 |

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
ghcr.io/xangelix/imageyard/arch/base@sha256:89e760438e11fc420d33c199d1dd157caaa243f6832c913d571cbe0e3b734da7
ghcr.io/xangelix/imageyard/cachyos/v3/base@sha256:428da3d8f4073a042acd3f3f01f3ac7ed982d1246b96c260ae03616dfc48534e
ghcr.io/xangelix/imageyard/cachyos/v4/base@sha256:e2f12a82f5f36168da5c81aa07ef73c7a0f4dba8a262efcf8bbcf6451befadbb
ghcr.io/xangelix/imageyard/cachyos/znver4/base@sha256:a0e7c547846edc3724760b359465c171e7ace51b3465c4c05eedd2229c893ef0
ghcr.io/xangelix/imageyard/arch/vulkan@sha256:d6f98f9b07b78672a224ba0d6817db55b6ad64d6ca94f61a244fea4c2d5a53ee
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan@sha256:516223126f202f876206cb6a6fd0c6c07a5d8524fa0b975d3c8aa005680f33a4
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan@sha256:fc280017a1cd3a5e09bd18788aa43bd02ba0e1e4b4ec7b0ae0f46cc7567e9a7c
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan@sha256:6a4e19dabf4e9372d2f44e8cb7dc81782ad13d62bf19b534a1a8a50ed6f4299d
ghcr.io/xangelix/imageyard/arch/vulkan/llamacpp@sha256:6ee9565b3836703a143ecfc5c410830aeddd10ed631f707fa2362d21964ad678
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/llamacpp@sha256:d0ff8d6392624b5018343fe6358e17c22ac67c2b89634d4b68408e7dfc99026c
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/llamacpp@sha256:096f152df275f9a6e535000f9339346ce55591d4093c8714d0a487884f0b4188
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/llamacpp@sha256:cef3b6e45685b58b523208293dd01746bd7c743dd8d63f38c8c1dc2048acd9d0
ghcr.io/xangelix/imageyard/arch/vulkan/whispercpp@sha256:205f7b2bf5d346056e6c2a8acbba914aaa803616bf0590480f0e6313c775218a
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/whispercpp@sha256:96df916bcd855326136bfee24dcf8ede6a1cb8eb3612690d46bb91441315edab
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/whispercpp@sha256:cc2bf45955e2e81b47d75f651dfcbcd865ad9599ae208848120f6b304de74291
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/whispercpp@sha256:5bc695cac086234957d107a9c4a1fd07dd6599c4ff90e941a68c58af6520da24
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp@sha256:058714215c14ce650ceced50a09f9beeb2cae2fc1a00f8abaab15537c457c957
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp@sha256:602d921fedfcc03701df6d9359ad27e8638985c9c03556cca79b30f6ab72ba5a
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp@sha256:18fa381eda9c9ee611d0e23b34563f6c37906abfc7c35093eeeef58b8a45efdd
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp@sha256:7cb47d771e75accbef4ced43b24f6348ae0b25db488420583da2dc351a333d35
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp/jobs@sha256:297193497a1801ff24979ba1fb9865c1868ee3bf45057be94c1d0ef53885b77f
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp/jobs@sha256:60bb8e5adb0f554a78724d9dfabb5b2d4cc2a4b294d6bc46672bec93c015824f
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp/jobs@sha256:2a318eae81f25f957d60bf3d97544dde9b2b1403b9d8208721f992a7e37eee29
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp/jobs@sha256:573b547afd9280a6282bddde623f55fce829fd3880af37391d3abd95d3bf368e
ghcr.io/xangelix/imageyard/arch/dev@sha256:e13bb90ad4d5a07870a01312bad1576629c7dba43aef9c229bdb8afc35438f99
ghcr.io/xangelix/imageyard/cachyos/v3/dev@sha256:2dbf1e329e1084cbf3bfd0d08050e14cdad502a9a1a3b12de0dd0e68f483e246
ghcr.io/xangelix/imageyard/cachyos/v4/dev@sha256:95fddfccec44908f97be635f9b5891123838e9ade3ad8dd52a813305021f713f
ghcr.io/xangelix/imageyard/cachyos/znver4/dev@sha256:57fa119df87f23cfdd07e213a4d46714f77db1a9d1620404d2079c0a9479d4ce
ghcr.io/xangelix/imageyard/arch/rocm@sha256:86cea99cfb8561e0c660d965c69e83ee6cae827d7f4452b8f406ce90fb8d5bce
ghcr.io/xangelix/imageyard/arch/dev/rust@sha256:a8aeb3e58bbec3ddf0c6eb1ad0cdccaaf0bad53b3ef28f6778700efe44df0f51
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust@sha256:8aa00ba9a8c3b9e20c3ab334fa28e9c8716fd503e451475ac377ae8abd4cc747
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust@sha256:b5f928c97d27b5a6afe8e128e0898d4f670277db65d6a4e36dca86c785a0bbf4
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust@sha256:4112e3310a25adc568df1cb28c8a529ed4d27ba3560c01d65ae413af23644b6b
ghcr.io/xangelix/imageyard/arch/dev/rust-common@sha256:9173fb58815b514a02e323fee83352672f4244e06deafc85e14bac09769dabea
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common@sha256:50501f219d278a88352683b3101dbca344d079ce53c9fbc5ffa13845efc454b7
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common@sha256:328d0c3f39bae55c1f582b5cf9771944832c4b84343dd768b8355b9e5673646e
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common@sha256:ce0c1f9188fb396f1c6ca463d3ab1f1be37e0036f004e70f3e1cc124292b609a
ghcr.io/xangelix/imageyard/arch/dev/rust-common/code-server@sha256:2fa0e33161a2b5ee4eac27ad43f1f506797ac064ed8047f8acfdb17d1bfc30c6
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common/code-server@sha256:bff1df7d9db08f5803e7dafcb8eaa52b7e9c7d9fd3c89d503864e24b2b60ba43
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common/code-server@sha256:bcc469dc778ee1e4d79898502acd5f3297fd31ade09a4efc407ff64df0652cee
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common/code-server@sha256:f73dc9829e3619fe74194150a97a7f6453915c79d03e3627f55b6744c210ac5f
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
