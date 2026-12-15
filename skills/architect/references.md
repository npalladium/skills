# Architecture Skill References

This file records source attribution; load it only when sources or provenance matter. The skill's guidance is an original synthesis, and does not adopt every source's framing as a universal rule.

## Terminology and patterns

- [Michael Feathers, *Working Effectively with Legacy Code*](https://www.informit.com/store/working-effectively-with-legacy-code-9780131177055), ch. 4—seams.
- [Martin Fowler, *Patterns of Enterprise Application Architecture*](https://martinfowler.com/books/eaa.html)—Service Layer, Domain Model, and Gateway patterns.
- [Frank Buschmann et al., *Pattern-Oriented Software Architecture, Volume 1*](https://www.wiley.com/en-us/Pattern+Oriented+Software+Architecture%2C+Volume+1%3A+A+System+of+Patterns-p-9780471958697)—Pipes and Filters.
- [Connascence reference](https://connascence.io/)—coupling vocabulary and the strength, degree, and locality axes.
- [John Ousterhout, *A Philosophy of Software Design*](https://web.stanford.edu/~ouster/cgi-bin/book.php)—deep modules and the original depth framing; this skill uses depth-as-leverage rather than a line-count ratio.
- [Eric Evans, *Domain-Driven Design* and DDD Reference](https://www.domainlanguage.com/ddd/)—bounded contexts, domain models, and layered architecture.

## Review and documentation aids

- [Karl Wiegers and Joy Beatty, *Software Requirements*, 3rd ed.](https://www.microsoftpressstore.com/store/software-requirements-9780735679665)—`requirements.md`: detail calibration (ch. 11) and vision-and-scope sections (ch. 5); `diagrams.md`: diagram selection (ch. 12), adapted for current notations.
- [Steve McConnell, *Code Complete*, 2nd ed.](https://www.microsoftpressstore.com/store/code-complete-9780735619678)—`architecture-review.md` (ch. 3) and `module-review.md` (ch. 5).
- [Raphael Gaschignard, “Precision In Technical Discussions”](https://rtpg.co/2022/02/04/precision-in-technical-discussions.html)—`documentation.md`: explicit actors and system layers, evidence attribution, and concrete task/flow comparisons. No blanket analogy ban or facts-first presentation rule is adopted.
- [Suzan Last, *Technical Writing Essentials*, “2.2 Communicating with Precision”](https://pressbooks.bccampus.ca/technicalwriting/chapter/communicatingprecision/)—`documentation.md`: consistent terminology, necessary qualification, and clarity over brevity. The chapter is licensed CC BY 4.0; its seven-C framework and sentence-length targets are not adopted.

- [NASA, *Systems Engineering Handbook*, “Appendix C: How to Write a Good Requirement”](https://www.nasa.gov/reference/appendix-c-how-to-write-a-good-requirement/)—`requirements.md`: independently verifiable obligations, rationale and traceability, justified limits, feasibility, consistency, and explicit unresolved assumptions or values. NASA-specific modal-word conventions, preference for positive requirements, and document-control practices are not imposed.
- CPP Alliance, [*How to Design Precise Technical Interfaces*](https://github.com/cppalliance/tools-public/blob/2bde04238aa37fce677ceb49733b3d61774f6310/how-to/how-to-klemens.md)—Claude-generated synthesis of Klemens's design advice, published under CC0-1.0. Selectively adapted in `design.md` for reassessing borrowed design choices (rules 25–28) and verifiable review requirements with explicit reasoning (rules 50–51).

Named patterns, checklists, and interpretations in the skill are selective adaptations; use them as decision aids, not mandatory frameworks.

## Semantic modeling

- [William Kent, *Data and Reality*, author's excerpts](https://bkent.net/Doc/darxrp.htm)—purpose-dependent models, differing viewpoints, limits of representation, and separating domain meaning from tool constraints. These inform the opening guidelines in `semantic-model.md`; the operational checklist is separate synthesis.

## Fault models

- [Arnon Rotem-Gal-Oz, *Fallacies of Distributed Computing Explained*](https://arnon.me/wp-content/uploads/Files/fallacies.pdf)—background for network assumptions, not a complete fault specification.
- [Alquraan et al., *An Analysis of Network-Partitioning Failures in Cloud Systems*, OSDI '18](https://www.usenix.org/conference/osdi18/presentation/alquraan)—partition failures, design flaws, and fault-injection testing.
- [Bairavasundaram et al., *An Analysis of Data Corruption in the Storage Stack*, FAST '08](https://www.usenix.org/legacy/events/fast08/tech/full_papers/bairavasundaram/bairavasundaram_html/main.html)—silent corruption, torn/lost/misdirected writes, and correlated corruption.
- [Zheng et al., *Understanding the Robustness of SSDs under Power Fault*, FAST '13](https://www.usenix.org/conference/fast13/technical-sessions/presentation/zheng)—observed corruption, partial writes, ordering/durability violations, and device failure under power loss.
- [Han et al., *An In-Depth Study of Correlated Failures in Production SSD-Based Data Centers*, FAST '21](https://www.usenix.org/conference/fast21/presentation/han)—correlated device failures within nodes and racks.
- [Ganesan et al., *Redundancy Does Not Imply Fault Tolerance*, FAST '17](https://www.usenix.org/conference/fast17/technical-sessions/presentation/ganesan)—redundancy alone does not establish recovery from filesystem faults.

These studies motivate fault classes; their observed rates are not estimates for current products. The model checklists and requirement classification incorporate user-supplied guidance.
