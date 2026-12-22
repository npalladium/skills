# References

## Construction checklists

Steve McConnell, _Code Complete_, 2nd ed.

| Checklist section | Chapter |
| --- | --- |
| Function extraction | 7 |
| Control flow | 19 |
| Loops | 16 |
| Defensiveness | 8 |
| Primitive data types | 12 |
| General considerations in using data | 10 |
| Exception-based languages | 8 |
| Explicit result/error languages | 8 |
| Identity/value equality languages | 19 |
| C-style imperative loop languages | 16 |

## Interface design

- CPP Alliance, [*How to Design Precise Technical Interfaces*](https://github.com/cppalliance/tools-public/blob/2bde04238aa37fce677ceb49733b3d61774f6310/how-to/how-to-klemens.md)—Claude-generated synthesis of Klemens's design advice, published under CC0-1.0. Selectively adapted for semantic naming in `SKILL.md` (rules 1–8), equivalent-entry-point guarantees in `checklists.md` (rules 17 and 42), and repeated scanning of incremental input (rule 38).

## Boolean predicates

- [ISO/IEC Directives, Part 2](https://www.iec.ch/standards-development/isoiec-directives-part-2), [Clause 7](https://www.iso.org/sites/directives/current/part2/index.xhtml)—distinguishes verbal forms in specifications. The naming convention adapts those distinctions to code; the directives do not prescribe identifiers.
- Dustin Boswell and Trevor Foucher, [*The Art of Readable Code*](https://www.oreilly.com/library/view/the-art-of/9781449318482/), chapters 2–3—choose specific words and avoid misleading names, especially for Booleans.

### Formal logic as a foundation for predicate naming

A format can support export even when a user lacks permission to export. These questions help distinguish what a predicate asserts when naming or modeling it. They neither mandate prefixes nor justify adding predicates.

| Branch | Question |
| --- | --- |
| [Predicate logic](https://plato.stanford.edu/entries/logic-classical/) | What is true of entities and their relationships? |
| [Alethic modal logic](https://plato.stanford.edu/entries/logic-modal/) | What is possible, necessary, impossible, or contingent? |
| [Deontic logic](https://plato.stanford.edu/entries/logic-deontic/) | What is permitted, forbidden, or obligatory? |
| [Temporal logic](https://plato.stanford.edu/entries/logic-temporal/) | What was, is, or will be true, and under what temporal conditions? |
| [Dynamic logic](https://plato.stanford.edu/entries/logic-dynamic/) | Which actions are possible, and what holds after every terminating execution? |
| [Epistemic logic](https://plato.stanford.edu/entries/logic-epistemic/) | Who knows what? |
| [Doxastic logic](https://plato.stanford.edu/entries/logic-epistemic/#PrinKnowBeli) | What does an agent believe, whether or not it is true? |
| [Preference logic](https://plato.stanford.edu/entries/preferences/) | What is preferable to what? |
| [Intention logic](https://cdn.aaai.org/AAAI/1987/AAAI87-073.pdf) | Which outcomes is an agent committed to pursuing? |
| [Counterfactual logic](https://plato.stanford.edu/entries/counterfactuals/) | What would be true under hypothetical circumstances? |
| [Probabilistic logic](https://plato.stanford.edu/entries/logic-probability/) | How probable is a proposition or outcome? |
| [Causal logic](https://plato.stanford.edu/entries/causal-models/) | What produces, enables, or prevents an outcome? |
| [Description logic](https://arxiv.org/abs/1201.4089) | How are entities classified, related, and organized into conceptual hierarchies? |
| [Non-monotonic logic](https://plato.stanford.edu/entries/logic-nonmonotonic/) | Which conclusions are justified now but might change with new evidence? |
| [Fuzzy logic](https://plato.stanford.edu/entries/logic-fuzzy/) | To what degree does a property or classification apply? |
| [Constructive logic](https://plato.stanford.edu/entries/logic-intuitionistic/) | What can be established by constructive evidence or proof? |
