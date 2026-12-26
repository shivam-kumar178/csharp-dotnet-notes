# 03. Boxing and unboxing

[Back to module index](README.md)

## Boxing

Boxing converts a value type into an object or a compatible interface reference by representing a copy of the value in a managed object.

~~~csharp
int a = 10;
object b = a;

a = 20;

Console.WriteLine(a); // 20
Console.WriteLine(b); // 10
~~~

~~~
a [20]

b [reference] --> Boxed object
                   | runtime type: Int32
                   | integer value: 10
~~~

The original value and the boxed copy are independent. A boxed object normally has the value payload plus managed object type and bookkeeping information.

## Why allocate an object?

An object variable stores an object reference. A normal int value does not by itself have the representation of a managed reference object. Boxing creates that representation so the runtime can treat it as an object and preserve its actual type. The JIT may eliminate an allocation when safe, so the heap diagram describes the standard model rather than every optimized execution.

~~~csharp
object a = "Hello"; // Reference conversion; string already is an object
object b = 10;      // Boxing; int is a value type

Console.WriteLine(a.GetType()); // System.String
Console.WriteLine(b.GetType()); // System.Int32
~~~

## Unboxing

Unboxing retrieves a value from a boxed object using the correct underlying value type.

~~~csharp
int a = 10;
object b = a;   // implicit boxing
int c = (int)b; // explicit unboxing
~~~

The cast from object checks the stored runtime type and extracts a value copy.

## A common interview trap

~~~csharp
object a = 10;

long b = (long)a; // InvalidCastException
~~~

The object contains a boxed Int32, not Int64. Unboxing is not an automatic numeric widening conversion. Unbox as the original value type first, then convert.

~~~csharp
object a = 10;
int value = (int)a;
long b = value; // valid numeric implicit conversion

long c = (long)(int)a;
Console.WriteLine(c); // 10
~~~

The explicit cast (long)a is syntactically valid but fails during execution. This differs from an ordinary int-to-long assignment.

## Cost of boxing and unboxing

- Boxing typically creates a managed allocation and copies the value.
- Repeated boxing may increase garbage collection pressure.
- Unboxing performs runtime type checks and extracts/copies a value.
- Generics can often avoid boxing.

~~~csharp
using System.Collections;
using System.Collections.Generic;

var oldList = new ArrayList();
oldList.Add(10);                // boxes int
int x = (int)oldList[0]!;       // unboxes int

var numbers = new List<int>();
numbers.Add(10);                // stores int without boxing here
int y = numbers[0];
~~~

## Interview checks

1. Does assigning string to object require boxing? No, the string is already a managed reference object.
2. Does modifying the original integer change a boxed copy? No.
3. Can a boxed int be directly unboxed as long? No.
4. Why are generic collections helpful for value types? They can store values without boxing them as object.
5. Does boxing always imply an observable heap allocation after JIT optimization? The standard boxing model allocates an object; the JIT can eliminate allocation in some cases.

Next: [Passing arguments](04-passing-by-value-and-reference.md).
