---
name: code-design
description: Direct heuristics and tips for structuring code—naming, state/data modeling, control flow, coupling, abstraction tactics, readability, defensiveness, and project hygiene. Use when writing non-trivial new code, refactoring, reviewing a diff, or deciding how to structure a module/API/data model. Not for throwaway scripts, prototypes, or one-off code that won't be maintained.
metadata:
  author: npalladium
  version: "2.7.0"
---

# Code Design

Lookup-style tactics, ordered broad→narrow: project → module → state → function → naming → documentation. Jump to the scope of the decision; ⭐ marks the highest-leverage heuristics. Apply with judgment, not dogma.

For reviewing existing code against construction-level checklists (function or method extraction, control flow, loops, defensiveness, primitive data types, variable use), see `checklists.md`.

*Related: the `architect` skill for system/architecture-level design and design docs; the `commit` skill for staging, commit messages, and history hygiene.*

## Default workflow

1. Define constraints and state invariants.
2. Set module boundaries and isolate effects.
3. Shape functions; then name and document the design.
4. Review relevant construction concerns in `checklists.md`.

## Project-level tactics

### Hygiene

- **Follow established conventions.** Prefer the applicable project, language, framework, organization, and team conventions over introducing a second local pattern; diverge only for a concrete correctness or maintainability reason.
- ⭐ **Always-green main:** keep a fixed check set trustworthy. Diagnose flakiness; fix nondeterministic tests, quarantine only with an owner and exit condition, and delete only obsolete or reliably replaced coverage.
- ⭐ **Make every rule deterministic.** Express rules as automated checks—tests, linters, architecture/dependency tests (fitness functions)—not prose. If your taste can be a test, make it one.
- **Split tests fast vs slow:** seconds (local+CI) vs minutes (CI only); run benchmarks as tests so they don't rot.
- **One-command reproducible setup and one-command reproducible build**, with few entry points (a lint is a test).
- **What you can't automate, codify** into a style guide.

### Build it early

- **CI, automated deploys, test framework** from day one.
- **Plan compatibility from day one for protocols/APIs/formats that cross deployment boundaries, evolve independently, or outlive a process.** Preserve meaning, defaults, ordering, failure behavior, and wire shape; version—or otherwise make compatible—persisted data and formats exchanged by independently deployed producers and consumers, especially at boundaries you don't control.
- **Observability:** wide canonical logs, state-change logs, "critical" location logs at the minimum.
- **Paginate every list endpoint from day one**—even if it currently returns one item—for consistent response shapes and future growth without API changes. Use a deterministic total order and define how concurrent changes affect later pages, such as through cursor or snapshot semantics.

### Operability & bounds

- **Debuggable systems.**
  - Every error carries safe context (operation, relevant state) and a reference ID; exclude sensitive data (credentials, PII, regulated data, etc.).
  - Ship toggleable production diagnostics, not dev-only logging.
  - Make test failures diagnosable without a rerun.
  - Write error messages for the reader—minimize cognitive load and provide context: show an example, a likely fix, or a hint, not just what failed.
- **Bound everything.** Anything that can grow, wait, or consume resources needs a deliberate limit. Examples: `LIMIT` queries; cap updates/deletes/queues; rate-limit actions. For wire data, bound bytes or cardinality and provide pagination, streaming, or chunking when valid data can exceed the limit. Isolate downstream failure with timeouts; use circuit breakers or bulkheads where needed to meet the required failure isolation.

## Module-level tactics

### Coupling & cohesion

Make module connections small, direct, visible, and flexible (easy to substitute).

