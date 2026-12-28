# 04. Grouping, set operations and joins

[Module index](README.md)

## GroupBy vs ToLookup

~~~csharp
var names = new List<string> { "Amit", "Ajay", "Rahul" };
var groups = names.GroupBy(n => n[0]);
var lookup = names.ToLookup(n => n[0]);
names.Add("Ankit");
Console.WriteLine(groups.First(g => g.Key == 'A').Count()); // 3
Console.WriteLine(lookup['A'].Count()); // 2
~~~

~~~text
GroupBy iterator:
  source ref -> names
  key selector -> first character
  groups built when consumed

ToLookup (already materialized):
  A -> [Amit, Ajay]
  R -> [Rahul]
~~~

Both associate keys with a sequence of elements. GroupBy returns a sequence of IGrouping objects, which expose Key and enumeration. ToLookup returns a materialized one-to-many mapping with direct key lookup. An absent key gives an empty sequence. Re-enumerating GroupBy generally regroups; ToLookup reuses its groups. The grouping is not a deep copy of referenced objects.

## Sets and equality

| Operation | Example with A=[1,2,3,4], B=[3,4,5,6] |
| --- | --- |
| A.Union(B) | 1,2,3,4,5,6 |
| A.Intersect(B) | 3,4 |
| A.Except(B) | 1,2 |
| Distinct | Removes duplicates using equality |
| Concat | 1,2,3,4,3,4,5,6 |

Hash-based set operators use the appropriate equality comparer. Distinct on three separate ordinary Employee instances with IDs 101,101,102 returns three if the class uses default identity equality. DistinctBy(e => e.Id) returns one representative for each ID; Select(e => e.Id).Distinct() returns the two integer IDs. Custom comparers must implement consistent equality and hashing.

## Join

~~~csharp
var employees = new[]
{
    new { Name = "Shivam", DeptId = 1 },
    new { Name = "Rahul", DeptId = 1 },
    new { Name = "Amit", DeptId = 2 }
};
var departments = new[]
{
    new { Id = 1, Name = "IT" },
    new { Id = 2, Name = "HR" },
    new { Id = 3, Name = "Finance" }
};

var joined = employees.Join(
    departments, e => e.DeptId, d => d.Id,
    (e, d) => new { Employee = e.Name, Department = d.Name });
~~~

The two key selectors express equality matching like SQL ON. The result selector determines output. Unmatched elements are excluded. LINQ-to-Objects builds a hash-based lookup on the inner collection; expected cost is O(n + m + k) for good hashing, where k is the number of matches.

## GroupJoin and left join

~~~csharp
var grouped = departments.GroupJoin(
    employees, d => d.Id, e => e.DeptId,
    (d, matching) => new { Department = d, Employees = matching });
~~~

~~~text
IT      -> [Shivam, Rahul]
HR      -> [Amit]
Finance -> []             (not null)
~~~

GroupJoin gives one result per outer element. DefaultIfEmpty provides a default element only for an empty sequence (null for these reference-type employees). SelectMany flattens the groups.

~~~csharp
var left = grouped.SelectMany(
    x => x.Employees.DefaultIfEmpty(),
    (x, e) => new { Department = x.Department.Name, Employee = e?.Name });
~~~

Output: IT/Shivam, IT/Rahul, HR/Amit, Finance/null. Without DefaultIfEmpty, Finance would disappear when flattened. This is the traditional LINQ-to-Objects left join pattern; provider translation support varies.

Next: [IQueryable and EF Core](05-queryable-and-expression-trees.md).
