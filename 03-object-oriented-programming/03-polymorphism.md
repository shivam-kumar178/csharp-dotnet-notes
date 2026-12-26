# 03. Polymorphism: overload, override and hiding

[Module index](README.md)

## Method overloading

Same name, different parameter signature. Ordinary overload resolution happens at compile time (dynamic calls can defer binding).

~~~csharp
int Add(int a, int b) => a + b;
int Add(int a, int b, int c) => a + b + c;
double Add(double a, double b) => a + b;
~~~

Changing parameter count, types or their order can distinguish overloads. Return type alone, parameter names and access modifiers cannot. Returning an int as double is valid; duplicate signatures are the reason the following fails:

~~~csharp
// Invalid pair in one type:
int GetValue(int n) => n;
double GetValue(int n) => n;
~~~

## Virtual and override

~~~csharp
class Employee
{
    public virtual void Work() => Console.WriteLine("Employee");
}
class Developer : Employee
{
    public override void Work() => Console.WriteLine("Developer");
}

Employee emp = new Developer();
emp.Work(); // Developer
~~~

The declared type determines available members at compile time. Virtual dispatch chooses the most-derived override at runtime. A normal non-virtual method is inherited without needing an override.

## Method hiding: new

~~~csharp
class Employee
{
    public void Work() => Console.WriteLine("Employee");
}
class Developer : Employee
{
    public new void Work() => Console.WriteLine("Developer");
}

Developer dev = new Developer();
Employee emp = dev;
dev.Work(); // Developer
emp.Work(); // Employee
~~~

Same object, different declared reference types. Hiding is not overriding. The new modifier explicitly marks intentional hiding; omitting it generally produces a warning when hiding an inherited member.

## base

~~~csharp
class Employee
{
    public virtual void Work() => Console.WriteLine("Employee");
}
class Developer : Employee
{
    public override void Work()
    {
        base.Work();
        Console.WriteLine("Developer");
    }
}
Employee emp = new Developer();
emp.Work(); // Employee, then Developer
~~~

base.Work() explicitly invokes the base implementation, bypassing virtual dispatch for that call.

| Mechanism | What happens |
| --- | --- |
| overload | Select a signature from the available candidates |
| virtual/override | Runtime dispatch to the object's override |
| new (hiding) | A distinct member; selected using compile-time type in this example |
| base.Method() | Explicit call to the base implementation |

Next: [Constructors](04-constructors.md).
