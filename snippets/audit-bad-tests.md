Audit the specified scope for two independent concerns.

## 1. Test value and correctness

Find tests that:

- Are too obvious, tautological, redundant, or implementation-coupled
  to justify maintaining.
- Don't actually verify their claimed behavior, giving false confidence.

Ask what meaningful regression each test catches and what plausible
broken implementation would still pass.

Simplicity alone isn't a defect. Preserve meaningful contracts, security
properties, boundary cases, and regression coverage. Prefer strengthening
valuable but ineffective tests over deleting them.

## 2. Trivially avoidable runtime

Find straightforward opportunities to reduce test runtime without
sacrificing coverage, isolation, determinism, or integration fidelity.
Distinguish measured costs from suspected ones.

## Method and reporting

Use multiple scout agents judiciously. Be the final judge: independently
validate findings against production code, fixtures, and neighboring tests.

Report the two concerns separately, prioritized by impact. Include exact
locations, concrete evidence, why each finding matters, and recommended
action (delete, consolidate, strengthen, or optimize).

Separate confirmed findings from hypotheses. State coverage and gaps.
Don't manufacture findings or optimize for deletion count.

Read-only investigation. No production access or full-suite runs.

Scope:
