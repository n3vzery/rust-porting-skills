# Rust Porting Skills

Four standalone Agent Skills for incremental Rust ports and native-library integrations. Use them with an AI coding agent when you need to check whether a port makes sense, design a safe C ABI, keep floating-point behavior aligned with an existing implementation, or measure whether crossing a language boundary actually pays off.

Nothing here requires compilation or external dependencies.

## Installation

Clone the repository or download the [latest release](https://github.com/n3vzery/rust-porting-skills/releases/latest):

```sh
git clone https://github.com/n3vzery/rust-porting-skills.git
```

Copy each desired skill directory from `skills/` into the skill discovery directory supported by your coding agent, keeping the complete skill directory together. Each skill works on its own and uses relative internal links. Check your agent's documentation for where it looks for skills.

## Skills

| Skill | When to use it |
| --- | --- |
| [`rust-port-feasibility`](skills/rust-port-feasibility/SKILL.md) | Before writing code: check source or SDK access, authorization, rollback safety, and whether there is a real path to exchange state with the target app. |
| [`rust-ffi-engineer`](skills/rust-ffi-engineer/SKILL.md) | When writing or reviewing `extern "C"` exports, `repr(C)` layouts, opaque handles, error codes, panic boundaries, C/C++ headers, or C# P/Invoke declarations. |
| [`rust-numerical-parity`](skills/rust-numerical-parity/SKILL.md) | When porting `f32`/`f64` or integer math and you need to preserve operation order, rounding, truncation, signed zero, overflow behavior, and independent test oracles. |
| [`rust-performance-engineer`](skills/rust-performance-engineer/SKILL.md) | When benchmarking a Rust library against an existing baseline and separating kernel time, boundary overhead, GC effects, and measurement noise. |

## Examples

Example prompts:

- **Feasibility:** "We want to move the spatial query step of our C++ simulation into Rust. We own the source and have a plugin boundary. Is it worth porting, and what is the smallest proof we should build first?"
- **FFI review:** "Check this Rust `extern "C"` file against its C header and C# P/Invoke structs. Look for layout mismatches, missing `# Safety` notes, ambiguous return codes, and header issues under strict C++17."
- **Numerical parity:** "Review this `no_std` port of our two-decimal truncation and step integration. Check whether our tests rely on decimal assumptions or the code itself instead of an independent IEEE-754 reference."
- **Performance:** "Benchmark calling `eval_step` from C# via P/Invoke versus running it directly in managed C#. Use the same bounded inputs, track GC collections and spread, and tell me if the boundary cost wipes out the savings."

## Skill structure

Each directory under `skills/` follows the same layout:

- `SKILL.md`: YAML frontmatter (`name` and `description`) plus the main workflow.
- `references/`: checklists, decision tables, and worked examples intended for on-demand lookup (actual resource loading depends on the agent client).
- `evaluations/scenarios.md`: four test scenarios per skill (16 total) covering a normal case, missing evidence, a misleading success, and an edge case.

Those 16 scenarios are Markdown fixtures for manual review. Live execution across different agent clients has not been verified yet.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for layout rules, numerical verification expectations, and link checks.

## License

MIT License. Copyright (c) 2026 n3vzery. See [LICENSE](LICENSE). If you copy or redistribute an individual skill or a substantial portion of it, keep the MIT notice with it.
