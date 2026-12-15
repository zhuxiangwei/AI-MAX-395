# AI-MAX-395 — Local LLM & Video Generation on 128 GB Unified Memory

Hands-on deployment notes from a single AMD Ryzen AI Max+ 395 machine.
Not a tutorial — a record of what this machine does, measured.

**Results at a glance**

- **Hy4-Flash SQ-128 on 128 GB unified memory**: 34.8 t/s median generation
  across 3,432 agent replies (P10–P90 28.5–45.0), 320K context, 298K peak
  prompt, flat from 32K to 256K (32.2–34.8 t/s), 8 days with zero OOM and
  zero tracebacks.
- **Four-model setup**: Qwen4-35B-A3B (MoE, 512K ctx) for daily agent coding at
  28.2 t/s, Hy4-Flash SQ-128 (125B MoE) for long context, Inkling 2 Mini for
  single-pass long documents (with images), and Qwen3.8-27B Q8 as a vision/control baseline.
  The 35B daily driver is BF16 (Q8 retired); throughput and quality were
  measured head-to-head on identical prompts. One model at a time —
  concurrency on this box is a bandwidth problem, not a scheduling one.
- **Video (MiniMax H3)**: VRAM peak is flat at 52.2–53.3 GiB across a 2.25×
  pixel-area range; wall time grows superlinearly.
- **Thermals**: 25 days of continuous operation, 14,104 full-load samples,
  **zero hard-throttle events**. Edge temperature is decided by the power tier,
  not the cooling: 160 W peaks at 94 °C, 120 W peaks at 88 °C with zero samples
  above 90 °C.

---

## Hardware

| | |
|---|---|
| SoC | AMD Ryzen AI Max+ 395 (Strix Halo) |
| Memory | 128 GB LPDDR5X unified, ~124 GB usable as GTT |
| iGPU | Radeon 8060S |
| Backend | ROCm / HIP, target `gfx1151` |
| OS | Ubuntu, kernel with `amdgpu` GTT exposed |

The point of this machine is that CPU and GPU share one pool. Hy4-Flash SQ-128
is 182 GB on disk (113.6 GB trunk + 67.6 GB Engram); the trunk stays resident
while the Engram table pages from NVMe into the same memory the iGPU reads
from — no PCIe copy, no discrete VRAM ceiling.

That is also its limit.

## The core constraint: one model at a time

Unified memory is a shared-bandwidth pool, not two pools that happen to be
close. Once a 125B MoE is resident, memory bandwidth is saturated. Running a
second model "concurrently" does not overlap — it time-slices, and both get
slower.

**So concurrency is not a scheduling problem on this box. It is a bandwidth
problem.** Scaling means more machines, each running one model — not a bigger
machine running several. Both LLM backends also bind port 8080 by default,
which enforces the same conclusion at the OS level: only one can be up.

