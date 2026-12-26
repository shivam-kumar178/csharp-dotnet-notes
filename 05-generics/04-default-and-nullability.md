# 04. default, new and nullable generics

[Module index](README.md)

## default(T)

~~~csharp
T? GetDefault<T>() => default;
~~~

default does not require a constructor constraint and does not execute a user-defined constructor.

| Type argument | Default value |
| --- | --- |
| int | 0 |
| bool | false |
| double | 0 |
| string | null |
| Employee (class) | null |
| Nullable int | null (HasValue is false) |

The snippet uses modern nullable-aware C#. For unconstrained T, T? is not always Nullable of T; its meaning depends on the type argument and constraints.

## Class: default does not allocate an instance

~~~csharp
class Employee
{
    public int Salary = 50000;
}

Employee? emp1 = default(Employee);
Employee emp2 = new Employee();
~~~

~~~text
emp1: null       (no Employee object)
emp2: reference ----> Employee object { Salary = 50000 }
~~~

Only one Employee instance is created.

## Struct: default versus explicit constructor

~~~csharp
struct Employee
{
    public int Salary;
    public Employee()
    {
        Salary = 50000;
    }
}

Employee emp1 = default;
Employee emp2 = new Employee();
Console.WriteLine(emp1.Salary); // 0
Console.WriteLine(emp2.Salary); // 50000
~~~

Modern C# supports explicit public parameterless struct constructors. default gives zero-initialized fields without running that constructor; new invokes it.

## Nullable value-type generics

~~~csharp
T? GetValue<T>() where T : struct
{
    return null;
}

var result = GetValue<int>();
~~~

Here result is int? (Nullable of int), with no value. No boxing occurs. The struct constraint guarantees a non-nullable value type, making T? a nullable value type.

Next: [Generic interfaces and deferred variance](05-interfaces-and-variance.md).
