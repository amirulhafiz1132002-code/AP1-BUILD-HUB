# Hardware Inventory

**Authority:** AP1-BUILD-HUB. **Initial state:** no physical component confirmed.

Machine-readable source: `registry/hardware-inventory.json`, validated by `schemas/hardware-inventory.schema.json`.

Each item keeps independent state dimensions:
- Procurement: PLANNED, ORDERED, SHIPPED, RECEIVED, NOT_APPLICABLE, UNKNOWN.
- Installation: NOT_INSTALLED, INSTALLED, NOT_APPLICABLE, UNKNOWN.
- Compatibility: NOT_ASSESSED, COMPATIBLE, INCOMPATIBLE, CONDITIONAL, UNKNOWN.
- Functional verification: NOT_TESTED, PASSED, FAILED, BLOCKED, UNKNOWN.

Do not collapse these into one VERIFIED flag. Delivered does not mean installed; installed does not mean compatible or functionally verified.

Use neutral IDs such as `HW-CPU-001`. Record exact manufacturer/model and relevant specifications only when known. Evidence may include order confirmation, receipt, physical inspection, manufacturer specifications, assembly checkpoint, or test output. Keep serials/order identifiers private or redacted.

The initial registry intentionally has zero items. Populate it only after the user supplies or confirms component identity.
