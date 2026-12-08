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
& "C:\path\to\Larp\bin\larp.exe" zip-logs
```

Attach the generated `Larp\logs\larp-logs-*.zip` along with your GPU, driver version, CPU, RAM, and launcher (`series-s` / `series-x`) in **[GitHub Issues](https://github.com/gamingwithhomie/larp/issues)** or our **[Fluxer Community Channel](https://fluxer.gg/AIsq2bg7)**.

---

## What's Added in This Fork (Up to v1.1.11 / v1.1.11-amd)

### Recent Release Highlights
- **v1.1.11 (Current Stable — Windows NVIDIA + Linux/Proton, Cache: NONE from `v1.1.7`–`v1.1.10`):**
  - **Hot Drawn-Pipeline Residency (`drawn-pipelines.txt`):** Records only the graphics pipelines actual draws use (zero hot-path lock contention, saved every 20 s and on exit) and keeps that hot subset resident from your 2nd launch onward — eliminating first-use driving hitches on 16–32 GB PCs without needing 64 GB RAM. Includes a built-in 4 GiB Windows commit-headroom OOM guard, `LARP_PRELOAD=1` skip, and `LARP_KEEP_DRAWN_PIPELINES=0` opt-out.
- **v1.1.11-amd (AMD Radeon [Pre-release Test]):**
  - Includes everything from `v1.1.9` + `v1.1.10` + `v1.1.11` (`#819` float null UAV, `drawn-pipelines.txt`, +12% FPS speedups, direct mouse camera, Series S 4K UI cap, auto TAA bypass with FSR, since reverted) **plus**:
  - **Pixel-shader `WaveReadLaneFirst` heap-index scalarization (#906, `LARP_HEAP_FIRST_LANE=1` on Windows AMD):** targets remaining `0x887A0006` low-VA view-heap page faults on RDNA 2/3/4 (`#151`, `#636`, `#430`) without touching compute shaders.
  - **AMD `amdxc64.dll` compiler-crash survival (#669, `LARP_COMPILER_GUARD=1`):** catches parallel compiler access violations (`#208`) on worker threads, records bad keys to `warm-bad.txt`, replaces the worker, and caps default AMD workers at 8.
  - **Opt-in AMD Radeon Anti-Lag 2 (#671, `F10 -> antilag2` or `LARP_ANTILAG2=1`)** and **Windows-only `LARP_NO_LIVE_QUADS` gate (#1039)** fixing `#1087` rainbow glass/glow on RDNA 4 under Linux/Proton.
- **v1.1.10 (Cache: NONE):**
  - **Direct 1:1 mouse camera ON by default** for KBM (`LARP_MOUSE_CAMERA=stick` or `0`/`off` to restore right-stick emulation).
  - **Series S 4K UI overlay swapchain cap (#1071)**, **Series X shorthand sub-4K presets & virtual-HUD UI pool fix (#1024)**, **automatic game TAA bypass with DLSS/FSR/DittoSR (#518, `LARP_KEEP_GAME_TAA=1` opt-out)** (since reverted: under DLSS/FSR/DittoSR the title runs its FidelityFX path instead of TAA2, so there is no second temporal pass to bypass; `taa` at `default` now keeps the title's own value and `LARP_KEEP_GAME_TAA` is gone), **Series S mode 7→6 TAA2 fallback & auto-detected `dlss\`/`fsr\` folders (#444)**, **built-in RTX 40/50 MFG Unlocker `2x`–`6x` (#640)**, **F10 Streamline/larp FG pacing switch (#503)**, **opt-in warmed graphics pipeline residency (#915, `LARP_KEEP_GRAPHICS_PIPELINES=1`, 64 GB+ RAM)**, **bounded parallel DXC builds (#531)**, and 14 maintainer-merged CPU/memory/stability fixes (`#768`, `#778`, `#805`, `#809`, `#911`, `#914`, `#934`, `#939`, `#940`, `#1095`, `#1096`, `#1106`, `#1111`, `#1127`).
- **v1.1.9 (Cache: NONE):**
  - **Measured RTX 3070 Ti A/B speedup:** **+12% median FPS** (`20.9 → 23.4`), **-20% p95** (`60.3 → 48.0 ms`), **-21% p99** (`66.6 → 52.7 ms`), **-41% longest spike** (`714.5 → 420.6 ms`) via once-per-submission buffer uploads, AVX2 shadow diffing, lock-free `RangeSet`, and DirectStorage scratch reuse (`#926`, `#899`, `#820`, `#811`, `#827`, `#868`, `#866`).
  - **RTX 5090 / Blackwell world-entry crash fix (#819)** (typed null UAVs match float channel formats), **8–12 GB VRAM pressure relief (#887, #641 `LARP_KEPT_MIPS_MB=512`)**, stale DLSS history reset (`#590`), and opt-in `LARP_REFLEX_SLEEP=0` (`#871`, `#770`).
- **v1.1.8 (Cache: NONE):**
  - Progressive host RAM leak fixed (`#795`, `#826`), 5-second periodic stutters removed (`#464`, `#497`), audio stutter/crackle fixed (`#515`, `#860` `LARP_AUDIO_LOCK=1`), hybrid-GPU laptop auto-selection (`#852`), DualSense R2 stuck-trigger fix (`#875`), 240Hz+ DSC borderless fix (`#804`), native `5120×1440` (`#508`), reversible F10 performance preset (`#824`), Linux/SteamOS/Proton `#755`/`#738`/`#720`/`#498`, and `v1.1.8-amd` live-quads breakthrough (`#353`/`#430`).
- **v1.1.7:** driver/adapter/PIX-scoped Windows PSO blobs (`#376`), NVIDIA 616.x 40–139 GB `ptxas` OOM leak fix (`#249`/`#452`), RAM-aware 9/12 pipeline workers (~8% faster cold compile) + blob-writer exit flush, configurable `LARP_PIPELINE_CACHE_DIR` / `pipeline_cache_dir` (`#512`), MFG Unlocker auto-Streamline backend (`#492`/`#438`/`#473`), per-minute `memory:` diagnostics (`#468`), Agility SDK loader (`#139`), crash stack-dump/watchdog switches (`#140`), full mouse button mapping, and optional Defender cache exclusion `.bat`.
- **v1.1.3 – v1.1.6:** `#335` BRDF/LUT drop fix, `#240` d16 integer view fix, `#227` dual-heap (1M + 2M) replacement shaders across all channels, `#153` vehicle auto-center & handbrake, `#296` live ultrawide HUD placement/scale, `#247` AMD loop register reduction, `#320`/`#301`/`#306` cross-page shader/readback/hot-path perf, `#309` `LARP_SKIP_INTRO`/`LARP_SKIP_BINK`, `#211` frame-82 audio lock fix, BC7 texture decode fix, native `3440×1440`, tabbed `F10` menu + live Controls editor, black ground tiles & save safety fixes.
- **v1.0.6 – v1.1.2:** FULL ready-to-run zips, FG UI/HUD exclusion, MVFG any-GPU frame gen, Streamline FG, DittoSR, direct 1:1 mouse camera & world-map mouse, first-person view (`F7`), wave64 stall-guard retry, Wine/Proton fixes, phone-call Opus/XMA2 audio fix, custom resolutions (`1440p`/`1080p`/`936p`/`720p`), water mosaic fix, aspect-ratio pillarbox, and 9-language UI localisation.

### Core Built-in Features
- **10-Language UI Localisation (`--lang` / `LARP_LANGUAGE` / `F10` Language Menu):** English, Deutsch, Français, Español, Polski, Português (Brasil), Русский, Türkçe, 简体中文, and 繁體中文.
- **Full Mouse & Keyboard + Live `F10 → Controls` Editor (`LARP_CONTROLS=auto|mnk|pad`):** Raw Input mouse look, direct 1:1 camera, world-map mouse, full mouse-button bindings, keyboard driving toggle, and custom `controls.ini`.
- **Native DualSense / DualSense Edge / DualShock 4 HID** (USB & Bluetooth) with rumble, lightbar (`LARP_DS_LIGHTBAR`), adaptive triggers (`LARP_DS_TRIGGERS=1`), and PlayStation / PC keycap prompts (`LARP_PROMPTS=auto|playstation|keys|xbox`).
- **Upscalers & Frame Gen:** DLSS, FSR, DittoSR, MVFG, NVIDIA Streamline FG (`LARP_FG_BACKEND=streamline`, or picked automatically when `LARP_MFG_UNLOCKER=1` and the Streamline files are present), Reflex, HDR10 (`LARP_HDR=1`), live Exposure slider, and `LARP_MFG_UNLOCKER=1`. The multiplier is chosen in the MFG Unlocker menu (Backspace by default), not only in `F10`. Setup: [docs/setup-and-quickstart.md](docs/setup-and-quickstart.md#6-mfg-unlocker-and-streamline-dlss-frame-generation).
- **Built-in Tools:** `larp nv-profile` (auto NVIDIA shader heap without Profile Inspector), `larp zip-logs` (sanitized log packager), startup hardware/driver advisor, `mods\` DLL/ASI loader, and `LARP_TRAINER=1`.

---

## Building from Source

Requirements: Windows 10/11 x64, Rust (`stable`), Visual Studio 2022 C++ Build Tools, and Windows 10/11 SDK (`dxc.exe`).

```powershell
$env:RUSTUP_TOOLCHAIN = 'stable'
>>>>>>> upstream/main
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
