# 05. const, readonly and static

[Back to module index](README.md)

## Comparison

| Feature | const field | readonly field | static field | static readonly field |
| --- | --- | --- | --- | --- |
| Value must be known at compile time | Yes | No | No | No |
| Belongs to individual object | No | Yes | No | No |
| Reassignment after initialization | No | No | Yes | No |
| Constructor can assign | No | Instance constructor | Any allowed code | Static constructor |

The static keyword determines ownership. Const and readonly restrict assignment.

## const

~~~csharp
public const int MaxRetries = 3;

const int A = 10;
const int B = A + 20; // compiler evaluates 30

// const DateTime C = DateTime.Now; // Invalid
~~~

A const value needs to be known at compile time and must use a supported constant type. A const field is implicitly static. The compiler can substitute a constant expression's value into referencing code, so changing a public constant in another assembly may require recompiling consumers.

## readonly

~~~csharp
public class Employee
{
    public readonly int Id = 100;
    public readonly DateTime CreatedAt = DateTime.Now;

    public Employee(int id)
    {
        Id = id; // permitted
    }
}
~~~

A readonly instance field may be assigned at declaration or in the instance constructor of its declaring type (on the instance being constructed). It can be assigned more than once in those permitted locations. If not assigned, a field has its default value.

### Readonly field vs immutable object

~~~csharp
public class Employee
{
    public readonly int Id = 101;
    public readonly List<string> Skills = new();

    public void Update()
    {
        Skills.Add("C#"); // Valid
        // Id = 200;      // Compilation error
        // Skills = new List<string>(); // Compilation error
    }
}
~~~

~~~
readonly int field:        [101]
                           Cannot replace 101 with 200.

readonly List field:       [reference] ---> [C#, .NET]
                           Cannot replace reference.
                           Can modify the existing mutable list.
~~~

Readonly protects the field's directly stored value. A reference-type field stores a reference; a value-type int field stores the integer itself. Readonly does not make all referenced objects immutable.

## static

~~~csharp
public class Employee
{
    public int Id;
    public static int Count;

    public Employee()
    {
        Count++; // instance constructor can update static field
    }

    public static void Print(Employee employee)
    {
        Console.WriteLine(Count);
        Console.WriteLine(employee.Id);
        // Console.WriteLine(Id); // no implicit this
    }
}
~~~

~~~csharp
var first = new Employee { Id = 101 };
var second = new Employee { Id = 102 };

Console.WriteLine(Employee.Count); // 2
~~~

A static field is shared by the instances of its declaring type. A static method has no implicit this reference; it can access instance members using an explicit object reference. Method parameters and local variables are still local to each invocation. Static does not imply readonly or thread safety.

## static readonly

~~~csharp
public class Application
{
    public static readonly DateTime StartedAt;

    static Application()
    {
        StartedAt = DateTime.Now;
    }
}
~~~

The field belongs to the type and can be assigned at its declaration or in the declaring type's static constructor.

## Interview checks

1. Can const int B = A + 20 compile when A is a const int? Yes.
2. Can a readonly List be modified with Add? Yes; its reference remains the same.
3. Can an instance method update an ordinary static field? Yes.
4. Can a static method directly read an instance field without an object reference? No.
5. Is readonly assignment restricted to exactly once? No; it is restricted to initialization locations.

Next: [Operators and control flow](06-operators-and-control-flow.md).
