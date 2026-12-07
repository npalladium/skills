# Checklists

Use relevant checks when designing, preparing changes, or reviewing code. Automate what tools can check; use these for the rest.

| Change | Checklist |
| --- | --- |
| Behavior, performance, or simplification | Behavior and simplicity |
| Extracting a function or method | Function extraction |
| Branches or loops | Control flow; Loops |
| Errors or input boundaries | Defensiveness |
| Primitive data or variables | Primitive data types; General considerations in using data |
| Mutable state, multi-step changes, or retries | Stateful operations |
| Language or runtime semantics | Language-specific checks |

## Behavior and simplicity

Establish expected input sizes, concurrency, deployment topology, and performance requirements. State unresolved assumptions.

### Correctness, safety, and performance

- [ ] **Correctness:** Are edge cases handled—empty input, zero, last item, rounding, and time zones? Do callers and return contracts agree? Is the same domain rule applied consistently? Do equivalent overloads and alternate access paths preserve the same validation and failure guarantees, with intentional differences explicit?
- [ ] **Security:** Are input validation and authorization enforced at the appropriate boundaries? Are injection defenses, randomness, and secret handling appropriate to the required guarantees?
- [ ] **Data integrity:** Can swallowed errors, write ordering, partial failure, or missing transaction boundaries lose data or leave invalid state?
- [ ] **Scale:** At the expected load, are check-then-write races, work repeated by every process, unbounded collections, per-item queries, and quadratic work addressed? Does shared state have coordination beyond a single process? When input arrives in chunks, does processing each new chunk rescan everything received so far? That can turn a linear operation into quadratic work.
- [ ] **Tests:** Do planned or existing tests catch plausible failures in consequential branches, parsers, financial calculations, security decisions, and data writes? Prioritize useful failure detection over coverage percentages.
- [ ] **Speed:** Do cost estimates or measurements support the expected latency, throughput, and resource requirements? Distinguish estimates from measured results. Address material slowdowns; treat small hot-path improvements as suggestions unless those requirements make them significant.

### Simplification

- [ ] **Delete:** Can dead code, unused options, flags and configuration, or speculative features be omitted or removed? Before declaring existing code unused, check dynamic references and supported external consumers as well as direct callers.
- [ ] **Reuse:** Can helpers implementing the same operation or rule share a canonical implementation? Identify its location; do not consolidate different concepts merely because their code looks similar.
- [ ] **Standard library / platform:** Can suitable built-in capabilities replace custom code or a dependency while preserving required semantics? Fewer lines alone does not justify reimplementing a dependency.
- [ ] **Merge:** Can near-copies of the same knowledge that must change together be consolidated?
- [ ] **Split:** Are unrelated responsibilities separated? Extract by responsibility or meaningful abstraction, not line count; do not create helpers merely to shorten a function.

## Function extraction

Use when deciding whether to extract code into a function or method, or verifying that an existing one earns its place. A function or method should serve at least one of these:

- Reduce complexity—hide deep nesting or a complicated algorithm.
- Introduce an intermediate, understandable abstraction.
- Avoid duplicate code.
- Support subclassing—smaller overrides, less duplication.
- Hide a sequence—the order in which events must be processed.
- Improve portability—wrap nonportable operations.
- Simplify a complicated boolean test behind a well-named function.
- Improve performance—one place to tune, cache, or optimize.
- Isolate complexity.
- Hide implementation details.
- Limit the effects of changes.
- Hide global data.
- Make a central point of control.
- Facilitate reusable code.
- Accomplish a specific refactoring.

## Control flow

For any function or method with non-trivial control flow.

- Are boolean values tested implicitly, not compared explicitly to `true`/`false`?
- Are expressions simplified by adding new boolean variables, functions, or decision tables?
- Are boolean expressions stated positively?
- Are tests written in number-line order?
- Are nested statements simplified—by retesting, `if`/`else`, `case`, extracting a function or method, or polymorphism?
- If a function or method's decision count exceeds ~10, is there a good reason not to redesign it?

## Loops

For any function or method containing loops.

