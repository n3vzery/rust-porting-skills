# FFI Boundary Review Checklist

## Layouts & headers
- [ ] Every cross-boundary struct has `#[repr(C)]` and explicit padding fields (`_pad`, `_tail`).
- [ ] No `bool`, `Option<T>`, `usize` in structs, `String`, or `Vec<T>` cross the boundary.
- [ ] C header includes `<stddef.h>` for `size_t` / `offsetof` and `<stdint.h>` for fixed-width ints.
- [ ] Include guards tested by double-including the header first in a clean translation unit.
- [ ] No C++ alternative operator keywords used as identifiers (`xor`, `and`, `or`, `not`, `compl`, `bitand`, `bitor`).
- [ ] Both C11 `_Static_assert` and C++ `static_assert` check `sizeof`, alignment (`_Alignof`/`alignof`), and **every** field's `offsetof`.
- [ ] C# P/Invoke structs use blittable scalar fields where possible (avoid `ByValArray` on hot paths) and assert `Marshal.SizeOf` + `Marshal.OffsetOf` for all fields.

## Safety & errors
- [ ] Every `pub extern "C"` function that dereferences a caller pointer is `pub unsafe extern "C"` with `# Safety` docs (alignment, range, capacity, lifetime, aliasing, null).
- [ ] No blanket `#![allow(clippy::not_unsafe_ptr_arg_deref)]`.
- [ ] No success/error return-value collisions (use `Status` return + `out` parameter).
- [ ] In one-based generational handle designs reserving zero, invalid handle checks test `index == 0` **before** `index - 1` (covers non-zero generation + zero index!).
- [ ] Invalid flag bits rejected with an explicit error status.
- [ ] `*out` is never modified on any error path; tests assert sentinel preservation.
- [ ] `catch_unwind` wraps every fallible export; `panic = "unwind"` verified in both dev and release profiles.
- [ ] Comments state panic-boundary semantics accurately: a Rust panic reaching non-unwinding `extern "C"` aborts the process; a foreign exception entering Rust across non-unwinding `extern "C"` is UB; `catch_unwind` catches unwinding Rust panics. It cannot catch aborting panics, and its behavior when encountering foreign exceptions must not be relied upon. Undefined behavior cannot be recovered through panic handling. `C-unwind` permits unwinding at the boundary but does not establish a safe cross-language exception policy.
- [ ] Null checks are never described as validating arbitrary non-null pointers.

## Concurrency & testing
- [ ] Production mutex poisoning behavior is documented (returns internal error, never UB).
- [ ] Do not confuse a test-only `Mutex<()>` serialization guard with production thread-safety proof.
- [ ] Registry-dependent tests acquire the test-only guard (recovering from poison with `unwrap_or_else(|p| p.into_inner())` so one failed test does not cascade).
- [ ] Run parallel stress tests (e.g., 10× Debug + 10× Release with `--test-threads=8`).
- [ ] Clearly document which host checks were *compile-only* vs *linked and executed*.
- [ ] Never test invalid non-null pointers via UB.

## Granularity & versioning
- [ ] Prefer coarse-grained stateless or batched requests over chatty per-field/per-object calls.
- [ ] Expose an explicit ABI version export and document whether the host checks exact equality or major/minor compatibility.
- [ ] Deprecate legacy ambiguous exports in docs rather than breaking existing callers silently.
