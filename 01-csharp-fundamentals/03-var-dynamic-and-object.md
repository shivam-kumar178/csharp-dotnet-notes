# 03. var, dynamic and object

[Back to module index](README.md)

## Quick comparison

| Feature | var | dynamic | object |
| --- | --- | --- | --- |
| Compile-time type | Inferred from initializer | dynamic binding | System.Object |
| Member access checked | Normally at compile time | Runtime for dynamic operations | Compile time against declared type |
| Assign unrelated types | Generally no | Yes | Yes |
| Declaration without initializer | No | Yes (must assign before use) | Yes (must assign before use) |

`var` is local type inference. It determines the static type from the initializer at compile time; it does not make the variable dynamically typed.

~~~csharp
var n = 10;    // int
n = 20;
// n = "Hello"; // Compilation error
~~~

## object and declared type vs actual type

~~~csharp
string a = "Hello";
object b = "Hello";

Console.WriteLine(a.Length);          // 5
// Console.WriteLine(b.Length);       // Compilation error
Console.WriteLine(((string)b).Length); // 5
Console.WriteLine(b.GetType());        // System.String
~~~

The string's actual runtime type has not changed. The compiler sees b as System.Object, which has no Length property.

A safer type check for values whose type is uncertain:

~~~csharp
if (b is string text)
{
    Console.WriteLine(text.Length);
}
~~~

A failed explicit cast can throw InvalidCastException. Assigning a value type to object boxes the value; assigning a string reference to object does not box it. Boxing is a separate memory topic.

## dynamic

~~~csharp
dynamic value = "Hello";
Console.WriteLine(value.Length); // 5

value = 100;
Console.WriteLine(value.Length); // RuntimeBinderException
~~~

Dynamic member binding defers the check to runtime. Unlike object, a dynamic expression can access members of its actual type without an explicit cast, but the compiler cannot validate those operations in the ordinary way.

Not every use of dynamic is automatically successful; it depends on the actual value and operation.

## Interview checks

~~~csharp
var a = "Hello";
dynamic b = "Hello";
object c = "Hello";

Console.WriteLine(a.Length); // 5
Console.WriteLine(b.Length); // 5
// Console.WriteLine(c.Length); // Compilation error
~~~

- Why does c fail? Length is not a member of its declared type, object.
- Is var always the actual runtime type? No. If the initializer is statically object, var also infers object.
- Which is preferable for routine typed backend code? Use explicit types or var to retain compile-time checks.

Next: [Naming conventions](04-naming-conventions.md).
