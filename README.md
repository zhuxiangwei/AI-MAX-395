# AI-MAX-395 — Local LLM & Video Generation on 128 GB Unified Memory

Hands-on deployment notes from a single AMD Ryzen AI Max+ 395 machine. Not a tutorial — a record of what this box actually runs, measured.

**Current as of 2026-12-27.** This repository is the overview; per-model deployment configs, service units and detailed benchmarks live in the linked repositories below. Numbers are from this specific unit, ROCm build and model quants — treat them as a data point, not a benchmark suite.

---

## Current deployment

Seven mutually-exclusive systemd targets share one 128 GB unified-memory pool. Only one can run at a time; switching is a full reboot (27–55 s, returning all GTT to the kernel).

| Target | Engine | Model | Context | Vision |
|---|---|---|---:|---|
| **`strata qwen4`** (default) | Strata 0.2.44 / Control 0.1.96 / q4-lite 0.1.94 | Qwen4-35B-A3B UD-Q8_K_XL + MTP K=3 | **1M** | ✅ |
| `strata mistral` | Strata 0.2.44 / Control 0.1.96 / nemochonk 0.1.96 | Mistral 5 Nano Ultra + DMTP5 | **1M** | ✅ |
| `strata inkling` | Strata 0.2.44 / Control 0.1.96 / inkling 0.1.83 | Inkling 2 Mini SQ-20 + DFlash2 | 1M | ✅ |
| `strata glimmer` | Strata 0.2.44 / Control 0.1.96 / glimmer 0.1.94 | Muse-Glimmer 1.5 30B Q8_0 + DFlash2 | 512K | ✅ |
| `strata hy4` | Strata 0.2.44 / Control 0.1.96 / hy4 0.1.95 | Hy4.1-Flash Q4_K_M + DFly2.1 | 512K | ✅ |
| `llamacpp` | llama.cpp v1.2.0 (`build-hip714-1.2.0`) | Qwen4-35B-A3B BF16 @ 1M (lazy + 16G cache-ram) / Qwen3.8-27B Q8 + MTP @ 256K | 1M / 256K | ✅ |
| `comfyui` | ComfyUI 0.50.0 | MiniMax H3 / FastH3 v2 video (+ H3-Image) | — | video |

Each backend runs as its own user-level systemd unit; Strata targets are mutually conflicting and auto-start is switched explicitly. The machine is normally restarted after a switch because GTT is only fully returned by reboot.

---

## Hardware

| | |
|---|---|
| SoC | AMD Ryzen AI Max+ 395 (Strix Halo), 16C/32T |
| Memory | 128 GB LPDDR5X unified, ~124 GB usable as GTT |
| iGPU | Radeon 8060S (`gfx1151`) |
| Backend | ROCm 7.14.1 (HIP) |
| OS | Ubuntu, kernel with `amdgpu` GTT exposed |

Key kernel parameters: `amd_iommu=off amdgpu.gttsize=126976 processor.max_cstate=1 ttm.pages_limit=32505856 ttm.page_pool_size=32505856 amdgpu.no_system_mem_limit=1`. `ttm.pages_limit` must match `amdgpu.gttsize` (pages = GiB × 262144).

---

## The core constraint: one model at a time

CPU and GPU share one memory pool. Once a large model is resident, memory bandwidth is saturated; running a second model “concurrently” time-slices and slows both. **Concurrency on this box is not a scheduling problem — it is a bandwidth problem.** Scaling means more machines, each running one model.

Practical consequences:

- The five Strata targets, llama.cpp and ComfyUI are mutually exclusive.
- Switching requires a full reboot for clean GTT; ~27 s for llama.cpp, ~33 s for Inkling, up to ~2 min 50 s for large Strata models.
- ComfyUI and LLM work cannot overlap; video peak is ~50 GiB GTT.
- Serving configs and switch scripts live in the per-model repositories; credentials and host-specific paths are kept out of these public repositories.

---

## Current measurements

### LLM throughput

