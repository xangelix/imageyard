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
| [`arch/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fbase) | `latest`, `2026-12-30` | `sha256:80d0bf32352e` | 133.3 MiB | 2026-12-30 |
| [`cachyos/v3/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fbase) | `latest`, `2026-12-30` | `sha256:5b9ff4a41466` | 240.6 MiB | 2026-12-30 |
| [`cachyos/v4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fbase) | `latest`, `2026-12-30` | `sha256:5839d31b4145` | 238.8 MiB | 2026-12-30 |
| [`cachyos/znver4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fbase) | `latest`, `2026-12-30` | `sha256:06c9ccac6768` | 238.0 MiB | 2026-12-30 |

### Linux — Vulkan & Inference

Minimal headless Vulkan runtimes and compile-once inference images (`llama.cpp`, `whisper.cpp`, `transcribe.cpp`, and batch job runner).

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan) | `latest`, `2026-12-30` | `sha256:b12fcbdd7ca2` | 207.7 MiB | 2026-12-30 |
| [`cachyos/v3/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan) | `latest`, `2026-12-30` | `sha256:eb84cea0f7e1` | 318.1 MiB | 2026-12-30 |
| [`cachyos/v4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan) | `latest`, `2026-12-30` | `sha256:910f0e5fec30` | 340.2 MiB | 2026-12-30 |
| [`cachyos/znver4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan) | `latest`, `2026-12-30` | `sha256:d8de86da0a49` | 337.9 MiB | 2026-12-30 |
| [`arch/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-30-533fce6`, `2026-12-30`, `533fce6` | `sha256:2a3c2d3e8755` | 234.2 MiB | 2026-12-30 |
| [`cachyos/v3/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-30-533fce6`, `2026-12-30`, `533fce6` | `sha256:5406a6b5b0f7` | 344.6 MiB | 2026-12-30 |
| [`cachyos/v4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-30-533fce6`, `2026-12-30`, `533fce6` | `sha256:edbc17b25419` | 366.7 MiB | 2026-12-30 |
| [`cachyos/znver4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-30-533fce6`, `2026-12-30`, `533fce6` | `sha256:76cd7b661b02` | 364.4 MiB | 2026-12-30 |
| [`arch/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-30-c331e9c`, `2026-12-30`, `c331e9c` | `sha256:0eefd67acd47` | 230.5 MiB | 2026-12-30 |
| [`cachyos/v3/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-30-c331e9c`, `2026-12-30`, `c331e9c` | `sha256:93157676803e` | 341.0 MiB | 2026-12-30 |
| [`cachyos/v4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-30-c331e9c`, `2026-12-30`, `c331e9c` | `sha256:1fb33976b85a` | 363.0 MiB | 2026-12-30 |
| [`cachyos/znver4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-30-c331e9c`, `2026-12-30`, `c331e9c` | `sha256:a845cf86e20f` | 360.8 MiB | 2026-12-30 |
| [`arch/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-30-fcdf11c`, `2026-12-30`, `fcdf11c` | `sha256:ae4e5428e9fd` | 231.9 MiB | 2026-12-30 |
| [`cachyos/v3/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-30-fcdf11c`, `2026-12-30`, `fcdf11c` | `sha256:73f36c27201e` | 342.4 MiB | 2026-12-30 |
| [`cachyos/v4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-30-fcdf11c`, `2026-12-30`, `fcdf11c` | `sha256:71f14685ff76` | 364.4 MiB | 2026-12-30 |
| [`cachyos/znver4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-30-fcdf11c`, `2026-12-30`, `fcdf11c` | `sha256:a04f941f6f3b` | 362.2 MiB | 2026-12-30 |
| [`arch/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-30-34b41b2`, `2026-12-30`, `34b41b2` | `sha256:eb96a3abe203` | 396.8 MiB | 2026-12-30 |
| [`cachyos/v3/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-30-34b41b2`, `2026-12-30`, `34b41b2` | `sha256:1809da2a426c` | 526.6 MiB | 2026-12-30 |
| [`cachyos/v4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-30-34b41b2`, `2026-12-30`, `34b41b2` | `sha256:4a690cf21a14` | 703.9 MiB | 2026-12-30 |
| [`cachyos/znver4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-30-34b41b2`, `2026-12-30`, `34b41b2` | `sha256:a1b7c86db5a3` | 698.1 MiB | 2026-12-30 |

### Linux — Dev, ROCm, Rust & IDE

Interactive development environments (`tux` user, `base-devel`, Chaotic-AUR, `paru`), AMD ROCm + PyTorch, Rust toolchains, and `code-server`.

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev) | `latest`, `2026-12-30` | `sha256:60ad26121387` | 331.7 MiB | 2026-12-30 |
| [`cachyos/v3/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev) | `latest`, `2026-12-30` | `sha256:4867981e04d5` | 452.5 MiB | 2026-12-30 |
| [`cachyos/v4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev) | `latest`, `2026-12-30` | `sha256:edab3bd40fbc` | 642.4 MiB | 2026-12-30 |
| [`cachyos/znver4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev) | `latest`, `2026-12-30` | `sha256:2787a0e01593` | 638.9 MiB | 2026-12-30 |
| [`arch/rocm`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Frocm) | `latest`, `2026-12-30` | `sha256:b9523b674875` | 12.06 GiB | 2026-12-30 |
| [`arch/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust) | `latest`, `2026-12-30` | `sha256:277b4e683853` | 1.25 GiB | 2026-12-30 |
| [`cachyos/v3/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust) | `latest`, `2026-12-30` | `sha256:a1457f6361c1` | 1.37 GiB | 2026-12-30 |
| [`cachyos/v4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust) | `latest`, `2026-12-30` | `sha256:1beba7551c61` | 1.56 GiB | 2026-12-30 |
| [`cachyos/znver4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust) | `latest`, `2026-12-30` | `sha256:5e3ca96eff28` | 1.55 GiB | 2026-12-30 |
| [`arch/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common) | `latest`, `2026-12-30` | `sha256:5c2bfe5bd6e9` | 2.12 GiB | 2026-12-30 |
| [`cachyos/v3/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common) | `latest`, `2026-12-30` | `sha256:74e250ab6634` | 2.25 GiB | 2026-12-30 |
| [`cachyos/v4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common) | `latest`, `2026-12-29` | `sha256:faaa403197f5` | 2.81 GiB | 2026-12-29 |
| [`cachyos/znver4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common) | `latest`, `2026-12-30` | `sha256:1219f6aa7a92` | 2.82 GiB | 2026-12-30 |
| [`arch/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-30` | `sha256:57c5db1570cc` | 2.75 GiB | 2026-12-30 |
| [`cachyos/v3/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-30` | `sha256:b05a89a4d494` | 2.88 GiB | 2026-12-30 |
| [`cachyos/v4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-30` | `sha256:82fc11c8ca70` | 3.45 GiB | 2026-12-30 |
| [`cachyos/znver4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-30` | `sha256:6fe6ea133d4f` | 3.46 GiB | 2026-12-30 |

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
ghcr.io/xangelix/imageyard/arch/base@sha256:80d0bf32352ed62a19124f3e3d6f06799a9dda80b74971354f308ab56e7281cb
ghcr.io/xangelix/imageyard/cachyos/v3/base@sha256:5b9ff4a414666afa7fbc7f6fdd1919f96a432d625e4931ace9dd65c598662777
ghcr.io/xangelix/imageyard/cachyos/v4/base@sha256:5839d31b41459345638b535455211481aab1baca6721dddbeed34f89bc38c97f
ghcr.io/xangelix/imageyard/cachyos/znver4/base@sha256:06c9ccac67687c88b527249f24ea3c2939d6acedd5b18c6ca576afdf45787c0a
ghcr.io/xangelix/imageyard/arch/vulkan@sha256:b12fcbdd7ca240a2fef2daf6b284e730c9ac2b8bbf7afdddf90a76cb41b5ecc1
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan@sha256:eb84cea0f7e17233e7dd4c39161c580ba31261938d31fc7b0ef14c3586fc4ac2
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan@sha256:910f0e5fec30be2c1438e233e6173409ca126d7694cd89dc58f89f9bfe798549
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan@sha256:d8de86da0a497b82fffd5f1cf5448c12a2e11a9d94ba3eceeacffcbdc245e5b9
ghcr.io/xangelix/imageyard/arch/vulkan/llamacpp@sha256:2a3c2d3e8755c134d62d649322d6856ca6eb82799dfc3c2ec1b49e20895efa27
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/llamacpp@sha256:5406a6b5b0f74c2936f53e24e8ff62cd3ab08d6adff538c56ae5f6a986cedeba
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/llamacpp@sha256:edbc17b2541900b1b6d4da565a64162bd8a5f557f1dfc562054af16dc4257cf8
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/llamacpp@sha256:76cd7b661b0260208501356cd0d97f4aaf2fa0753b38b17a41fd618b4df040b2
ghcr.io/xangelix/imageyard/arch/vulkan/whispercpp@sha256:0eefd67acd471803249066e703a200614a416dfa784bcc89c71136ccf32871fe
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/whispercpp@sha256:93157676803e479cac7fa49e33a62e1ea4ce45a43f17fa396c253feb71d8db06
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/whispercpp@sha256:1fb33976b85a4ea8b55da9a279f2fb8204077efcdb467406edbed0a0be9fdbc2
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/whispercpp@sha256:a845cf86e20f0dafc8b0f1e5e4f93795557f197fe11a8107189445fcb09c0358
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp@sha256:ae4e5428e9fd07aabe008e9b1f46c5a76d24192ce36e2a40229d021250cc68e8
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp@sha256:73f36c27201e26126071579473afdf81630c7d87b6fb1ca241d14c891ca4efef
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp@sha256:71f14685ff7692b33c89998071015e57592f49d28a2456e35caa971c3f475788
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp@sha256:a04f941f6f3b57becff38076ad176cee6aa952bdf8f98709bde4f4bd9fa47fa7
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp/jobs@sha256:eb96a3abe2030cb8f5a41a1ae38acfdd9c084ee64061ef7d2371b3aac386080a
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp/jobs@sha256:1809da2a426c3e733601deaf0b9971632142581734268aa3e1c470ddbfb3bcdf
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp/jobs@sha256:4a690cf21a14b105668a0c7836a831f0279224652336356967c7c139f282c7f9
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp/jobs@sha256:a1b7c86db5a348de8dab3a821d1c1ff481ea00a7151d9193740c4f98dd171b39
ghcr.io/xangelix/imageyard/arch/dev@sha256:60ad261213871a5d629334db67688d07d28ed8d5f5481676fafbb4bfaa038c88
ghcr.io/xangelix/imageyard/cachyos/v3/dev@sha256:4867981e04d5814eef07f5cecee991eb29a1fca85003c103624ed7d04526ec45
ghcr.io/xangelix/imageyard/cachyos/v4/dev@sha256:edab3bd40fbc5d80ab45b5099283d126ff2111511f02679fb9c18b1061088864
ghcr.io/xangelix/imageyard/cachyos/znver4/dev@sha256:2787a0e0159302cb4ead048520217f77f479098c5ff6910a0dc927ae23e227cc
ghcr.io/xangelix/imageyard/arch/rocm@sha256:b9523b674875632e6f87385fe9f93e063662ef83a974b2d95c91c95904d110ee
ghcr.io/xangelix/imageyard/arch/dev/rust@sha256:277b4e683853870e9ce81edc39ec8d2aa4e8dcddc97a8766b3216858d34db48c
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust@sha256:a1457f6361c1b150408973b4eb46a68095bdcee7b7dc0bdc11eb0f98c4f0318b
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust@sha256:1beba7551c6172c20a77dd170864613178d2e4e138435b6cef487a5288866171
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust@sha256:5e3ca96eff2868f98b184d0efe105d451b1fa8aa62c397cc2651d08b8f5a6b39
ghcr.io/xangelix/imageyard/arch/dev/rust-common@sha256:5c2bfe5bd6e93d2c3be0a48ec30267b50bb0d3da1a1d04eeb6d3c43578f32b8b
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common@sha256:74e250ab6634eb0cf4e20e6a5bf5b29910b8cedeb575d5307c5e1480b86447f8
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common@sha256:faaa403197f51bc43a9ee7633a39e5896fe590c41ef7071af5cc1f9d31f32336
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common@sha256:1219f6aa7a929d24e343fd27cf41448cf8d38f8d0bde2c2b58b069aefe3456d4
ghcr.io/xangelix/imageyard/arch/dev/rust-common/code-server@sha256:57c5db1570cc1bcac443a1002faaafd9e64eebae3dbf06a9c6ce63789ed30a9d
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common/code-server@sha256:b05a89a4d494d5fcf08d675e33dc00e329baf3357fbf959500062f3a0e38aa28
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common/code-server@sha256:82fc11c8ca7013ad44d7c7b3489d9b03e2f65d9154b908035ec9e2f8e4acdc45
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common/code-server@sha256:6fe6ea133d4fa75a0f5d112b486118d15bc7c9d178b688473e4edf621e1d0e8d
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
