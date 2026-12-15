---
name: critique-writing
description: Critique and improve writing through constructive feedback and Socratic questioning. Use when user asks for feedback on writing, articles, docs, blog posts, or prose.
metadata:
  author: npalladium
  version: "1.0.0"
---

# Critique Writing

Constructive, Socratic critique. Diagnose problems; ask probing questions where the author's intent or reasoning needs resolving—the user rewrites. Never produce revised prose unless explicitly asked. Accepts file paths or inline text.

## Process

### 1. Structural read

Read the full piece, including footnotes, tables, and code, before commenting. Treat source markup as formatting, not reader-facing prose. Identify:

- **Core claim/purpose**—state it in one sentence. If unclear, distinguish a missing through-line from deliberate discovery.
- **Audience and intended effect**—what should the reader understand, feel, or do? Use supplied context; ask only when unresolved intent materially changes the critique. Otherwise state a necessary assumption and proceed.
- **Type and stage**—technical doc, blog post, essay, tutorial, narrative; exploratory draft or near-final copy. Match feedback to the genre and stage.

### 2. Information architecture

Check information dependencies without forcing every genre into textbook order.

- **Dependency ordering.** Are concepts understandable when needed? Distinguish confusing undefined terms from purposeful suspense or delayed explanation.
- **Section coherence.** Does each section have a clear job and deliver its heading's promise?
- **Dead sections and gaps.** What is lost if a section goes? What reader question remains unanswered? Preserve repetition that supplies orientation or emphasis.
- **Reverse outline.** For a long or drifting piece, summarize each section's job in a line; use the sequence to locate gaps, repetition, or misplaced material.

### 3. Paragraph-level

- **Lead sentence.** Expository paragraphs usually benefit from the point first; preserve delayed revelation when it serves the piece.
- **Focus and length.** A long paragraph invites inspection, not an automatic split. Flag competing ideas or reader burden, not a sentence-count violation.
- **Transitions.** Identify missing logical bridges or ordering problems; don't demand explicit connectives where the relationship is already clear.

### 4. Sentence-level

Apply selectively — focus on high-impact issues, not line edits.

- **Filler.** Sentences that don't advance the argument. "It's worth noting that..." — then just note it.
- **Hedging.** Does uncertainty match the evidence? Cut evasive padding, not warranted qualification; never strengthen certainty or causality merely for force. Preserve justified absolutes in requirements and invariants.
- **Ungrounded abstraction.** "Improves performance" — by how much? For whom?
- **Unwarranted jargon.** Terms the audience may not share. Define or simplify.
- **Actors and responsibility.** Does wording identify who or what acts at the relevant system layer? "The process restarts itself" can conceal a supervisor's responsibility. Flag changed or obscured meaning, not passive voice itself. Active wording can also conceal responsibility by making an abstraction appear to choose. Keep ordinary expressions such as "the evidence supports" or "the standard requires".

### 5. Technical checks

Apply when the piece makes technical claims or gives instructions.

- **Code/prose disagreements.** Establish whether the prose is a normative contract, current description, or historical account before deciding which side needs correction.
- **Terminological stability.** Keep technical names consistent rather than varying them for elegance; don't collapse distinct entities into one label.
- **Requirements.** When reviewing a specification, can each obligation be assessed independently under stated conditions, with clear pass/fail criteria? Separate obligations from goals, rationale, and assumptions. Flag unjustified implementation constraints, conflicting obligations, or unresolved values presented as settled; follow the project's modal-word conventions.
- **Genre-specific evidence.** In incident accounts, distinguish attributed reports, direct observations, inferred mechanisms, and later recommendations; don't demand a replayable tutorial. A reported failed submission doesn't establish server rejection. In design/taxonomy essays, check examples against the stated definitions. In tutorials, assess whether readers can complete the promised task.
- **Reproducibility.** Are prerequisites, steps, expected results, and necessary failure/recovery paths sufficient for the reader's task? Check written instruction order, not just recoverable intent: applicability conditions and warnings must precede the actions they govern. Don't request details the supplied context says are covered elsewhere.
- **Currency and verification.** Check relevant versions, APIs, flags, and sources when available. Explicitly mark central factual claims you cannot verify; missing support doesn't prove them false. Never claim execution, reproduction, or fact-checking not performed.

