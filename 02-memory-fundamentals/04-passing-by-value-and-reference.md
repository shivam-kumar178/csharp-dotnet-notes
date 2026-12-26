# 04. Passing by value and passing by reference

[Back to module index](README.md)

## Default: pass by value

C# copies the argument's value into the parameter by default. For a value type, this copies the value itself. For a reference type, it copies the object reference.

~~~csharp
static void Update(int number)
{
    number = 100;
}

int value = 10;
Update(value);
Console.WriteLine(value); // 10
~~~

## Passing a reference-type argument

Assume Employee is a class with an int Id field.

~~~csharp
static void Update(Employee employee)
{
    employee.Id = 200;
}

var emp = new Employee { Id = 100 };

Update(emp);
Console.WriteLine(emp.Id); // 200
~~~

The method's parameter and caller variable reference the same object. Updating a property or field of that object is visible through both references.

~~~csharp
static void Update(Employee employee)
{
    employee = new Employee { Id = 200 };
}

var emp = new Employee { Id = 100 };

Update(emp);
Console.WriteLine(emp.Id); // 100
~~~

Here only the local parameter receives the new reference. The original caller variable continues pointing to the existing Employee object.

## ref: alias the caller's variable

~~~csharp
static void Update(ref Employee employee)
{
    employee = new Employee { Id = 200 };
}

var emp = new Employee { Id = 100 };

Update(ref emp);
Console.WriteLine(emp.Id); // 200
~~~

Now the method can replace the reference held in the caller's variable.

| Parameter | What is passed? |
| --- | --- |
| int | Copy of the integer |
| Employee | Copy of the reference |
| ref int | Alias to the caller's integer variable |
| ref Employee | Alias to the caller's reference variable |

A managed reference type and passing by reference describe different concepts. Refer to [methods and parameters](../01-csharp-fundamentals/08-methods-and-parameters.md) for ref, out and in rules.

## Final combined interview example

~~~csharp
static void Update(Employee employee)
{
    employee.Id = 200;
    employee = new Employee { Id = 300 };
}

var emp = new Employee { Id = 100 };
Update(emp);

Console.WriteLine(emp.Id); // 200
~~~

1. The parameter initially contains a copy of emp's reference.
2. The existing object is changed to Id = 200.
3. The parameter receives a different reference to a new object with Id = 300.
4. The caller still references the original object, whose Id is now 200.

This is why methods can update array elements without ref, whereas Array.Resize uses ref to replace the caller's array variable when allocating a differently sized array.

Next: [Revision questions](05-revision-questions.md).
