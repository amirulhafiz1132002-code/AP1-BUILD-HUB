# Procurement and Payment Records

Track procurement without retaining sensitive financial credentials.

Allowed fields: component ID, vendor if supplied, seller-listed model, order date/currency/amount if user elects, procurement state, redacted order reference, evidence reference, and supported warranty/return dates.

Never store full card numbers, security codes, bank credentials, passwords, authentication codes, API keys, unredacted identity documents, private delivery addresses, or personal contact details.

State flow: PLANNED → ORDERED → SHIPPED → RECEIVED. Each transition needs evidence. Chat statements or estimates are not proof of delivery. At receipt, compare the delivered item to the exact order; record discrepancies as OPEN until reconciled. Preserve history when cancelled or returned.
