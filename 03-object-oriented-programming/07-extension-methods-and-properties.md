# 07. Extension methods and properties

[Module index](README.md)

## Extension methods: why and how

An extension method is an external method callable using instance-style syntax. The original type is not modified, inherited or merged.

~~~csharp
// Employee.cs
public class Employee { }

// Helper.cs
namespace Utilities
{
    public static class Helper
    {
        public static void Work(this Employee emp)
        {
            Console.WriteLine("Working");
        }
    }
}
~~~

At the call site (with namespace in scope):

~~~csharp
using Utilities;

Employee emp = new Employee();
emp.Work();
Helper.Work(emp); // Equivalent static call
~~~

The compiler first looks for an applicable instance method; if none is found, it searches applicable extension methods in scope. The this parameter identifies the receiver. Removing this makes the declaration an ordinary static method, no longer available through instance-style extension syntax.

Traditional extension methods are static methods inside non-generic static classes. They cannot directly access private members of the extended type merely because they extend it. The compiler resolves the static call; it does not add a member to Employee. An applicable instance method wins over an extension method, and the helper can still be called explicitly.

Examples: LINQ Where/Select, dependency registration AddScoped. C# 14 also has extension-block syntax; the examples here use the traditional syntax.

## Field vs property

~~~csharp
class Employee
{
    private int _salary; // Field stores data
    public int Salary    // Property exposes access
    {
        get => _salary;
        private set
        {
            if (value < 0)
                throw new ArgumentException();
            _salary = value;
        }
    }
    public void IncreaseSalary() => Salary += 1000;
}
~~~

An auto-property (int Salary { get; set; }) has a compiler-generated backing field. A computed property need not have any backing field. The private setter is callable inside the declaring class, including normal methods.

| Declaration | Meaning |
| --- | --- |
| get; set; | Read and assign wherever accessor accessibility allows |
| get; private set; | Read publicly (if property is public); assign internally |
| get; | Getter-only auto-property; assign at declaration or in declaring constructor |
| get; init; | Assign during initialization; no ordinary later reassignment |

## required and init

~~~csharp
class Employee
{
    public required string? Name { get; init; }
    public int Age { get; set; }
}

var emp = new Employee { Name = null }; // Valid: initialized explicitly
// emp.Name = "Shivam"; // Invalid: init-only
// var other = new Employee(); // Missing required initialization
~~~

required (C# 11+) means initialization is required, not that the value is non-null. Nullable annotations are independent. init (C# 9+) restricts ordinary assignment after initialization. A required property may instead have a set accessor for later reassignment. Constructors annotated SetsRequiredMembers can signal that callers need not initialize required members themselves.

Next: [Records and equality](08-records-and-equality.md).
