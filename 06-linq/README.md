# LINQ — roadmap module 7, part 2

[Back to repository](../README.md) · [Generics](../05-generics/README.md)

**Status:** LINQ fundamentals and execution model covered; deeper expression trees and generic variance deferred until after delegates. The notes use independent teaching examples, not proprietary code.

| Topic | Focus |
| --- | --- |
| [Enumeration and iterators](01-enumeration-and-iterators.md) | foreach lowering, MoveNext, Current, yield, independent state |
| [Execution and materialization](02-execution-and-materialization.md) | deferred/lazy evaluation, Take pipeline, repeated enumeration, mutation |
| [Operators and pipelines](03-operators-and-pipelines.md) | Where, lambda, streaming/buffering, projection, Aggregate |
| [Grouping, sets and joins](04-grouping-sets-and-joins.md) | GroupBy vs ToLookup, hashing, equality, left join |
| [Queryable and expression trees](05-queryable-and-expression-trees.md) | delegate vs tree, provider, SQL boundary |
| [Performance and pitfalls](06-performance-and-pitfalls.md) | short-circuit, First/Single, multiple queries and pagination |
| [Revision questions](07-revision-questions.md) | 32 questions with expandable answers |

## Most important doubts to revisit

- The consumer requests values; an iterator doesn't automatically know when a value is needed.
- Take is deferred; ToList consumes it, and Take advances its upstream iterator only as needed.
- Three enumerations after materialization do not mean three runs of the original iterator.
- Where preserves the source reference, not a reference to the caller's variable.
- GroupJoin yields empty groups; DefaultIfEmpty preserves them when flattening.
- IEnumerable can enumerate a database-backed source; IQueryable is not necessarily SQL. AsEnumerable changes operator binding without materialization.
- Expression trees describe operations; delegates execute behavior.

Diagrams show conceptual execution/memory relationships rather than exact runtime layouts. Snippets are illustrative and independent.

Next module: Delegates, callbacks, lambdas and events.
