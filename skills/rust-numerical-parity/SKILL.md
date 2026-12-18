---
name: rust-numerical-parity
description: Enforces exact IEEE-754 floating-point, integer conversion, truncation, rounding, overflow, and signed-zero parity when porting numerical logic to portable Rust. Use when porting math/physics/simulation kernels, comparing f32 vs f64 behavior, investigating decimal or cumulative rounding drift, replacing std math helpers in no_std crates, or designing golden-vector regression tests.
---

# Rust Numerical Parity

## Purpose
Prevent silent numerical drift when porting deterministic computational logic into `#![no_std]` Rust by reproducing observable operation order, precision, and bit-level edge cases against independent oracles.

## Non-goals
- Do not optimize away observable rounding differences (e.g., substituting `mul_add` or `start + i * step`) without explicit parity approval.
- Do not invent sanitization for `NaN`/`Infinity` or default values when the specification is silent.
- Do not use the Rust implementation under test to generate its own expected test constants.

## Required inputs
1. Specification of exact source formula, operand types (`f32`/`f64`/`i32`), and operation sequence.
2. Known static/golden vectors and whether **bitwise parity** or a justified **absolute, relative, or ULP-based tolerance** applies.
3. Input domain policy (e.g., finite-only, positive-only, overflow handling).
4. Target crate constraints (`no_std`, zero dependencies, Debug vs Release equivalence).

## Workflow
1. **Lock exact operation order:** Preserve operand precision and separate steps (e.g., `let d = dt * rate; x = x + d;` — no accidental FMA; repeated addition vs `start + i * step`).
2. **Audit conversions & integer division:** Check signed integer truncation *before* negation or float cast, checked integer multiplication before `usize` conversion, and `f32` ↔ `f64` promotion/narrowing points.
3. **Evaluate vectors independently:** Before writing tests, compute expected `f32`/`f64` values and hexadecimal bit patterns with an independent IEEE-754 oracle (e.g., Python `struct`, C reference, or recorded runtime trace). Never use ideal decimal math as the oracle!
4. **Handle `no_std` truncation/rounding safely:** Verify the exact safe integer domain (e.g., for `f32`, `|v| >= 2^23` are already exact integers so two-decimal truncation is identity, avoiding `i64` saturation on `±f32::MAX`). Explicitly preserve `-0.0` (`0x8000_0000`) when the reference operation preserves it.
5. **Distinguish chained vs standalone steps:** When two vectors differ by 1 ULP, add a chained regression test reusing the previous step's actual computed bits directly without reinitializing.
6. **Sample & cross-check:** Compare any `no_std` helper against a `std` reference across boundary anchors (subnormals, `±0.0`, decimal edges, `±2^23`, `±f32::MAX`) and a fixed deterministic sample of *accepted* finite bit patterns (count only finite samples).
7. **Report provenance honestly:** Separate *derived* expectations (computed from a formula) from *observed runtime* evidence (recorded from the target application).

Detailed examples & hex tables: [references/numerical-pitfalls.md](references/numerical-pitfalls.md).

## Mandatory invariants
- Verify exact Debug vs Release parity for all boundary and overflow paths.
- Validate output slice capacity *before* writing any element; leave buffers unchanged on error.
- Avoid hidden FMA, fast-math, or wall-clock/RNG side effects.
- Document any deferred policy (`NaN`, `±Infinity`, negative domain) explicitly rather than inventing clamps.

## Verification criteria
- Exact bit-pattern assertions (`to_bits()`) where bitwise parity is required (e.g., discrete transitions, integer conversions, golden vectors on the same ISA/rounding mode).
- Justified absolute, relative, or ULP-based tolerances where exact bit-identity is not a realistic portable guarantee (e.g., transcendental `libm` functions across OSes, compiler-permitted FMA, or cross-ISA floating-point pipelines).
- Independent oracle comparison passes in Debug and Release with zero external property-testing dependencies.
- Chained multi-step determinism test passes identically across repeated runs.
- Behavioral fixtures: [evaluations/scenarios.md](evaluations/scenarios.md).

## Stop conditions
Stop and request clarification when two specification sources contradict each other on a branch/guard condition, when non-finite behavior is unspecified, or when a target `f32` formula lacks a verified reference.

## Output contract
1. Exact operation sequence & precision table.
2. Independently derived vector table (decimal, `f32` hex bits, comparison outcome).
3. Signed-zero, overflow, and non-finite policy status.
4. Reference comparison coverage (anchors + finite sample count).
5. Remaining specification ambiguities or runtime-parity gaps.
