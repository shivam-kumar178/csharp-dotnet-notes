# 04. Naming conventions

[Back to module index](README.md)

Naming conventions improve readability and consistency. They do not change how a field or method executes. C# is case-sensitive.

| Convention | Example | Typical usage |
| --- | --- | --- |
| PascalCase | EmployeeName | Types, public methods, properties, constants |
| camelCase | employeeName | Local variables, parameters |
| _camelCase | _employeeName | Common .NET private instance field convention |
| snake_case | employee_name | Common in Python and some databases |
| kebab-case | employee-name | URLs, filenames, CSS (not a C# identifier) |
| SCREAMING_SNAKE_CASE | EMPLOYEE_NAME | Environment variables, constants in some languages |

~~~csharp
namespace EmployeeManagement;

public class EmployeeService
{
    private readonly int _employeeId;
    public const int MaxRetries = 3;

    public EmployeeService(int employeeId)
    {
        _employeeId = employeeId;
    }

    public int GetEmployeeId()
    {
        int id = _employeeId;
        return id;
    }
}
~~~

## Why use an underscore?

It distinguishes fields from parameters and local variables.

~~~csharp
// Using an underscore
private readonly int _id;
public Employee(int id)
{
    _id = id;
}
~~~

~~~csharp
// Another valid convention
private readonly int id;
public Employee(int id)
{
    this.id = id;
}
~~~

The two approaches behave the same way. Team-specific style rules may vary.

## Common doubts

- Why MaxRetries in PascalCase? This is a conventional C# constant name. The const keyword makes it a constant, rather than capitalization.
- Why is int lowercase but Parse uppercase? int is a language alias; Parse is a method name.
- Is _id readonly because of the underscore? No. readonly must be specified explicitly.
- Are employee, Employee and EMPLOYEE the same? No. C# identifiers are case-sensitive.

Next: [const, readonly and static](05-const-readonly-and-static.md).
