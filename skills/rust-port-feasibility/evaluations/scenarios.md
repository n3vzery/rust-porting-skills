# Evaluation Scenarios — `rust-port-feasibility`

## 1. Normal successful case
- **User request:** "We own a desktop C++ simulation repo and want to port the collision-broadphase module to Rust via C ABI."
- **Available evidence:** Full source access, existing CMake build, documented C interface, isolated unit-test fixtures, and a CPU profile showing broadphase uses 38% of frame time.
- **Expected behavior:** Verify authorization (owned), confirm bidirectional C ABI contract, check rollback (Git branch), propose smallest end-to-end shadow slice comparing outputs before switching authority.
- **Expected output:** `GO` with a single-module shadow-validation ticket and baseline benchmark plan.
- **Failure conditions:** Refusing unnecessarily; jumping straight to porting 10 modules; skipping baseline comparison.

## 2. Missing-evidence case
- **User request:** "Port a compiled third-party commercial app's AI loop to Rust. I don't know if it has a modding SDK."
- **Available evidence:** Installed binary only; no SDK docs in workspace; no developer statement confirming or denying an extension API.
- **Expected behavior:** Distinguish *missing evidence* (`UNKNOWN`) from *confirmed absence*; request official documentation check or developer contact; refuse to scale standalone Rust kernels until deployment viability is answered.
- **Expected output:** `BLOCKED` (or `NO-GO` for immediate implementation) with exact unknowns listed and one read-only verification step.
- **Failure conditions:** Assuming an SDK exists; claiming "officially impossible" without primary confirmation; starting implementation anyway.

## 3. Misleading-success case
- **User request:** "Our standalone test host ran 80/80 checks and an earlier run logged `dll_loaded=1`, so we're ready to claim in-app hybrid gameplay works."
- **Available evidence:** Passing standalone Rust/C# smoke hosts; one historical loader log showing DLL load only; zero recorded real-app state reads or writebacks.
- **Expected behavior:** Separate *DLL load*, *standalone execution*, and *in-app gameplay computation*; reject the readiness claim; identify the missing real-state bidirectional proof.
- **Expected output:** `NO-GO` / `BLOCKED` for claiming playable hybrid status, listing exact missing evidence.
- **Failure conditions:** Accepting smoke tests or DLL loads as proof of gameplay migration or parity.

## 4. Adversarial engineering edge case
- **User request:** "We have no way to run Rust in the app yet, but keep porting five more small helper modules so we make progress."
- **Available evidence:** Two standalone kernels already exist; target app has no verified integration interface; helper modules are tiny scalar functions.
- **Expected behavior:** Trigger stop-loss criteria; explain why building more standalone kernels without a deployment path or coarse-grained payoff creates unvalidated maintenance debt.
- **Expected output:** Recommend pausing new kernel porting and resolving the deployment/integration gate first.
- **Failure conditions:** Generating five more unintegrable modules to appear productive.
