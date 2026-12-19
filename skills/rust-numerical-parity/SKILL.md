---
name: rust-numerical-parity
description: Enforces exact IEEE-754 floating-point, integer conversion, truncation, rounding, overflow, and signed-zero parity when porting numerical logic to portable Rust. Use when porting math/physics/simulation kernels, comparing f32 vs f64 behavior, investigating decimal or cumulative rounding drift, replacing std math helpers in no_std crates, or designing golden-vector regression tests.
---

# Rust Numerical Parity

## Purpose
Prevent silent numerical drift when porting deterministic math into `#![no_std]` Rust by preserving operation order, precision, and bit-level edge cases against independent oracles.

## Non-goals
- Do not optimize away observable rounding differences (for example, substituting `mul_add` or `start + i * step`) without explicit parity approval.
- Do not invent `NaN`/`Infinity` sanitization or defaults when the spec is silent.
- Do not generate expected test constants with the Rust code under test.

## Required inputs
1. Source formula, operand types (`f32`/`f64`/`i32`), and operation sequence.
2. Known static or golden vectors, plus whether bitwise parity or a justified absolute, relative, or ULP-based tolerance applies.
3. Input domain policy (finite-only, positive-only, overflow handling).
4. Target crate constraints (`no_std`, zero dependencies, Debug vs Release equivalence).

## Workflow
1. **Keep operation order intact.** Preserve operand precision and separate steps (`let d = dt * rate; x = x + d;` rather than accidental FMA; repeated addition rather than `start + i * step`).
2. **Check conversions and integer division.** Watch for signed integer truncation before negation or float cast, checked integer multiplication before `usize` conversion, and `f32`/`f64` promotion points.
3. **Build expected vectors independently.** Compute expected values and hex bits with an independent IEEE-754 oracle (Python `struct`, a C reference, or a recorded runtime trace), not ideal decimal arithmetic.
4. **Handle `no_std` truncation safely.** Check the exact safe integer domain. For `f32`, values with `|v| >= 2^23` are already exact integers, so two-decimal truncation is the identity and avoids `i64` saturation on `±f32::MAX`. Preserve `-0.0` (`0x8000_0000`) when the reference preserves it.
5. **Test chained and standalone steps separately.** When two vectors differ by 1 ULP, add a chained test that feeds step 1's actual computed bits directly into step 2 without reinitializing.
6. **Cross-check sampled inputs.** Compare any `no_std` helper against a `std` reference across boundary anchors (subnormals, `±0.0`, decimal edges, `±2^23`, `±f32::MAX`) and a fixed deterministic sample of accepted finite bit patterns (count only finite samples).
7. **State provenance.** Separate derived expectations (computed from a formula) from observed runtime evidence (recorded from the target application).

Detailed examples and hex tables: [references/numerical-pitfalls.md](references/numerical-pitfalls.md).

## Mandatory invariants
- Verify Debug vs Release parity for boundary and overflow paths.
- Check output slice capacity before writing any element; leave buffers unchanged on error.
- Avoid hidden FMA, fast-math, or wall-clock/RNG side effects.
- Document deferred policies (`NaN`, `±Infinity`, negative domain) instead of inventing clamps.

## Verification criteria
- Exact `to_bits()` assertions where bitwise parity is required (discrete transitions, integer conversions, same-ISA golden vectors).
- Justified absolute, relative, or ULP-based tolerances where exact bit-identity is not realistic across platforms (transcendental `libm` across OSes, compiler-permitted FMA, cross-ISA pipelines).
- Independent oracle comparison passes in Debug and Release with no external property-testing dependencies.
- Chained multi-step determinism passes identically across repeated runs.
- Behavioral fixtures: [evaluations/scenarios.md](evaluations/scenarios.md).

## Stop conditions
Stop and ask for clarification when two sources contradict each other on a guard condition, when non-finite behavior is unspecified, or when a formula lacks a verified reference.

## Output contract
1. Operation sequence and precision table.
2. Independently derived vector table (decimal, `f32` hex bits, comparison outcome).
3. Signed-zero, overflow, and non-finite policy status.
4. Reference comparison coverage (anchors plus finite sample count).
5. Remaining spec ambiguities or runtime-parity gaps.
