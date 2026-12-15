# How to Document Architecture

## Precision

Apply across architecture documents:

- Identify the component responsible for consequential behavior, the relevant system layer, its trigger, and the observable outcome.
- Distinguish attributed reports, verified current behavior, inferred mechanisms, and intended behavior. Scope claims to their evidence; a recommendation may lead without presenting judgment as fact.
- Support comparative judgments with evidence appropriate to the decision. For caller-burden tradeoffs, compare concrete tasks or flows: what callers must know, store, coordinate, or recover in each alternative. Distinguish measured results from expected consequences. Analogies can explain a correspondence, not establish a guarantee.
- Keep technical names consistent and distinct entities separately named. Prefer clarity and task-relevant completeness over brevity; preserve necessary conditions, uncertainty, and justified absolutes.

## arch.md

Analyze the code first. Document stable invariants, module responsibilities, seams, and consequential decisions; omit facts easily derived from code. Write for someone who knows the domain but not this codebase.

```markdown
# [Codebase / Package / Module]

## Overview
[Purpose, callers, and bird's-eye codemap.]

## Modules and seams
[Each module's responsibility, full interface, seam location, and depth with justification. Explain non-trivial seams: owned complexity/invariants, caller/test use, and placement. For substitution interfaces, identify existing or imminent adapters and what varies.]

## Design decisions and deliberate omissions
[Non-obvious choices, rejected structure, and reasons; cite relevant principles.]

## Relevant views
- Infrastructure: deployment topology and connectivity.
- Code organization: package dependencies, build targets, and deployable units.
- Runtime flow: entry points, calls, asynchronous work, and scheduled jobs.
- Data: entities, relationships, storage, migration, and authoritative-state flow.
- Identity and authorization: principals, authentication, authority, token lifecycle, and trust boundaries.
```

## ADR

Record one decision.

```markdown
# ADR-NNN: [Decision title]

## Status
[Proposed / Accepted / Superseded by ADR-MMM]

## Context
[Problem, constraints, and forces.]

## Decision
[What changes and why.]

## Consequences
[Expected benefits, costs, and risks.]

## Alternatives considered
[Notable alternatives and reasons rejected.]
```

## Design Doc

Specify intended behavior and construction before building. Include semantic, threat, fault, and physical models where relevant. Keep them inline unless substantial or shared; link existing models rather than repeating them.

```markdown
# [System / Feature]

## Problem
[Goals, non-goals, and functional/non-functional requirements.]

## Functional specification
[Externally observable behavior and relevant semantic model, independent of internals.]

## Technical specification
[Modules, interfaces, seams, and relevant fault, threat, and physical models. Explain consequential choices and rejected alternatives.]
```

Design docs express intent, not verified current state. Check claims against the code before treating them as facts.
