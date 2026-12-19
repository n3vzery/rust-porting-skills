---
name: rust-ffi-engineer
description: Designs, implements, and audits safe C ABI boundaries for application-owned Rust cdylib/staticlib libraries consumed by C, C++, C#, or other native hosts. Use when creating extern "C" exports, defining repr(C) structs, reviewing raw pointer safety, designing generational handle registries, handling panics across FFI, validating C/C++/C# header compatibility, or fixing flaky global-registry tests.
---

# Rust FFI Engineer

## Purpose
Build and audit thin, versioned C ABI boundaries for application-owned Rust libraries and documented, authorized integration interfaces.

## Non-goals
- Do not design process injection, unauthorized hooks, binary patches, or proxy loaders.
- Do not move host-engine ownership or platform APIs into the portable Rust core.
- Do not pass Rust-native types (`bool`, `Option`, `Vec`, `String`, slices, trait objects) across the ABI.

## Required inputs
1. Target architecture(s), calling convention, and host languages (C11, C++17, C# P/Invoke, etc.).
2. Operations to expose (prefer coarse-grained requests over chatty scalar calls).
3. Host lifetime, ownership, and threading rules.
4. Compatibility and versioning policy (`major << 16 | minor`).

## Workflow
1. **Define POD structs.** Use `#[repr(C)]`, fixed-width integers (`u32`, `u64`, `i32`, `u8`, `f32`), and explicit `_pad` fields so tail layout does not depend on compiler defaults. Keep `bool` and `Option` out of ABI structs.
2. **Separate errors from values.** Return a `#[repr(i32)]` status code exclusively and write payloads via `out` parameters. Never mix positive error codes with arbitrary unsigned payload values.
3. **Validate before arithmetic or mutation.** Reject null pointers and unknown flag bits before locking or writing. In one-based generational handle designs that reserve zero as invalid (one common pattern, not mandatory for every ABI), reject `index == 0` before computing `index - 1`. Leave `*out` untouched on every error.
4. **Mark pointer-dereferencing exports `unsafe`.** Any `pub extern "C" fn` that dereferences a caller pointer must be `pub unsafe extern "C" fn` with a `# Safety` section covering alignment, readable/writable range, buffer capacity, lifetime, non-overlap/aliasing, and null handling. Do not suppress `clippy::not_unsafe_ptr_arg_deref` crate-wide.
5. **Contain panics accurately.** Configure `panic = "unwind"` where unwinding Rust panics are caught inside a host process. Wrap fallible exports in `catch_unwind` and return an internal error code. A Rust panic reaching a non-unwinding `extern "C"` boundary aborts the process; a foreign exception entering Rust across a non-unwinding `extern "C"` boundary is undefined behavior. `catch_unwind` catches unwinding Rust panics. It cannot catch aborting panics, and its behavior when encountering foreign exceptions must not be relied upon. Undefined behavior cannot be recovered through panic handling. `extern "C-unwind"` permits unwinding at the ABI boundary but does not itself establish a safe cross-language exception policy.
6. **Guard shared state and isolate tests.** Document mutex poisoning behavior so recoverable malformed input cannot poison a global mutex. Serialize unit tests touching a global registry with a dedicated `#[cfg(test)]` `Mutex<()>` instead of relying on `--test-threads=1`.
7. **Mirror and compile-test headers.** Include `<stddef.h>` and `<stdint.h>` in the C header. Avoid C++ alternative operator keywords (`and`, `or`, `xor`, `not`, `bitand`, `bitor`, `compl`) as field names. Add matching C11 `_Static_assert` and C++ `static_assert` checks for size, alignment, and every field offset.
8. **Verify across hosts.** Compile headers with strict flags (`/W4 /WX`, `/permissive-` or `-Wall -Wextra -Werror -pedantic`), check C# blittable `Marshal.SizeOf` and `Marshal.OffsetOf` for every field, and run standalone round-trip hosts against the same built DLL.

Detailed checklist: [references/review-checklist.md](references/review-checklist.md).

## Mandatory invariants
- No unwinding across non-unwinding `extern "C"` boundaries.
- No pointers escaping into Rust heap memory; use opaque handles (such as generational integers or another documented scheme) for persistent state.
- Write output memory only after all fallible checks succeed.
- Keep existing exports compatible across minor ABI versions; check symbol availability and ABI version before use.
- Never imply in docs that a null check makes an arbitrary non-null pointer valid.

## Verification criteria
- Format, clippy (`-D warnings`), Debug and Release unit tests pass.
- Parallel test stress runs pass without global-registry races.
- C11 and C++17 compile cleanly. Always distinguish compile-only header fixtures from linked and executed interoperability tests.
- Standalone host round trips verify sizes, offsets, valid/boundary/error cases, and sentinel preservation.
- Behavioral fixtures: [evaluations/scenarios.md](evaluations/scenarios.md).

## Stop conditions
Stop and report if a change breaks the ABI version policy, requires undefined behavior to test, introduces unreviewed `unsafe`, or relies on undocumented third-party internals.

## Output contract
1. ABI version and compatibility impact.
2. Struct layout table (size, alignment, field offsets, padding).
3. Pointer `# Safety` and error-channel summary.
4. Verification matrix distinguishing compiled, executed, and unverified hosts.
5. Remaining concurrency or platform gaps.
