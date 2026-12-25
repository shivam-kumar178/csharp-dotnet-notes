# 02. Type conversions and parsing

[Back to module index](README.md)

## Implicit and explicit conversions

Implicit conversions are permitted without a cast. Explicit conversions require a cast because information can be lost or the conversion needs explicit acknowledgement.

~~~csharp
int a = 100;
long b = a;        // implicit
int c = (int)b;   // explicit

int d = (int)3.9;  // 3
int e = (int)-3.9; // -3
~~~

An implicit numeric conversion does not always preserve precision: large integers converted to float may lose precision.

## Overflow: checked and unchecked

~~~csharp
long value = 2147483648L;

int a = unchecked((int)value);
Console.WriteLine(a); // -2147483648

int b = checked((int)value); // OverflowException
~~~

For the unchecked integral conversion above, the low 32 bits are retained. The signed int interpretation wraps to its minimum value. Overflow checking can also be set in project configuration. Constant expressions known to be out of range can fail compilation.

~~~csharp
int n = 2147483648; // Compilation error
~~~

## Cast vs Convert

| Input | Cast to int | Convert.ToInt32 |
| --- | ---: | ---: |
| 3.4 | 3 | 3 |
| 3.9 | 3 | 4 |
| 3.5 | 3 | 4 |
| 4.5 | 4 | 4 |
| -3.9 | -3 | -4 |

Floating-point-to-integer casts truncate toward zero when the value is in range. Convert.ToInt32(double) rounds to the nearest integer, with midpoint-to-even rounding, and throws on out-of-range results. This is often called banker's rounding.

## Parse, TryParse and Convert

~~~csharp
int a = int.Parse("123");              // 123
bool ok = int.TryParse("abc", out int b); // false, b = 0
int c = Convert.ToInt32(true);         // 1
int d = Convert.ToInt32("123");        // 123
~~~

| String input | int.Parse | int.TryParse | Convert.ToInt32(string?) |
| --- | --- | --- | --- |
| "123" | 123 | true, 123 | 123 |
| "abc" | FormatException | false, 0 | FormatException |
| null | ArgumentNullException | false, 0 | 0 |
| "3.4" | FormatException | false, 0 | FormatException |
| Outside int range | OverflowException | false, 0 | OverflowException |

Use TryParse when invalid input is expected, such as values coming from API requests. Parse is appropriate when a string is expected to be valid and a failure is exceptional. Convert supports multiple source types; be aware of its null and rounding behaviour.

~~~csharp
static bool TryGetEmployeeId(string? input, out int id)
{
    return int.TryParse(input, out id) && id > 0;
}
~~~

Parsing validates representation. Business validation (for example, an ID must be positive) remains separate.

## What exactly are int.Parse and Convert.ToInt32?

- `int` aliases `System.Int32`, a struct. Parse and TryParse are static methods on that type.
- `Convert` is the static BCL class `System.Convert`. ToInt32 is an overloaded static method.
- `a.ToString()` is an instance method invoked on a value.

## Interview checks

1. What happens with `int x = 3.4;`? Compilation fails; there is no implicit double-to-int conversion.
2. What happens with `(int)3.9`? It returns 3.
3. Can an explicit cast fail or lose data? Yes; the cast does not guarantee representability.
4. Why prefer TryParse for external input? Expected invalid input can be handled without relying on exceptions.

Next: [var, dynamic and object](03-var-dynamic-and-object.md).
