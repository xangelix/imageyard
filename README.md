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
| [`arch/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fbase) | `latest`, `2026-12-13` | `sha256:e69a45b4cea2` | 135.6 MiB | 2026-12-13 |
| [`cachyos/v3/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fbase) | `latest`, `2026-12-13` | `sha256:681914940973` | 235.0 MiB | 2026-12-13 |
| [`cachyos/v4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fbase) | `latest`, `2026-12-13` | `sha256:d90921cbc23d` | 234.4 MiB | 2026-12-13 |
| [`cachyos/znver4/base`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fbase) | `latest`, `2026-12-13` | `sha256:b751699e990d` | 230.4 MiB | 2026-12-13 |

### Linux — Vulkan & Inference

Minimal headless Vulkan runtimes and compile-once inference images (`llama.cpp`, `whisper.cpp`, `transcribe.cpp`, and batch job runner).

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan) | `latest`, `2026-12-13` | `sha256:35229eacbbbe` | 217.8 MiB | 2026-12-13 |
| [`cachyos/v3/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan) | `latest`, `2026-12-13` | `sha256:d9713e5dee4c` | 312.3 MiB | 2026-12-13 |
| [`cachyos/v4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan) | `latest`, `2026-12-13` | `sha256:89fa97122587` | 390.4 MiB | 2026-12-13 |
| [`cachyos/znver4/vulkan`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan) | `latest`, `2026-12-13` | `sha256:37cefe7c3d0a` | 390.4 MiB | 2026-12-13 |
| [`arch/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-13-e985837`, `2026-12-13`, `e985837` | `sha256:0b6e8c68b9e1` | 252.0 MiB | 2026-12-13 |
| [`cachyos/v3/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-13-e985837`, `2026-12-13`, `e985837` | `sha256:bb5316f5d34d` | 346.5 MiB | 2026-12-13 |
| [`cachyos/v4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-13-e985837`, `2026-12-13`, `e985837` | `sha256:cb29126d55ea` | 424.6 MiB | 2026-12-13 |
| [`cachyos/znver4/vulkan/llamacpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fllamacpp) | `latest`, `2026-12-13-e985837`, `2026-12-13`, `e985837` | `sha256:f034b818cb06` | 424.6 MiB | 2026-12-13 |
| [`arch/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-13-c331e9c`, `2026-12-13`, `c331e9c` | `sha256:f5c962831fcf` | 240.6 MiB | 2026-12-13 |
| [`cachyos/v3/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-13-c331e9c`, `2026-12-13`, `c331e9c` | `sha256:c52fc057ecdd` | 335.1 MiB | 2026-12-13 |
| [`cachyos/v4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-13-c331e9c`, `2026-12-13`, `c331e9c` | `sha256:221072973320` | 413.3 MiB | 2026-12-13 |
| [`cachyos/znver4/vulkan/whispercpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Fwhispercpp) | `latest`, `2026-12-13-c331e9c`, `2026-12-13`, `c331e9c` | `sha256:e8d52f33fe47` | 413.3 MiB | 2026-12-13 |
| [`arch/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-13-fcdf11c`, `2026-12-13`, `fcdf11c` | `sha256:01594115e36a` | 242.1 MiB | 2026-12-13 |
| [`cachyos/v3/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-13-fcdf11c`, `2026-12-13`, `fcdf11c` | `sha256:49f23c486da2` | 336.5 MiB | 2026-12-13 |
| [`cachyos/v4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-13-fcdf11c`, `2026-12-13`, `fcdf11c` | `sha256:1ea75a4c33df` | 414.7 MiB | 2026-12-13 |
| [`cachyos/znver4/vulkan/transcribecpp`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp) | `latest`, `2026-12-13-fcdf11c`, `2026-12-13`, `fcdf11c` | `sha256:525ed86dd9c1` | 414.7 MiB | 2026-12-13 |
| [`arch/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-13-dd94c43`, `2026-12-13`, `dd94c43` | `sha256:8bb49fadcaba` | 406.6 MiB | 2026-12-13 |
| [`cachyos/v3/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-13-dd94c43`, `2026-12-13`, `dd94c43` | `sha256:ab54e410f097` | 520.3 MiB | 2026-12-13 |
| [`cachyos/v4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-13-dd94c43`, `2026-12-13`, `dd94c43` | `sha256:5d93d52e019c` | 744.6 MiB | 2026-12-13 |
| [`cachyos/znver4/vulkan/transcribecpp/jobs`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fvulkan%2Ftranscribecpp%2Fjobs) | `latest`, `2026-12-13-dd94c43`, `2026-12-13`, `dd94c43` | `sha256:abd57b07e750` | 747.3 MiB | 2026-12-13 |

### Linux — Dev, ROCm, Rust & IDE

Interactive development environments (`tux` user, `base-devel`, Chaotic-AUR, `paru`), AMD ROCm + PyTorch, Rust toolchains, and `code-server`.

| Image | Release Tags | Digest | Size | Built |
| --- | --- | --- | ---: | --- |
| [`arch/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev) | `latest`, `2026-12-13` | `sha256:abe4996ac5a1` | 332.1 MiB | 2026-12-13 |
| [`cachyos/v3/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev) | `latest`, `2026-12-13` | `sha256:c28389d608e1` | 444.5 MiB | 2026-12-13 |
| [`cachyos/v4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev) | `latest`, `2026-12-13` | `sha256:30108899546a` | 632.8 MiB | 2026-12-13 |
| [`cachyos/znver4/dev`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev) | `latest`, `2026-12-13` | `sha256:f97c8e762b7c` | 627.5 MiB | 2026-12-13 |
| [`arch/rocm`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Frocm) | `latest`, `2026-12-13` | `sha256:5465bb669b05` | 11.69 GiB | 2026-12-13 |
| [`arch/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust) | `latest`, `2026-12-13` | `sha256:4ddeaf39855d` | 1.25 GiB | 2026-12-13 |
| [`cachyos/v3/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust) | `latest`, `2026-12-13` | `sha256:15d5f726f264` | 1.36 GiB | 2026-12-13 |
| [`cachyos/v4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust) | `latest`, `2026-12-13` | `sha256:9b44afa1e28b` | 1.55 GiB | 2026-12-13 |
| [`cachyos/znver4/dev/rust`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust) | `latest`, `2026-12-13` | `sha256:77bf50d8f26e` | 1.54 GiB | 2026-12-13 |
| [`arch/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common) | `latest`, `2026-12-13` | `sha256:702bd12cc13c` | 2.13 GiB | 2026-12-13 |
| [`cachyos/v3/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common) | `latest`, `2026-12-13` | `sha256:5f870970f170` | 2.24 GiB | 2026-12-13 |
| [`cachyos/v4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common) | `latest`, `2026-12-13` | `sha256:0d0826df2ba6` | 2.98 GiB | 2026-12-13 |
| [`cachyos/znver4/dev/rust-common`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common) | `latest`, `2026-12-13` | `sha256:c74b8a74a1b8` | 2.98 GiB | 2026-12-13 |
| [`arch/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Farch%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-13` | `sha256:ef4bafb4caae` | 2.74 GiB | 2026-12-13 |
| [`cachyos/v3/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv3%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-13` | `sha256:4d73d6a85d22` | 2.85 GiB | 2026-12-13 |
| [`cachyos/v4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fv4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-13` | `sha256:fbfdcf711ce3` | 3.59 GiB | 2026-12-13 |
| [`cachyos/znver4/dev/rust-common/code-server`](https://github.com/users/xangelix/packages/container/package/imageyard%2Fcachyos%2Fznver4%2Fdev%2Frust-common%2Fcode-server) | `latest`, `2026-12-13` | `sha256:fae6abfbf5d9` | 3.59 GiB | 2026-12-13 |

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
ghcr.io/xangelix/imageyard/arch/base@sha256:e69a45b4cea2cc9dfe19fc24293499362a3a953cc16efeafe07a3e11e4046f3b
ghcr.io/xangelix/imageyard/cachyos/v3/base@sha256:68191494097302c138dac57dcee61f998aa910aa77cd68be837696cf93e1e811
ghcr.io/xangelix/imageyard/cachyos/v4/base@sha256:d90921cbc23dbca4349ceaf39a7db63709cef3a482c919eabd56cc0e3c156143
ghcr.io/xangelix/imageyard/cachyos/znver4/base@sha256:b751699e990d11817e354cf5111762e5a20f35a8053e90110053a760a46da34a
ghcr.io/xangelix/imageyard/arch/vulkan@sha256:35229eacbbbebf466fb4e5e3b94c10b5793c9d4712474b3d52d2e5bbb0c8a75e
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan@sha256:d9713e5dee4c55abd10cdd5d66938a08bf79b65fd498afdba3a60e28b250e03e
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan@sha256:89fa9712258764a3d2e0b7757099c4e67c830dd493bce1d0eb092f7b317cb9f5
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan@sha256:37cefe7c3d0ac9bedce7e862f74f89ff8eef1618af8f0c75016b927146b8576e
ghcr.io/xangelix/imageyard/arch/vulkan/llamacpp@sha256:0b6e8c68b9e18bf3bde55db9b76132aa06f5d1260038d988b5c4d68b6ec8744b
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/llamacpp@sha256:bb5316f5d34d887201a8581d168dfad9b6490174b5dab46d1443fad35d073673
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/llamacpp@sha256:cb29126d55ea601a243615c7cadd931b16cf45b02be70f710972060a847e17e4
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/llamacpp@sha256:f034b818cb062d3c54d978cd15b2fa162f851e4b62396c723b0edfcc8b68e3a5
ghcr.io/xangelix/imageyard/arch/vulkan/whispercpp@sha256:f5c962831fcfe99c12fe052e7f806e38a101b0762f1bcfbe41f9fb5be3d47041
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/whispercpp@sha256:c52fc057ecddeae9f6a3d0ac219fe1f9cefc08e4cffd0129eaf7225f0ce145ea
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/whispercpp@sha256:221072973320d79e8c6bb74718746fad9f5ab7934509b773f36cbe6f081b2c91
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/whispercpp@sha256:e8d52f33fe474762a579bdc38f6db547a89755ade6775bbc85369b626fbf061c
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp@sha256:01594115e36a5a8bbad69857097450a5d911a55949f7ed2c6ed4748690237e13
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp@sha256:49f23c486da29c838645efa0f272b5460cc125a8d8f066da8d35d0e82bef6001
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp@sha256:1ea75a4c33dfe4fbb5a8a15ed12b8ea57e49a68978a9933776031a7d600295ce
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp@sha256:525ed86dd9c1234dc244ebd3fc026a8b77d4daf480b01dfeb13f1676d6a9ddc1
ghcr.io/xangelix/imageyard/arch/vulkan/transcribecpp/jobs@sha256:8bb49fadcaba893f8a556f9eb6e69bb1501c00ea699401ca3e5ec11d5ce67982
ghcr.io/xangelix/imageyard/cachyos/v3/vulkan/transcribecpp/jobs@sha256:ab54e410f0979a4e105a98b3957f9d6a940a41a5832ae06bc617d1b2208a0864
ghcr.io/xangelix/imageyard/cachyos/v4/vulkan/transcribecpp/jobs@sha256:5d93d52e019ca84ec4fb7c043933cb719a54a82e71bb45be0cdbf8fb44fcd3be
ghcr.io/xangelix/imageyard/cachyos/znver4/vulkan/transcribecpp/jobs@sha256:abd57b07e750a13a51c84f09a397ca4061e899da9cbcaa0f44c7afa97723ad74
ghcr.io/xangelix/imageyard/arch/dev@sha256:abe4996ac5a119bb27f2ba41cf79ab3410c959a475be2b155c4a02863ceb5fc0
ghcr.io/xangelix/imageyard/cachyos/v3/dev@sha256:c28389d608e1277bc81f0c7dbc05b627fe4cd35e0a430ccd67b4b29d7f6fba85
ghcr.io/xangelix/imageyard/cachyos/v4/dev@sha256:30108899546ade0f30f28fddda83d6c11ed9c22a800f32d39e8d214f5c733565
ghcr.io/xangelix/imageyard/cachyos/znver4/dev@sha256:f97c8e762b7cdf1683d476dae7d81c8b5fb2f9630624f085c617dc027d0eaf9b
ghcr.io/xangelix/imageyard/arch/rocm@sha256:5465bb669b052350d4128d5653123b7c3000b84f821c1ab401e940b41a2e3b2c
ghcr.io/xangelix/imageyard/arch/dev/rust@sha256:4ddeaf39855d675ee3a23fd557a8bf44b6dfc5c349445c4e1e51d43a44d8199f
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust@sha256:15d5f726f264533b4e5b577a9c5f3a51864259a827a761aef2875a9af7325c7f
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust@sha256:9b44afa1e28baccc02d528de270aa0ea87cd088f7c2a9b5d5597fa15c25db31c
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust@sha256:77bf50d8f26ea0b31302b9e46f6aaabf0171b846f84131d17ff6807f9bcc2fdd
ghcr.io/xangelix/imageyard/arch/dev/rust-common@sha256:702bd12cc13cd66251779451569eda7b10edb34369583c70bb65ce629a1962e7
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common@sha256:5f870970f170ea8ba332c68e4e454f58f975022aea25e468e5d178cf7e70fb71
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common@sha256:0d0826df2ba66f50c80d99588fe543e45a3e04dfedd5650418e4035270458407
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common@sha256:c74b8a74a1b84881ca054d45362f0019c58b7b624af8f674441348b721b45c3f
ghcr.io/xangelix/imageyard/arch/dev/rust-common/code-server@sha256:ef4bafb4caae068b1ffd1ae1e93abb983e9a0f63838d3555e04614950c457316
ghcr.io/xangelix/imageyard/cachyos/v3/dev/rust-common/code-server@sha256:4d73d6a85d22416f1a9b97c30d0b0b51d37d4b8f5bf6f121f9e87816ac5ba8c2
ghcr.io/xangelix/imageyard/cachyos/v4/dev/rust-common/code-server@sha256:fbfdcf711ce3ba32851fd90d2aaafaa058e2b0444a3004dc60fdddbbb8e92c2c
ghcr.io/xangelix/imageyard/cachyos/znver4/dev/rust-common/code-server@sha256:fae6abfbf5d9c25ef7e6410902d1ce99f437346838ce9d35a02c3dd4f0a9875b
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
