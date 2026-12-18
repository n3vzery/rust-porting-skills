# IEEE-754 Numerical Pitfalls (Generic Examples)

All hexadecimal bit patterns below were independently computed using IEEE-754 binary32/binary64 arithmetic.

## 1. Repeated addition vs index multiplication
When accumulating a fractional step such as `1.0_f32 / 6.0_f32` (`0x3e2aaaab`) starting from `-2.0_f32` (`0xc0000000`):

| Index `i` | Repeated add (`cur += step`) | `start + (i as f32) * step` | Match? |
|---:|---|---|---|
| 0 | `-2.0` (`0xc0000000`) | `-2.0` (`0xc0000000`) | Yes |
| 1 | `-1.83333337` (`0xbfeaaaab`) | `-1.83333337` (`0xbfeaaaab`) | Yes |
| 2 | `-1.66666675` (`0xbfd55556`) | `-1.66666663` (`0xbfd55555`) | **No (1 ULP)** |

**Rule:** Never replace `current += step` with `start + (i as f32) * step` unless bitwise differences are explicitly approved.

## 2. Decimal arithmetic trap (ideal math ≠ binary32)
Consider `e0 = -0.01_f32` (`0xbc23d70a`), `dt = 0.1_f32`, `rate = -0.1_f32`:
- `delta = f32(0.1_f32 * -0.1_f32)` = `-0.0100000007` (`0xbc23d70b`)
- `e1 = f32(e0 + delta)` = `-0.0199999996` (`0xbca3d70a`) — slightly **greater** than `-0.02`!
- `f64(e1) * 100.0` = `-1.9999999552965164`
- Truncated toward zero = `-1` → **`-0.00999999978` (`0xbc23d70a`)**, **NOT** `-0.02`!
- Therefore `trunc2(e1) < -0.01_f32` evaluates to **`false`**.

**Rule:** Always compute expected test constants with real IEEE-754 arithmetic, never mental base-10 math.

## 3. Signed zero under truncation
- IEEE-754 `f64::trunc(-0.5)` produces **`-0.0`** (`0x8000_0000` when cast to `f32`).
- Integer cast `(-0.5_f64 as i64) as f64` produces **`+0.0`** (`0x0000_0000`).
- Note that `-0.0 == +0.0` and `-0.0 < +0.0` is `false`, so comparisons agree, but `to_bits()` differs.
- In a dependency-free `#![no_std]` helper, explicitly restore `-0.0` when `result == 0.0 && value.is_sign_negative()` if matching `f64::trunc`.

## 4. `as i64` saturation on large finite `f32`
- Casting `f32::MAX` (`~3.4e38`) `* 100.0` to `i64` saturates to `i64::MAX` (`~9.22e18`), producing catastrophic error.
- Every finite `f32` with `|v| >= 8_388_608.0` (`2^23`) is already an exact integer (zero fractional bits). Returning `value` directly for `|v| >= 2^23` is mathematically exact for two-decimal truncation and eliminates overflow/saturation across the entire finite `f32` range.

## 5. Integer division & negation order
- `-(n / 2)` (signed integer division truncated before negation) yields `-2` for both `n = 5` and `n = 4`, and `+0.0_f32` (`0x0000_0000`, **not** `-0.0`) for `n = 1`.
- Casts `as f32` must happen *after* integer division and negation to preserve exact semantics.

## 6. Fused Multiply-Add (FMA) & non-finite policy
- `a.mul_add(b, c)` rounds once instead of twice; do not introduce it when matching separate `a * b + c`.
- `NaN <= 0.0` is `false`; document whether `NaN`/`±Infinity` pass through or are rejected — never add silent sanitization without approval.
