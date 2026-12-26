# 01. Generics fundamentals

[Module index](README.md)

Generics let a type or method accept type parameters, so one implementation can work with multiple types while preserving compile-time type safety.

## Why they exist

Without generics, we can duplicate classes for different types or use object:

~~~csharp
class Container
{
    public object Value { get; set; } = new object();
}

var c = new Container();
c.Value = 100; // Boxing
c.Value = "Shivam";
int number = (int)c.Value; // InvalidCastException
~~~

Using a type parameter avoids the need to treat every value as object:

~~~csharp
class Container<T>
{
    public T Value { get; set; } = default!;
}

var numbers = new Container<int>();
numbers.Value = 100;
// numbers.Value = "Shivam"; // Compilation error

var names = new Container<string>();
names.Value = "Shivam";
~~~

T is the type parameter; int and string are type arguments. The C# compiler checks the types of assignments and method arguments. Using a value type as T does not inherently box it. Generic implementations can still box explicitly or when converting to object.

## Generic classes versus methods

~~~csharp
class Printer
{
    public T Echo<T>(T value) => value;
}

var printer = new Printer();
int a = printer.Echo<int>(100);
string b = printer.Echo("Shivam"); // T inferred as string
~~~

The class is not generic, but its method is. The compiler can often infer method type arguments from call arguments. A generic class's type arguments belong to the constructed type, while generic method arguments may differ between calls.

Use an explicit type argument if inference cannot establish it:

~~~csharp
T DefaultValue<T>() => default!;
int number = DefaultValue<int>();
// int number = DefaultValue(); // Return type alone does not infer T here
~~~

Next: [Runtime and memory](02-clr-jit-and-memory.md).
