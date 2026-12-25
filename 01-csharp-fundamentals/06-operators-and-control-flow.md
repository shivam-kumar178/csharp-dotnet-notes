# 06. Operators and control flow

[Back to module index](README.md)

## Logical operators and short-circuiting

~~~csharp
static bool Check()
{
    Console.WriteLine("Called");
    return true;
}

bool a = false && Check(); // Check skipped
bool b = false & Check();  // Check called
bool c = true || Check();  // Check skipped
bool d = true | Check();   // Check called
~~~

For Boolean operands, && and || are conditional logical operators. The single-character & and | evaluate both operands. This matters when the right operand has side effects or may dereference null.

~~~csharp
if (employee != null && employee.Id > 0)
{
    Console.WriteLine("Valid employee");
}
~~~

## Bitwise operators

For integral operands, & and | work on bits. Bitwise XOR (^) compares differing bits; ~ inverts bits, and << and >> shift them.

~~~
a = 5       0101
b = 3       0011

a & b       0001  -> 1
a | b       0111  -> 7
a ^ b       0110  -> 6
~~~

The single-character operators also have uses with nullable Boolean values, enums and overloads. Do not add a backslash in C# source before |; a backslash in a Markdown table may only be escaping table formatting.

## Pre-increment and post-increment

~~~csharp
int x = 10;
int a = x++; // a = 10, x = 11
int b = ++x; // b = 12, x = 12
~~~

C# evaluates operands from left to right. A post-increment produces the old value and updates the variable during evaluation, before later operands are evaluated.

~~~csharp
int a = 5;
int b = a++ + ++a;

Console.WriteLine(a); // 7
Console.WriteLine(b); // 12
~~~

Prefer separate statements when repeated changes make expressions harder to understand.

## Conditions

~~~csharp
if (n > 0)
{
    Console.WriteLine("Positive");
}
else if (n < 0)
{
    Console.WriteLine("Negative");
}
else
{
    Console.WriteLine("Zero");
}
~~~

~~~csharp
switch (day)
{
    case 1:
        Console.WriteLine("Monday");
        break;
    default:
        Console.WriteLine("Other");
        break;
}

string label = day switch
{
    1 => "Monday",
    2 => "Tuesday",
    _ => "Other"
};
~~~

The underscore pattern is a fallback in the switch expression.

## Loops and jumps

~~~csharp
int[] arr = { 10, 20, 30 };

for (int i = 0; i < arr.Length; i++)
    Console.WriteLine(arr[i]);

for (int i = arr.Length - 1; i >= 0; i--)
    Console.WriteLine(arr[i]);

int j = 0;
while (j < arr.Length)
{
    Console.WriteLine(arr[j]);
    j++;
}

foreach (int item in arr)
    Console.WriteLine(item);

int k = 0;
do
{
    k++;
} while (k < 3);
~~~

| Keyword | Behaviour |
| --- | --- |
| break | Exits nearest enclosing loop or switch |
| continue | Skips remaining work in current loop iteration |
| return | Returns from the current method or local function |

## Interview checks

~~~csharp
int x = 10;
if (true || ++x > 10)
    Console.WriteLine(x); // 10

for (int i = 0; i < 5; i++)
{
    if (i == 2) continue;
    if (i == 4) break;
    Console.WriteLine(i); // 0, 1, 3
}
~~~

Why is x still 10? The right-hand operand of || never executes.

Next: [Nullable types and null-handling operators](07-nullability-and-null-operators.md).
