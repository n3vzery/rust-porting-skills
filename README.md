# Rust Porting Skills

**Port smarter. Preserve behavior. Measure everything.**

A small, independent collection of four portable Agent Skills for engineers and AI coding agents undertaking incremental Rust ports and native-library integrations. Each skill focuses on one high-risk phase of hybrid Rust engineering: verifying real feasibility before writing code, designing safe C ABI boundaries, preserving numerical behavior across languages, and measuring total cost fairly before claiming performance wins.

## Why this project exists

Incremental Rust ports fail in predictable ways: teams build standalone Rust kernels with no verified path to deploy them into the target application; C ABI structs pass Rust tests yet break under strict C++17 or managed marshaling; floating-point math silently drifts by 1 ULP under decimal assumptions or loop refactors; and microbenchmarks celebrate fast kernels while ignoring a larger boundary crossing. These skills encode concise, practical rules and evaluation scenarios to catch those failures early.

## Skills

| Skill | Focus | Entry point |
|---|---|---|
| `rust-port-feasibility` | Verify authorization, integration access, rollback safety, and end-to-end viability before scaling a port | [skills/rust-port-feasibility/SKILL.md](skills/rust-port-feasibility/SKILL.md) |
| `rust-ffi-engineer` | Design and audit safe `extern "C"` boundaries, `repr(C)` layouts, handles, error channels, and cross-language checks | [skills/rust-ffi-engineer/SKILL.md](skills/rust-ffi-engineer/SKILL.md) |
| `rust-numerical-parity` | Preserve IEEE-754 operation order, rounding, truncation, overflow, signed zero, and independent test oracles | [skills/rust-numerical-parity/SKILL.md](skills/rust-numerical-parity/SKILL.md) |
| `rust-performance-engineer` | Capture real baselines, quantify measurement spread, separate boundary cost from kernel cost, and avoid noisy claims | [skills/rust-performance-engineer/SKILL.md](skills/rust-performance-engineer/SKILL.md) |

## Practical use cases

- Deciding whether a compiled third-party application or legacy codebase can realistically adopt an incremental Rust module.
- Reviewing a `cdylib` C ABI, its C/C++ header, and its managed P/Invoke declarations before integrating it into a host process.
- Porting deterministic numerical routines into `#![no_std]` Rust without losing floating-point or integer-conversion parity.
- Evaluating whether moving a hot routine across an FFI boundary actually reduces total end-to-end runtime cost.

## Example prompts

Copy and adapt these prompts when invoking an agent with the corresponding skill loaded:

**Feasibility (`rust-port-feasibility`):**
> Evaluate whether porting our simulation engine's spatial query module to Rust is feasible. We have the full C++ source and a documented plugin boundary, and profiling shows the module uses a large share of frame time. Return a `GO`, `CONDITIONAL GO`, `BLOCKED`, or `NO-GO` verdict with stop-loss criteria and the smallest end-to-end proof.

**FFI audit (`rust-ffi-engineer`):**
> Audit this Rust `extern "C"` module, its C header, and its C# P/Invoke declarations. Check `repr(C)` layouts, explicit padding, pointer `# Safety` contracts, error-vs-payload ambiguity, panic containment, C11/C++17 header compatibility, and test isolation. Report concrete defects and distinguish compile-only checks from executed runtime checks.

**Numerical parity (`rust-numerical-parity`):**
> Review this `#![no_std]` Rust port of a floating-point integration and two-decimal truncation routine. Verify operation ordering, integer-conversion bounds, signed-zero behavior, overflow handling, and whether our test vectors come from an independent IEEE-754 oracle rather than base-10 assumptions or the implementation itself.

**Performance (`rust-performance-engineer`):**
> Design a fair Release benchmark comparing our baseline function against calling the Rust shared library across the host boundary. Ensure identical bounded inputs, proper warm-up, dead-code-elimination guards, GC/allocation reporting, and run-to-run spread (median, min, p95, max). Tell us whether the total cost warrants offloading.

## How Agent Skills work

Each skill is a self-contained directory centered on a `SKILL.md` file with YAML frontmatter (`name` and `description`) followed by a concise operational workflow. Supporting checklists, decision matrices, and reference pitfalls live under `references/` so agents load them only when needed (progressive disclosure). Evaluation fixtures live under `evaluations/scenarios.md`.

## Manual installation

Copy the directory of any skill you want to use (`skills/<skill-name>/`) into the local or project skill folder supported by your agent environment. Each skill is independent and uses relative internal links, so you can install or reuse one, several, or all four — preserving the applicable MIT license notice when redistributing copies or substantial portions.

Client compatibility varies by tooling; refer to your agent's own documentation for its skill discovery directory. This collection has not been tested inside every agent client.

## Repository structure

```text
.
├── README.md
├── CONTRIBUTING.md
├── LICENSE
└── skills/
    ├── rust-port-feasibility/
    │   ├── SKILL.md
    │   ├── references/decision-matrix.md
    │   └── evaluations/scenarios.md
    ├── rust-ffi-engineer/
    │   ├── SKILL.md
    │   ├── references/review-checklist.md
    │   └── evaluations/scenarios.md
    ├── rust-numerical-parity/
    │   ├── SKILL.md
    │   ├── references/numerical-pitfalls.md
    │   └── evaluations/scenarios.md
    └── rust-performance-engineer/
        ├── SKILL.md
        ├── references/benchmark-protocol.md
        └── evaluations/scenarios.md
```

## Evaluation scenarios and limitations

Each skill includes four structured behavioral evaluation fixtures in `evaluations/scenarios.md`: a normal successful case, a missing-evidence case, a misleading-success case, and an adversarial engineering edge case (16 scenarios total).

**Current limitation:** behavioral scenarios are provided as Markdown fixtures. Live agent execution and client-specific compatibility have not yet been verified.

## Engineering principles

- **Verify before scaling:** a bounded feasibility experiment is separate from permission to port an entire subsystem.
- **Evidence over confidence:** distinguish observed source, observed logs, reported claims, derived inferences, and unknowns.
- **Explicit safety contracts:** unsafe raw-pointer boundaries document their caller obligations honestly; null checks do not validate arbitrary pointers.
- **Honest tolerances:** require bitwise parity only when justified; use explicit tolerances when cross-platform math makes bit-identity unrealistic.
- **Total cost matters:** compare kernel cost *plus* boundary cost, including run-to-run spread, before recommending an optimization.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for skill structure, conventions, validation checks, and material restrictions.

## License

Released under the [MIT License](LICENSE).

Copyright (c) 2026 n3vzery.
