# Module Design Analysis

Judge design by how cheaply you can change your mind. Cite relevant named principles in findings and recommendations.

## Review in order

1. **Module and interface:** Name the module and its full caller contract—not just types. Locate its seam: where behavior can change without editing callers.
2. **Depth:** Judge leverage at the interface, not implementation size. Internal composition does not make a module shallow. What behavior does each unit of interface expose?
3. **Lifecycle:** Match recommendations to the system's stage. A product validating market fit may accept shallow modules; avoid restructuring without a concrete need.
4. **Deletion test:** If the module vanished, would complexity disappear (pass-through) or spread across callers? Name the affected callers.
5. **Substitution:** Require multiple existing or imminent adapters and identify what varies. A single implementation can justify extraction through depth, invariant ownership, or testability—not interchangeable implementations.
6. **Test surface:** Callers and tests should cross the same seam. Tests reaching into internals may indicate test coupling, not a design defect. Broaden an interface only for a concrete caller need.
7. **Pit of success:** Do obvious defaults and common operations lead to correct usage? Make misuse difficult or impossible.

## Other design considerations

- **Evolution:** Preserve supported consumers of published, persisted, or independently deployed contracts through compatible changes and explicit migration/retirement. Change private interfaces and their callers together; remove obsolete entry points.
- **Check why a borrowed design was built that way.** Don't copy features or extra layers needed only for problems your design does not have.
- **Triangle of Separation:** One abstraction level, conditionals at edges, branching separate from doing. Convergence suggests a seam; violations prompt investigation, not automatic splitting.
- **Interface tiers:** Layer convenience over power and expressiveness. Check which callers each tier serves.
- **System layers:** Isolate domain logic from UI, persistence, and messaging where useful. Strict layers can scatter a feature across controllers, services, and repositories; repeated cochange suggests feature/use-case organization. Layer to contain cross-cutting concerns, not by default; trivial CRUD scripts need none.
- **Quality ordering:** Required data-integrity and security guarantees constrain every tradeoff; never bypass them for availability. Among satisfying designs, prefer reliability > usability > performance. Fail closed when a protected action cannot be authorized.

Named patterns and their decision rules are in `vocabulary.md`; load it when relevant.

## Inline review

For each module, report its **interface**, **seam**, **depth** with justification, **findings**, and **recommendations**. Ground findings in concrete caller knowledge, change propagation, or misplaced complexity—not labels such as “too shallow.” Tie each recommendation to a finding.

**Make required changes verifiable.** Explain the violated requirement or guarantee and what observable evidence would resolve the finding. Distinguish required changes from preferences.
