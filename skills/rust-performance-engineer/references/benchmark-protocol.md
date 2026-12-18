# Reproducible Benchmark Protocol

## 1. Real application baseline (before optimization)
- Lock display resolution, graphics preset, starting state/scene, and background apps.
- Run a fixed warm-up (e.g., 60 s), then ≥3 identical runs (e.g., 180 s each).
- Record: average FPS, **1% low FPS**, frame-time percentiles (`p50`, `p95`, `p99`), CPU utilization, and GPU utilization.
- Classify bottleneck:
  - **GPU-bound:** CPU optimization cannot improve frame rate — stop CPU porting for speed.
  - **CPU-bound:** profile to locate real hot spots before choosing Rust candidates.

## 2. Microbenchmark hygiene (kernel & FFI boundary)
- **Zero extra dependencies:** use `std::time::Instant` + `std::hint::black_box` (Rust) and `Stopwatch` + `[MethodImpl(NoInlining)]` + static sink (C#).
- **Build flags:** Rust `--release`; C# `/optimize+ /platform:x64`.
- **Input stability:** generate one deterministic bounded slice outside timing; read immutable inputs (or reset before each timed region) so repeated rounds do **not** drift into a different branch or fast path.
- **Equal work:** never leave extra `+`/`*` operations inside one scenario while omitting them in another.
- **Structs:** verify blittability (scalar padding bytes vs `[MarshalAs(ByValArray)]`) and note explicitly which layout was measured.
- **Alternating order:** alternate A/B execution per round to reduce thermal/frequency drift bias.
- **GC tracking:** snapshot `GC.CollectionCount(0/1/2)` before and after measured regions in managed hosts.
- **Statistics:** run ≥15 rounds; sort samples; report **median**, **min**, **p95**, and **max** — never cherry-pick the minimum. These are descriptive statistics, not by themselves proof of statistical significance. When making significance claims, require adequate repetitions, workload equivalence, measurement uncertainty, practical effect size, and appropriate statistical analysis; avoid calling regressions or improvements from noise.

## 3. Reading the numbers
- `boundary_cost ≈ dll_call_median - direct_kernel_median`.
- `transition_cost ≈ managed_pinvoke_median - native_dll_call_median`.
- **Scalar offload rule of thumb:** if the *measured* `managed_pinvoke_median` exceeds `managed_baseline_median` beyond run-to-run noise, scalar offloading is a net **regression** for that runtime and workload — reject it and only consider coarse-grained/batched boundaries where `kernel_work >> transition_cost`. Avoid assuming any language or boundary is universally faster or slower.
- **Distinguish clearly:**
  - *Repeated scalar calls* (looping `N` times over a single-item ABI) ≠ *true batch ABI* (1 crossing for `N` items).
  - *Standalone managed runtime* ≠ *compiled AOT/native runtime* (e.g., IL2CPP).
  - *Microbenchmark throughput* ≠ *application FPS*.
