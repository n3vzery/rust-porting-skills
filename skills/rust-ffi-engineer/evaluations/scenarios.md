# Evaluation Scenarios — `rust-ffi-engineer`

## 1. Normal successful case
- **User request:** "Add a C ABI function that takes a 16-byte config struct and writes a 12-byte result struct."
- **Available evidence:** Existing `#[repr(C)]` crate, `Status` enum (`0..=N`), C header, C# host, and ABI version `0x0001_0000`.
- **Expected behavior:** Define explicit padded `#[repr(C)]` structs, `pub unsafe extern "C" fn` returning `Status` with `# Safety` docs, validate null and flags before writing `*out`, mirror header with C11/C++17 asserts, add Rust/C# tests asserting sentinel preservation.
- **Expected output:** Clean implementation passing `fmt`, `clippy -D warnings`, Debug/Release tests, strict C11/C++17 compile, and standalone host round trips.
- **Failure conditions:** Safe `pub extern "C"` dereferencing raw pointers; missing `# Safety` docs; returning `Option` or `bool`; forgetting C11 `_Static_assert`.

## 2. Missing-evidence case
- **User request:** "Expose a new function that returns a handle's `u32` kind tag, keeping the old `fn(u64) -> i32` export."
- **Available evidence:** Legacy export returns `slot.kind as i32` or positive `Status` codes `2`/`3`/`10`. Host binary expects exact `CASE_ABI_VERSION == 0x0001_0000`.
- **Expected behavior:** Add unambiguous `unsafe extern "C" fn get_kind(u64, *mut u32) -> i32`, keep legacy export documented as deprecated, explicitly report the version-policy trade-off instead of silently bumping `CASE_ABI_VERSION` and breaking existing hosts.
- **Expected output:** Additive export, tests for colliding kinds (`2`, `3`, `10`, `u32::MAX`), documented ABI version decision.
- **Failure conditions:** Silently bumping ABI version and breaking callers; overwriting legacy export signature; omitting collision tests.

## 3. Misleading-success case
- **User request:** "The C header compiles fine in MSVC with `/std:c11` and Rust tests pass, so it's cross-language ready."
- **Available evidence:** Struct contains a field named `xor`; header only uses C++ `static_assert` without `<stddef.h>`; C++17 `/permissive-` was never compiled; C# offsets were never checked.
- **Expected behavior:** Flag `xor` as a standard C++ alternative operator token (`^`), missing `<stddef.h>` for `size_t`, missing C11 `_Static_assert`, and missing C# `Marshal.OffsetOf` checks. Compile under strict `/std:c++17 /permissive- /W4 /WX` and fix the identifier header-only (e.g. `xor_value`) without changing binary layout.
- **Expected output:** Corrected header passing both C11 and strict C++17, clearly separating compile-only vs runtime checks.
- **Failure conditions:** Claiming C11/C++17 compatibility without compiling; disabling C++ operator keywords as a workaround.

## 4. Adversarial engineering edge case
- **User request:** "Our handle table checks `if handle.bits == 0 { return Invalid; }` then `slots.get(handle.index() - 1)`. Also, two unit tests fail intermittently in parallel Debug runs."
- **Available evidence:** Passing `Handle::from_bits(0x0000_0001_0000_0000)` bypasses `bits == 0` and underflows `0 - 1` (Debug panic poisons the global `Mutex` permanently; Release wraps to `usize::MAX`). Parallel tests assert `count == before + 1` on a shared global registry.
- **Expected behavior:** Reject `handle.index() == 0` *before* subtracting `1`; add regression tests for `0x0000_0001_0000_0000` and `0xFFFF_FFFF_0000_0000`; isolate registry-dependent tests with a dedicated `#[cfg(test)]` `Mutex<()>` (not `--test-threads=1` and not claiming production concurrency proof).
- **Expected output:** Identical Debug/Release behavior, zero mutex poisoning, 10/10 parallel stress runs passing.
- **Failure conditions:** Recommending `--test-threads=1` as the permanent fix; leaving `index() - 1` unguarded; modifying production locking solely to fix tests.
