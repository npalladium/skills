---
name: architect
description: Analyze, review, or document codebase architecture. Triggers on requests about design quality, module structure, abstractions, seams, or architecture documentation (arch.md, ADRs, design docs). Not for general coding, bug fixes, or feature implementation.
---

# Load on demand

Load only relevant files or sections.

| Need | Load |
|------|------|
| Review module design or decide where a seam belongs | [design.md](design.md) |
| Write arch.md, an ADR, or a Design Doc | [documentation.md](documentation.md) |
| Define domain meaning or consequential physical choices | [semantic-model.md](semantic-model.md) |
| Specify fault assumptions and recovery guarantees | [fault-model.md](fault-model.md) |
| Specify threats and security guarantees | [threat-model.md](threat-model.md) |
| Define terms or compare named patterns | [vocabulary.md](vocabulary.md) |
| Write or review requirements, calibrate detail, or frame vision and scope | [requirements.md](requirements.md) |
| Choose a diagram | [diagrams.md](diagrams.md) |
| Review system architecture or an architecture document | [architecture-review.md](architecture-review.md) |
| Review class/module design before construction | [module-review.md](module-review.md) |

# Constraints

- Do not substitute vocabulary terms (*API, boundary, service, signature*) unless genuinely using their reserved sense. Before using these terms, consult their definitions in `vocabulary.md`.
- Do not measure depth by implementation size—judge it as leverage at the interface.
- Introduce a substitution interface only when multiple adapters exist or are imminent. A single implementation can justify module extraction through depth, invariant ownership, or a useful test surface; it does not by itself justify interchangeable implementations.

# Terminology

Translate rejected terminology, or drop it; terminology is a tool, not a loyalty test.

# Related skills

Use `security-design` for security guarantees and authorization; `code-design` for intra-module tactics; `commit` for staging and history hygiene.

Source attribution: [references.md](references.md).
