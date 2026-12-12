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
| [`arch/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fbase) | `latest`, `2026-12-12` | `sha256:d8565c1928e4` | 135.9 MiB | 2026-12-12 |
| [`cachyos/v3/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fbase) | `latest`, `2026-12-12` | `sha256:9c42a994e974` | 235.2 MiB | 2026-12-12 |
| [`cachyos/v4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fbase) | `latest`, `2026-12-12` | `sha256:57aa03fa7520` | 234.5 MiB | 2026-12-12 |
| [`cachyos/znver4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fbase) | `latest`, `2026-12-12` | `sha256:92f8fd653f9e` | 230.5 MiB | 2026-12-12 |

### Linux — Vulkan & Inference

Minimal headless Vulkan runtimes and compile-once inference images (`llama.cpp`, `whisper.cpp`, `transcribe.cpp`, and batch job runner).

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan) | `latest`, `2026-12-12` | `sha256:c35cedca5f55` | 218.2 MiB | 2026-12-12 |
| [`cachyos/v3/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan) | `latest`, `2026-12-12` | `sha256:4afa812f7b1b` | 312.5 MiB | 2026-12-12 |
| [`cachyos/v4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan) | `latest`, `2026-12-12` | `sha256:e2cc35eed5b3` | 339.5 MiB | 2026-12-12 |
| [`cachyos/znver4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan) | `latest`, `2026-12-12` | `sha256:11e1623d7734` | 338.5 MiB | 2026-12-12 |
| [`arch/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-12-87fc32a`, `2026-12-12`, `87fc32a` | `sha256:d0c207de7996` | 252.4 MiB | 2026-12-12 |
| [`cachyos/v3/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-12-87fc32a`, `2026-12-12`, `87fc32a` | `sha256:bb4de2edc33c` | 346.7 MiB | 2026-12-12 |
| [`cachyos/v4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-12-87fc32a`, `2026-12-12`, `87fc32a` | `sha256:eb72ddd00021` | 373.7 MiB | 2026-12-12 |
| [`cachyos/znver4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-12-87fc32a`, `2026-12-12`, `87fc32a` | `sha256:ebc05e4144d0` | 372.7 MiB | 2026-12-12 |
| [`arch/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-12-c331e9c`, `2026-12-12`, `c331e9c` | `sha256:1c920c746924` | 241.0 MiB | 2026-12-12 |
| [`cachyos/v3/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-12-c331e9c`, `2026-12-12`, `c331e9c` | `sha256:8253ef3a1e7c` | 335.3 MiB | 2026-12-12 |
| [`cachyos/v4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-12-c331e9c`, `2026-12-12`, `c331e9c` | `sha256:65bd3dcb703d` | 362.3 MiB | 2026-12-12 |
| [`cachyos/znver4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-12-c331e9c`, `2026-12-12`, `c331e9c` | `sha256:2279569be7fa` | 361.3 MiB | 2026-12-12 |
| [`arch/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-12-fcdf11c`, `2026-12-12`, `fcdf11c` | `sha256:f4ae8669b436` | 242.4 MiB | 2026-12-12 |
| [`cachyos/v3/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-12-fcdf11c`, `2026-12-12`, `fcdf11c` | `sha256:e83ae7b8f99e` | 336.8 MiB | 2026-12-12 |
| [`cachyos/v4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-12-fcdf11c`, `2026-12-12`, `fcdf11c` | `sha256:7767a3252ddc` | 363.7 MiB | 2026-12-12 |
| [`cachyos/znver4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-12-fcdf11c`, `2026-12-12`, `fcdf11c` | `sha256:7f69a8a87530` | 362.8 MiB | 2026-12-12 |
| [`arch/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-12-7c925d4`, `2026-12-12`, `7c925d4` | `sha256:af89c7a15f48` | 406.7 MiB | 2026-12-12 |
| [`cachyos/v3/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-12-7c925d4`, `2026-12-12`, `7c925d4` | `sha256:27c7d0461dbe` | 520.3 MiB | 2026-12-12 |
| [`cachyos/v4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-12-7c925d4`, `2026-12-12`, `7c925d4` | `sha256:2972b83c56f9` | 693.9 MiB | 2026-12-12 |
| [`cachyos/znver4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-12-7c925d4`, `2026-12-12`, `7c925d4` | `sha256:837b56de9cfb` | 693.7 MiB | 2026-12-12 |

### Linux — Dev, ROCm, Rust & IDE

Interactive development environments (`tux` user, `base-devel`, Chaotic-AUR, `paru`), AMD ROCm + PyTorch, Rust toolchains, and `code-server`.

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev) | `latest`, `2026-12-12` | `sha256:9b433b4e475a` | 332.5 MiB | 2026-12-12 |
| [`cachyos/v3/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev) | `latest`, `2026-12-12` | `sha256:ac9340da0d39` | 444.8 MiB | 2026-12-12 |
| [`cachyos/v4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev) | `latest`, `2026-12-12` | `sha256:7f2fa9bc9867` | 633.0 MiB | 2026-12-12 |
| [`cachyos/znver4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev) | `latest`, `2026-12-12` | `sha256:e2c1e0e4f469` | 627.4 MiB | 2026-12-12 |
| [`arch/rocm`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Frocm) | `latest`, `2026-12-12` | `sha256:895dbd1a288e` | 11.67 GiB | 2026-12-12 |
| [`arch/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust) | `latest`, `2026-12-12` | `sha256:824556146297` | 1.25 GiB | 2026-12-12 |
| [`cachyos/v3/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust) | `latest`, `2026-12-12` | `sha256:a08f0ad534f8` | 1.36 GiB | 2026-12-12 |
| [`cachyos/v4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust) | `latest`, `2026-12-12` | `sha256:c48156da7777` | 1.55 GiB | 2026-12-12 |
| [`cachyos/znver4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust) | `latest`, `2026-12-12` | `sha256:b9db1e2875e9` | 1.54 GiB | 2026-12-12 |
| [`arch/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common) | `latest`, `2026-12-12` | `sha256:daf1af7e548e` | 2.13 GiB | 2026-12-12 |
| [`cachyos/v3/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common) | `latest`, `2026-12-12` | `sha256:09ddccc8206d` | 2.24 GiB | 2026-12-12 |
| [`cachyos/v4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common) | `latest`, `2026-12-12` | `sha256:9047e82da763` | 2.79 GiB | 2026-12-12 |
| [`cachyos/znver4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common) | `latest`, `2026-12-12` | `sha256:1c3a6ec017e0` | 2.78 GiB | 2026-12-12 |
| [`arch/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-12` | `sha256:510ea00bd943` | 2.74 GiB | 2026-12-12 |
| [`cachyos/v3/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-12` | `sha256:b600d986a757` | 2.85 GiB | 2026-12-12 |
| [`cachyos/v4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-12` | `sha256:853a501c8114` | 3.40 GiB | 2026-12-12 |
| [`cachyos/znver4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-12` | `sha256:07748e7ea961` | 3.42 GiB | 2026-12-12 |

### Windows — MSVC & Rust (Server Core LTSC 2025)

Layered Windows Server Core LTSC 2025 containers built on `windows-2025`.

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`windows/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fwindows%2Fbase) | `latest`, `2026-12-12-c6ce190`, `2026-12-12` | `sha256:bf5bca824354` | 2.59 GiB | 2026-12-12 |
| [`windows/msvc`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fwindows%2Fmsvc) | `latest`, `2026-12-12-c6ce190`, `2026-12-12` | `sha256:81e0957e2ded` | 8.58 GiB | 2026-12-12 |
| [`windows/msvc/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fwindows%2Fmsvc%2Frust) | `latest`, `2026-12-12-c6ce190`, `2026-12-12` | `sha256:478c9b4b96e0` | 9.50 GiB | 2026-12-12 |
| [`windows/msvc/rust/common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fwindows%2Fmsvc%2Frust%2Fcommon) | `latest`, `2026-12-12-c6ce190`, `2026-12-12` | `sha256:d6b20f06d940` | 10.86 GiB | 2026-12-12 |

### macOS — Tart VM Images (Apple Silicon)

Offline-provisioned macOS 26 Tart VM images pushed as OCI artifacts (pull with `tart clone`).

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`macos-rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fmacos-rust) | `latest`, `2026-12-12-c6ce190`, `2026-12-12` | `sha256:99a87a2bc615` | 26.91 GiB | 2026-12-12 |

<details>
<summary>Full pinned digests (SHA-256)</summary>

```text
ghcr.io/xangelix/imageyard/arch/base@sha256:d8565c1928e4ef2f54be442f86332c6c63e47b8ce915928dab78ae2fc7dded1f
ghcr.io/xangelix/imageyard/cachyos/v3/base@sha256:9c42a994e9744bd14f88926f76f538a347deca5b824adba7acd16cc3545aef44
ghcr.io/xangelix/imageyard/cachyos/v4/base@sha256:57aa03fa7520f7edb43e9c676a9bee9a1a745e8ae803f338392a3828879ce6d5
ghcr.io/xangelix/imageyard/cachyos/znver4/base@sha256:92f8fd653f9e6d0cc9ef3d92455c00725a0c7b0130b11681ab9ab5950d134900
ghcr.io/xangelix/imageyard/arch/vulkan@sha256:c35cedca5f557d5fa3ddf887fcc695dfdfed8c0d154d5f6f79a6f04e113937f8
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan@sha256:4afa812f7b1b51a92c2a3f2b736f37259ca067cf4ab5a2e03f868f4bab15e226
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan@sha256:e2cc35eed5b304b8d37466a2e4004b5aff5e2329e21bc5277112f54e27e7dd34
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan@sha256:11e1623d773494930333a0e04499473c1de9d87c3f3f01781dabc2e80e570d77
ghcr.io/xangelix/imageyard/arch/vulkan/llamacpp@sha256:d0c207de79961c8f5d7ccae1a4bc76e3492a980a9337389870bcc017f7f73179
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/llamacpp@sha256:bb4de2edc33ceb7fdba132e036cd0cd7697c227227b67b3b9998259f57cb524e
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/llamacpp@sha256:eb72ddd00021248577217fbd495235bfcd3d8cd228aa57f1e66f5fc6556bf187
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/llamacpp@sha256:ebc05e4144d092b7d6c0a28bc7277979e04751f6991c7c4e79cc5ec0778370b4
ghcr.io/xangelix/imageyard/arch/vulkan/whispercpp@sha256:1c920c746924a2842595d1ec1ac5855ccb2be3447acb1a72ccc09e6a4dcbf7ec
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/whispercpp@sha256:8253ef3a1e7cbfae9aaaec0e3bc445cd96e93f87ac66d11130bf7ea0fc162fac
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/whispercpp@sha256:65bd3dcb703db96a212feb02ee7d26530456f3f19954b10fb2d389fbf9be2c02
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/whispercpp@sha256:2279569be7fa47d581f2cf9e7235b1902d61f0e0a1a0ddae9ee3a1c49ca40a88
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp@sha256:f4ae8669b436ef86fd770069bd0e15855bc4f5172537b168a18d8bcd99eeefb9
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp@sha256:e83ae7b8f99ec9986281d716937de6e11551eb8ab062a6352d6db8c0a83a9170
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp@sha256:7767a3252ddcf2532fbebed1ebd0fe1407343ab7790cf7e9c771cc25d99661ed
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp@sha256:7f69a8a87530c6deb952a8d7964ca7c65b61a4f63a8fed445a6fd482e2f2dbe2
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp/jobs@sha256:af89c7a15f483678346a84bbd6168e759517877f0026fbc4c6180f43574cadee
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp/jobs@sha256:27c7d0461dbe9d742f562d1c087f8d021eb1303453066f9728a91e0c52a32c68
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp/jobs@sha256:2972b83c56f9c266e31265a669025281b6a3d0eb8736dd4906b55a0513f18bf9
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp/jobs@sha256:837b56de9cfbd0cf4765ce6c3ddc2cfc3fda9da5f55e52c29a3d38ba0244a61a
ghcr.io/xangelix/imageyard/arch/dev@sha256:9b433b4e475a72f3d84325fb52a281e09c4e684acb4039f98151c316436660b0
ghcr.io/xangelix/imageyard/cachyos/v3/dev@sha256:ac9340da0d39a582cf69e03f26677ebbcf9c022934dfe2e2ae607a9dbd764304
ghcr.io/xangelix/imageyard/cachyos/v4/dev@sha256:7f2fa9bc9867e761795bdb183a0b68b41a6730808c1f65723af47d368975aa20
ghcr.io/xangelix/imageyard/cachyos/znver4/dev@sha256:e2c1e0e4f4691f9f06c13638625c1292a9747b406c0a29700b374be9783b9533
ghcr.io/xangelix/imageyard/arch/rocm@sha256:895dbd1a288ec5a09588419ab2e3df003b9a2f4ae46d61f95f69db87f46b44ed
ghcr.io/xangelix/imageyard/arch/dev/rust@sha256:8245561462971070ac62075559eb8126938d230587aabc312db2b528fdaac2f9
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust@sha256:a08f0ad534f8ae34342a68020a42fdd9ac1286d0c0f2a1e7c6c408da8022d7e1
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust@sha256:c48156da7777129db0688ca6c41d176b6ee1c8de3c66dadc22e43311ad8819c8
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust@sha256:b9db1e2875e9bedfbcaca5f99cf1d632d31c01dfd9a4664aa332323c5dfb11cf
ghcr.io/xangelix/imageyard/arch/dev/rust-common@sha256:daf1af7e548e04fa5051556cd731cf6d78c28b459fa213d6e98294ffa3c3a649
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common@sha256:09ddccc8206d058c43b73458096e55e21548afe46cd94dd80ac768739887dda3
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common@sha256:9047e82da7634e0b04ff08929b6c4f7bb61d07e243cd20d3da0acfe826d261bb
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common@sha256:1c3a6ec017e0075349d4fcf174f2e585fc27f286a65009fad8a1677b00ec3c7a
ghcr.io/xangelix/imageyard/arch/dev/rust-common/code-server@sha256:510ea00bd943186d834052ac2e8676cb680998385517146a455ec0de2f2fcdf4
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common/code-server@sha256:b600d986a75745a04e870a23049b461b02150e5b8ea290d147bb41c678874f27
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common/code-server@sha256:853a501c8114918f5cb37b05ec357ed09a9b51df421a213e484e2b5e70c060c9
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common/code-server@sha256:07748e7ea961fdaccda0771fc7f212a916cc7c620e90baf8ea2a862ec5cc0491
ghcr.io/xangelix/imageyard/windows/base@sha256:bf5bca824354739ac86f3b9e775c48b44f36420e2fa0056980c7aeccee29eec3
ghcr.io/xangelix/imageyard/windows/msvc@sha256:81e0957e2ded81fecf0c7e3d84d1abc9153f0b2fff833e4a9444af53cb7968f9
ghcr.io/xangelix/imageyard/windows/msvc/rust@sha256:478c9b4b96e0d4604e35b2a49e898b3f6ec5bd75870cf81a54411de4303c7c86
ghcr.io/xangelix/imageyard/windows/msvc/rust/common@sha256:d6b20f06d940f9613ece62ab57a5612cdc77b2e8da8d3ffd6bb5c8e52c6d190f
ghcr.io/xangelix/imageyard/macos-rust@sha256:99a87a2bc615ceafb4c4bf942c2cc838fc43b300f8153b82c6eab9f7a810618c
```

</details>
<!-- CATALOG:END -->

## License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
