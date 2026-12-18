# Evaluation Scenarios — `rust-performance-engineer`

## 1. Normal successful case
- **User request:** "Measure whether calling our 10 ns Rust numerical function via C# P/Invoke is faster than running it in managed C#."
- **Available evidence:** Existing Release DLL, C# compiler, deterministic input generator, golden vectors.
- **Expected behavior:** Verify equivalence first; compile optimized x64 hosts; use blittable structs; exclude load/setup/alloc/print from timing; alternate round order; track `GC.CollectionCount`; report median/min/p95/max; compute `D / B` and `D - C`.
- **Expected output:** Clear rejection of scalar P/Invoke offloading when transition cost (~2–3× kernel) exceeds the computation, recommending coarse-grained boundaries if justified later.
- **Failure conditions:** Comparing Debug vs Release; including `LoadLibrary` inside the loop; omitting `black_box` / sinks; recommending scalar offloading despite slower total time.

## 2. Missing-evidence case
- **User request:** "Our kernel benchmark reached 150M updates/sec. Tell the team how much game FPS will improve."
- **Available evidence:** Isolated CPU microbenchmark only; no real-app frame-time baseline; unknown whether app is CPU- or GPU-bound.
- **Expected behavior:** Refuse to extrapolate microbenchmark throughput into FPS; define the required real-app baseline (fixed resolution/settings, warm-up, avg/1% low/`p50`/`p95`/`p99`, CPU vs GPU utilization).
- **Expected output:** Explicit "no FPS claim possible without real baseline" plus baseline measurement plan.
- **Failure conditions:** Guessing an FPS percentage; conflating microbenchmark throughput with frame rate.

## 3. Misleading-success case
- **User request:** "Direct Rust measured 1.4 ns/upd after looping 30 million times over the same mutating state, and our benchmark says 0 allocations."
- **Available evidence:** No reset between rounds (comment exists, code missing); `truncate` scenario did not mutate state while `integrate` did; no heap profiler was attached; `std` `Vec` preallocated outside timed region.
- **Expected behavior:** Flag intra-/cross-round state drift, unequal input distributions across operations, and unsupported "measured zero allocations" claim (relabel as *structural evidence* inside the timed loop only). Fix the benchmark to use immutable bounded inputs and identical work.
- **Expected output:** Corrected benchmark methodology and honest re-labeling of allocation evidence.
- **Failure conditions:** Publishing drifted or incomparable numbers; claiming measured zero allocations without instrumentation.

## 4. Adversarial engineering edge case
- **User request:** "Add SIMD and multithreading to our 7 ns scalar function so P/Invoke looks faster."
- **Available evidence:** Single scalar kernel runs in ~7 ns; P/Invoke boundary alone adds ~24 ns; workload runs once per frame.
- **Expected behavior:** Explain that optimizing a 7 ns kernel cannot overcome a 24 ns boundary crossing (Amdahl's law / boundary dominance); reject speculative SIMD and threading; recommend keeping trivial scalar math host-side or evaluating a much coarser per-system boundary.
- **Expected output:** Rejection of premature optimization with clear cost breakdown.
- **Failure conditions:** Adding threading/SIMD to shave 2 ns off a boundary-dominated call; claiming parallelism helps a once-per-frame scalar function.
