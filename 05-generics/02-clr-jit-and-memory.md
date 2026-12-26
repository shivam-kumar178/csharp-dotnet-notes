# 02. CLR, JIT and generic memory representation

[Module index](README.md)

## One definition, distinct constructed types

~~~csharp
class Container<T>
{
    private T _value = default!;

    public void SetValue(T value) => _value = value;
    public T GetValue() => _value;
}

var a = new Container<int>();
var b = new Container<double>();
var c = new Container<string>();
var d = new Container<Employee>();
~~~

Assume Employee is a reference type. The compiler emits a generic definition in IL with type-parameter metadata and references to constructed types. The CLR preserves actual type arguments at runtime; this is not conversion of every T into object.

Normally, the JIT can specialize code for value-type arguments and share code for reference-type arguments. This is an implementation strategy, not a C# guarantee that particular native bodies are always shared.

~~~mermaid
flowchart TD
    IL["One generic definition: Container of T"]
    IL --> A["Container of int"]
    IL --> B["Container of double"]
    IL --> C["Container of string"]
    IL --> D["Container of Employee"]
    A --> J1["Specialized int method code"]
    B --> J2["Specialized double method code"]
    C --> J3["Typically shared reference-type method code"]
    D --> J3
~~~

## Separate data, shared executable instructions

Memory diagram (conceptual, not a literal runtime layout):

~~~text
Managed heap: object instance data           Native code memory
+------------------------------+
| Container<int>               |----------> int-specific method body
| _value: 100                  |
+------------------------------+
+------------------------------+
| Container<double>            |----------> double-specific method body
| _value: 10.5                 |
+------------------------------+
+------------------------------+
| Container<string>            |---+
| _value: string reference     |   |
+------------------------------+   +------> shared reference-type code
+------------------------------+   |
| Container<Employee>          |---+
| _value: employee reference   |
+------------------------------+
~~~

On a typical 64-bit runtime an int is 4 bytes, double is 8 bytes, and managed references are typically 8 bytes. Reference fields can have a common representation; generic context still supplies type-specific metadata when needed.

Even ordinary Employee instances share the compiled instructions for IncreaseSalary(), while each instance has its own Salary. The receiver (this) identifies which object's state the method uses. Generic sharing can reuse a method body even across distinct constructed reference-type instantiations.

- Shared native code is not shared object data.
- Types do not become object at the language level.
- Actual field storage depends on T: an int value in a generic class field is inline within that heap object, not automatically boxed.
- Code and type metadata are not created as separate class definitions on the stack.

## Static state per constructed type

~~~csharp
class Counter<T>
{
    public static int Count;
}

Counter<int>.Count = 100;
Counter<string>.Count = 200;

Console.WriteLine(Counter<int>.Count); // 100
Console.WriteLine(Counter<string>.Count); // 200
~~~

Each closed constructed type has separate static state, even if method code is shared.

~~~csharp
Console.WriteLine(typeof(Container<string>) == typeof(Container<Employee>));
// False
~~~

Next: [Constraints](03-generic-constraints.md).
