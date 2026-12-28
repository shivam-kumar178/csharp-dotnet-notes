# 02. Deferred execution, lazy evaluation and materialization

[Module index](README.md)

Deferred execution describes when computation starts. Lazy evaluation describes computing values on demand rather than all in advance. Streaming means results can be produced incrementally. These are related, not interchangeable.

~~~csharp
var numbers = new List<int> { 10, 20, 30, 40, 50 };
var query = numbers.Where(n => n > 20);
var result = query.Take(2).ToList(); // [30, 40]
~~~

Where and Take return deferred sequences. ToList consumes the resulting sequence. The Take iterator asks its source for at most two matching results; Where may need to examine more input elements to produce them. Here it examines 10, 20, 30 and 40, but not 50.

~~~mermaid
flowchart TD
    T["ToList requests results"] --> K["Take limits to two matches"]
    K --> W["Where requests source values and tests condition"]
    W --> S["Source iterator or collection"]
    S -->|values| W
    W -->|matching values| K
    K -->|two results| T
~~~

Conceptual implementation:

~~~csharp
IEnumerable<int> MyTake(IEnumerable<int> source, int count)
{
    if (count <= 0) yield break;
    using var e = source.GetEnumerator();
    for (int i = 0; i < count; i++)
    {
        if (!e.MoveNext()) yield break;
        yield return e.Current;
    }
}
~~~

MyTake itself is an iterator. Calling it doesn't immediately call MoveNext. A consumer advances it; it in turn advances the source.

## Deferred vs immediate

| Deferred sequence operators | Immediate terminal operators |
| --- | --- |
| Where, Select, Take, Skip | ToList, ToArray, ToLookup |
| OrderBy, GroupBy | Count, Any, First, Single |
| Distinct, Join | Sum, Min, Max, Aggregate |

Return type is a useful heuristic, not a universal rule. Immediate execution does not always require scanning every element: Any/First can short-circuit, and Count may use available collection metadata.

## Multiple enumeration

~~~csharp
IEnumerable<int> GetNumbers()
{
    Console.WriteLine("Started");
    yield return 10;
    yield return 20;
}

var query = GetNumbers();
foreach (var n in query) Console.WriteLine(n);
foreach (var n in query) Console.WriteLine(n);
~~~

Output: Started, 10, 20, Started, 10, 20. Each foreach requests a new iteration state for this iterator sequence.

~~~csharp
var list = GetNumbers().ToList();
foreach (var n in list) Console.WriteLine(n);
foreach (var n in list) Console.WriteLine(n);
~~~

Output: Started, 10, 20, 10, 20. Three enumerations occur, but only one runs the original iterator body. The two later enumerations read stored values.

~~~mermaid
flowchart TD
    S["GetNumbers iterator"] -->|ToList consumes once| L["List with internal array: 10, 20"]
    L --> F1["First foreach: list enumerator"]
    L --> F2["Second foreach: list enumerator"]
~~~

Materialization creates a collection of results, not necessarily a deep copy. When the elements are reference types, a List typically contains copied references to the same instances.

## Mutation vs reassignment

~~~csharp
var numbers = new List<int> { 10, 20, 30 };
var query = numbers.Where(n => n > 15);
numbers.Add(40);
numbers = new List<int> { 100, 200 };
Console.WriteLine(string.Join(", ", query)); // 20, 30, 40
~~~

~~~text
After Where:   numbers ─────> List A [10,20,30]
               query ───────> List A + predicate
After Add:     List A [10,20,30,40]
After new:     numbers ─────> List B [100,200]
               query ───────> List A [10,20,30,40] + predicate
~~~

Where received the original list reference by value. Mutation changes that object; reassigning numbers changes only the variable. Deferred filtering happens later, against the referenced source. If ToList had been called before Add, the separate result list would contain only 20 and 30. Modification before ordinary enumeration begins differs from modifying the List during an active enumeration.

Next: [Operators and pipelines](03-operators-and-pipelines.md).
