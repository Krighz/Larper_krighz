# Larper_krighz (Rebased on larpcity/larp v1.2.3)

[![License: GPL-3.0-or-later](https://img.shields.io/badge/license-GPL--3.0--or--later-blue.svg)](LICENSE)

**Larper_krighz** is a performance-optimized fork rebased onto **[larpcity/larp](https://github.com/larpcity/larp)** (`v1.2.3`, downstream of [VIctory](https://github.com/Marvisak/VIctory)), pairing `larp`'s Xbox Series → Windows D3D12.X compatibility runtime with a minimalist native desktop launcher (`larp-launcher`) and targeted DXR/CPU/VRAM optimizations tuned for **12 GB GPUs** (e.g., RTX 3060) and **6-core / 12-thread CPUs**.

> **This repository contains no game files, code, or assets.** You must supply your own copy of the game. It is not affiliated with or endorsed by the game's developer or publisher.

---

## Upstream Baseline (`larpcity/larp` `v1.2.3`)

Includes 100% of `larpcity/larp` `v1.2.3` features and fixes:
- **RT/BVH & GPU Stability:** Early-frame non-BVH walk guard (`0x887A0006` fix), `RwLock`-backed `map_read()` + `live_parts()`, per-resource `uav_barrier_for`, NVIDIA 616/617 & `v1.2.2` square shadow fixes.
- **Concurrency & Memory:** Striped `AtomicU64` descriptor heap locks (`#1064`, `#1735`, `#1836`, `#1419`), async call UAF fix (`#1742`), GPU object bookkeeping (`#1765`), host RAM leak fixes (`#795`/`#826`), lock-free `RangeSet`, AVX2 shadow diffing, DirectStorage scratch reuse.
- **Audio & Shader Cache:** Safer XMA decoder state (`#722`) with `voice`/`ring` lock-split and lock-free `Slot::state`, Opus/PCM voice fixes, hot drawn-pipeline residency (`LARP_KEEP_DRAWN_PIPELINES`), concurrent shader conversion dedup (`#687`).
- **Upscaling, FG, Input & Display:** DLSS / FSR / MVFG / DittoSR, HUD-less & paced Frame Generation (`LARP_FG_HUDLESS`, `LARP_FG_PACE_MADE`), Streamline + MFG Unlocker, Direct 1:1 mouse camera (`LARP_MOUSE_CAMERA=direct`), DualSense/DS4 triggers & haptics, HDR10 (`LARP_HDR`), `LARP_CVV`, `LARP_DISPLAY_MODE`, `nv-profile`, and `zip-logs`.

---

## Launcher Showcase

![Larper_krighz Launcher](docs/launcher-preview.jpg)

Built in pure native Rust (**`eframe` / `egui`**) with zero Electron or WebView bloat:
- **Three-Mode Theme Switcher (`Dark` / `White` / `Cream`):** Restyles opaque UI chrome while keeping the Home artwork untouched.
- **Bottom Quick-Settings Dock:** Instant controls for **Resolution**, **Ray Tracing (DXR)** toggle, **Upscaler & Mode** (DLSS / FSR), **Console Profile** (`Series S (12 GB)` / `Series X` / `Custom`), **Live Log**, and one-click **Play**.
- **2-Column Settings Menu & Advanced Inspector:** Sliders for graphics/streaming options plus a searchable **Advanced Settings** view for `v1.2.3` and custom `LARP_*` environment variables (`LARP_FRAME_GENERATOR` `dlss`/`fsr`/`mvfg`/`ditto`, `LARP_FG_HUDLESS`, `LARP_FG_PACE_MADE`, `LARP_MOUSE_CAMERA`, `LARP_KEEP_DRAWN_PIPELINES`, `LARP_CVV`, `LARP_HDR`, `LARP_TEXTURE_DETAIL`, `LARP_DISPLAY_MODE`, etc.).

---

## Ported Optimizations & Fixes

### DXR 1.1 & `bvh::build` Pipeline (`rt.rs`, `bvh.rs`)
- **Bulk Syscall Elimination:** Bulk `read_into` for `built()` descriptors (`count * 80`), `post_asks`, `describe_bytes` (`count * 56`), and `bvh::packed_indices` (`read::<[u32; 2]>` + TLS `SCRATCH`).
- **Fence-Retired Transient RT Slab Sub-Allocator:** Replaces per-call transient `INPUT` / `SCRATCH` / `POST_BUILD` D3D12 buffer allocations with pooled 256-byte-aligned UAV chunks (`LARP_RT_TRANSIENT_POOL`).
- **Contention-Guarded Persistent `RtPool` (`>= 8` entries):** Uses an `AtomicBool` busy guard so concurrent recording threads fall back cleanly without lock contention.
- **Batched `blocks()` & `map()` Lookups + `range_at` Fast-Path:** Acquires `blocks()` once per batch and drops it before any `bvh::*` hook, plus stack-local 2-slot `Shadow` cache in `job_isolated` and `title_scratch_cached`.
- **Prebuild Info Caches (`TLAS_PREBUILD_CACHE` / `BLAS_PREBUILD_CACHE`), Hoisted TLAS `live()` Uploads & Coalesced UAV Barriers.**

### CPU Recording, Submission & 12 GB VRAM
- **Opt-In `frame_profile` Telemetry (`LARP_FRAME_PROFILE`, `LARP_FRAME_PROFILE_RECORD`):** Coarse frame/submit/BVH telemetry with per-call `Bucket::Record` timing gated behind `LARP_FRAME_PROFILE_RECORD=1` (default `0`).
- **TLS-Batched Draw/Dispatch Counters, `subrender` SMT (`LARP_SUBRENDER_WORKERS` / `LARP_SUBRENDER_THREADS`), `LARP_NO_RT`, and `LARP_REFLEX=0` alias.**
- **`heapfeed`, Descriptor & `mips` Batching:** `mirror_now_batch` (lock-free `AtomicU64` fast-skip), `unmake_shown_batch`, `texevents::tried_batch`, lock-free `mips::submission()`, and `LARP_MIPS_CAP_MB` fallback for `LARP_KEPT_MIPS_MB`.
- **Copyback & Taken-Range Safety:** `repack` for smaller `console_pitch`, `fallback_zero_buffer` for missing readback buffers, `non_taken_ranges` in `Shadow::copy`, and `wrote_kept` tracking.
- **FP16 Interpolation Fix (`v_interp_p2_f16`):** Preserves upper/lower 16-bit halves (`op_sel[3]`) with `omod` and `clamp` applied accurately (bumps `Converter::version` to `3`).

---

## Quick Start & Building From Source

Requirements: Windows 10/11 x64, Rust toolchain (pinned in `rust-toolchain.toml`), a C++17 compiler (MSVC), and `dxc` (Windows SDK / `DXC` env var / `PATH`).

```powershell
cargo test --workspace
cargo build --release -p larp -p larp-launcher
```

---

## Credits

- **[larpcity/larp](https://github.com/larpcity/larp)** (`v1.2.3`) — community fork baseline, upstream fixes, FG/input/HDR/stability improvements.
- **[VIctory](https://github.com/Marvisak/VIctory)** by Marvisak and contributors (GPL-3.0-or-later) — original upstream base.
- **[XCL](https://github.com/ivall/xcl)** by ivall and contributors (GPL-2.0-only) — reference for title behavior.

## License

Licensed under **GPL-3.0-or-later**. See [LICENSE](LICENSE).
