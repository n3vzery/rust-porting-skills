---
name: rust-port-feasibility
description: Evaluates whether an incremental Rust hybrid port is technically viable, authorized, and worth building before committing to large implementation work. Use when asked to plan a Rust port, migrate modules from an existing application or compiled binary, assess native plugin/SDK availability, decide GO/NO-GO, or prevent endless standalone work with no deployment path.
---

# Rust Port Feasibility

## Purpose
Check whether a Rust port is authorized, deployable, reversible, and worth building before writing significant implementation code.

## Non-goals
- Do not write production port code, native hooks, loaders, or binary patches.
- Do not inspect or bypass DRM, licensing, or access controls.
- Do not treat a passing standalone test host as proof of integration with the target application.

## Required inputs
1. Target shape (source-available or binary-only, runtime, architecture, OS).
2. Documented extension mechanisms (official SDK, plugin API, external I/O).
3. Ownership, licensing, and authorization constraints.
4. Goal of the port (correctness, portability, or measured performance).
5. Persistent user-data locations and rollback constraints.

## Workflow
1. **Verify target and authorization.** Separate source-owned projects from binary-only releases. Confirm you are allowed to modify or redistribute derived artifacts.
2. **Check supported integration.** Look in official docs for an API, SDK, or plugin interface that can pass real state into Rust and accept outputs back. See [references/decision-matrix.md](references/decision-matrix.md).
3. **Classify evidence.** Mark each claim as observed source, observed log, reported claim, derived inference, or unknown. Missing local docs count as missing evidence (`BLOCKED`), not proof that an external API does not exist.
4. **Separate experiments from scaling.** Approval for a bounded feasibility experiment is not approval to port an entire subsystem. Get a minimal end-to-end proof running with real application inputs and outputs before porting more modules.
5. **Check data safety and rollback.** Confirm user data and settings are backed up or isolated. Verify that any check command is actually read-only before running it.
6. **Estimate computational payoff.** Check whether the target work is CPU-bound and large enough to amortize boundary overhead. Set up a baseline measurement plan before promising speedups.
7. **Issue a verdict.** Return exactly one of `GO`, `CONDITIONAL GO`, `BLOCKED`, or `NO-GO`, along with stop-loss criteria.

## Decision rules
- `GO`: Authorized target, verified bidirectional I/O contract, minimal end-to-end proof ready or passing, reversible rollback, and plausible benefit.
- `CONDITIONAL GO`: Viable design, but bounded items (baseline measurement, contract ambiguity, or stakeholder sign-off) must close before scaling.
- `BLOCKED`: A concrete prerequisite is missing or unverified (missing integration/SDK evidence, unverified user-data safety, or unresolved spec contradiction). Blocks progress without proving impossibility.
- `NO-GO`: Primary official evidence confirms no authorized, supported path exists to exchange real state with the target product, or measured total cost defeats the goal.

## Mandatory invariants
- Do not conflate app launch, library load, standalone computation, and in-app computation.
- Do not keep adding standalone kernels when deployment into the target product is unverified.
- Preserve newer legitimate user data over stale backups; never restore by default.

## Verification criteria
- Every feasibility claim cites a file or official source, or is tagged `UNKNOWN`.
- Stop-loss criteria state the exact condition that pauses further work.
- Behavioral fixtures: [evaluations/scenarios.md](evaluations/scenarios.md).

## Stop conditions
Stop and report to the project owner or stakeholder if the target has no source access and no verified integration interface, if authorization is unclear, or if verification risks overwriting user data.

## Output contract
1. Verdict (`GO`, `CONDITIONAL GO`, `BLOCKED`, or `NO-GO`).
2. Integration and ownership matrix (availability plus evidence class).
3. Evidence separation (launch vs load vs standalone vs in-app).
4. Hard blockers vs optional improvements.
5. Stop-loss criteria and one smallest next action.
