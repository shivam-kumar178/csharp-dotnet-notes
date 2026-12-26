# Generics — roadmap module 7, part 1

[Back to repository](../README.md)

**Status:** Generic fundamentals covered. Variance needs a deeper revisit. LINQ is the next separate set of notes.

| Topic | Revision focus |
| --- | --- |
| [01 — Fundamentals](01-generics-fundamentals.md) | Purpose, boxing, type safety, generic methods and inference |
| [02 — CLR and JIT](02-clr-jit-and-memory.md) | IL, runtime types, code sharing, memory diagrams, static state |
| [03 — Constraints](03-generic-constraints.md) | Interface/base type constraints, new(), class/struct, constructor rules |
| [04 — Default and nullability](04-default-and-nullability.md) | Class vs struct, default vs new, nullable value types |
| [05 — Interfaces and variance](05-interfaces-and-variance.md) | Generic repository contract; preliminary variance examples |
| [06 — Revision questions](06-revision-questions.md) | 20 questions with expandable answers |

## High-priority doubts

- Shared JIT code does not imply a shared object or identical types.
- A generic static field belongs to its constructed type.
- A declared parameterized class constructor removes the implicit parameterless constructor.
- default for a class means null, not a new object; default for a struct does not run the constructor.
- Adding a derived object to a base-type list differs from converting a whole generic list.

## Pending

- Deeper variance and generic variance rules (after interfaces/delegates).
- Additional constraints and advanced generic design as needed.
- LINQ, iteration and execution model (separate notes).
- Collections module is paused and will occupy its earlier reserved folder.

Examples and memory diagrams are illustrative; snippets are independent and not a compiled project.