- Is `while` used instead of `for` where flexibility was needed?
- Is the loop entered only from the top?
- Is initialization placed directly before the loop?
- Is housekeeping grouped at the start or end of the loop?
- Does the loop perform only one function?
- Is a long loop especially clear?
- Is the loop index an ordinal or enum, never floating-point?
- Does the loop index have a meaningful name?
- Does the loop avoid index cross-talk between nested loops?
- Does the loop end under all possible conditions?
- Are safety counters used, if standard for the project?
- Is the termination condition obvious?
- Are `break` and `continue` used correctly?

## Defensiveness

For a function, method, class, or subsystem before merging or releasing.

**General:**
- Does the function or method protect itself from bad input data?
- Do assertions document assumptions, including pre- and postconditions?
- Are assertions used only for conditions that should never occur—not for expected errors?
- Does the architecture or high-level design specify a set of error-handling techniques?
- Does it specify whether error handling favors robustness or correctness?
- Have barricades been created to contain the damage from errors?
- Are debugging aids used, and installed so they can be activated or deactivated without fuss?
- Is the amount of defensive code appropriate—neither too much nor too little?
- Have offensive-programming techniques been used to make errors hard to overlook during development?

**Security:**
- Does input-checking guard against buffer overflows, SQL injection, HTML injection, integer overflows, and the like?
- Do error messages avoid revealing information that would help an attacker?

## Stateful operations

Use for code that owns mutable state, changes it in multiple steps, or may retry side effects.

- When the same mutable fact exists in multiple places, is its authority defined within each consistency boundary, with every writer and synchronization path explicit?
- When authoritative data changes, are derived values invalidated or recomputed within the allowed staleness?
- For a multi-step state change, are the invariant and commit points explicit, and does failure after each commit leave valid or recoverable state?
- If cancellation arrives after effects begin, are committed effects and the operation's outcome handled explicitly? Cancellation does not imply rollback.
- If an operation may repeat after an unknown outcome, is automatic retry prohibited or made idempotent with a stable idempotency key and atomic deduplication whose record lasts for the full retry window?

## Primitive data types

For any function or method that manipulates primitive data.

**Numbers:**
- Does the code avoid magic numbers?
- Does it anticipate divide-by-zero?
- Are type conversions obvious?
- Does it avoid mixed-type comparisons?

**Integers:**
- Does integer division behave as intended, and is overflow avoided?


**Strings:**
- Does it avoid magic strings and characters, and is it free of off-by-one errors?

**Booleans:**
- Are extra boolean variables used to document and simplify tests?

**Enums:**
- Are enums used instead of named constants or booleans where they're richer?

**Constants:**
- Are named constants used in data declarations and loop limits rather than literals, and used consistently—never mixed with bare literals?

**Arrays:**
- Are indexes within bounds and free of off-by-one errors?
- Is subscript order correct in multidimensional arrays, with the right index variable in each nested loop?

**Custom types:**
- Do domain-specific types clarify meaning or enforce invariants that primitives would lose?
- Are type names oriented to real-world entities rather than redefining predefined types?

## General considerations in using data

For variable hygiene in a function, method, or class.

**Initialization:**
- Does each function or method check input parameters for validity?
- Are variables declared close to where they're first used?
- Are variables initialized as they're declared, where possible?
- Where declare-and-initialize isn't possible, are variables initialized close to first use?
- Are counters and accumulators initialized properly and reset each time they're reused?
- Are variables reinitialized properly in code that runs repeatedly?

**Other usage:**
- Do all variables have the smallest scope possible?
- Are references to a variable kept as close together as possible?
- Do control structures match the data types?
- Are variables bound at appropriate times—balancing the flexibility of late binding against its complexity?
- Does each variable have one and only one purpose?
- Is each variable's meaning explicit, with no hidden meanings?

## Language-specific checks

Apply every matching group.

### Exception-based languages (Java, Python, Ruby, C#, etc.)

- Are exceptions handled or translated where recovery or context is available?
- Do exceptions match the API's abstraction and carry safe diagnostic context?
- Are ignored exceptions explicitly justified?

### Explicit result/error languages (C, Go, Rust, etc.)

- Is each error or result handled, propagated, or explicitly discarded?

### Identity/value equality languages (Java, Python, JavaScript, etc.)

- Does each comparison use the intended identity or value semantics?

### C-style imperative loop languages (C, C++, Java, C#, etc.)

- Are intentional infinite loops idiomatic rather than fake-bounded?
- Does each `for` header contain only iteration control, without body mutation of its variable?
- Are post-loop values captured explicitly rather than inferred from the final index?
