# 08. Methods and parameters

[Back to module index](README.md)

## Method syntax

~~~csharp
public static int Add(int a, int b)
{
    return a + b;
}

int result = Add(10, 20);
~~~

public is the access modifier, static specifies type-level ownership, int is the return type, Add is the method name, a and b are parameters, and 10 and 20 are arguments.

## Pass by value (default)

~~~csharp
static void Update(int number)
{
    number = 100;
}

int value = 10;
Update(value);
Console.WriteLine(value); // 10
~~~

The method receives a copy of the value. Static methods do not make their parameters shared fields. For reference-type arguments, the copied value is a reference to the same object:

~~~csharp
static void Update(int[] arr)
{
    arr[0] = 100; // modifies same array object
    arr = new int[5]; // reassigns local reference only
}

int[] values = { 10, 20, 30 };
Update(values);
Console.WriteLine(values[0]);   // 100
Console.WriteLine(values.Length); // 3
~~~

## ref, out, in

| Feature | ref | out | in |
| --- | --- | --- | --- |
| Passed by reference | Yes | Yes | Readonly reference |
| Caller must supply initialized value | Yes | No | Yes |
| Method can read before assignment | Yes | No | Yes |
| Method can assign through parameter | Yes | Yes | No |
| Required assignment before normal return | No | Yes | No |
| Modifier at ordinary call site | Required | Required | Generally optional |

### ref — modify the caller's variable

~~~csharp
static void Swap(ref int a, ref int b)
{
    int temp = a;
    a = b;
    b = temp;
}

int x = 10, y = 20;
Swap(ref x, ref y);
Console.WriteLine(x); // 20
Console.WriteLine(y); // 10
~~~

A ref variable must already be definitely assigned; the callee may choose not to change it.

### out — provide an output

~~~csharp
static void GetNumber(out int number)
{
    // Console.WriteLine(number); // error: not assigned
    number = 100;
}

int value;
GetNumber(out value);
Console.WriteLine(value); // 100

bool ok = int.TryParse("123", out int parsed);
~~~

An out parameter is considered unassigned in the method, even if the caller initialized its variable. It must be definitely assigned on every normal return path.

### in — readonly reference

~~~csharp
static void Print(in int number)
{
    Console.WriteLine(number);
    // number = 100; // Compilation error
}

int value = 10;
Print(value);    // Valid
Print(in value); // Also valid
~~~

The in modifier can avoid copying a large struct while preventing assignment through the parameter. The compiler can create a temporary or make a defensive copy in some circumstances. For a reference-type in parameter, readonly applies to the reference, not the mutable object's state.

## params — variable number of arguments

~~~csharp
static int Sum(params int[] numbers)
{
    int total = 0;
    foreach (int number in numbers)
        total += number;
    return total;
}

Sum();           // 0
Sum(10, 20, 30); // 60
Sum(new int[] { 1, 2 }); // 3
~~~

Only one params parameter is allowed and it must be last. The traditional syntax is a one-dimensional array; C# 13 also supports certain collection types as params parameters.

## Optional parameters and named arguments

~~~csharp
static void CreateEmployee(
    string name,
    int age = 25,
    string department = "IT")
{
    Console.WriteLine($"{name}, {age}, {department}");
}

CreateEmployee("Alex");
CreateEmployee("Alex", 27);
CreateEmployee("Alex", department: "Engineering");
~~~

Optional parameters have default values. Ordinary required parameters precede optional parameters; params can still appear last. Named arguments allow specific parameters to be selected by name.

~~~csharp
static void Print(int? number) { }
static void Display(int? number = null) { }

Print(null); // Valid
// Print(); // Missing required argument
Display(); // Valid
~~~

Nullable describes accepted values; optional describes whether an argument can be omitted.

## Interview checks

1. Does a static method change all values of a parameter? No; parameters belong to each call.
2. Can a ref method read without writing? Yes.
3. Can an out method read before assigning? No, even if the caller initialized the variable.
4. Is in required in the method call? Generally no.
5. Can a method modify an array's contents without ref? Yes.
6. Why does Array.Resize use ref? It may replace the original array reference.

Next: [Arrays](09-arrays.md).
