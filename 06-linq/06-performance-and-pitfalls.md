# 06. Performance and common mistakes

[Module index](README.md)

## Any vs Count

Use Any(predicate) for existence: it may stop at the first match. Count(predicate) needs the total count. EF Core often translates them to EXISTS and COUNT, depending on provider. Count without a predicate can use collection metadata when available.

## First and Single

| Operator | Zero matches | One match | Multiple matches |
| --- | --- | --- | --- |
| First | Exception | Element | First matching element |
| FirstOrDefault | Default | Element | First matching element |
| Single | Exception | Element | Exception |
| SingleOrDefault | Default | Element | Exception |

Assuming default-value overloads, no match returns default(T) (0 for int, null for reference types). Single expresses uniqueness, not merely retrieval. It cannot guarantee database uniqueness; enforce business uniqueness through appropriate constraints.

## Multiple enumeration and materialization

~~~csharp
var query = dbContext.Employees.Where(e => e.Salary > 50000);
int count = query.Count();
var all = query.ToList();
~~~

Typically two database queries. If the entire list is needed, it may be reasonable to materialize once and use list.Count. If only count or a page is needed, do not fetch all rows merely to avoid a second query.

~~~csharp
int total = await query.CountAsync();
var page = await query.OrderBy(e => e.Id)
    .Skip((pageNumber - 1) * pageSize)
    .Take(pageSize)
    .ToListAsync();
~~~

Use deterministic ordering with a unique tie-breaker. This example assumes valid page arguments; count and page can differ under concurrent updates. Query plans, indexes, transaction consistency and pagination design belong in EF Core study.

## Trade-offs

- Deferred queries can repeat work; materializing once trades memory for reuse.
- Source changes before enumeration can affect results; an iterator source reference does not follow reassignment of the original variable.
- ToList copies element values/references rather than deep-cloning objects.
- Streaming can stop early; full ordering/grouping generally needs buffering.
- Avoid accidental client-side filtering of large relational datasets.
- For a custom C# predicate, consider filtering in the database first, then intentionally switch with AsEnumerable if needed.
- A query's precise performance depends on its source, provider and implementation; generic complexity descriptions apply to LINQ-to-Objects unless stated otherwise.
