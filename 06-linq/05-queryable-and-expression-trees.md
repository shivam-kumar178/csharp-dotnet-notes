# 05. IEnumerable, IQueryable and expression trees

[Module index](README.md)

A query requests information from a source. Both LINQ-to-Objects and provider-based LINQ express queries. IEnumerable is not restricted to data in memory, and IQueryable is not SQL-specific.

IQueryable<T> extends IEnumerable<T> and IQueryable; the latter exposes Expression, Provider and ElementType. It enables a provider to inspect query structure.

## Two different Where overloads

~~~csharp
IEnumerable<Employee> a = employees;
IQueryable<Employee> b = dbContext.Employees;

var q1 = a.Where(e => e.Salary > 50000);
var q2 = b.Where(e => e.Salary > 50000);
~~~

Enumerable.Where accepts a Func<T, bool> delegate. Queryable.Where accepts an Expression<Func<T, bool>>. Same lambda syntax, different compiler conversion and operator selection.

~~~mermaid
flowchart TD
    E["Enumerable query iterator"] --> S["Source reference"]
    E --> D["Predicate delegate"]
    D --> C["Executable behavior"]
    Q["Queryable query object"] --> P["Query provider"]
    Q --> X["Expression tree"]
    X --> W["Where call"]
    W --> R["Source query"]
    W --> L["Predicate lambda"]
    L --> G["GreaterThan"]
    G --> M["Salary member access"]
    G --> N["Constant 50000"]
~~~

Conceptual representation, not exact physical memory fields. The actual tree includes additional nodes, types and metadata.

A delegate can execute a condition directly. An expression tree describes the operation as objects that can be inspected or translated. EF Core relational providers translate supported operations to SQL. Expression trees may represent method calls, but providers cannot translate arbitrary C# method bodies. Unsupported predicates usually fail at query execution.

~~~csharp
Func<Employee, bool> predicate = e => e.Salary > 50000;
Expression<Func<Employee, bool>> expression = e => e.Salary > 50000;
~~~

The deeper expression-tree and delegate discussion is pending after delegates.

## AsEnumerable vs ToList

~~~csharp
IQueryable<Employee> query = dbContext.Employees;
IEnumerable<Employee> sequence = query.AsEnumerable();
~~~

AsEnumerable exposes the same source as IEnumerable, without executing SQL or producing a List. It changes subsequent extension-method selection. Enumeration still uses the underlying EF query to obtain data.

~~~csharp
var result = dbContext.Employees
    .Where(e => e.Age > 25)
    .AsEnumerable()
    .Where(e => e.Salary > 50000)
    .ToList();
~~~

~~~mermaid
flowchart TD
    A["ToList starts consumption"] --> B["EF provider: Age > 25 translated to SQL"]
    B --> C["Rows retrieved"]
    C --> D["Enumerable.Where: Salary > 50000 in .NET"]
    D --> E["Final List"]
~~~

AsEnumerable does not translate SQL itself; it is a boundary between provider operations and LINQ-to-Objects operations. ToList materializes results immediately. If ToList is placed before a filter, later filtering is done on the stored List. For database queries, push supported filters and projections to the provider whenever appropriate.

IQueryable can also operate entirely in memory via AsQueryable on a List. The provider decides execution; SQL is one possible translation.

Next: [Performance and pitfalls](06-performance-and-pitfalls.md).
