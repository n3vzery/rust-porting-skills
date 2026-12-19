# Feasibility Decision Matrix

## Gate criteria

| Dimension | `GO` | `CONDITIONAL GO` | `BLOCKED` | `NO-GO` |
|---|---|---|---|---|
| Ownership & licensing | Confirmed owned or explicitly authorized | Pending written confirmation for distribution | Unclear rights to inspect/ship | Prohibited |
| Source / SDK access | Original source or documented bidirectional SDK | SDK exists; exact contract unverified | External existence unknown | Binary-only with no supported interface |
| Real I/O contract | Inputs, units, outputs, errors documented | Minor edge cases open | Contradictory core contract | Cannot read/write real state |
| End-to-end slice | Smallest reversible proof runnable now | Blocked on 1–2 bounded prerequisites | No runnable integration path | Requires unauthorized patching |
| Baseline benefit | CPU-bound workload dominates call cost | Plausible; baseline not yet captured | Missing measurement plan | Trivial scalar call dominated by FFI cost |
| Rollback / user data | Isolated test data; verified read-only check | Backup exists; restore unverified | Unknown live data state | Irreversible overwrite risk |

## Stop-loss rules

Pause implementation when **any** of the following holds:
1. More than two standalone modules are completed with zero verified path to receive real application state.
2. External official documentation shows no SDK/plugin interface and the user has not authorized an alternative strategy.
3. The measured boundary transition cost exceeds the kernel execution cost by >2× with no viable batching boundary.
4. A restoration script can overwrite newer legitimate user data without explicit diff review.

## Evidence distinction checklist

- **Confirmed absence:** A primary official source explicitly states a feature is unsupported.
- **Missing evidence:** Local files or secondary summaries do not mention a feature (`UNKNOWN`, not proven absent).
- **Historical load:** A log confirms a dynamic library loaded in memory; it does not prove application state was processed.
- **Standalone pass:** An external host called the Rust library with synthetic vectors; it does not prove target-app integration.
