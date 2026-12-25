# 01. Data types and numeric precision

[Back to module index](README.md)

## Quick recall

A data type defines the values a variable can represent and the operations allowed on those values. C# keywords such as `int` are aliases for .NET types.

| C# type | .NET type | Size of value | Typical use |
| --- | --- | --- | --- |
| `byte` | System.Byte | 1 byte | Unsigned integer, 0–255 |
| `short` | System.Int16 | 2 bytes | Smaller signed integer |
| `int` | System.Int32 | 4 bytes | General integer, −2³¹ to 2³¹−1 |
| `long` | System.Int64 | 8 bytes | Larger integer |
| `float` | System.Single | 4 bytes | Approximate binary floating point |
| `double` | System.Double | 8 bytes | More precise binary floating point |
| `decimal` | System.Decimal | 16 bytes | Decimal arithmetic |
| `bool` | System.Boolean | 1 byte in managed size | True or false |
| `char` | System.Char | 2 bytes | One UTF-16 code unit |
| `string` | System.String | Variable | Text |
| `object` | System.Object | Reference type | Common base type |

The sizes above are not the complete memory footprint of a boxed value or a managed object. Signed and unsigned integral types have different ranges. `int`, `uint`, `long` and `ulong` have integer range constants such as `int.MaxValue`.

~~~csharp
int a = 10;
System.Int32 b = 10;

Console.WriteLine(a.GetType() == b.GetType()); // True
~~~

This is an example of the Common Type System (CTS) that we studied in [.NET foundations](https://github.com/shivam-kumar178/dotnet-ecosystem-notes).

## Floating-point types

| Type | Approximate significant decimal digits | Representation |
| --- | --- | --- |
| float | 6–9 | Binary floating point |
| double | 15–17 | Binary floating point |
| decimal | 28–29 | Base-10 scaled integer representation |

~~~csharp
double a = 0.1;
double b = 0.2;
Console.WriteLine(a + b); // Typically 0.30000000000000004 in modern .NET

decimal x = 0.1m;
decimal y = 0.2m;
Console.WriteLine(x + y); // 0.3
~~~

Binary floating point cannot exactly represent many decimal fractions, such as 0.1. Decimal is commonly preferred for financial arithmetic because many decimal fractions are exactly representable. It still has finite precision and business-specific rounding rules matter. Double has a much wider magnitude range and usually faster arithmetic.

## Literal suffixes

~~~csharp
var a = 10;    // int
var b = 10.5;  // double
var c = 10.5f; // float
var d = 10.5m; // decimal
var e = 10L;   // long
var f = 10u;   // uint
~~~

A fractional real literal defaults to double. The suffix `d` already means double, so decimal uses `m` (money is a useful mnemonic, not an official expansion). A whole-number literal without a suffix uses the first fitting type among int, uint, long and ulong.

## Interview checks

- Are int and System.Int32 different? **No.** int is a keyword alias for the struct System.Int32.
- Why not use decimal everywhere? It has trade-offs in speed, memory and range.
- Is every char an entire Unicode character? **No.** It represents a single UTF-16 code unit; some characters need multiple code units.

Next: [Type conversions](02-type-conversions-and-parsing.md).
