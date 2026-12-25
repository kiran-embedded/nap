# Nap CPUIdle Governor (ARM64 4.14 Port)

Fork of [firelzrd/nap](https://github.com/firelzrd/nap) by **Masahito Suzuki**, backported and tuned for **ARM64 Linux 4.14** kernels.

The upstream repository targets x86-64 on Linux 6.12+. On ARM64 4.14 kernels, `may_use_simd()` returns `false` inside `cpuidle_select()` because IRQs are disabled, which makes a direct port fall back to a static heuristic on almost every idle entry. This fork adds a pure-integer path (`nap_int.c`) so Nap runs natively without falling back, along with a lightweight energy/latency cost model.

## Current Release

- **Version:** `v0.7.1-aether-int`
- **Patch:** [`patches/arm64-4.14/0001-4.14-arm64-nap-v0.7.1-aether-int.patch`](patches/arm64-4.14/0001-4.14-arm64-nap-v0.7.1-aether-int.patch)
- **Tested on:** Xiaomi Redmi Note 10 (`mojito` / `sunny`, Snapdragon 678 / SM6150), Linux `4.14.357`, Clang `23.1.7` (LLVM/LLD), Android 17
- **Upstream patches:** Kept intact under `patches/stable/` and `patches/testing/`

## What Changed vs. Upstream

- **Native integer path (`nap_int.c`):** Compiles with normal kernel flags (`-mgeneral-regs-only`) so it runs safely with IRQs disabled when `may_use_simd()` is `false`.
- **Two runtime modes (`/sys/devices/system/cpu/nap/mode`):**
  - `cost` *(default)*: 16-bin exponentially decayed surprise-wakeup histogram + per-state overshoot penalty EMA. Picks the feasible C-state minimizing expected energy plus weighted wakeup delay.
  - `survival`: Q16.16 fixed-point 8→8 MLP with ordinal survival head (with scalar FP fallback via `nap_fpu.c` when `may_use_simd()` is `true`).
- **Hot-path cleanup in `v0.7.1`:**
  - Skips unused NN feature extraction, MLP forward pass, backprop, and floor histogram updates while in `cost` mode (`learn_count` stays `0`).
  - Routes `cost` mode straight to `nap_int_select()` without checking/entering `kernel_neon_begin()`/`end()`.
  - Replaces per-bin 64-bit divisions with a precomputed reciprocal (`inv_total = floor(2^32 / total_mass)`, with `total_mass` floored at `2`) updated only on surprise wakeups.
  - Factors expected energy into a single `O(max_bin)` pass instead of a nested `O(states × bins)` loop.
  - Replaces power-of-2 divides (`/ 128`) with shifts (`>> 7`) and caches Q16.16 sysfs tunables on write.
- **Correctness fixes:**
  - Symmetric round-to-nearest `q16_mul_round()` in `survival` mode SGD to avoid negative floor-shift weight drift.
  - `int_nn_valid` guard so switching from `cost` to `survival` never backprops on stale hidden activations.
  - `atomic_t nap_enabled_cpus` so hotplug-offlining a single CPU does not clear `nap_cached_drv` for online CPUs.
  - Calls `tick_nohz_get_sleep_length()` once in `nap_select()` and passes `sleep_length_ns` into both paths.
  - Guarded `*stop_tick` with `idx > 0`.

## Apply & Enable

```sh
cd /path/to/kernel
git apply /path/to/nap/patches/arm64-4.14/0001-4.14-arm64-nap-v0.7.1-aether-int.patch
```

Or with `patch`:

```sh
cd /path/to/kernel
patch -p1 < /path/to/nap/patches/arm64-4.14/0001-4.14-arm64-nap-v0.7.1-aether-int.patch
```

Enable in your defconfig:

```kconfig
CONFIG_CPU_IDLE_GOV_NAP=y
```

Nap registers with `rating = 35`, so it is selected automatically over `menu` unless another governor has a higher rating or `cpuidle.governor=` is set on the command line.

Verify after booting:

```sh
cat /sys/devices/system/cpu/cpuidle/current_governor_ro
cat /sys/devices/system/cpu/nap/version
cat /sys/devices/system/cpu/nap/simd
cat /sys/devices/system/cpu/nap/stats
```

## Runtime Tuning (`/sys/devices/system/cpu/nap/`)

| Node | Default | Values | Notes |
| --- | --- | --- | --- |
| `mode` | `cost` | `cost`, `survival` | `cost` is faster and avoids NN overhead |
| `power_profile` | `balanced` | `powersave`, `balanced`, `performance` | Sets `latency_weight_milli` to `2143` / `3000` / `57143` |
| `latency_weight_milli` | `3000` | `1..500000` | Lower favors deeper C-states; higher favors faster wake |
| `confidence` | `500` | `1..999` | `survival` mode confidence threshold |
| `learning_rate` | `1` | `1..100` | `survival` mode SGD step (in millths) |
| `learn_interval` | `16` | `1..10000` | `survival` mode reflects between updates |
| `reset_weights` | — | `all` or cpulist | Schedules per-CPU reset |
| `reset_stats` | — | any write | Clears counters in `stats` |

## Hardware Measurements (Redmi Note 10, SM6150)

Unplugged screen-on idle over wireless ADB (`Discharging`, `usb=0`, brightness `19`, 10s per mode):

| Mode | Avg mA | Avg mW | CPU0 C2 | CPU6 C2 | Avg C2 (ms) | Selects | NN `learn` | Overshoot |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `cost` + `powersave` (`2143`) | 376.7 | 1,582.2 | 96.6% | 96.5% | 7.00 | 15,360 | 0 | 32.0% |
| `cost` + `balanced` (`3000`) | **275.3** | **1,160.8** | 91.5% | 94.9% | **6.99** | 16,694 | **0** | 27.9% |
| `cost` + `performance` (`57143`) | 335.5 | 1,413.4 | 0.0% | 0.0% | 0.00 | 35,537 | 0 | 0.0% |
| `survival` (Q16 NN) | 328.9 | 1,378.7 | 98.3% | 98.4% | 5.41 | 15,368 | 831 | 26.2% |

*Notes:*
- `powersave` ran first immediately after unplugging and likely caught a short background spike; its C2 residency and 7.00 ms average C2 duration match `balanced` closely.
- `performance` intentionally holds both clusters in `C0` for minimum wakeup latency.
- Screen-off deep sleep (`suspend-to-RAM`) is controlled by suspend/wakeup sources rather than the cpuidle governor.

## Credits

- **Masahito Suzuki** — original Nap CPUIdle Governor ([firelzrd/nap](https://github.com/firelzrd/nap))
- **kiran-embedded** — ARM64 4.14 port, `v0.7.1-aether-int` fixes, and Redmi Note 10 testing
