# PC Environment Verification

Purpose: repeatable baseline after physical assembly and network access.

A. Identify OS edition/build, architecture, CPU, RAM, storage/free space, GPU/driver, network adapters, and firmware. Mark unavailable fields explicitly.

B. Capture existing runtimes, package managers, build tools, and drivers before changes. Do not assume phone tools already exist on PC.

C. Reconcile project dependency declarations, versions, platform constraints, sources, disk impact, and conflicts. Produce a proposed install plan; installation is separately approval-gated.

D. After approved setup, verify versions/imports and run tests. Record exact command, exit status, timestamp, environment, output, and evidence. Package import success is not proof of model inference.

E. Hand verified environment facts to AMRHZ-AI-13 for model loading and inference checks.

States: UNKNOWN (not inspected), PARTIAL (some facts captured), READY (named checks passed for named scope), BLOCKED (documented issue prevents named task). Boot or internet access alone never means the whole PC is READY.
