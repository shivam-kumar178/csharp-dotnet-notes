# 02. Stack, managed heap and object lifetime

[Back to module index](README.md)

## Stack and heap

| Aspect | Call stack | Managed heap |
| --- | --- | --- |
| Typical contents | Call frames, locals and parameters when needed | Managed objects and arrays |
| Ownership | Each thread has a call stack | Managed memory shared by threads |
| Lifetime | Frames follow method calls and returns | Objects depend on reachability |
| Management | Runtime/native calling convention | Garbage collector |

These are conceptual layouts. JIT optimization can store locals in registers, inline methods, shorten variable lifetimes and sometimes eliminate allocations. Avoid claiming every local resides on the stack.

## Call frames and LIFO

~~~csharp
static void Main()
{
    MethodA();
}

static void MethodA()
{
    int x = 10;
    MethodB();
}

static void MethodB()
{
    int y = 20;
}
~~~

Illustrative stack while MethodB runs (assuming no inlining):

~~~
Top    | MethodB: y = 20 |
       | MethodA: x = 10 |
Bottom | Main            |
~~~

MethodB returns first, followed by MethodA and Main. Excessive recursive calls can exhaust stack space and cause StackOverflowException.

## Where are value types stored?

Value type describes storage and copying semantics, not one specific memory region.

~~~csharp
public class Employee
{
    public int Id;
    public string Name = "";
}

var employee = new Employee
{
    Id = 101,
    Name = "Alex"
};
~~~

~~~
Local reference employee --> Employee object on heap
                              | Id = 101 (inline)
                              | Name (reference) --> String object "Alex"
~~~

Id is an integer value stored directly inside the class object. Name is a reference field that points to a string object. The local employee variable holds a reference; a JIT may keep it in a register or stack location.

~~~csharp
int[] numbers = { 10, 20, 30 };
~~~

The array is a managed object, and its integer elements occupy storage inside that array.

| Example | Typical location of the actual value |
| --- | --- |
| Local int a = 10 | Register or stack |
| int field inside an Employee class instance | Inside its managed heap object |
| int[] elements | Inside the managed heap array |
| Boxed int | Inside the boxed managed object |

## Method lifetime vs object lifetime

~~~csharp
static Employee CreateEmployee()
{
    var employee = new Employee { Id = 101 };
    return employee;
}

Employee? result = CreateEmployee();
~~~

The callee's frame ends when it returns, but result references the same managed object. The object can remain reachable outside the callee.

~~~csharp
result = null;
~~~

If no other reference makes that object reachable from the GC roots, the object is eligible for garbage collection. Collection is not automatically triggered by setting a variable to null or by returning from a method.

Compare:

~~~csharp
static void CreateEmployee()
{
    var employee = new Employee { Id = 101 };
}

CreateEmployee();
~~~

Assuming the object is allocated and its reference does not escape, it can become unreachable when it is no longer needed. The GC may reclaim its memory in a later collection. The JIT can also determine that a local is dead before the method returns.

## What does reachable mean?

The GC determines reachable objects starting from roots such as live managed references in threads' execution state and static fields. Objects reachable indirectly from those roots through other live objects also remain live. Unreachable cycles can be collected as well; the GC does not simply count references.

The full GC implementation, generations, LOH and performance are covered later in the .NET internals module.

## Interview checks

1. Does an int always reside on the stack? No; fields inside heap objects are stored there.
2. Does returning from a method immediately trigger a garbage collection? No.
3. Can a heap object survive the method that created it? Yes, if it remains reachable.
4. Is object reclamation guaranteed as soon as it becomes unreachable? No.

Next: [Boxing and unboxing](03-boxing-and-unboxing.md).
