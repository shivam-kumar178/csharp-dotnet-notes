# 02. Inheritance and access modifiers

[Module index](README.md)

Inheritance models an IS-A relationship.

~~~csharp
class Employee
{
    private int _salary;
    protected int Age;
    public string Name { get; set; } = "";
    public void Work() => Console.WriteLine("Employee working");
}
class Developer : Employee
{
    public void WriteCode() => Console.WriteLine("Writing code");
}
~~~

Developer can directly access Age and Name, but not the private field. The inherited Work method is available without redeclaring it. Private base state still exists within the derived object; it is not directly accessible from the derived class.

## Access modifiers

| Modifier | Accessibility |
| --- | --- |
| public | Wherever the containing type and member are accessible |
| private | Within the declaring type |
| protected | Declaring and derived types, subject to protected receiver rules |
| internal | Same assembly (or a designated friend assembly) |
| protected internal | Same assembly OR protected access |
| private protected | Declaring type and derived types in the same assembly (subject to protected receiver rules) |

Example: Domain and Application projects compile to separate assemblies. An unrelated class in Application can access public Publish(), but not internal UpdateStatus() or protected Validate(). A derived class in Application can access a protected internal member, but not a private protected member, assuming no friend-assembly configuration.

Protected access from a derived class is not permission to access a protected member through an arbitrary base-typed receiver.

## Inheritance shapes

- Single: Developer : Employee.
- Multilevel: Developer : Employee : Person (conceptually; each class declares its own single direct base).
- Hierarchical: Developer and Tester each derive from Employee.
- Multiple direct base classes are not supported: class Developer : Employee, Manager is invalid if both are classes.
- A class may implement multiple interfaces, in addition to one base class.

The restriction avoids multiple-class inheritance ambiguity (often illustrated by the diamond problem).

## Composition vs inheritance

Use inheritance for a genuine IS-A relationship, not just code reuse.

~~~csharp
interface IRepository
{
    void Save();
}
class WorkflowService
{
    private readonly IRepository _repository;
    public WorkflowService(IRepository repository)
    {
        _repository = repository;
    }
    public void Publish() => _repository.Save();
}
~~~

A WorkflowService is not a Repository. It has a repository dependency. Constructor injection supplies that dependency; composition/delegation builds functionality using it. Inheritance does not physically copy code into the derived class.

An injected interface allows implementation replacement and easier testing. A shared dependency is often called aggregation in stricter UML terminology; composition in everyday design discussions broadly means building behavior from collaborating objects.

Next: [Polymorphism](03-polymorphism.md).
