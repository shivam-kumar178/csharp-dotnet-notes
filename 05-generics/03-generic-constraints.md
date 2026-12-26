# 03. Generic constraints

[Module index](README.md)

The compiler must verify the generic body without assuming arbitrary members exist on T.

~~~csharp
// Does not compile: T may not have Name.
void PrintName<T>(T value)
{
    Console.WriteLine(value.Name);
}
~~~

A constraint supplies the required contract.

~~~csharp
interface IEmployee
{
    string Name { get; }
}

void PrintName<T>(T value) where T : IEmployee
{
    Console.WriteLine(value.Name);
}
~~~

The compiler now knows T supports Name. The constraint also restricts allowed type arguments.

| Constraint | Meaning |
| --- | --- |
| class | Reference type (non-nullable annotation when nullable analysis is enabled) |
| struct | Non-nullable value type |
| Employee | Employee or derived type, assuming Employee is a permitted base class |
| IEmployee | Type satisfying the interface constraint |
| new() | Non-abstract type with a public parameterless constructor |

Additional constraints such as notnull and unmanaged are deferred for deeper revision.

## Construction

~~~csharp
T Create<T>() where T : new()
{
    return new T();
}
~~~

Without the constraint (or a suitable value-type constraint), new T() cannot be guaranteed to work.

~~~csharp
class Employee
{
    public Employee(string name) { }
}
~~~

Create of int is valid and returns 0. Create of Employee is invalid here because only a parameterized constructor is available. Create of string is also invalid because string has no public parameterless constructor.

~~~csharp
T CreateReference<T>() where T : class, new() => new T();
~~~

Now int is invalid because class constrains T to a reference type. The constraint applies to the type argument, not to whether Create itself is a class or method.

## Constructor misconception

For an ordinary non-static class, the compiler supplies an implicit parameterless instance constructor only if no instance constructor is declared. A parameterized constructor suppresses it; declare both constructors explicitly if both are needed. Constructors are overloaded, not overridden. Struct initialization has different rules.

Next: [Default and nullable generics](04-default-and-nullability.md).
