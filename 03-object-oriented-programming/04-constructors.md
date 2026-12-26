# 04. Constructors and initialization

[Module index](README.md)

A constructor initializes an object. It has the type name and no return type. Constructors can be overloaded but are not inherited. A non-static class with no declared instance constructor normally gets an implicit parameterless one.

## Base constructor

~~~csharp
class Employee
{
    public Employee(string name)
    {
        Console.WriteLine(name);
    }
}
class Developer : Employee
{
    public Developer(string name) : base(name)
    {
        Console.WriteLine("Developer");
    }
}

var dev = new Developer("Shivam"); // Shivam, Developer
~~~

One object. Base constructor body runs before derived constructor body. If there is no explicit initializer, the compiler tries base(). If the base class has no accessible parameterless constructor, supply the appropriate arguments.

Field initialization has its own ordering rules; the statement above concerns constructor bodies.

## this(): constructor chaining

~~~csharp
class Employee
{
    public Employee() : this(10) => Console.WriteLine("A");
    public Employee(int id) : this(id, "Shivam") => Console.WriteLine("B");
    public Employee(int id, string name) => Console.WriteLine("C");
}

var emp = new Employee(); // C, B, A
~~~

this(...) calls another constructor on the same object; base(...) calls a base constructor. The selected constructor completes before the current constructor body runs.

## Static constructor

~~~csharp
class Employee
{
    public static int Count = 0;
    static Employee()
    {
        Count = 100;
    }
    public Employee()
    {
        Count++;
    }
}

var e1 = new Employee();
var e2 = new Employee();
Console.WriteLine(Employee.Count); // 102
~~~

An explicit static constructor runs automatically once for a type before its first instance is created or its static members are used. Static field initializers run before its body. It cannot have parameters or access modifiers and is not called explicitly. Instance constructors run for each new object. For a generic type, initialization is per closed constructed type.

Next: [Abstract classes and interfaces](05-abstract-classes-and-interfaces.md).