**Two endpoints, one port.** Every LLM backend binds `0.0.0.0:8080`, reachable
both on the LAN (`http://192.168.x.x:8080/v1`, low latency, used at home) and
over the public tunnel (`https://lezhongyou.com/v1`, ~6.75 Mbps, used away).
The cloud path is nginx `proxy_pass 127.0.0.1:8080` over an SSH reverse tunnel
(`-R 8080:127.0.0.1:8080`). OpenCode keeps two parallel providers —
`wan-llm` (public, name 外网) and `lan-llm` (LAN, name 内网) — with identical model lists;
switch with `/models` or `-m lan-llm/<model>`. The public tunnel points
at loopback, so binding `0.0.0.0` does not break it, and both strata configs
carry an api_key (which disables strata's Host/DNS-rebinding check).

## Four services, mutually exclusive

| Backend | Model | Role |
|---|---|---|
| **llama.cpp** v1.1.1 | Qwen4-35B-A3B BF16 (MoE, 512K ctx, 3B active) + Qwen3.8-27B UD-Q8_K XL (Dense VLM, BF16 projector) + MTP drafts | daily agent coding / vision & control baseline |
| **Strata** `strata-hy4` 0.1.67 | Hy4-Flash SQ-128 — 125B-class MoE, 182 GB, 320K ctx, SSD conversation cache | long-context work |
| **Strata** `strata-inkling` 0.1.73 | Inkling 2 Mini SQ-20 — 256K ctx, DFlash2 draft, Vision-v2 images | single-pass long documents |
| **ComfyUI** | MiniMax H3 — FastH3 v2 (8-step distill) / Ref2VA (20-step) | video generation |

Switching services means changing which unit auto-starts, then rebooting:
**~27–55 s per switch** for llama.cpp (up to ~2 min 50 s for the big Strata
models), and any in-flight session dies. So the machine is configured for one
primary mode, and the others are scheduled windows.

## What I measured

### LLM throughput

| Backend | Model | Median TG | Notes |
|---|---|---|---|
| llama.cpp | Qwen4-35B-A3B BF16 (MoE) | **28.2 t/s** at 0–50K, **13.8** at 448K | 327 tasks, ctx to 447,550 (85% of 512K), −51% end-to-end, zero truncation; 255k generated tokens, MTP 0.69–0.77 stable. Q8 baseline was 38–41→10.2 t/s over 650K (−75%), retired. |
| Strata | Hy4-Flash SQ-128 | **34.8 t/s** | P10–P90 28.5–45.0 over 3,432 replies; long replies (≥1k tokens) 30.8; flat 32.2–34.8 from 32K to 256K |
| Strata | Inkling 2 Mini SQ-20 | **20.3 t/s** | 628 requests, 97K median ctx; prefill is the fastest here but 160K+ cold reads are very slow |
| llama.cpp | Qwen3.8-27B Q8 + BF16 projector | **13.2 t/s** | 2,376 tasks; prefill median only ~1.2K incremental tokens on >100K sessions |

The Dense 27B number looks low until you look at the prompt cache: most agentic
coding turns only prefill a few hundred new tokens because the slot-internal KV
prefix reuse carries the rest (LCP similarity median 0.998, zero truncation
across a 19-hour / 546-task session). **Throughput per second is the wrong metric
for agentic use — tokens-per-turn-latency is.**

### Video generation (MiniMax H3, 124 frames, 8 steps)

| Resolution | Wall time | VRAM peak |
|---|---|---|
| 576 × 1024 | 436.5 s | 52.24 GiB |
| 768 × 1344 | 933.4 s | 53.27 GiB |
| 864 × 1536 | 1441.5 s | 52.60 GiB |

**VRAM is essentially flat (52.2–53.3 GiB) across a 2.25× pixel-area range.
Wall time is superlinear.** The practical consequence: when you need better
quality, raise resolution and accept the time cost — do not ration VRAM,
because it is not the binding constraint. All three outputs verified with
`ffprobe`: 124 frames, 5.167 s, h264+aac, zero decode errors.

## Memory

- Hy4-Flash leaves ~3 GiB available while serving: 113.6 GB of weights stay
  resident, the Engram table pages from NVMe, and the conversation cache holds
  240 GiB on SSD. Designed steady state, **not a leak** — no other process may
  allocate meaningfully during an LLM session.
- Key flags: `HY4_KV_HOST=1`, `--max-context 327680`,
  `--conversation-cache-gib 240`.

## Thermals: recirculation, not dissipation

Sustained load pushes the edge temperature to **~94 °C** on the highest power
tier. The SoC downclocks a few percent rather than hitting the hard throttling
floor — the clock never fell below it across 14,104 full-load samples over 25
days.

But dissipation was never the bottleneck. The rear I/O panel is the exhaust;
on a desk, that hot air curls back into the top intake about thirty centimetres
above it. **The machine ends up heating its own supply air.**

![Exhaust hood](inference-host-cooling.svg)

*Schematic — the plenum, the single intake path, and where the probe sits.*

![The actual build](inference-host-build.jpg)

*The actual build. Enclosure is a reused mooncake gift box; two 80 mm fans bolted through the lid; the controller is taped to the right side and reads 33 °C — below the 35 °C ramp start.*

### The fix, and the one number that matters

Do not touch the internal airflow — change only the boundary conditions. One
intake path, one exhaust path, **and the box sealed so there is no third
opening**:

1. **One intake path.** Invert the machine so the stock intake grille faces
   down, and press it flat against a filtered cut-out in the bottom of a box.
2. **Capture the exhaust.** The box becomes a plenum: the rear panel vents into
   it, and two fans on the lid pull that air out before it can come back.

The box adds no cooling capacity. It only stops the machine from breathing its
own exhaust.

A filter plus a sealed box is a **high-impedance system**. A normal 25 mm case
fan moves 2–3 mmH₂O of static pressure; behind a lint sheet it stalls to nearly
nothing — it spins, and no air moves. The fans used here push **50.8 mmH₂O**,
roughly twenty times more. **Airflow rating is irrelevant here; static pressure
is the only number that matters.**

| Item | What | Why this one |
|---|---|---|
| Enclosure | Reused mooncake gift box, ~1.5 L | Free, the right size, and stiff enough that the fans don't sag the lid |
| Filter | Washing-machine lint sheet | Catches dust without choking airflow |
| Fans | 2× SilverStone **SST-FHS80X** | 80 × 38 mm, **50.8 mmH₂O** static, 83.7 CFM, PWM 2k–10k RPM |
| Control | PWM temperature controller, probe taped at the rear vent | Tracks exhaust temperature, not a lagging die sensor |
| Setpoint | 35–45 °C ramp | Quiet at idle, full speed well before throttling |

### Results

**Twenty-five days of continuous operation, 14,104 full-load samples, zero
hard-throttle events** — and the fans stayed at the low end of their ramp,
because the intake air never gets hot.

**Power tiers decide the tail, not the median.** The box has two tiers, set in
firmware: **160 W and 120 W**.

| PPT tier | Samples | Median edge temp | p90 | Peak | Samples ≥ 90 °C |
|---|---|---|---|---|---|
| 120–130 W | 3,921 | 79.0 °C | 82 °C | **88 °C** | **0** |
| 140–150 W | 4,150 | 79.0 °C | 82 °C | 91 °C | 7 |
| 150–160 W | 4,104 | 79.0 °C | 87 °C | **94 °C** | **160** |

Median temperature is identical across all three tiers. What the lower tier
buys is the **tail**: p90 drops by 5 °C, peak by 6 °C, and the ≥ 90 °C samples
go to zero. Dropping the tier does not make the machine cooler on average — it
makes the worst case stop happening.

**And the enclosure is what makes that possible.** Over a five-day stretch with
no cooling rig at all, ambient was about 10 °C lower than usual — and the
full-load temperature was **not lower at all**, sitting in the same 76–82 °C
band. Cooler ambient should have helped. It did not, because the limiting
factor was never the room temperature but the air path itself: without the
sealed plenum, the machine keeps re-breathing its own exhaust. **A 10 °C cooler
room is worth nothing if the box still inhales its own tail.**

*(Temperatures are `edge` readings from the SoC die, sampled once a minute.
The `power` column in the logs is package power — whole-APU, not the GPU core
— so tiers have to be compared within the same power band.)*

## Setup notes

- llama.cpp is built from source against ROCm 7.14.1 for `gfx1151`; Hy4 ships as
  a prebuilt portable engine. A tuned `hipBLASLt` table made a measurable
  difference and is worth generating per-machine.
- Each backend runs as its own systemd unit; a small switch script flips the
  auto-start target, reboots, then polls until the service port is actually
  serving (machine-up ≠ service-ready — the 125B model takes minutes to load).
- Video generation and LLM work are gated by an atomic lock file, so a submit
  from one never lands while the other holds the GPU.

## Status

Personal research setup. Numbers above are from this specific unit, this ROCm
build, these model quants. Treat them as a data point, not a benchmark suite.

> **On thermals:** 14,104 is the count of **full-load** samples and 37,013 is
> the **total** samples in the same 25-day window (2026-10-17 – 11-11); both
> come from the same recomputation.
