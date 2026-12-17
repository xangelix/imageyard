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
| [`arch/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fbase) | `latest`, `2026-12-17` | `sha256:e340497ca6ef` | 135.7 MiB | 2026-12-17 |
| [`cachyos/v3/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fbase) | `latest`, `2026-12-17` | `sha256:d70eb2422eb9` | 248.3 MiB | 2026-12-17 |
| [`cachyos/v4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fbase) | `latest`, `2026-12-17` | `sha256:53d45491fe95` | 246.6 MiB | 2026-12-17 |
| [`cachyos/znver4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fbase) | `latest`, `2026-12-17` | `sha256:e6a38fddc6d6` | 243.7 MiB | 2026-12-17 |

### Linux — Vulkan & Inference

Minimal headless Vulkan runtimes and compile-once inference images (`llama.cpp`, `whisper.cpp`, `transcribe.cpp`, and batch job runner).

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan) | `latest`, `2026-12-17` | `sha256:e1b407d947bf` | 210.1 MiB | 2026-12-17 |
| [`cachyos/v3/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan) | `latest`, `2026-12-17` | `sha256:18c2181adfd0` | 325.6 MiB | 2026-12-17 |
| [`cachyos/v4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan) | `latest`, `2026-12-17` | `sha256:7206bfe84bc2` | 340.4 MiB | 2026-12-17 |
| [`cachyos/znver4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan) | `latest`, `2026-12-17` | `sha256:b12866ac45a8` | 345.4 MiB | 2026-12-17 |
| [`arch/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-17-4fd7910`, `2026-12-17`, `4fd7910` | `sha256:f948336a1643` | 236.2 MiB | 2026-12-17 |
| [`cachyos/v3/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-17-4fd7910`, `2026-12-17`, `4fd7910` | `sha256:a3030ca6153f` | 351.6 MiB | 2026-12-17 |
| [`cachyos/v4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-17-4fd7910`, `2026-12-17`, `4fd7910` | `sha256:b39dc86bcde6` | 366.5 MiB | 2026-12-17 |
| [`cachyos/znver4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-17-4fd7910`, `2026-12-17`, `4fd7910` | `sha256:fd3be976223c` | 371.5 MiB | 2026-12-17 |
| [`arch/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-17-c331e9c`, `2026-12-17`, `c331e9c` | `sha256:d62edf8c7c46` | 232.9 MiB | 2026-12-17 |
| [`cachyos/v3/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-17-c331e9c`, `2026-12-17`, `c331e9c` | `sha256:f78f9987b37e` | 348.4 MiB | 2026-12-17 |
| [`cachyos/v4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-17-c331e9c`, `2026-12-17`, `c331e9c` | `sha256:36f81bc4521e` | 363.2 MiB | 2026-12-17 |
| [`cachyos/znver4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-17-c331e9c`, `2026-12-17`, `c331e9c` | `sha256:ed5c0a3da123` | 368.3 MiB | 2026-12-17 |
| [`arch/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-17-fcdf11c`, `2026-12-17`, `fcdf11c` | `sha256:4a0faae70e43` | 234.4 MiB | 2026-12-17 |
| [`cachyos/v3/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-17-fcdf11c`, `2026-12-17`, `fcdf11c` | `sha256:936c2c04e39e` | 349.8 MiB | 2026-12-17 |
| [`cachyos/v4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-17-fcdf11c`, `2026-12-17`, `fcdf11c` | `sha256:77f220936e43` | 364.6 MiB | 2026-12-17 |
| [`cachyos/znver4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-17-fcdf11c`, `2026-12-17`, `fcdf11c` | `sha256:e509aac9090e` | 369.7 MiB | 2026-12-17 |
| [`arch/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-17-35690db`, `2026-12-17`, `35690db` | `sha256:3342929d41e4` | 399.0 MiB | 2026-12-17 |
| [`cachyos/v3/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-17-35690db`, `2026-12-17`, `35690db` | `sha256:697b499f5c62` | 531.9 MiB | 2026-12-17 |
| [`cachyos/v4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-17-35690db`, `2026-12-17`, `35690db` | `sha256:f2402b7a8b58` | 670.1 MiB | 2026-12-17 |
| [`cachyos/znver4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-17-35690db`, `2026-12-17`, `35690db` | `sha256:11702cbdbeb2` | 700.7 MiB | 2026-12-17 |

### Linux — Dev, ROCm, Rust & IDE

Interactive development environments (`tux` user, `base-devel`, Chaotic-AUR, `paru`), AMD ROCm + PyTorch, Rust toolchains, and `code-server`.

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev) | `latest`, `2026-12-17` | `sha256:badff2036c53` | 332.3 MiB | 2026-12-17 |
| [`cachyos/v3/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev) | `latest`, `2026-12-17` | `sha256:e796212e9664` | 458.1 MiB | 2026-12-17 |
| [`cachyos/v4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev) | `latest`, `2026-12-17` | `sha256:5ac57d5183d3` | 646.1 MiB | 2026-12-17 |
| [`cachyos/znver4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev) | `latest`, `2026-12-17` | `sha256:abaf4b8d466b` | 642.6 MiB | 2026-12-17 |
| [`arch/rocm`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Frocm) | `latest`, `2026-12-17` | `sha256:99d494c33676` | 11.68 GiB | 2026-12-17 |
| [`arch/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust) | `latest`, `2026-12-17` | `sha256:6f9fc2662709` | 1.25 GiB | 2026-12-17 |
| [`cachyos/v3/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust) | `latest`, `2026-12-17` | `sha256:a432987b28fb` | 1.37 GiB | 2026-12-17 |
| [`cachyos/v4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust) | `latest`, `2026-12-17` | `sha256:96138e1dfa2a` | 1.56 GiB | 2026-12-17 |
| [`cachyos/znver4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust) | `latest`, `2026-12-17` | `sha256:70af088f336a` | 1.55 GiB | 2026-12-17 |
| [`arch/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common) | `latest`, `2026-12-17` | `sha256:69e3f4db3982` | 2.11 GiB | 2026-12-17 |
| [`cachyos/v3/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common) | `latest`, `2026-12-17` | `sha256:7cbaea0c9fd9` | 2.25 GiB | 2026-12-17 |
| [`cachyos/v4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common) | `latest`, `2026-12-17` | `sha256:326c27a1530f` | 2.79 GiB | 2026-12-17 |
| [`cachyos/znver4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common) | `latest`, `2026-12-17` | `sha256:f430edec2b48` | 2.80 GiB | 2026-12-17 |
| [`arch/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-17` | `sha256:f4d6c2c2ea6e` | 2.73 GiB | 2026-12-17 |
| [`cachyos/v3/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-17` | `sha256:e2a54fb993af` | 2.87 GiB | 2026-12-17 |
| [`cachyos/v4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-17` | `sha256:3dac904d5d10` | 3.42 GiB | 2026-12-17 |
| [`cachyos/znver4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-17` | `sha256:3f2cc26598c6` | 3.43 GiB | 2026-12-17 |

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
ghcr.io/xangelix/imageyard/arch/base@sha256:e340497ca6ef8cb65a508feb71260291ea23c57c61ff52f1db06ed49d05c6a28
ghcr.io/xangelix/imageyard/cachyos/v3/base@sha256:d70eb2422eb93f5006c204e878b2671c4d8a940621ebb77884da12be66cc2d4d
ghcr.io/xangelix/imageyard/cachyos/v4/base@sha256:53d45491fe95ea633dbdc90f70955115d1de9a25ed70ed4ac75485a73786e2c9
ghcr.io/xangelix/imageyard/cachyos/znver4/base@sha256:e6a38fddc6d6132ab5115a9b289e33db5d272a808029f47579f33318615e7927
ghcr.io/xangelix/imageyard/arch/vulkan@sha256:e1b407d947bf20ca8890655ef17b7118102d9bdf0a83f835fa07e819c23e8805
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan@sha256:18c2181adfd0b270a8c85a884dcca8cb26e4c07f885720fe3ec375ebe3d3452b
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan@sha256:7206bfe84bc2a1e43916717e505dce5634265675406c574d68a7e5049e36c4d4
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan@sha256:b12866ac45a8e8e965941b4d9b975b0c73a639e795c16f6b239ad2bdb071bce6
ghcr.io/xangelix/imageyard/arch/vulkan/llamacpp@sha256:f948336a1643fdb3aa4bc57f4fed08be4f390e6d71c3467b5a2b460f8f0f4857
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/llamacpp@sha256:a3030ca6153fe747a9f1b6fbc2dd9187a35f0b7cb9af4c3608953b111aa6ba98
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/llamacpp@sha256:b39dc86bcde67dea048c850c307c90c768e3955bb4e8544b01b2883ff7b5f36e
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/llamacpp@sha256:fd3be976223ce2e158f638b06ee3c6f74f5a09f1253915be1a935da0c794a9b1
ghcr.io/xangelix/imageyard/arch/vulkan/whispercpp@sha256:d62edf8c7c46e26b7220660ca33190adf7d7d4c80f0889974dd772e72f9b75a2
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/whispercpp@sha256:f78f9987b37e2c68ab7e8d86bd07d054a9f828c9bd8b93af28b20511b089f850
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/whispercpp@sha256:36f81bc4521ed5cdfa7b815e1b25bd1477090dc57625867112531ce97dccd3fa
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/whispercpp@sha256:ed5c0a3da12326852e2e81ee0966efcc8e0aa31e09ef3c550a07b9a35aaa6d1d
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp@sha256:4a0faae70e4304cd3acdf24ab3262b8f050835a0108ba1f9e21bd97640627921
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp@sha256:936c2c04e39e744a8f5587b55b7899cd14fe73329728fb34d8af3e826b8cb3ee
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp@sha256:77f220936e43343ba5a1971deca9d6217449d2d113fc9cae140597ecddb2e56a
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp@sha256:e509aac9090eff885c3e81d12ee94abfd7e61ff2aebb10d54e4a6a46891ba6e6
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp/jobs@sha256:3342929d41e453049f1f84142f7c8f4023ffa5c3b5b887cb082f3d67dd58b1e8
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp/jobs@sha256:697b499f5c6295896d1d3957871c6305f9f01d968dc1df84ee2850ea40b32e02
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp/jobs@sha256:f2402b7a8b587f7a5f3c1d6c6d7fb45dc36e4e052daf2d0b89e9c5f80928cd1f
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp/jobs@sha256:11702cbdbeb21759bb82c42e8461eb1da9a61de44671e57f39a4b189bd83fa10
ghcr.io/xangelix/imageyard/arch/dev@sha256:badff2036c538c1c136498988d6ec8f078b2141c961655f4c03b702c4c4fe9b7
ghcr.io/xangelix/imageyard/cachyos/v3/dev@sha256:e796212e9664ff33bf19315a8a2100c06bd2d09f791782b0a9e3469626a719e6
ghcr.io/xangelix/imageyard/cachyos/v4/dev@sha256:5ac57d5183d38d9c07457026b248431cf5dee564c9e88224f360d00b361c53d4
ghcr.io/xangelix/imageyard/cachyos/znver4/dev@sha256:abaf4b8d466b54bbd2bc2747287619f116db7c230995d417463e9d1640dc09ae
ghcr.io/xangelix/imageyard/arch/rocm@sha256:99d494c336768859d234c8cd54a819d14ad5f7cbbb89f196535883ea5a1f388b
ghcr.io/xangelix/imageyard/arch/dev/rust@sha256:6f9fc26627096cdcca350ad6047494f7871b1dab02c2f280ec41c3223d9caf63
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust@sha256:a432987b28fbb270b85f04cef2d8ed82b1c5adc437b1ad3ccc2e39362f4314fc
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust@sha256:96138e1dfa2a30c210e9ec42d8038b72291e4efa6a7b8ae97d768b02c1431cb6
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust@sha256:70af088f336af386cd9bfec6f500189e582734cd3e10966d3c83c0bed0ddeda5
ghcr.io/xangelix/imageyard/arch/dev/rust-common@sha256:69e3f4db3982285545a052c533415277d205d5732b3803169b1c785f3326b039
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common@sha256:7cbaea0c9fd902b18c9f7a458c31afd38b98efa2d00de2cf46b3d3dba625eeb6
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common@sha256:326c27a1530fb0c49e2f68f63da69e7c999e2de03074e96ddb4c79a62658245b
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common@sha256:f430edec2b48da650293d967e427ac5a93bb2c1011e951240944205af8b9cd63
ghcr.io/xangelix/imageyard/arch/dev/rust-common/code-server@sha256:f4d6c2c2ea6eecb90e3ddbe36e861286080c1ad58df0f4e404da607264b0ebe1
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common/code-server@sha256:e2a54fb993af78c3e2fee2a80925f89c82fcb26726768bcad70a4d1622bb5624
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common/code-server@sha256:3dac904d5d10ac144a8e802411857567bc478078e74357a34788e4a3d179f0f3
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common/code-server@sha256:3f2cc26598c6c924fd28445774f1521aad7a2deb7fd88385efda6b90df7b7cb9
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
