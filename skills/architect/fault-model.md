# Fault Model

Select relevant faults; do not treat the catalogue as mandatory coverage. Name the layer, guarantees relied on, and failures still visible there.

## Specify each model

Shared assumptions can be stated once.

| Dimension | Question |
|---|---|
| Assumptions | What behaviours may go wrong? |
| Multiplicity | How many components can fail simultaneously? |
| Correlation | Which failures may share a cause? |
| Duration | Are faults transient, intermittent, or permanent? |
| Detectability | Can faults be distinguished from normal behaviour? |
| Safety | What must never happen despite the fault? |
| Liveness | What must eventually happen, under which conditions? |
| Containment | How far can consequences propagate? |
| Recoverability | Can a valid state be restored? |
| Recovery bounds | How much data, time, or functionality may be lost? |
| Composition | What happens when fault classes occur together? |
| Exclusions | Which faults are outside the design's guarantees? |

Distinguish permitted behaviour from a broken guarantee. State what recovery and progress depend on; unbounded delay cannot support an unconditional completion deadline. A timeout does not prove an operation failed. Exclusions must not contradict required guarantees.

## Network faults

- Message loss, duplication, corruption, and reordering.
- Arbitrarily delayed messages.
- Complete or partial network partitions.
- Asymmetric connectivity: A can send to B, but B cannot send to A.
- Intermittent connectivity.
- Ambiguous outcomes: an operation succeeds but its acknowledgement is lost.
- Congestion and resource exhaustion.

## Storage faults

- Loss: disks, volumes, or storage nodes become permanently unavailable.
- Corruption: stored bytes change, potentially without a reported error.
- Partial writes: only part of an operation persists.
- Write reordering: persistence order differs from submission order.
- False durability: an acknowledgement promises crash persistence, but the write does not survive.
- Stale reads: an older version is returned.
- Correlated failures: supposedly independent devices fail together.

Specify required persistence ordering and allowed staleness; not every reordering or stale read violates a guarantee. Count failure domains, not merely devices or replicas.

## Human faults

- Mistaken commands or wrong-target operations.
- Omitted, repeated, or out-of-order steps.
- Misinterpreted status or delayed intervention.

Account for the workflows and information that make mistakes possible; do not stop at "human error."

## Other fault classes

| Class | What can go wrong |
|---|---|
| Execution | Crashes, hangs, restarts, interrupted operations. |
| Resource | Exhausted memory, disk, CPU, file descriptors, connections, or quotas. |
| Software | Defects, incorrect computations, violated invariants. |
| Input | Malformed, inconsistent, incomplete, or unexpectedly large input. |
| Dependency | Unavailable, slow, or semantically incorrect services. |
| Concurrency | Lost updates, races, deadlocks, conflicting operations. |
| Configuration | Missing, inconsistent, stale, or partially applied configuration. |
| Evolution | Incompatible versions or formats, interrupted migrations. |
| Identity and authority | Stale permissions, conflicting ownership, expired credentials. |
| Observability | Missing logs, misleading metrics, stale health information. |
| Environmental | Host, power, or infrastructure failure. |
| Adversarial | Malicious actors, compromised components, deliberate malformed requests; link the [threat model](threat-model.md). |
