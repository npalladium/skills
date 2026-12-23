# Information Architecture

Load this file when changing navigation, content grouping, labels, or a content-heavy product structure.

## Model the structure

- Start from important user tasks and how users describe them, not the organization chart or internal system boundaries.
- Inventory relevant screens, sections, and content types. Record parent/child relationships, primary and utility navigation, and contextual links.
- For each important object or action, trace a plausible path:
  - Where can people arrive directly? Where would they look first, and what distinguishes the label from its neighbors? Separate evidence from assumptions.
  - Which role, account, or owner changes what is visible or actionable? Distinguish absence from lack of access where safe.
  - Can people move from overview to item, action, and history, then return with their place, filters, and relevant context intact?
  - After interruption, what identifies the item and restores the task? What happens if a saved link now points to a moved, archived, missing, or stale item?
- Identify orphaned content, dead ends, duplicate routes, competing labels, and places where an item could reasonably belong in more than one category.
- Keep the conceptual hierarchy separate from URL shape. URLs, breadcrumbs, and navigation can reflect related structure without being identical.
- Define only the content types, attributes, and relationships needed to support the interface's grouping, labels, and navigation. Coordinate persistence and domain modeling with the owning application design.

## Choose navigation and labels

- Use global navigation for destinations needed across the product; local navigation for a section; utility navigation for secondary cross-product tasks; contextual links for related items and onward movement.
- Prefer labels drawn from user vocabulary. Use the same names in navigation, page headings, search, and empty states unless the context requires a clearer variant.
- Make the destination predictable from its label. Avoid unexplained internal jargon and brand terms that obscure the task.
- Show the current location and useful neighboring paths. Deep links should still provide orientation and an understandable way onward or back.
- Balance breadth, depth, and scanning effort for the actual content and device. Do not impose a fixed click count, maximum depth, or menu width.
- Search supplements coherent organization; it does not fix unknown labels, poor categorization, or missing wayfinding.

## Validate proportionately

- Test the most consequential uncertain assumption with the smallest check that could disprove it. An inventory can reveal a missing route; it cannot tell you where users expect to find it. Name the method, evidence, and remaining uncertainty.
- When category boundaries or user vocabulary are uncertain, use an open card sort to explore groupings or a closed card sort to assess proposed categories.
- When findability through a proposed hierarchy is uncertain, use a tree test before building navigation UI. Use first-click or task-based testing for key destinations where appropriate.
- Revisit the structure when content volume, product tasks, or user vocabulary changes; do not redesign it merely to follow a preset depth threshold.
- State which artifacts and paths were inspected. Distinguish heuristic review from validation with target users; never report unrun research as verified.
