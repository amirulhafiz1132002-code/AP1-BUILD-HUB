# Phone ↔ PC Synchronization

Phone/Termux remains a supported development/control environment. PC is an additional runtime/build environment only after its capabilities are verified. Git repositories remain the source-controlled project record; local paths, caches, model weights, and credentials are not automatically shared.

Rules: synchronize source through approved Git workflows; inspect status/diffs before writes; never copy secrets or credential stores; keep large model files/caches outside Git unless intentionally tracked; record each device's OS/architecture/runtime/dependencies separately; do not transfer test results between devices as if equivalent; stop and reconcile conflicts before selecting a state.

Readiness flow: PHONE BASELINE → PC BASELINE → SOURCE RECONCILIATION → DEPENDENCY PLAN → APPROVED SETUP → PROJECT TESTS → MODEL LOAD → INFERENCE → INTEGRATED VERIFICATION. Online connectivity alone does not complete synchronization.