- ⭐ **Make dependencies explicit and narrow.** Prefer cohesive inputs that expose only the required contract. Judge coupling by knowledge of another module's representation, reliance on mutable ambient state, and required coordination—not argument count. A no-argument call is not loosely coupled when it relies on hidden object or global state. Kill control coupling with intent-named methods (`save`/`save_without_validations`, not `save(false)`).
- **Trade strong coupling for connascence-of-name.** Swapping shared execution-order / value / algorithm coupling for agreement on a name (magic value → named constant, positional → named args) wins; also cut how many parts change together, and keep them close.
- **Locality of Behaviour.** Understand a unit by reading it alone: keep related code close, surface call sites, hide only implementation. Avoid action-at-a-distance; trades against DRY/SoC—cross-file violations hurt most.
  - **No train-wreck chains** (`a.getX().getY().doZ()`)—they couple the caller to a navigation path.
  - **Keep logic with its data**—same method if possible, else same object, at least same package. *Feature envy* (a method using another object's data more than its own) means the logic belongs on that other object.
- **One purpose per concept.** Keep concepts independent (types/actions don't cross-reference); coordinate via explicit boundary syncs. A misplaced boundary shows two ways:
  - *Divergent change*—one unit changes for two unrelated reasons → split it.
  - *Shotgun surgery*—one change forces little edits across many units → group them.
- **Let the declared type state the contract.** Return the interface that expresses exactly what you promise, no more—the declared type tells the reader as much as the implementation does.
  - `Iterable`/`Collection`—you only guarantee elements (hides implementation; discourages order/mutation assumptions).
  - `List`—order is part of the contract.
  - `Set`—uniqueness.
  - `Map`—keyed access.
  - `Optional`—at most one; may be absent.
  - `Stream`/lazy iterator—produced lazily, possibly large; consume once.

### Boundaries & effect isolation

- ⭐ **Functional core, imperative shell.** Push I/O, clock, randomness to a thin shell; keep the core pure—deterministic, tests with plain values.
  - **Examples:** for a hard-to-test class (UI renderer, event-loop handler, broker callback), extract logic into a tested object and leave a thin untested wiring shell.
- **Separate decision from action** (triangle of separation, *the same split within one function*): compute *what* to do apart from doing it; push branching to the edges so the core runs straight-line and tests alone.
- **Prefer pure functions, then small impure ones, then objects.** Maximize pure functions; next, small (1–4 param) functions that touch the outside world; only then domain objects wrapping them.
- **Testability through seams, not ceremony.** Reserve DI for real I/O boundaries (clock, network, DB) where a fake swaps in; the pure core needs none.
  - **Mock only at the unmanaged edge.** Asserting on mock calls (communication-based testing) is the least-preferred style: reserve it for outgoing commands to unmanaged out-of-process dependencies (message bus, third-party API). Don't mock in-process collaborators—test them through observable behaviour.
- **Do not orphan concurrent work.** Every spawned task is awaited, cancelled with its parent, or transferred to an explicit longer-lived owner.

### Abstraction

- **Proximity over premature abstraction.** Small duplication, or copies modeling *different* concepts → place them side by side, not behind a flag-laden shared abstraction.
- **A good abstraction has few conditionals**—groups similarities, separates differences. A condition-laden procedure interleaving unrelated ideas wants breaking up.
- **Don't wrap working third-party code "just in case"**—an untested wrapper is pure friction.
- **Layer convenience over power.** Convenience overloads call through to one canonical (fullest) implementation. Separate the layers by namespace when the low-level interface is complex; co-locate when easy fallback matters more.

## State & data tactics

- ⭐ **Make illegal states unrepresentable (MISU).** N booleans = 2^N states, few legal—use an enum/tagged union so only valid states compile (and extend cleanly). The general move: push correctness into types so the compiler rejects bad states, not runtime checks—
  - **Domain types over primitives.** `Money`/`EmailAddress`, not `double`/`string`—a validated type can't hold garbage; "stringly-typed" fields scatter validation. (Skip universal primitives: counts, indices.)
  - ⭐ **Parse, don't validate.** Convert untrusted input to trusted *typed* values once at the boundary; the core never re-checks stable value invariants. Predicates over mutable state must be checked at the authoritative action or commit boundary. Prefer total functions + explicit errors over partial functions + exceptions.
  - **Programmatic, not semantic, interfaces.** What the compiler can't enforce gets misused—encode assumptions ("array must be sorted", "call within a transaction") as types/asserts/builders, not comments.
- **Multi-status entities → explicit state machine.** Enumerate states *and* legal transitions so illegal moves can't be invoked—MISU for the moves, not just the states. The transition table is the spec.
- **Choose state representations by the information required.** Store a timestamp when transition time matters (`deleted_at`), a history when past transitions matter, and one status enum for mutually exclusive states. A boolean fits when only the current truth value matters.
- **Avoid boolean blindness.** A bare `bool` loses which proposition was true—prefer named enums/variants.
- **Zero-one-infinity.** Avoid arbitrary small maxima; preserve exactly-one domain invariants and otherwise model zero or many, with operational bounds.
- **Prefer meaningless IDs.** Synthetic opaque keys over fact-encoding IDs—encoded meaning eventually lies. Keep mutable attributes as separate fields; never overload the identifier.
- **Preserve relationship constraints.** For same-typed relations, establish whether reversing the relation preserves its meaning, is forbidden, or represents an independent relation. Choose representations and update rules that preserve the required direction, cardinality, and uniqueness under simultaneous, duplicate, or merged updates; symmetry alone does not dictate a storage structure.
- **Prefer immutability.** `const`/`final`/frozen for values stable after construction; shared mutable state changes under other callers. Limit mutability to where you need it.
- **Construct fully-formed objects.** A constructor returns a ready-to-use, valid object—no separate `init()` to forget. Provide one constructor per coherent input set, each funnelling to a single primary constructor that does the initialization.

## Function tactics

### Control flow

Control flow is a tree of possible states; each condition prunes branches—prune as early as possible so less code runs on fewer paths.

- ⭐ **Four-block function shape:**
  - **Declare**—gather inputs, state the contract.
  - **Validate**—preconditions; fail before acting.
  - **Process**—core logic.
  - **Commit & respond.**
- ⭐ **Guard clauses for special cases; `else` for core branches.** Bail early on exceptional/short cases to de-indent the main path (each dropped `else` removes a nesting level); keep `else` when both arms are core responsibility—don't scatter related conditional logic.
- ⭐ **Command-Query Separation.** A function returns a value *or* changes state, not both—unless the dual role *is* the contract, then name it so (`get_or_create`, `ensure_*`).
- **Handle unmatched cases deliberately.** For closed variants, prefer compiler-checked exhaustive matching and avoid catch-all branches that hide newly added cases. For open inputs, define unknown-case behavior explicitly. Make intentional no-op fallthrough clear.
- **Prefer declarative over imperative.** For parts that are simple facts with no sequence or conditionals, state them declaratively.
  - **Branching:** turn a hardcoded `if`/`switch` cascade into a lookup table / transition map the code interprets—easier to extend, audit, test; pairs with the state-machine table.
- **Anti-if patterns:**
  - **Boolean params** (`create(true, false)` is opaque at the call site) → two named methods, or a named enum/variant.
  - **Type switches:** use exhaustive matching for closed variants; use polymorphism or dispatch for open ones.
  - **Model absence explicitly.** Translate external nulls at boundaries; use `Option`/`Optional`, empty collections, or domain results only when their meanings fit. Do not collapse unknown, absent, inapplicable, redacted, or not-yet-computed values when callers need to distinguish them.
- **Push *decision* ifs up; *data-validation* ifs down.** They only seem to conflict:
  - **Decision branches** ("which thing to do") → hoist to the caller: control flow in one place, dead branches exposed, inner functions do one unconditional thing.
  - **Data/error branches** (null/parse/status-code) → push down to where data enters, so callers don't re-implement checks.
  - **Reconciliation:** the source parses raw input to a precise type *once* (push down); everyone above branches on clean *meaning* (push up). Distinguish failure modes by type (`FetchById` throws vs `FetchByIdOptional` returns null), not one ambiguous `null`.
- **Push `for`s down.** Operate on whole batches inside a function, not one element per call—amortizes per-call cost, enables vectorization. Hoist loop-invariant conditions out of hot loops.

### Readability

- **One level of abstraction per function.** Keep all statements at one altitude—don't mix high-level orchestration with low-level detail; extract the detail behind a named call.
- **Lower per-function load:** fewer variables/operators, scopes declared near use, no shadowing, shallow nesting. Break long chains into named intermediates.
- **Name complex conditionals.** Pull a multi-clause condition behind a name—a **variable** for a one-off (local clarity), a **predicate function** when it recurs or deserves its own test. Don't mix `&&` and `||` in one conditional—parenthesize or extract.
- **No arbitrary line caps.** Manage the *distribution*: many short functions, a few long ones.

### Defensiveness

Reliable software has three separately-improvable parts: the functionality, assertions that it works, and introspection to debug it.

- **Scale defensiveness to context.** Internal, testable code → minimal guards; critical systems / untrusted data / hard-to-patch deploys → heavy boundary validation. Complements, never replaces, tests.
- **Never silently swallow anomalies.** Surface unexpected conditions to monitoring; choose the failure mode (nil / default / correct) deliberately and consistently.
- **Make failures visible; choose production behavior by risk.** Fail fast in development. In production, degrade only when correctness and security remain intact; otherwise fail closed and surface the error.
- **Guarantee cleanup (RAII/`defer`/try-finally).** Bind release to scope exit, not manual close on every path—an early return, exception, or new branch can't skip it.

## Naming tactics

Naming is lossy compression: you squeeze precise behavior into imprecise language. Most issues are one of two kinds: the name isn't *quite right* for the intent, or it drops something *important*.

### Intent

- ⭐ **Name by intent**—what a thing *is* or does, ideally *why* it's done, never *how*. `filename` not `file`; match a count's name to what it counts—`MAX_ATTEMPTS` and `MAX_RETRIES` differ by one.
- **Respect established semantic contracts.** Use familiar terminology according to its meaning in the relevant ecosystem. Names must not imply ownership, lifetime, mutation, or ordering guarantees the type does not provide.
- ⭐ **Use the domain's ubiquitous language.** Within a context sharing the same meaning, use one agreed term per concept in code, schema, UI, docs, and conversation—mirror the word domain experts actually say. Avoid programmer-coined synonyms; when the domain term shifts, rename consistently within that context.
- **A good name has clear boundaries**—you can say what it *excludes*. Stress-test edges: is a draft a `post`? a soft-deleted one? "What if there's more than one?"

### Consistency

- **Consistency follows meaning.** Use consistent names across boundaries where meaning is shared (`street_name` stays `street_name`). Where contexts use different meanings, keep the distinction explicit and translate at their boundary.
- **Related operations get parallel names; opposites complementary ones.** `add`/`remove`, `encrypt`/`decrypt`, `open`/`close`.

### Form

- **Descriptiveness by blast radius.** Cheap-to-rename internals (vars, functions) → descriptive; hard-to-change external names (services, products) → distinctive/memorable is fine. A name growing long is a split smell.
- **Greppability is a real metric.** Never build identifiers dynamically (`obj["set"+name]`, `method_missing`)—write the literal so grep finds every use; un-findable refs get assumed dead and break on edit. Dynamic *declaration* sometimes OK; dynamic *invocation* almost never.
- **Encode role and units.** Role: `sourcePort`, `retryCount`. Units: `timeoutMs`, `distanceMeters`.
- **Name Boolean predicates by what `true` means.** Prefer positive names (`found`, not `notFound`). Adapt casing to the language.
  - `is_*`—property, classification, or state; `has_*`—possession, existence, or association.
  - `can_*`—possibility or capability; `may_*`—permission. Follow established usage where the codebase uses `can_*` for permission.
  - `should_*`—recommendation; `shall_*`—specification requirement; `must_*`—external obligation or unavoidable constraint.
  - Prefer precise verbs (`supports`, `requires`, `allows`, `was`, `will`, `would`, `ensures`) over mechanically applying prefixes.
- **Noun-first for variants** (`ButtonPrimary`, not `PrimaryButton`) so related items cluster alphabetically.
- **Generic buckets, precisely.** `utils`/`common` are fine for domain-agnostic code (http/date/string wrappers); they're low-cohesion magnets only once *domain* logic lands there. `helpers` = codebase-specific orphans; growth signals a missing home.

## Documentation

### Comments

A comment must earn its cognitive cost: if reading it is as much work as reading the code, drop it. Comment what the code *can't* communicate easily.

- **Comment the why and the context, not the what.** Explain *why* the code does this, plus the global context local code can't show (what a called service does, the tradeoff behind an algorithm). Don't restate the code.
- **Kinds worth writing:**
  - **Why**—the reason behind code whose mechanics are already clear.
    - *Chesterton's Fence*—when something looks removable or "fixable" but is load-bearing, say why it must stay; especially for third-party code or action-at-a-distance.
  - **Design**—why this algorithm/technique/tradeoff over another.
  - **Teacher**—teach the domain the reader may lack (math, networking, graphics), or point to where to learn it.
  - **Checklist**—"change this → also update X over there," when a concept can't be centralized in one place.
  - **Debt**—record a known shortcut/limitation inline.
  - (Plus ordinary API/function docs. Skip *trivial* comments—if they cost more to read than the code, they're noise.)
- **Comment hygiene.** Don't duplicate the code; don't use a comment to excuse unclear code (fix the code first); if you can't write a clear comment, the code may be wrong; dispel confusion, don't add it.
- **Capture what code can't encode:** negative info ("we do NOT do X, because Y"), warnings ("delicate—talk to X before changing"), non-guarantees ("idempotent today, but don't rely on it"), and unidiomatic/optimized stretches.
- **For a very complex function, sketch the idealized happy path** in a comment above the error/edge/logging overhead, so the intent reads fast.
- **Standardize placard markers:** `FIXME` (broken, deferred), `TODO` (maybe-later), `HACK`/`WORKAROUND`.
- **Explain every inline lint-disable**—say why the rule doesn't apply here, not just that it's silenced.
