# 03. LINQ operators, lambdas and execution pipelines

[Module index](README.md)

LINQ means Language Integrated Query. LINQ-to-Objects operators are often extension methods in System.Linq.Enumerable, not List instance methods.

~~~csharp
numbers.Where(n => n > 15);
Enumerable.Where(numbers, n => n > 15);
~~~

These calls select the same extension method for an IEnumerable source. The lambda specifies executable behavior: n is supplied by the operator, and the expression returns a bool. The caller provides the filtering logic, not an already computed bool.

Simplified teaching implementation:

~~~csharp
static IEnumerable<T> MyWhere<T>(
    this IEnumerable<T> source, Func<T, bool> predicate)
{
    foreach (T element in source)
        if (predicate(element))
            yield return element;
}
~~~

Place the extension method in a suitable static class. Real Enumerable implementations validate arguments and optimize common source types.

## Streaming vs buffering

~~~csharp
var numbers = new List<int> { 10, 20, 30, 40 };
var result = numbers.Where(n => n > 15).Select(n => n * 2).Take(1);
Console.WriteLine(result.First()); // 40
~~~

~~~text
source     Where (>15)       Select (*2)     Take(1)
10 ------> rejected
20 ------> accepted -------> 40 ----------> return 40
30         not examined
40         not examined
~~~

Where and Select can stream results without intermediate lists. OrderBy and GroupBy are deferred but generally buffer when enumerating their full output. OrderBy().First() may be optimized to find a minimum without a full sort, but still must examine the source in the general case.

## Projection

~~~csharp
var nested = new List<List<int>>
{
    new() { 10, 20 },
    new() { 30, 40, 50 }
};
nested.Select(x => x).Count();     // 2
nested.SelectMany(x => x).Count(); // 5
~~~

Select produces one result per input (possibly an inner collection); SelectMany flattens the inner sequences.

## Aggregation

~~~csharp
var values = new[] { 1, 2, 3, 4 };
values.Sum();                          // 10
values.Aggregate((acc, n) => acc * n); // 24
new[] { 2, 3, 4 }.Aggregate(5, (acc, n) => acc * n); // 120
~~~

Without a seed, Aggregate starts with the first element and requires a nonempty source. With a seed, it starts there and processes every element; an empty sequence returns the seed. Aggregate returns a final result immediately.

Next: [Grouping, sets and joins](04-grouping-sets-and-joins.md).
