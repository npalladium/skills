# Semantic Model

Specify meaning independently of implementation. Select relevant questions; not every distinction needs its own model.

- Model for a stated purpose; make consequential omissions explicit.
- Different contexts may legitimately describe the same thing differently.
- Don't let a storage format or programming construct decide domain meaning.

## Semantic questions

- **Identity and relationships:** What identifies the same entity? Specify identifier scope, uniqueness, stability, reuse, and external versus internal identifiers; relationship cardinality and direction; ownership, sharing, transfer, and orphaned resources.
- **State and history:** Define invariants, valid transitions, terminal states, and reversibility. Distinguish entity identity from revision identity, current state from history, and logical deletion from physical removal; specify concurrent-change behavior, cascading deletion, retention, and recovery.
- **Time and ordering:** Define what each time value represents and how it affects validity and behavior. Define time zones, interval boundaries, expiry, and clock authority; specify total or partial ordering, tie-breaking, and sequence identity.
- **Information:** Distinguish unknown, absent, inapplicable, redacted, and not-yet-computed values where meaning differs; define nulls and defaults. Identify authoritative and derived data; specify recomputation, invalidation, and acceptable staleness. State what must survive versus what can be reconstructed.
- **Measurement:** Specify units, precision, rounding, aggregation, and measurement uncertainty.
- **Operations:** Define operation identity, idempotency, cancellation, completion, and reversal; distinguish requesting cancellation from stopping work or undoing effects.
- Distinguish domain invariants from current business policies.

## Physical model

Specify where consequential:

- Persistence boundaries.
- Partitioning and locality.
- Transactional boundaries.
- Retention and deletion semantics.
- Access patterns and acceptable consistency guarantees.

Show how physical choices preserve the semantic model.
