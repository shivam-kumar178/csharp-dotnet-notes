# 01. IEnumerable, IEnumerator and iterator methods

[Module index](README.md)

IEnumerable<T> is a sequence that exposes enumeration, not a guarantee that data is already in memory. Arrays, lists, database query objects and generated sequences can expose it. The declared interface does not expose List.Add or an indexer.

~~~csharp
void Print(IEnumerable<int> source)
{
    foreach (int n in source)
        Console.WriteLine(n);
}
~~~

## Enumerator

GetEnumerator obtains an iteration state. MoveNext advances it, returns whether an element is available, and Current retrieves that element. Before the first successful MoveNext and after completion, Current is undefined. An IEnumerator does not support backward traversal; Reset may be unsupported.

~~~csharp
var numbers = new List<int> { 10, 20, 30 };
var e1 = numbers.GetEnumerator();
var e2 = numbers.GetEnumerator();
e1.MoveNext();
e1.MoveNext();
e2.MoveNext();
Console.WriteLine(e1.Current); // 20
Console.WriteLine(e2.Current); // 10
~~~

~~~text
                         shared source
                    [10] [20] [30]
                     ^    ^
                     e2   e1
                 independent cursors
~~~

Direct List<T>.GetEnumerator returns a struct enumerator; using the generic interface can involve boxing. Other sources have different enumeration implementations.

## foreach lowering (conceptual)

~~~csharp
using var enumerator = source.GetEnumerator();
while (enumerator.MoveNext())
{
    int number = enumerator.Current;
    Console.WriteLine(number);
}
~~~

Each new foreach requests an enumerator; each loop iteration advances it. The compiler disposes the enumerator when applicable, including early break. Arrays and other patterns may use specialized lowering.

Changing a List during ordinary active enumeration invalidates its enumerator. For example, Add changes the list version; the next MoveNext throws InvalidOperationException. A for loop that adds one element on each iteration while using i < list.Count may instead keep growing until a resource or size limit is reached.

## yield return and yield break

~~~csharp
IEnumerable<int> GetNumbers()
{
    Console.WriteLine("Generating 10");
    yield return 10;
    Console.WriteLine("Generating 20");
    yield return 20;
    Console.WriteLine("Generating 30");
    yield return 30;
}
~~~

Calling GetNumbers returns an iterator sequence; the body does not execute yet. The compiler generates a state machine, storing the execution position, current value and necessary locals. Calling MoveNext starts/resumes execution until the next yield or completion. Current just reads the last yielded value. No background thread is necessary.

~~~mermaid
sequenceDiagram
    participant C as Caller
    participant I as Iterator
    C->>I: GetEnumerator
    C->>I: MoveNext
    I-->>C: true (Current = 10)
    Note over I: Paused
    C->>I: MoveNext
    I-->>C: true (Current = 20)
    Note over I: Paused
    C->>I: MoveNext
    I-->>C: true (Current = 30)
    C->>I: MoveNext
    I-->>C: false (completed)
~~~

yield break terminates the iteration; it does not return another element. Iterator return types include IEnumerable<T>, IEnumerator<T>, their non-generic equivalents, and appropriate async iterator interfaces. A List return type cannot be used directly with yield.

Next: [Execution and lazy evaluation](02-execution-and-materialization.md).
