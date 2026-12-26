# 01. Value types and reference types

[Back to module index](README.md)

## Core distinction

Value-type variables contain their value directly. Reference-type variables contain a reference to an object (or null). The important difference is what is copied during an assignment, rather than a simplistic stack/heap rule.

| Value types | Reference types |
| --- | --- |
| int, long, float, double, decimal | string, object |
| bool, char | Classes |
| struct | Arrays |
| enum | Delegates |
| DateTime, Guid | Interface references |
| Nullable value types | Other managed object references |

An interface variable can reference a class instance or a boxed value type. A value type can itself contain reference-type fields, so copying a struct can copy those references; it does not recursively clone referenced objects.

## Copying a value

~~~csharp
int a = 10;
int b = a;

b = 20;

Console.WriteLine(a); // 10
Console.WriteLine(b); // 20
~~~

Each variable has its own integer value.

~~~
a [10]       b [20]
~~~

## Copying a reference

~~~csharp
public class Employee
{
    public int Id;
}
~~~

~~~csharp
var a = new Employee { Id = 10 };
var b = a;

b.Id = 20;
Console.WriteLine(a.Id); // 20
Console.WriteLine(b.Id); // 20
~~~

~~~
a [reference] ----+
                  +--> Employee { Id = 20 }
b [reference] ----+
~~~

Both copied references point to the same mutable object. The object is not cloned by assignment.

## Reassigning a reference

~~~csharp
var a = new Employee { Id = 10 };
var b = a;

b = new Employee { Id = 20 };

Console.WriteLine(a.Id); // 10
Console.WriteLine(b.Id); // 20
~~~

~~~
a [reference] --> Employee { Id = 10 }

b [reference] --> Employee { Id = 20 }
~~~

Only b receives the new reference. It does not change the value stored in a.

~~~csharp
var a = new Employee { Id = 10 };
Employee? b = a;

b.Id = 50;
b = null;

Console.WriteLine(a.Id); // 50
~~~

The first statement modifies the shared object's state; the second changes only b. The object remains accessible through a.

| Operation | Effect |
| --- | --- |
| b = a | Copies the reference |
| b.Id = 50 | Modifies the referenced object |
| b = new Employee() | Assigns another object reference to b |
| b = null | Clears b's reference |

This is the same distinction behind readonly reference fields and array passing.

## Declared type vs runtime type

~~~csharp
object a = "123";
object b = 123;

Console.WriteLine(a.GetType()); // System.String
Console.WriteLine(b.GetType()); // System.Int32

Console.WriteLine(a is string); // True
Console.WriteLine(b is int);    // True
~~~

The CLR knows a managed object's actual type through runtime type information associated with the object. The exact internal object layout is implementation-dependent.

Both variables above are declared object, but a refers to a string and b refers to a boxed int.

~~~csharp
object a = "Hello";
var b = a;

// Console.WriteLine(b.Length); // Compilation error
Console.WriteLine(((string)b).Length); // 5
~~~

var infers object from the static type of the initializer. The compiler checks member access against that static type. GetType returns the object's actual type at runtime. A dynamic expression instead performs applicable member binding at runtime.

See [var, dynamic and object](../01-csharp-fundamentals/03-var-dynamic-and-object.md) for the earlier comparison.

## Interview checks

- Does assigning one reference-type variable to another clone the object? No.
- Does setting one variable to null automatically clear other references? No.
- Can an object variable hold values of different actual runtime types? Yes.
- Are all value types necessarily stored on the stack? No; value placement depends on context.

Next: [Stack and heap](02-stack-heap-and-object-lifetime.md).
