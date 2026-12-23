---
name: frontend-product-design
description: Design web interfaces around user jobs, information architecture, navigation, hierarchy, interaction, content, and resilient states. Use when deciding what a page communicates, how users find content, how a flow behaves, or how to critique a rendered UI. Separate from CSS implementation and visual art direction.
metadata:
  author: npalladium
  version: "1.0.0"
---

# Frontend Product Design

This skill decides what an interface means and how it behaves. Use `css-styling` for implementation and `backend-for-frontend` for data/state transitions. For deliberate visual art direction, optionally use Anthropic's external [`frontend-design`](https://github.com/anthropics/skills/tree/main/skills/frontend-design) skill if installed; it is not bundled here.

## Brief

Identify who is doing what, how often, where they enter, what proves completion, and what could be lost. Note relevant constraints on input, viewport, content, and latency. Use product evidence; mark assumptions and surface unknowns that change the design.

## Interaction and hierarchy

- Design recurring tasks for **perpetual intermediates**: people who know the routine but forget occasional steps. Keep frequent actions close, rare ones findable, and instruction skippable. Offer shortcuts alongside discoverable controls, not instead of them.
- Name actions by result and preserve that vocabulary through confirmation. Consequential actions name target, scope, and reversibility; confirm only when the outcome is not easily undone.
- Use links for destinations and buttons for actions. For choices, consider whether people need to compare options, choose one or many, or search a large set. Keep alternatives visible when comparison matters.
- Do not hide core functionality behind hover/gesture. Preserve focus and reading order through dialogs, route changes, validation, and inline updates.

## Task flows and interactions

- Trace the task from entry to an observable result. At interruptions, define what Back, Cancel, and re-entry preserve. If another person must act, distinguish delivery from completion.
- Look for **excise**—work the interface adds to the task. What must people decipher (cognitive), remember or re-enter (memory), hunt for (visual), or repeatedly reach for and switch between (physical)? Remove avoidable work without removing safeguards or useful context.
- For a non-obvious interaction, describe the **trigger** (person or system), **rules** (conditions and effects), **feedback** (what people perceive), and **loops and modes** (what changes over time or with context). Don't restate standard control behavior.
- For a loop, specify what repeats, when it stops or expires, and what changes with repeated use. For a mode, identify which inputs change meaning, how people recognize the mode, and how they leave it. Prefer an explicit exit or automatic reset after one action or release, as appropriate.

For example, in bulk selection, clicking a row toggles selection instead of opening it. Show the selected count and scope, define whether selection survives filtering, and make exiting selection mode obvious.

## Information architecture

- Organize around user tasks and vocabulary, not the org chart or storage model. Labels should predict their destinations and remain consistent across navigation, headings, and search.
- Make current location, broader context, and a route onward or back apparent, including when entering through a deep link.

For changes to navigation, content grouping, or taxonomy, read [information-architecture.md](information-architecture.md). Do not load it for isolated component or visual-detail work.

## Content and states

Check each interactive element for reachable states: resting, hovered, focused, pressed, unavailable, selected, expanded, dragging, or invalid. Check combinations that change what people can perceive or do. Distinguish keyboard focus from selection and a press from a committed change.

Derive task states from what can happen, not a universal checklist:

- First use, no records, or no matches → explain the specific absence and offer the appropriate next step.
- Input constraints → decide when to validate, what to retain, and how to correct it.
- Delayed or partial work → distinguish initial loading, refresh, pending changes, and partial results. Preserve usable context and prevent unsafe repeats.
- Role or ownership changes → explain unavailable actions and legitimate recovery without disclosing restricted information.
- Connectivity, cached data, or concurrent edits → distinguish stale, offline, conflicting, and unknown outcomes. Explain how to check the result before retrying.
- Consequential changes or failures → show what took effect, what can be undone or retried, and how to recover or get help. A toast alone is not proof of completion.

For consequential transitions, name the event, visible result, available actions, and recovery. Explain a missing state only when omitting it could conceal risk.

- Empty: what is absent and what to do next. Error: what failed, whether work was retained, and the narrowest recovery action. Prefer inline recovery; use route/app errors only when state is untrustworthy.
- Treat long labels, partial permissions, missing media, zero results, and large result sets as normal states.

### Feedback timing

Acknowledge input promptly; distinguish receipt from completion. Use these as rough attention thresholds, not guarantees or timers:

- **Up to ~100 ms:** the visible state change is usually enough.
- **~100 ms–1 s:** keep the response apparent without flashing a spinner for fast work.
- **~1–10 s:** show what is happening and meaningful progress when known. Offer cancellation if it can actually stop the work.
- **Beyond ~10 s:** where possible, let people leave, return to durable status, and learn when work finishes. Don't invent progress or time estimates.

Measure from the user's action to perceptible feedback, separately from time to completion. These are not animation durations, performance budgets, or reasons to delay feedback.

## Visual and responsive decisions

- Establish hierarchy through type, space, contrast, and grouping before decoration. Tokens and vocabulary follow the product unless the brief calls for new visual identity.
- Visual boldness must clarify hierarchy, state, or subject. Do not add generic effects by default.
- Specify responsive transformation; retain task order and reachable primary actions. Never rely on color or hover alone for critical information.

## Handoff

When handing work to an implementer, specify what cannot be inferred from the existing product. Point to established components, tokens, and assets rather than restating their defaults. Cover the relevant differences:

- **Structure and content:** layout relationships, container constraints, responsive changes, final copy, limits, wrapping or truncation, localization, and asset alternatives.
- **Behavior:** entry and completion, input methods, applicable states and transitions, feedback timing, interruption, permissions, and failure recovery.
- **Accessibility:** control names and semantics, focus movement and return, announcements, non-pointer alternatives, target size, and contrast requirements.
- **Acceptance:** observable outcomes, unresolved decisions, and what was actually checked. Flag missing copy or assets rather than presenting placeholders as final.

## Verify in the browser

- [ ] Walk the primary task from a realistic entry point through observable completion. Repeat it: can people bypass instruction and find an occasional action without memorizing a shortcut?
- [ ] Exercise relevant control combinations, interruption, re-entry, and recovery. For delayed work, check fast and slow responses, repeat activation, and what users see when the outcome is uncertain.
- [ ] Keyboard, zoom, screen-reader, high-contrast, touch, and reduced-motion behavior work with realistic content.

For reviews, identify the inspected screens, paths, and states; distinguish browser inspection from validation with target users. For each material finding, name the task, observed obstacle, consequence, and smallest useful correction. Uninspected behavior is not verified.

## Modern platform reference

For browser-capability decisions—forms, overlays, navigation, transitions, accessibility, performance, or progressive enhancement—consult [GoogleChrome/modern-web-guidance](https://github.com/googlechrome/modern-web-guidance). It is a maintained external reference—do not copy its guides here. Match adoption to the project’s browser support policy.
