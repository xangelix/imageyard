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
| [`arch/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fbase) | `latest`, `2026-12-18` | `sha256:2752bf5a4069` | 135.7 MiB | 2026-12-18 |
| [`cachyos/v3/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fbase) | `latest`, `2026-12-18` | `sha256:6d583c8e68db` | 248.3 MiB | 2026-12-18 |
| [`cachyos/v4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fbase) | `latest`, `2026-12-18` | `sha256:bd73a121996e` | 247.5 MiB | 2026-12-18 |
| [`cachyos/znver4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fbase) | `latest`, `2026-12-18` | `sha256:c8e962d24a96` | 245.3 MiB | 2026-12-18 |

### Linux — Vulkan & Inference

Minimal headless Vulkan runtimes and compile-once inference images (`llama.cpp`, `whisper.cpp`, `transcribe.cpp`, and batch job runner).

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan) | `latest`, `2026-12-18` | `sha256:66fd7f0fc52d` | 210.1 MiB | 2026-12-18 |
| [`cachyos/v3/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan) | `latest`, `2026-12-18` | `sha256:c54957504bfa` | 325.7 MiB | 2026-12-18 |
| [`cachyos/v4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan) | `latest`, `2026-12-18` | `sha256:b31aa63e04a6` | 343.7 MiB | 2026-12-18 |
| [`cachyos/znver4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan) | `latest`, `2026-12-18` | `sha256:acfe2b89f2f1` | 344.0 MiB | 2026-12-18 |
| [`arch/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-18-4474dd2`, `2026-12-18`, `4474dd2` | `sha256:4d51ce95e726` | 236.3 MiB | 2026-12-18 |
| [`cachyos/v3/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-18-4474dd2`, `2026-12-18`, `4474dd2` | `sha256:35559ec72d89` | 351.9 MiB | 2026-12-18 |
| [`cachyos/v4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-18-4474dd2`, `2026-12-18`, `4474dd2` | `sha256:14e8a60b8f96` | 369.9 MiB | 2026-12-18 |
| [`cachyos/znver4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-18-4474dd2`, `2026-12-18`, `4474dd2` | `sha256:f8d4e94cf656` | 370.2 MiB | 2026-12-18 |
| [`arch/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-18-c331e9c`, `2026-12-18`, `c331e9c` | `sha256:c419a5dd42ff` | 232.9 MiB | 2026-12-18 |
| [`cachyos/v3/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-18-c331e9c`, `2026-12-18`, `c331e9c` | `sha256:6329a7dea5cd` | 348.5 MiB | 2026-12-18 |
| [`cachyos/v4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-18-c331e9c`, `2026-12-18`, `c331e9c` | `sha256:c1bf686806e9` | 366.5 MiB | 2026-12-18 |
| [`cachyos/znver4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-18-c331e9c`, `2026-12-18`, `c331e9c` | `sha256:9279aa34ab83` | 366.8 MiB | 2026-12-18 |
| [`arch/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-18-fcdf11c`, `2026-12-18`, `fcdf11c` | `sha256:4b7159351bc3` | 234.4 MiB | 2026-12-18 |
| [`cachyos/v3/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-18-fcdf11c`, `2026-12-18`, `fcdf11c` | `sha256:4b2042415958` | 349.9 MiB | 2026-12-18 |
| [`cachyos/v4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-18-fcdf11c`, `2026-12-18`, `fcdf11c` | `sha256:cb14defebc1a` | 367.9 MiB | 2026-12-18 |
| [`cachyos/znver4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-18-fcdf11c`, `2026-12-18`, `fcdf11c` | `sha256:22e428b3582c` | 368.2 MiB | 2026-12-18 |
| [`arch/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-18-35690db`, `2026-12-18`, `35690db` | `sha256:b9795bc0bfff` | 399.0 MiB | 2026-12-18 |
| [`cachyos/v3/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-18-35690db`, `2026-12-18`, `35690db` | `sha256:4474eb8f0294` | 534.0 MiB | 2026-12-18 |
| [`cachyos/v4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-18-35690db`, `2026-12-18`, `35690db` | `sha256:18ed16737460` | 699.1 MiB | 2026-12-18 |
| [`cachyos/znver4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-18-35690db`, `2026-12-18`, `35690db` | `sha256:47a8b492f392` | 702.7 MiB | 2026-12-18 |

### Linux — Dev, ROCm, Rust & IDE

Interactive development environments (`tux` user, `base-devel`, Chaotic-AUR, `paru`), AMD ROCm + PyTorch, Rust toolchains, and `code-server`.

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev) | `latest`, `2026-12-18` | `sha256:eb6672a10824` | 332.1 MiB | 2026-12-18 |
| [`cachyos/v3/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev) | `latest`, `2026-12-18` | `sha256:4d5a7bce39c5` | 456.5 MiB | 2026-12-18 |
| [`cachyos/v4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev) | `latest`, `2026-12-18` | `sha256:f45fb5234e65` | 633.6 MiB | 2026-12-18 |
| [`cachyos/znver4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev) | `latest`, `2026-12-18` | `sha256:31fb74ac5f80` | 640.3 MiB | 2026-12-18 |
| [`arch/rocm`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Frocm) | `latest`, `2026-12-18` | `sha256:c7a929dce6c5` | 11.68 GiB | 2026-12-18 |
| [`arch/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust) | `latest`, `2026-12-18` | `sha256:a6efe5bd1ab5` | 1.25 GiB | 2026-12-18 |
| [`cachyos/v3/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust) | `latest`, `2026-12-18` | `sha256:16e52a493540` | 1.37 GiB | 2026-12-18 |
| [`cachyos/v4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust) | `latest`, `2026-12-18` | `sha256:2b485bf42b10` | 1.55 GiB | 2026-12-18 |
| [`cachyos/znver4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust) | `latest`, `2026-12-18` | `sha256:56954f464f73` | 1.55 GiB | 2026-12-18 |
| [`arch/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common) | `latest`, `2026-12-18` | `sha256:6a0a6ae021b8` | 2.11 GiB | 2026-12-18 |
| [`cachyos/v3/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common) | `latest`, `2026-12-18` | `sha256:fbe464501f2b` | 2.25 GiB | 2026-12-18 |
| [`cachyos/v4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common) | `latest`, `2026-12-18` | `sha256:cf7aa8453d97` | 2.80 GiB | 2026-12-18 |
| [`cachyos/znver4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common) | `latest`, `2026-12-18` | `sha256:479d49ac1ad6` | 2.78 GiB | 2026-12-18 |
| [`arch/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-18` | `sha256:35b51ff993c4` | 2.74 GiB | 2026-12-18 |
| [`cachyos/v3/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-18` | `sha256:801862c73085` | 2.88 GiB | 2026-12-18 |
| [`cachyos/v4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-18` | `sha256:4853ec01991f` | 3.43 GiB | 2026-12-18 |
| [`cachyos/znver4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-18` | `sha256:b974dd066e44` | 3.44 GiB | 2026-12-18 |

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
ghcr.io/xangelix/imageyard/arch/base@sha256:2752bf5a4069cdf5d5feaabb98025db20c5bae140254e589ab9db92a913ef41c
ghcr.io/xangelix/imageyard/cachyos/v3/base@sha256:6d583c8e68dbeb6a089b7c22a8218cb5ad6af75a65ede2c27db740fe42ce2dd3
ghcr.io/xangelix/imageyard/cachyos/v4/base@sha256:bd73a121996e309dcf23ddce1328c4680885fa5dd2595585a30e0da3e7b2b58e
ghcr.io/xangelix/imageyard/cachyos/znver4/base@sha256:c8e962d24a96ebbbdd96df1365fa082da33a7ceaf0324c9c36ac2e9357bcc4c6
ghcr.io/xangelix/imageyard/arch/vulkan@sha256:66fd7f0fc52da121954968ec9ce629ced510c0e4c877ac9440417dc78ba6145a
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan@sha256:c54957504bfac42158b41a1dbea518c7efe23f25c7425ae4b9223f192df174ba
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan@sha256:b31aa63e04a64740fce61e08f5425103357dd9a77c51bbc504ca6700ea3ab7fc
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan@sha256:acfe2b89f2f180060740e05e1b42932ec7bbcd9aba45d139e7c1ec684f675355
ghcr.io/xangelix/imageyard/arch/vulkan/llamacpp@sha256:4d51ce95e7263748a1ddedc25c88c56e9ead32f11fd2a75f9a9d779f203b914c
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/llamacpp@sha256:35559ec72d8971e2e6e412c284598cc08df1d78a380af43aca26da7f9338804c
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/llamacpp@sha256:14e8a60b8f96f527222cc0ef159c8430649998a52d21a29abb41436136618c26
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/llamacpp@sha256:f8d4e94cf6568b42dc8528ef8beb7bd76d2d56135d0093f2fbbb8733bad7cdcc
ghcr.io/xangelix/imageyard/arch/vulkan/whispercpp@sha256:c419a5dd42ff28a92d3daddc25eb4ecd3a04e52d22ce08a8b55f025bcdd69691
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/whispercpp@sha256:6329a7dea5cd523f3dea948d47b15d84a76465b0b7767e96e0ce196d4309598f
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/whispercpp@sha256:c1bf686806e96d4d074c5384a6e4a411b6dcb286823075e49fbcd77954296355
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/whispercpp@sha256:9279aa34ab837e210f7cb5f77b9e227a968b6d9c8d96770e2d89f9cc6c6389e5
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp@sha256:4b7159351bc3ee0a1767a6e245c383608c777806815c738d4fa3d7b87abc5c6a
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp@sha256:4b2042415958ca3ea6b3f6a1191db92e833948f020798c4343d03d4eb542cbf7
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp@sha256:cb14defebc1a050e01b194aed49e6c3e8ad3e08fe7e26ecc7f510a924d6511e7
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp@sha256:22e428b3582cb3e006f15c5c308aee70fd25ad1d90565a993deb5cafa6157900
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp/jobs@sha256:b9795bc0bfff71243d635035a523c227c2f015208a9cc9741bd9bb117e4cf9c4
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp/jobs@sha256:4474eb8f0294163030c6b2f5d6d57694001ec763d845af6cf6bdc276eb95e678
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp/jobs@sha256:18ed1673746098e6118b84dd2843ad80c6e4d41b6029425ead91efad40ba7bf4
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp/jobs@sha256:47a8b492f3922ead34c3707d6a1dcbd426250dcd753a413a4f37146468967eac
ghcr.io/xangelix/imageyard/arch/dev@sha256:eb6672a10824a0e1408b7bacf5c28d976e0e651f082a127b1604250e317e0d52
ghcr.io/xangelix/imageyard/cachyos/v3/dev@sha256:4d5a7bce39c50237465772658f6ad7436be278b2906b3334453b475e9b2501f8
ghcr.io/xangelix/imageyard/cachyos/v4/dev@sha256:f45fb5234e65c92e311f85c219e313ae9ca9471e20c399bd29631a6481ada419
ghcr.io/xangelix/imageyard/cachyos/znver4/dev@sha256:31fb74ac5f800eef37da60ff9cf41106bc5c6eeddc49bc55d7dbcdb9548ed81e
ghcr.io/xangelix/imageyard/arch/rocm@sha256:c7a929dce6c5dd969c525253f373ae403a3361290e4a87ef90f67e1b902ea751
ghcr.io/xangelix/imageyard/arch/dev/rust@sha256:a6efe5bd1ab5cac1fba74a86189db404b06c3cd05f770ed570dc0c384d019ab1
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust@sha256:16e52a493540e55085d518634d0eb416cfbb9ba17a4c95042533196b2ae87f6f
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust@sha256:2b485bf42b104e10cf08eaa8d75db2e3eda159ba30b3f3e585f32125b13eccdd
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust@sha256:56954f464f73c5dcdb4f104518b2432434c08753f2f8c2eb73217b6a46dd17ac
ghcr.io/xangelix/imageyard/arch/dev/rust-common@sha256:6a0a6ae021b8f7ced02cfdb9e5854307f714eae25ee9367559ee2bc0712d2d0b
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common@sha256:fbe464501f2be492812a3adff8684660f787a34fa16c49d3eedd2747d7201761
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common@sha256:cf7aa8453d97b7da60833fa3f45d7c2e2df23b1283c08fb470cc7f9d310103af
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common@sha256:479d49ac1ad62999a4fa11c6f921d9da98cfb24de569c2be4111c1a1d53fab2d
ghcr.io/xangelix/imageyard/arch/dev/rust-common/code-server@sha256:35b51ff993c4d4162f099dcbca10ff1ce18b251d6c72aac4067bfea06e371494
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common/code-server@sha256:801862c73085dcd9a528ab691422c9f4f4969820d383c6a98a864777216f619f
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common/code-server@sha256:4853ec01991f0b21c847ebed9aa9c73dd453a33114e14aea1492d24d68922f7f
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common/code-server@sha256:b974dd066e4417a47ab247e3fffa45f8929e4b2bbf58856943cc85dde40de602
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