| Model / backend | Measured | Notes |
|---|---|---|
| **Qwen4-35B-A3B Q8_K_XL**, Strata @1M | A/B 4K→448K: prefill **1403→1128 t/s**, decode with MTP **59.1→49.3 t/s** | Same weights vs llama.cpp Q8: 987→274 and 40.6→14.2 t/s; 1M deployment uses 91 GiB, 33 GiB available |
| **Qwen4-35B-A3B BF16**, llama.cpp @1M (since 12-28, lazy + 16G cache-ram) | 320K full-load ~**21.2 tok/s** (historical); 1M lazy 12-28: **17.62→12.07 t/s** at 250–550K cumulative, **550,129** peak cumulative, 106.4/107.5 GB used RAM, 82 tasks / 231,440 gen, 0 truncations; 512K-era single session: **28.2** (0–50K) → **13.8** (448K) t/s | Full-load fixed footprint 109.4 GiB; 1M lazy single-gen max 20,209 (320K-era max **45,633**); 0 failures/truncation over 327 tasks (512K era) |
| **Mistral 5 Nano Ultra**, Strata @1M | Short decode **30.0 t/s**; weighted **20.98 t/s** over 1,081 requests (512K period) | 464,148 tokens, 1 truncation; 1M state 62.2 GiB |
| **Inkling 2 Mini SQ-20**, Strata @512K | Prefill **884 t/s**; 133k single-pass **TG 17.7**; weighted 15.92 / 11.98 | 160K+ cold reads can take hundreds of seconds; >130K prefer Qwen4 |
| **Muse-Glimmer 1.5 30B Q8_0**, Strata @512K | Weighted **8.71 t/s** (first long session); decode 13–25 → 6–9 t/s | Constant **40.8 GB** memory — the low-footprint option |
| **Hy4.1-Flash Q4_K_M**, Strata @512K | Production baseline pending | Replaces retired Hy4-Flash SQ-128; old numbers do not apply |
| **Qwen3.8-27B Q8**, llama.cpp @256K | Median **13.23 t/s** over 2,376 tasks; MTP acceptance 0.65 | 19h single session: 546 tasks, zero truncation, LCP similarity 0.998 |

**2026-12-28 BF16 1M lazy long-session detail** (117 tasks / 382,482 generated tokens / 0 truncations across the day): median TG by cumulative context 250–300K **17.62** → 300–350K **17.59** → 350–400K **14.47** → 400–450K **15.20** → 450–500K **13.73** → 500–550K **12.07** t/s; sustained 550,129-token cumulative context with 106.4 GB median / 107.5 GB peak used RAM (~16.5 GB headroom), no swap growth. Single-generation max refreshed to **45,633** tokens (320K full-load era; 1M lazy tier max 20,209). The earlier <=400K safe-waterline estimate can be relaxed to ~550K.

**2026-12-28 same-prompt six-model run** (identical 391-character prompt + 1778×789 image, one full multi-turn agent session per model; excluded hy4.1-flash, first Inkling run, and the in-progress job). Memory = busy median (`MemTotal−MemAvailable`); prefill = first cold request; decode = pure decode, first request / session weighted. This is the current authoritative short-context comparison.

| Model / backend | Memory GB (med / peak) | Prefill t/s (first cold) | Decode t/s (first / weighted) | TTFT | Peak prompt |
|---|---:|---:|---:|---:|---:|
| **Qwen4-35B-A3B Q8_K_XL**, Strata @1M | **92.1 / 92.1** | **1441.8** (8,579 / 5.95 s) | **66.4 / 66.1** | 5.95 s | 143,345 |
| Inkling 2 Mini SQ-20, Strata @512K | **34.3 / 35.4** | 1393.3 (9,753 / 7 s) | ~42.5 / 18.5 | 7 s | 193,572 |
| Mistral 5 Nano Ultra, Strata @1M | 65.2 / 68.1 | 1368.7 (8,212 / 6 s) | 41.8 / 42.6 | 6 s | 292,468 |
| Qwen4-35B-A3B BF16, llama.cpp @320K (full-load, historical) | 123.5 / 124.2 | 390.2 (8,514 / 21.8 s) | 30.8 / 24.2 | 21.8 s | 16,023* |
| Muse-Glimmer 1.5 30B Q8_0, Strata @512K | 45.3 / 45.3 | 465.9† (9,318 / 20 s) | 17.3 / 10.5 | 20 s | 93,260 |
| Qwen3.8-27B Q8, llama.cpp @256K | 59.6 / 62.8 | 394.9 (8,651 / 21.9 s) | 17.3 / 12.4 | 21.9 s | 39,631* |

\* llama.cpp periodic timing sample only. † Includes 13.05 s first-time vision encoding; ~1,331 t/s without it. Zero cancellations / truncations across all six; per-model repositories hold the full request, wall-clock and draft-acceptance figures.

Throughput depends on context length and whether prefill is included. Compare models only at the same context and measurement basis; the detailed per-model repositories record the methodology.

