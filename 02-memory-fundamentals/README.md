# Memory fundamentals — roadmap module 3

[Back to repository](../README.md) · [Active-recall questions](05-revision-questions.md)

This module follows the C# language fundamentals brush-up. It explains what C# variables contain, what gets copied, how managed memory and object lifetimes work, and why boxing exists.

## Topic index

| # | Topic | Revision focus |
| --- | --- | --- |
| 01 | [Value types and reference types](01-value-and-reference-types.md) | Value copying, reference copying, reassignment, declared and runtime types |
| 02 | [Stack, heap and object lifetime](02-stack-heap-and-object-lifetime.md) | Call frames, memory placement, references, GC eligibility |
| 03 | [Boxing and unboxing](03-boxing-and-unboxing.md) | Allocation, copies, type checks, InvalidCastException |
| 04 | [Passing arguments](04-passing-by-value-and-reference.md) | Default passing behaviour, modifying an object, replacing a reference with ref |
| 05 | [Active-recall revision](05-revision-questions.md) | Predict output and explain the reasoning |

## High-priority doubts to revisit

- A reference copied into another variable does not permanently link the variables together.
- An int field inside a class and int elements inside an array are usually stored on the managed heap.
- Returning from a method does not automatically collect its heap objects.
- Boxing an int and unboxing it as long fails; first unbox it as int and then convert to long.
- Passing a reference-type argument by value still copies its reference.

## Revision approach

Answer the questions without expanding the answers first. Revisit only the corresponding topic when unsure. Draw the references and objects when predicting outputs.

**Next module:** Object-oriented programming (OOP) and SOLID.
