# 05. Abstract classes and interfaces

[Module index](README.md)

## Abstract class

~~~csharp
abstract class Employee
{
    public string Name { get; }
    protected Employee(string name) => Name = name;
    public abstract void Work();
    public virtual void AttendMeeting() => Console.WriteLine("Meeting");
}
class Developer : Employee
{
    public Developer(string name) : base(name) { }
    public override void Work() => Console.WriteLine("Writing code");
}

Employee emp = new Developer("Shivam"); // Valid
// new Employee("Shivam"); // Invalid
emp.AttendMeeting();
~~~

An abstract class cannot be instantiated directly, but can be a reference type for a concrete derived object. It may have constructors, instance fields and implemented methods. A concrete derived class must implement inherited abstract members, while another abstract derived class can defer them. It need not override normal or virtual methods that already have implementations. An abstract class need not declare abstract members.

## Interface

~~~csharp
interface INotificationService
{
    void Send(string message);
}
class EmailService : INotificationService
{
    public void Send(string message) => Console.WriteLine("Email");
}
class SmsService : INotificationService
{
    public void Send(string message) => Console.WriteLine("SMS");
}

INotificationService service = new EmailService();
service.Send("Hello"); // Email
service = new SmsService();
service.Send("Hello"); // SMS
~~~

A common contract lets callers work independently of the concrete implementation. A class can have one base class and implement many interfaces. Interfaces cannot have instance fields or instance constructors, but may define property contracts, static members and static constructors.

| Feature | Abstract class | Interface |
| --- | --- | --- |
| Direct instantiation | No | No |
| Reference variable type | Yes | Yes |
| Instance state/constructors | Yes | No instance fields/constructors |
| Shared implementation | Yes | Default interface methods (C# 8+) |
| Multiple | A single direct class base | Multiple implemented interfaces |
| Typical role | Shared base state and behavior | Contract/capability |

## Default interface implementation

~~~csharp
interface ILogger
{
    void Log() => Console.WriteLine("Default logging");
}
class FileLogger : ILogger { }

ILogger logger = new FileLogger();
logger.Log(); // Default logging
var fileLogger = new FileLogger();
// fileLogger.Log(); // Compilation error
((ILogger)fileLogger).Log(); // Valid
~~~

A default interface method does not automatically become a directly callable class member.

## Explicit interface implementation

~~~csharp
interface IEmail { void Send(); }
interface ISms { void Send(); }
class Notification : IEmail, ISms
{
    void IEmail.Send() => Console.WriteLine("Email");
    void ISms.Send() => Console.WriteLine("SMS");
}

var notification = new Notification();
IEmail email = notification;
ISms sms = notification;
email.Send(); // Email
sms.Send(); // SMS
// notification.Send(); // Compilation error
~~~

The same object may expose different implementations through different interface views. Explicit implementations have no public access modifier and are accessed through that interface.

Next: [Class modifiers and casting](06-class-modifiers-and-casting.md).