### Video generation (MiniMax H3, 124 frames, 8 steps)

| Resolution | Wall time | VRAM peak |
|---|---:|---:|
| 576 × 1024 | 436.5 s | 52.24 GiB |
| 768 × 1344 | 933.4 s | 53.27 GiB |
| 864 × 1536 | 1441.5 s | 52.60 GiB |

**VRAM is essentially flat (52.2–53.3 GiB) across a 2.25× pixel-area range; wall time grows superlinearly.** Raise resolution when quality matters — memory is not the binding constraint. Outputs verified with `ffprobe`: 124 frames, 5.167 s, h264+aac, zero decode errors.

### Thermals: recirculation, not dissipation

Sustained load pushes edge temperature to ~94 °C on the highest power tier; the SoC downclocks a few percent without hitting the hard-throttle floor.

The rear I/O panel is the exhaust. On an open desk, hot air curls back into the top intake; the machine heats its own supply air. The fix adds no cooling capacity — it changes boundary conditions with a sealed plenum box, one intake path and one exhaust path captured by two high-static-pressure fans (SilverStone SST-FHS80X, 50.8 mmH₂O). A lint-sheet filter makes this a high-impedance system; airflow rating is irrelevant, static pressure is what moves air.

**Result: 25 days of continuous operation, 14,104 full-load samples (37,013 total), zero hard-throttle events.**

| PPT tier | Samples | Median edge | p90 | Peak | Samples ≥ 90 °C |
|---|---:|---:|---:|---:|---:|
| 120–130 W | 3,921 | 79.0 °C | 82 °C | **88 °C** | **0** |
| 140–150 W | 4,150 | 79.0 °C | 82 °C | 91 °C | 7 |
| 150–160 W | 4,104 | 79.0 °C | 87 °C | **94 °C** | 160 |

Median temperature is identical across tiers; the lower power tier only shortens the tail. With no cooling rig (and ~10 °C cooler ambient) temperatures were not lower at all — the limit was the air path, not room temperature.

![Exhaust hood](inference-host-cooling.svg)

*Schematic — plenum, single intake path and probe location.*

![The actual build](inference-host-build.jpg)

*Actual build: reused gift-box enclosure, two 80 mm fans, PWM controller reading exhaust temperature.*

---

## Deployment repositories

| Repository | Scope |
|---|---|
| [AI-MAX-395](https://github.com/zhuxiangwei/AI-MAX-395) | Overview, hardware, thermals, cross-model summary |
| [AI-MAX-395-Qwen4-35B-A3B](https://github.com/zhuxiangwei/AI-MAX-395-Qwen4-35B-A3B) | Qwen4-35B-A3B dual tier: UD-Q8_K_XL on Strata @1M + BF16 on llama.cpp @1M (lazy + cache-ram 16G) |
| [AI-MAX-395-Mistral-5-Nano](https://github.com/zhuxiangwei/AI-MAX-395-Mistral-5-Nano) | Mistral 5 Nano Ultra on Strata @1M, DMTP5 + Vision |
| [AI-MAX-395-Inkling2mini](https://github.com/zhuxiangwei/AI-MAX-395-Inkling2mini) | Inkling 2 Mini SQ-20 on Strata @1M, DFlash2 + Vision-v2 |
| [AI-MAX-395-Muse-Glimmer-1.5-30B](https://github.com/zhuxiangwei/AI-MAX-395-Muse-Glimmer-1.5-30B) | Muse-Glimmer 1.5 30B Q8_0 on Strata @512K, DFlash2 + Vision |
| [AI-MAX-395-Hy4.1-flash](https://github.com/zhuxiangwei/AI-MAX-395-Hy4.1-flash) | Hy4.1-Flash Q4_K_M on Strata @512K, DFly2.1 + Vision |
| [AI-MAX-395-Qwen3.8](https://github.com/zhuxiangwei/AI-MAX-395-Qwen3.8) | Qwen3.8-27B Q8 on llama.cpp v1.2.0 @256K, MTP + Vision (control baseline) |
| [AI-MAX-395-MiniMax-H3](https://github.com/zhuxiangwei/AI-MAX-395-MiniMax-H3) | ComfyUI 0.50.0 + MiniMax H3 / FastH3 v2 video generation |

Retired setups — Hy4-Flash SQ-128, Qwen3.6, and the ASR/TTS voice assistant — are historical and not maintained.

---

## Status

Personal research setup. Numbers come from this unit, this ROCm build and these model quants. Configuration is documented per repository; no credentials are published.
