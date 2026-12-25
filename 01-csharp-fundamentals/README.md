# Module 01 — C# language fundamentals

[Back to repository](../README.md) · [Active-recall revision](11-revision-questions.md)

These notes summarize the first C# brush-up module. Use them to recall syntax before solving DSA problems and prepare short interview answers. The .NET runtime and platform foundations are in the separate [.NET ecosystem repository](https://github.com/shivam-kumar178/dotnet-ecosystem-notes).

## Topic index

| # | Read | Key revision focus |
| --- | --- | --- |
| 01 | [Data types](01-data-types.md) | Type aliases, precision, literal suffixes |
| 02 | [Conversions and parsing](02-type-conversions-and-parsing.md) | Casting, overflow, checked, Parse and TryParse |
| 03 | [var, dynamic, object](03-var-dynamic-and-object.md) | Declared type, runtime type, member access |
| 04 | [Naming conventions](04-naming-conventions.md) | PascalCase, camelCase, fields |
| 05 | [const, readonly, static](05-const-readonly-and-static.md) | Initialization, scope, shared and mutable state |
| 06 | [Operators and control flow](06-operators-and-control-flow.md) | Short-circuiting, increments, bitwise, loops |
| 07 | [Nullability and null operators](07-nullability-and-null-operators.md) | `Nullable<T>`, required, optional, null handling |
| 08 | [Methods and parameters](08-methods-and-parameters.md) | Passing by value, ref/out/in, params, defaults |
| 09 | [Arrays](09-arrays.md) | Fixed length, copies, resize, matrices and jagged arrays |
| 10 | [Strings and StringBuilder](10-strings-and-stringbuilder.md) | Immutability, repeated edits, string syntax |
| 11 | [Active-recall questions](11-revision-questions.md) | Predict outputs and explain tricky cases |

## How to revise

1. Attempt the questions in file 11 without opening their answers.
2. Open the relevant topic only when an answer is incomplete.
3. For DSA, write the code examples independently, especially array traversal, matrix initialization, string reversal and swapping.
4. Explain why the code behaves as it does before memorizing the output.

## High-priority doubts to revisit

- What gets copied when passing an array to a method?
- Why can readonly `List<T>` be modified but readonly int cannot be reassigned?
- Why does a static method have no implicit instance?
- What is the difference between nullable and optional?
- Why do jagged inner arrays start as null?
- Why doesn't calling string.ToUpper() change the original?
- Why does a++ + ++a produce 12 when a starts at 5?

The module is covered. Mastery will be checked during revision.

**Next:** Value/reference types, stack, heap, boxing and unboxing.
