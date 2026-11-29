# Hardware Records

**Owner:** AP1-BUILD-HUB. **State:** DRAFT. No physical component is confirmed by this initial record.

## Responsibility
- AP1-BUILD-HUB: physical inventory, procurement, compatibility, assembly, and PC setup evidence.
- AMRHZ-AI-13: runtime capability detection, dependency readiness, model loading, and inference verification.
- amrhz-architecture-core: shared governance/evidence standards; unchanged by this work.

## Rules
1. Never infer a model, purchase, payment, delivery, installation, or test result.
2. Use UNKNOWN for unknown facts and null for an unprovided optional value.
3. Keep procurement, installation, compatibility, and functional verification separate.
4. Every inspected/verified claim needs an evidence reference.
5. Never store passwords, API keys, payment credentials, private addresses, or identity documents.
6. Schema validity is not proof that hardware exists or works.

## Start sequence
Populate one item per user-confirmed component; reconcile receipts; inspect labels/specifications; assess compatibility; record assembly checkpoints; then capture the PC environment. Pass verified runtime facts to AMRHZ-AI-13. Do not mark runtime ready from inventory alone.

## Files
See HARDWARE-INVENTORY.md, PROCUREMENT-AND-PAYMENT.md, HARDWARE-COMPATIBILITY.md, ASSEMBLY-CHECKPOINTS.md, PC-ENVIRONMENT-VERIFICATION.md, PHONE-PC-SYNCHRONIZATION.md, registry/hardware-inventory.json, schemas/hardware-inventory.schema.json, and evidence/hardware/README.md.
