# Pre-construction Module Review

Use for class/module design before construction. For implementation tactics, see `code-design`.

**Design process:**
- Have you iterated, picking the best of several attempts rather than the first?
- Have you tried decomposing the system in several different ways?
- Have you prototyped risky or unfamiliar parts with the minimum throwaway code?
- Have you driven the design to where the implementation seems obvious?

**Design goals:**
- Does the design address issues identified and deferred at the architectural level?
- Does each layer have a clear purpose? Are responsibilities clearly divided between layers?
- Are you satisfied with how the program decomposes into subsystems, packages, and classes?
- Are you satisfied with how classes decompose into routines?
- Are classes designed for minimal interaction with each other?
- Where reuse is required, are classes and subsystems reusable in other systems?
- Will the program be easy to maintain?
- Is the design lean—every part strictly necessary?
- Does it use standard techniques and avoid exotic, hard-to-understand elements?
- Overall, does it minimize both accidental and essential complexity?
