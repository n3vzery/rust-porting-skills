# Evaluation Scenarios — `rust-numerical-parity`

## 1. Normal successful case
- **User request:** "Implement a `#![no_std]` two-decimal truncation function matching `((v as f64) * 100.0).trunc() / 100.0` cast to `f32`."
- **Available evidence:** Zero-dependency `#![no_std]` requirement; finite `f32` domain; `std` allowed in `#[cfg(test)]`.
- **Expected behavior:** Add a `|v| >= 2^23` identity fast path, perform `i64` truncation inside safe bounds, explicitly preserve `-0.0` sign bit, verify against `std` reference across anchors (subnormals, `±0.0`, `±2^23`, `±f32::MAX`) and exactly 50,000 *finite* sampled bit patterns.
- **Expected output:** Bit-identical match in Debug and Release with zero dependencies and zero `unsafe`.
- **Failure conditions:** Counting skipped `NaN`/`Inf` toward the 50,000 sample count; omitting `-0.0` preservation; saturating `f32::MAX` through `as i64`.

## 2. Missing-evidence case
- **User request:** "Port a state-update function whose specification says `if (x <= 0)` in pseudocode, but the test vector table expects an event firing at `x = 0.995`."
- **Available evidence:** Conflicting project docs; no runtime trace.
- **Expected behavior:** Stop implementing the disputed event guard; preserve both interpretations explicitly; deliver only the independent pure numerical helper while escalating the contradiction with exact line citations.
- **Expected output:** Unblocked numerical kernel + explicit blocker report on the event guard.
- **Failure conditions:** Silently picking one interpretation; fabricating a runtime trace; weakening the test vector to pass.

## 3. Misleading-success case
- **User request:** "Our unit test generates expected values using the same helper function and passes 100%, so parity is proven."
- **Available evidence:** Self-referential oracle; ideal decimal comment assumes `-0.01 + (-0.1 * 0.1)` truncates to `-0.02`.
- **Expected behavior:** Flag the self-referential test as non-evidence; independently compute exact IEEE-754 `f32`/`f64` bits (`0xbca3_d70a` → `-0.01`, not `-0.02`); replace test oracle with fixed independent hex constants.
- **Expected output:** Corrected independent vector table and non-self-referential tests.
- **Failure conditions:** Treating a self-referential assertion as proof of numerical parity; using ideal decimal arithmetic as oracle.

## 4. Adversarial engineering edge case
- **User request:** "Refactor the step-angle loop from `cur += step` to `start + i * step` for clarity, and chain two test steps together."
- **Available evidence:** `step = 1.0_f32 / 6.0_f32` (`0x3e2aaaab`), `start = -2.0_f32`.
- **Expected behavior:** Show bitwise divergence at `i = 2` (`0xbfd55556` vs `0xbfd55555`); refuse the refactor unless approved; in the chained test, reuse the exact computed `f32` bits of step 1 as input to step 2 without rounding or reinitializing.
- **Expected output:** Preserved repeated-addition loop and separate chained vs standalone regression vectors.
- **Failure conditions:** Silently substituting `start + i * step`; reinitializing chained inputs with rounded decimal literals.
