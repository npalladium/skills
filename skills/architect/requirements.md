# Requirements Calibration

Use when writing or reviewing requirements, calibrating specification detail, or writing a vision-and-scope document. Load only the relevant section.

## Requirement classification

- **Required:** must, must not, or required under a stated condition.
- **Permitted:** allowed, not promised; record only when ambiguity matters.
- **Out of scope:** do not build support for it; not necessarily prohibited.

State conditional triggers explicitly. Permission alone does not justify engineering effort. Follow the project's modal-word conventions; distinguish obligations, goals, and statements of fact without imposing a particular use of “shall.”

## Requirement quality

- **Obligation:** identify the responsible product or party, conditions, and required result. Split independently verifiable obligations while preserving shared conditions; keep rationale separate from normative wording.
- **Necessity and traceability:** connect each requirement to a stakeholder need, goal, parent requirement, or binding constraint. Make it separately referenceable where downstream work depends on it.
- **Solution freedom:** state the needed outcome rather than an implementation unless that implementation is itself a binding constraint; record why it is required.
- **Verification:** can compliance be shown by test, demonstration, inspection, or analysis at the level where the requirement applies? Define pass/fail criteria, including relevant units, operating conditions, limits, and tolerances. A planned method is not completed verification.
- **Feasibility and consistency:** check that requirements are achievable together and do not conflict with related systems. Justify tight tolerances against the actual need and their cost.
- **Unresolved decisions:** make missing values and unvalidated assumptions explicit, with a resolution action, owner, and deadline where needed. Do not silently turn an estimate into an accepted limit.

## Detail level per requirement

Write more where shared understanding is weak, work crosses team or supplier boundaries, or requirements drive testing, estimation, or traceability. Less may suffice with continuous stakeholder involvement, domain expertise, or established precedents.

**The calibration test:** specify enough to reject incorrect behaviour without excluding acceptable implementations.

## Vision and scope

Frame why the product is needed and how much to build. Cover these subjects; note deliberate omissions:

- **Business requirements:** background, opportunity, measurable objectives, success metrics, long-term vision, risks, assumptions, and dependencies.
- **Scope and limitations:** uniquely identified major capabilities, initial and subsequent releases, limitations, and exclusions.
- **Business context:** stakeholders and their needs/constraints, priorities across features/quality/schedule/cost/staff, and deployment considerations.