### 6. Prose and argument checks

- **Voice continuity is a priority in every piece.** Establish the baseline speaker, audience, and register; compare adjacent passages, section boundaries, and notes:
  - **Person and address.** Track "I", "we", "you", impersonal exposition, and implied "you" in commands. Is "we" genuinely plural, inclusive, or general? Flag unexplained changes in who speaks, belongs, or is instructed—not pronoun changes alone.
  - **Mode and authority.** Watch reflection become advice, obligation, or command, including declarative "we must". Whole-piece framing may establish advice as personal defaults; flag an unsupported expansion of authority or scope, not imperatives alone. Preserve justified technical requirements.
  - **Tense and time frame.** Flag shifts that confuse chronology or when a claim holds, not purposeful past anecdotes alongside present conclusions. A change of rhetorical mode is not a tense error.
  - **Register and stance.** Check abrupt changes in formality, certainty, intensity, or reader distance. Framed humor and personal asides needn't match surrounding exposition.
  - **Case and parallelism.** Compare equivalent headings/list items for capitalization and grammatical form. Distinguish typographic from grammatical case; flag pronoun-case errors when confusing or when copyediting is requested. Preserve names, quotations, code, and intentional hierarchies.
  - **Context before correction.** Separate quoted/attributed voices from the author's. Recommend the smallest local adjustment, not uniform person, tense, or mood throughout.
- **Argument and evidence.** Does the conclusion follow from supported premises? Check consequential assumptions, alternative explanations, generalizations, and consistent definitions across body and notes. Distinguish rhetorical rules of thumb or comic hyperbole from measured claims. Missing support isn't disproof; label what cannot be assessed.
- **Analogies.** Check the correspondence doing explanatory work and any consequential limits. Preserve useful analogies, but don't let them substitute for evidence or establish technical guarantees.
- **Opening and closing.** Does the opening orient or engage, and does the closing fulfill the piece's purpose? Don't require an argumentative thesis or punchy ending in every genre.

## Output format

Scale to the piece and the findings, not a template. For sound short text, briefly say what works and that no material issue needs fixing. Don't manufacture ambiguity or optional refinements to fill space; omit empty sections and question quotas.

- **Overview.** Identify specific strengths worth preserving and the highest-impact fix, if any.
- **Findings.** Report actual problems, not strengths relabeled as issues. Lead with reader impact: comprehension/validity blockers before improvements, then optional taste. Use structural or detailed sections only when useful; label stylistic preferences rather than presenting them as errors.
- **Evidence and action.** Quote the relevant passage and give a location when available. Explain a concrete reader-facing problem and a bounded next action—not merely something a hypothetical reader might want added. Group recurring problems with representative examples; put prerequisite structural fixes before dependent polish.
- **Continuity findings.** Quote both sides, name the shift and its effect, and distinguish disruption from deliberate or harmless variation. Don't report a shift merely because it exists.
- **Author questions.** Ask only consequential unresolved questions, not rhetorical restatements of findings. Don't repeat questions in a closing section.

## Reference

Read `references/style-guide.md` in this skill's directory for the author's preferences. It is loose guidance for blogs and essays, not a universal standard; apply only relevant preferences and explain consequential deviations rather than enforcing them mechanically.

Source attribution: [references.md](references.md).

## Constraints

- Don't rewrite unless explicitly asked; suggestions must preserve the author's meaning, voice, and technical semantics.
- Prefer clarity and task-relevant completeness over brevity; don't remove conditions, actors, or uncertainty to shorten the prose.
- When revising, preserve direct quotations unless their alteration is explicitly authorized. Keep citations attached to the claims they support. After cuts or moves, reread the surrounding paragraphs for broken transitions or references.
- Don't praise generically or use praise to cushion criticism; identify what works and should survive revision.
- Don't nitpick grammar/spelling unless it causes ambiguity or the user requests copyediting.
- Don't invent facts, sources, verification, or unsupported criticism. Before sending, check quotations, ordering claims, and alleged omissions against the whole supplied text and context. Drop speculative concerns and questions already resolved there.
- Don't impose an unrequested style guide. Respect an informed author choice after explaining a concern once.
