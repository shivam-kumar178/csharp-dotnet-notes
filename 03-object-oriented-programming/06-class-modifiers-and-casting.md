# 06. Class modifiers and casting

[Module index](README.md)

## sealed

A sealed class cannot be inherited. A sealed override prevents further overriding of that virtual member, but does not seal the class.

~~~csharp
class Employee { public virtual void Work() { } }
class Developer : Employee
{
    public sealed override void Work() { }
}
class SeniorDeveloper : Developer
{
    // public override void Work() { } // Invalid
}
~~~

## partial

~~~csharp
// Employee.cs
public partial class Employee
{
    private int _salary = 50000;
}
// Employee.Methods.cs
public partial class Employee
{
    public void PrintSalary() => Console.WriteLine(_salary);
}
~~~

The declarations of a partial type within the same compilation form one type. Its private members are accessible across its parts. This is useful with generated code, such as gRPC, scaffolding and source generators.

## static class

~~~csharp
public static class Calculator
{
    public static int Count;
    public static void Calculate() => Count++;
}

Calculator.Calculate();
Calculator.Calculate();
Console.WriteLine(Calculator.Count); // 2
~~~

Cannot instantiate or derive from a static class. It has no instance members or instance constructors, but may have static ones. A regular class can also have static members.

## Upcasting and downcasting

~~~csharp
class Employee { }
class Developer : Employee { }
class Tester : Employee { }

Developer dev = new Developer();
Employee emp = dev; // Implicit upcast; same object
Developer same = (Developer)emp; // Explicit downcast; same object

Employee tester = new Tester();
// Developer wrong = (Developer)tester; // InvalidCastException at runtime
~~~

Declared type determines available members. A reference conversion does not change the underlying object.

## is and as

~~~csharp
Employee emp = new Tester();
Console.WriteLine(emp is Developer); // False
Developer? dev = emp as Developer; // null

if (emp is Tester tester)
{
    // tester is a typed local
}
~~~

is checks runtime type compatibility (null does not match a type pattern). as returns null when a supported reference or nullable-value-type conversion fails. It does not perform arbitrary numeric or user-defined conversions.

Next: [Extension methods and properties](07-extension-methods-and-properties.md).
