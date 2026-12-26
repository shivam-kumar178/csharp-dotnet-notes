# 01. OOP, encapsulation and abstraction

[Module index](README.md)

## Paradigms, classes and objects

A programming paradigm is an approach to organizing programs. C# supports procedural (operations and methods), object-oriented (objects with data and behavior), and functional-style programming (functions and transformations, e.g. LINQ). A paradigm is not a language or framework.

A class defines a type. An object is an instance of that type. A reference variable refers to an object.

~~~csharp
class Employee
{
    public string Name { get; set; } = "";
    public decimal Salary { get; set; }
    public decimal CalculateAnnualSalary() => Salary * 12;
}

Employee emp1 = new Employee();
Employee emp2 = new Employee();
~~~

One class, two objects, two reference variables. Each object has separate instance state.

## Encapsulation

Group state and behavior and control access to implementation details.

~~~csharp
class BankAccount
{
    public decimal Balance { get; private set; }

    public void Deposit(decimal amount)
    {
        if (amount <= 0)
            throw new ArgumentException("Invalid amount");
        Balance += amount;
    }
}

var account = new BankAccount();
account.Deposit(5000);
// account.Balance = -10000; // Compilation error
~~~

An unvalidated public setter or a public SetSalary method can still provide encapsulation by hiding the underlying field, but does not enforce a useful invariant. Validation is not a prerequisite for encapsulation.

## Abstraction

Expose what a caller needs to do, without requiring it to know how the operation works.

~~~csharp
class EmailService
{
    public void SendEmail(string message)
    {
        Connect();
        Authenticate();
        Send(message);
    }
    private void Connect() { }
    private void Authenticate() { }
    private void Send(string message) { }
}
~~~

A caller uses SendEmail("Hello") without knowing the implementation. The private helpers also demonstrate encapsulation. Both concepts can coexist.

In a domain model a Publish() method can protect state transitions while hiding validation and event creation from callers.

| Concept | Focus |
| --- | --- |
| Encapsulation | Control access to internal state and implementation |
| Abstraction | Expose useful operations while hiding unnecessary detail |
| Inheritance | Specialize a base type |
| Polymorphism | One contract or operation, varying implementations |

Next: [Inheritance and access modifiers](02-inheritance-and-access-modifiers.md).
