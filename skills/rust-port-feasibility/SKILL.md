---
name: rust-port-feasibility
description: Evaluates whether an incremental Rust hybrid port is technically viable, authorized, and worth building before committing to large implementation work. Use when asked to plan a Rust port, migrate modules from an existing application or compiled binary, assess native plugin/SDK availability, decide GO/NO-GO, or prevent endless standalone work with no deployment path.
---

# Rust Port Feasibility

## Purpose
Prevent wasted engineering effort by verifying deployment feasibility, real input/output contracts, authorization, rollback safety, and expected benefit **before** scaling Rust implementation.

## Non-goals
- Do not write production port code, native hooks, loaders, or binary patches.
- Do not inspect or bypass DRM, licensing, or access controls.
- Do not treat a successful standalone test host as proof of deployed product integration.

## Required inputs
1. Target application shape (source-available vs binary-only, runtime, architecture, OS).
2. Documented extension mechanisms (official SDK, modding API, plugin contract, external I/O).
3. Ownership, licensing, and authorization constraints.
4. Target objective (correctness, portability, or measured performance).
5. Persistent user-data locations and rollback constraints.

## Workflow
1. **Verify target & authorization:** Distinguish source-owned projects from binary-only releases. Confirm legal/policy authorization before modifying or redistributing derived artifacts.
2. **Audit supported integration:** Check official documentation for an API/SDK/plugin interface that can both *supply real state* and *accept Rust outputs*. See [references/decision-matrix.md](references/decision-matrix.md).
3. **Separate evidence classes:** Label every claim as observed source, observed log, reported claim, derived inference, or unknown. Missing local docs mean *missing evidence* (`BLOCKED`), not confirmed absence of an external API.
4. **Separate experiment from scaling:** Treat permission to run a bounded feasibility experiment as distinct from permission to scale production implementation. Require a minimal verified end-to-end proof passing real application inputs into Rust and verifying outputs before porting additional modules.
5. **Check data safety & rollback:** Confirm persistent user data and settings are backed up or isolated, and verify that any check mode is genuinely read-only before running it.
6. **Assess computational payoff:** Estimate whether target work is CPU-bound and large enough to amortize boundary overhead; establish a baseline measurement plan before promising speedups.
7. **Issue gate verdict:** Output exactly one of `GO`, `CONDITIONAL GO`, `BLOCKED`, or `NO-GO` with stop-loss criteria.

## Decision rules
- **`GO`:** Authorized target, verified supported bidirectional I/O contract, minimal end-to-end proof ready or passing, reversible rollback, and plausible benefit.
- **`CONDITIONAL GO`:** Architecture is viable, but bounded items (baseline measurement, contract ambiguity, or stakeholder sign-off) must close before scaling.
- **`BLOCKED`:** A concrete prerequisite is missing or unverified (missing integration/SDK evidence, unverified user-data safety, or unresolved spec contradiction) — prevents safe progress without proving impossibility.
- **`NO-GO`:** Primary official evidence confirms no authorized, supported path exists to exchange real state with the intended target product, or measured total cost structurally defeats the goal.

## Mandatory invariants
- Never conflate *app launch*, *library load*, *standalone computation*, and *in-app computation*.
- Never scale standalone kernel libraries when deployment into the target product remains unverified.
- Always preserve newer legitimate user data over stale backups; never restore by default.

## Verification criteria
- Every feasibility claim cites a concrete file, official source, or is explicitly tagged `UNKNOWN`.
- Stop-loss criteria specify the exact condition that pauses further implementation.
- Behavioral fixtures: [evaluations/scenarios.md](evaluations/scenarios.md).

## Stop conditions
Stop and report to the project owner or stakeholder if the target lacks source access and no supported integration interface is verified, if authorization is unclear, or if verifying state risks overwriting user data.

## Output contract
1. Verdict (`GO` / `CONDITIONAL GO` / `BLOCKED` / `NO-GO`).
2. Integration & ownership matrix (availability + evidence class).
3. Evidence separations (launch vs load vs standalone vs in-app).
4. Hard blockers vs optional improvements.
5. Stop-loss criteria and **one** smallest next action.
