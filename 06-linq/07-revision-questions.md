# Active recall — LINQ

[Module index](README.md)

Predict output or explain mechanism before expanding.

**1. What does IEnumerable guarantee?**

<details>
<summary>Answer</summary>

A way to enumerate, not that values are in memory or that mutation/indexing is available.

</details>

**2. What does IEnumerator maintain?**

<details>
<summary>Answer</summary>

Iteration state; MoveNext advances and Current reads the available element.

</details>

**3. Two foreach loops on the same yield sequence: how many iterator-body executions?**

<details>
<summary>Answer</summary>

Two in the discussed example, because each loop starts a fresh enumeration.

</details>

**4. Does GetNumbers() with yield run its body immediately?**

<details>
<summary>Answer</summary>

No; the body executes when the iterator advances.

</details>

**5. Does Current resume execution?**

<details>
<summary>Answer</summary>

No. MoveNext does.

</details>

**6. What does yield break do?**

<details>
<summary>Answer</summary>

Terminates iteration; MoveNext then returns false.

</details>

**7. Does Take(2) immediately call MoveNext?**

<details>
<summary>Answer</summary>

No. Its deferred sequence only requests source values when consumed.

</details>

**8. GetNumbers().Take(2).ToList(): does the third yield run?**

<details>
<summary>Answer</summary>

Not in the simple iterator example; Take limits source requests.

</details>

**9. Define deferred, lazy and streaming.**

<details>
<summary>Answer</summary>

Deferred delays start; lazy produces on demand; streaming produces incrementally.

</details>

**10. GetNumbers().ToList() followed by two foreach loops: how many original body executions?**

<details>
<summary>Answer</summary>

One. The two loops enumerate the stored list.

</details>

**11. Where query created, original List Add(40), then source variable assigned a new List. Source?**

<details>
<summary>Answer</summary>

Original List including the added element. Reassignment changes the variable, not the reference retained by the query.

</details>

**12. Can ToList deep-copy an Employee object automatically?**

<details>
<summary>Answer</summary>

No. References to existing objects are copied unless you explicitly project new objects.

</details>

**13. Why can Where followed by Take stop early?**

<details>
<summary>Answer</summary>

A consumer can stop requesting source elements after enough matches.

</details>

**14. Is OrderBy deferred and streaming?**

<details>
<summary>Answer</summary>

Deferred, generally buffering when fully enumerated. First may use an optimized minimum search.

</details>

**15. Select vs SelectMany for 10 workflows with five activities each?**

<details>
<summary>Answer</summary>

Select returns 10 collections; SelectMany returns 50 activities.

</details>

**16. Aggregate with seed 5 multiplying 2,3,4?**

<details>
<summary>Answer</summary>

120; immediate execution.

</details>

**17. GroupBy vs ToLookup after adding an element to source?**

<details>
<summary>Answer</summary>

Later GroupBy enumeration sees current source; materialized Lookup retains original group membership.

</details>

**18. Union vs Intersect vs Except?**

<details>
<summary>Answer</summary>

Union combines unique elements, Intersect returns common elements, Except returns unique first-sequence elements absent from second.

</details>

**19. Distinct on separate ordinary Employee objects with same ID?**

<details>
<summary>Answer</summary>

Default identity equality may keep all; DistinctBy selects the ID key.

</details>

**20. What does Join use internally in LINQ-to-Objects?**

<details>
<summary>Answer</summary>

A hash-based lookup of the inner sequence, matching keys.

</details>

**21. GroupJoin unmatched department: null or empty sequence?**

<details>
<summary>Answer</summary>

Empty matching sequence; the department still appears.

</details>

**22. Why use DefaultIfEmpty with SelectMany?**

<details>
<summary>Answer</summary>

It preserves unmatched outer items by yielding a default inner element.

</details>

**23. Where is an extension method for a List defined?**

<details>
<summary>Answer</summary>

Enumerable.Where in System.Linq; it is not a List instance member.

</details>

**24. IEnumerable vs IQueryable: fundamental difference?**

<details>
<summary>Answer</summary>

Enumeration contract vs additional provider/expression capabilities.

</details>

**25. Two Where overloads accept what?**

<details>
<summary>Answer</summary>

Enumerable.Where accepts a delegate; Queryable.Where accepts an expression tree.

</details>

**26. Does expression tree automatically imply SQL?**

<details>
<summary>Answer</summary>

No. The query provider decides interpretation, translation and execution.

</details>

**27. Does AsEnumerable execute the database query?**

<details>
<summary>Answer</summary>

No; it changes the exposed type and downstream operator selection.

</details>

**28. Filter before and after EF Core AsEnumerable?**

<details>
<summary>Answer</summary>

Translatable filters before may run in database; Enumerable filters after run in .NET when consumed.

</details>

**29. ToList on DbSet, then Where and ToList?**

<details>
<summary>Answer</summary>

Initial query loads source; later filtering is in memory, then another result list is created.

</details>

**30. Any vs Count for existence?**

<details>
<summary>Answer</summary>

Any can short-circuit; Count computes the total.

</details>

**31. FirstOrDefault on missing int? SingleOrDefault on duplicate matches?**

<details>
<summary>Answer</summary>

0 by default; InvalidOperationException on duplicates.

</details>

**32. Count plus paginated ToList on EF query: why not load all rows?**

<details>
<summary>Answer</summary>

Separate count and limited page queries avoid transferring all matching rows.

</details>
