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
| [`arch/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fbase) | `latest`, `2026-12-29` | `sha256:fe67a429bd7b` | 133.6 MiB | 2026-12-29 |
| [`cachyos/v3/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fbase) | `latest`, `2026-12-29` | `sha256:2b4de1e750b9` | 240.9 MiB | 2026-12-29 |
| [`cachyos/v4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fbase) | `latest`, `2026-12-29` | `sha256:786e58b7d822` | 239.0 MiB | 2026-12-29 |
| [`cachyos/znver4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fbase) | `latest`, `2026-12-29` | `sha256:e380f3bb4900` | 238.1 MiB | 2026-12-29 |

### Linux — Vulkan & Inference

Minimal headless Vulkan runtimes and compile-once inference images (`llama.cpp`, `whisper.cpp`, `transcribe.cpp`, and batch job runner).

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan) | `latest`, `2026-12-29` | `sha256:19081adb6d4f` | 207.9 MiB | 2026-12-29 |
| [`cachyos/v3/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan) | `latest`, `2026-12-29` | `sha256:3c50d2017c17` | 318.4 MiB | 2026-12-29 |
| [`cachyos/v4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan) | `latest`, `2026-12-29` | `sha256:d7be0f031935` | 340.5 MiB | 2026-12-29 |
| [`cachyos/znver4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan) | `latest`, `2026-12-29` | `sha256:f36dfa8e16f8` | 336.7 MiB | 2026-12-29 |
| [`arch/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-29-e7cf044`, `2026-12-29`, `e7cf044` | `sha256:c1085bf11ae5` | 234.4 MiB | 2026-12-29 |
| [`cachyos/v3/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-29-e7cf044`, `2026-12-29`, `e7cf044` | `sha256:72981b28aebc` | 344.9 MiB | 2026-12-29 |
| [`cachyos/v4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-29-e7cf044`, `2026-12-29`, `e7cf044` | `sha256:fac92f81b250` | 366.9 MiB | 2026-12-29 |
| [`cachyos/znver4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-29-e7cf044`, `2026-12-29`, `e7cf044` | `sha256:7ddec641e0e6` | 363.2 MiB | 2026-12-29 |
| [`arch/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-29-c331e9c`, `2026-12-29`, `c331e9c` | `sha256:99de1b1d055f` | 230.7 MiB | 2026-12-29 |
| [`cachyos/v3/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-29-c331e9c`, `2026-12-29`, `c331e9c` | `sha256:a4b2329891f6` | 341.3 MiB | 2026-12-29 |
| [`cachyos/v4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-29-c331e9c`, `2026-12-29`, `c331e9c` | `sha256:095517c02862` | 363.3 MiB | 2026-12-29 |
| [`cachyos/znver4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-29-c331e9c`, `2026-12-29`, `c331e9c` | `sha256:f0b3d625f95a` | 359.5 MiB | 2026-12-29 |
| [`arch/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-29-fcdf11c`, `2026-12-29`, `fcdf11c` | `sha256:d12272c81c54` | 232.2 MiB | 2026-12-29 |
| [`cachyos/v3/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-29-fcdf11c`, `2026-12-29`, `fcdf11c` | `sha256:75f30285b1be` | 342.7 MiB | 2026-12-29 |
| [`cachyos/v4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-29-fcdf11c`, `2026-12-29`, `fcdf11c` | `sha256:e0e96ad78fdd` | 364.7 MiB | 2026-12-29 |
| [`cachyos/znver4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-29-fcdf11c`, `2026-12-29`, `fcdf11c` | `sha256:4a46fef6d233` | 360.9 MiB | 2026-12-29 |
| [`arch/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-29-34b41b2`, `2026-12-29`, `34b41b2` | `sha256:3b97ccc7ff18` | 397.0 MiB | 2026-12-29 |
| [`cachyos/v3/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-29-34b41b2`, `2026-12-29`, `34b41b2` | `sha256:f49263bc6030` | 526.9 MiB | 2026-12-29 |
| [`cachyos/v4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-29-34b41b2`, `2026-12-29`, `34b41b2` | `sha256:554335f2c98c` | 704.2 MiB | 2026-12-29 |
| [`cachyos/znver4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-29-34b41b2`, `2026-12-29`, `34b41b2` | `sha256:a7336edf7bbb` | 699.5 MiB | 2026-12-29 |

### Linux — Dev, ROCm, Rust & IDE

Interactive development environments (`tux` user, `base-devel`, Chaotic-AUR, `paru`), AMD ROCm + PyTorch, Rust toolchains, and `code-server`.

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev) | `latest`, `2026-12-29` | `sha256:01ccd01b473d` | 332.0 MiB | 2026-12-29 |
| [`cachyos/v3/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev) | `latest`, `2026-12-29` | `sha256:15f7b0d6e696` | 452.8 MiB | 2026-12-29 |
| [`cachyos/v4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev) | `latest`, `2026-12-29` | `sha256:5479931383a5` | 642.6 MiB | 2026-12-29 |
| [`cachyos/znver4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev) | `latest`, `2026-12-29` | `sha256:ee1a15f29ac1` | 639.2 MiB | 2026-12-29 |
| [`arch/rocm`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Frocm) | `latest`, `2026-12-29` | `sha256:007008b693a3` | 12.06 GiB | 2026-12-29 |
| [`arch/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust) | `latest`, `2026-12-29` | `sha256:c2eb1c216a4e` | 1.25 GiB | 2026-12-29 |
| [`cachyos/v3/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust) | `latest`, `2026-12-29` | `sha256:1df9e0d92da4` | 1.37 GiB | 2026-12-29 |
| [`cachyos/v4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust) | `latest`, `2026-12-29` | `sha256:ed00f4ed72b0` | 1.56 GiB | 2026-12-29 |
| [`cachyos/znver4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust) | `latest`, `2026-12-29` | `sha256:89387252eaef` | 1.55 GiB | 2026-12-29 |
| [`arch/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common) | `latest`, `2026-12-29` | `sha256:85f00ed51657` | 2.12 GiB | 2026-12-29 |
| [`cachyos/v3/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common) | `latest`, `2026-12-29` | `sha256:11ba5db2e16d` | 2.25 GiB | 2026-12-29 |
| [`cachyos/v4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common) | `latest`, `2026-12-29` | `sha256:faaa403197f5` | 2.81 GiB | 2026-12-29 |
| [`cachyos/znver4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common) | `latest`, `2026-12-29` | `sha256:72b624e7433b` | 2.80 GiB | 2026-12-29 |
| [`arch/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-29` | `sha256:e98a59426573` | 2.75 GiB | 2026-12-29 |
| [`cachyos/v3/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-29` | `sha256:9ae17cbe3768` | 2.88 GiB | 2026-12-29 |
| [`cachyos/v4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-29` | `sha256:3f5db2ecf0af` | 3.45 GiB | 2026-12-29 |
| [`cachyos/znver4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-29` | `sha256:e00b2db77f71` | 3.46 GiB | 2026-12-29 |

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
ghcr.io/xangelix/imageyard/arch/base@sha256:fe67a429bd7b50f6844636650bebd02cd3cc75148b2863ab088c49b2ee19807a
ghcr.io/xangelix/imageyard/cachyos/v3/base@sha256:2b4de1e750b929bc36a40558c6afadc41825cdabf000fcb932aeef5210694fdc
ghcr.io/xangelix/imageyard/cachyos/v4/base@sha256:786e58b7d8220dac95fff22304b69fdd18cc82c06a33c2d0a5494621fb3adeab
ghcr.io/xangelix/imageyard/cachyos/znver4/base@sha256:e380f3bb490030479e527d0e7b974b1426c12d3af7247727d488e915c43e540e
ghcr.io/xangelix/imageyard/arch/vulkan@sha256:19081adb6d4f68ca3e5eb5db53a362ea28916c9128f9743ad91c0bfbe12b5d44
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan@sha256:3c50d2017c175e48c4bb85b6a282272be8fda2309dbdc5ecc42a985e25e06f49
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan@sha256:d7be0f031935d45ea7cddd693d7715343972608f35bbb6507d242baf8cd6fae5
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan@sha256:f36dfa8e16f880ab6740b3ae4324c4e63c1f236b96eafbf32e69c95874e71b7a
ghcr.io/xangelix/imageyard/arch/vulkan/llamacpp@sha256:c1085bf11ae5de8735668ad3cafb1a6325b4390bd423a4ad7208aa3d57c3b0ab
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/llamacpp@sha256:72981b28aebc21440efce2080e2a22d4d6260cbdab2a1494a11868a2edbdc246
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/llamacpp@sha256:fac92f81b250009da05c55f5c33ab96445d6b65173522cf1ce7b4e8182e25041
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/llamacpp@sha256:7ddec641e0e6e26b5e1c897ffca34bccc97c4ad12f68aa804f16268b52afb3a2
ghcr.io/xangelix/imageyard/arch/vulkan/whispercpp@sha256:99de1b1d055f1225a16cb256715dfd8777ca3a806921aba752d0a74ce9a5a3c1
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/whispercpp@sha256:a4b2329891f6b51d52b0db6823c11bbe2acca7a08f7a6ba2f043c20d7c2c4e2b
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/whispercpp@sha256:095517c02862ea01c8ce926818108b276111ad6a275bc44e4394a48c7c91794d
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/whispercpp@sha256:f0b3d625f95ab29eaa1cc75fa23aebcc30fcbad2cc5c396de838e461e2dac17b
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp@sha256:d12272c81c54c25c3bb6314355d9b2d1db6ec5fb7f484255a6ab4cc3f55935e2
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp@sha256:75f30285b1be93eeb7f47bd4ff575f65e01967a9fd153f5f9725f69f87bbbf8f
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp@sha256:e0e96ad78fdd30c339f83aee1527514f3998a63a300639f9a5b28b5204beb14d
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp@sha256:4a46fef6d233f4d49b92633008a78493eb5856f48ba1ef3bb3fcb125c1f23d10
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp/jobs@sha256:3b97ccc7ff186c0b46471f4a80dc7ee0c5aaf26b67582ea630abdd700d7e7c78
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp/jobs@sha256:f49263bc6030f1a0d056588c53cc4a85e5be6ec5860174668435b44a48a201a3
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp/jobs@sha256:554335f2c98c4247d46fca509826514f1b7a92379bd4191796d6ff55d64d5510
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp/jobs@sha256:a7336edf7bbb6808823d72c2f26dac9c8ad1eb76677a1a207d95b2a175b8f2b4
ghcr.io/xangelix/imageyard/arch/dev@sha256:01ccd01b473df317ea90fa8be1a255857645a714a60c69e8bb41102273e6d2a2
ghcr.io/xangelix/imageyard/cachyos/v3/dev@sha256:15f7b0d6e696cbe37750a7f4a0bb7933db0954ca418232838f3df0671234c913
ghcr.io/xangelix/imageyard/cachyos/v4/dev@sha256:5479931383a5d4eed9b6dddcc045d80c3d2ef0d17008700fc8878a2bab9c75d6
ghcr.io/xangelix/imageyard/cachyos/znver4/dev@sha256:ee1a15f29ac1057f1f4f7f1f46e8d30fd0655216a415aae8cb6fb0cdaddc778e
ghcr.io/xangelix/imageyard/arch/rocm@sha256:007008b693a31a33b121400670479dbff39620950cb713f19e3d6c4539a3d395
ghcr.io/xangelix/imageyard/arch/dev/rust@sha256:c2eb1c216a4edd5b7989a64e0de90f3cb1b964c664810f79d6166ea8620b1277
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust@sha256:1df9e0d92da453064c6e4d7e0393ba7dac63057725bba832b90ad84d6ea78b46
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust@sha256:ed00f4ed72b0597fcb8d7d1edfc680620626f53b4ca5f4c02d3ed726ac8ccb09
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust@sha256:89387252eaef18cb1eb75c6376757290cb432f0ba6e7d2b663f4d81430ec2fbb
ghcr.io/xangelix/imageyard/arch/dev/rust-common@sha256:85f00ed5165725ccc91a8e02f0bbac3b3ca3e7d6181319a090f31e5d6b817c97
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common@sha256:11ba5db2e16de5a7cab9b147b7b78958a33a5212e1523a40c75485b6adf0dbbf
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common@sha256:faaa403197f51bc43a9ee7633a39e5896fe590c41ef7071af5cc1f9d31f32336
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common@sha256:72b624e7433b980562b799b88a9295c393c24db762ac327ddfa0d754709b9ca6
ghcr.io/xangelix/imageyard/arch/dev/rust-common/code-server@sha256:e98a5942657383a6d1931fcacea12b274aeaae8440c36d3d1ae737703466a362
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common/code-server@sha256:9ae17cbe3768e03437904448d404fe94f917482e1168aea70aa8db0dceeaf03f
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common/code-server@sha256:3f5db2ecf0afdff88676c8e8b57721fb5986f4d2d87f54080fa4f8502db7689d
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common/code-server@sha256:e00b2db77f718292cba7aa7e00ee5e255f17087be77938e0bdad9f4d0282870a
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
