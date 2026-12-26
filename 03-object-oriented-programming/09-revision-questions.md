# 09. Active-recall interview questions

[Module index](README.md)

Predict the result and explain why before expanding each answer.

**1. What is a programming paradigm?**

<details>
<summary>Answer</summary>

An approach to organizing programs; C# supports procedural, OOP and functional-style code.

</details>

**2. Two new Employee expressions: how many classes, objects and distinct references?**

<details>
<summary>Answer</summary>

One class and two objects, with each variable referring to its own object.

</details>

**3. Does an unvalidated SetSalary method still provide encapsulation?**

<details>
<summary>Answer</summary>

Yes, if the field is hidden and access is controlled; it does not ensure salary invariants.

</details>

**4. SendEmail hides connect/authenticate/send helpers. Which OOP pillars?**

<details>
<summary>Answer</summary>

Abstraction and encapsulation.

</details>

**5. Can a derived class directly access a private, protected and public member of its base?**

<details>
<summary>Answer</summary>

Not private; protected and public are accessible subject to the normal accessibility rules.

</details>

**6. A separate assembly has an unrelated caller. Can it call public, internal and protected methods?**

<details>
<summary>Answer</summary>

Only public, assuming no special access configuration.

</details>

**7. Derived class in another assembly: protected internal or private protected?**

<details>
<summary>Answer</summary>

Protected internal accessible via inheritance; private protected not accessible in this scenario.

</details>

**8. Can a class inherit two base classes? What about multilevel inheritance?**

<details>
<summary>Answer</summary>

No multiple direct base classes; multilevel inheritance is valid.

</details>

**9. Why prefer injected IRepository over WorkflowService : Repository?**

<details>
<summary>Answer</summary>

The service has a repository dependency; it is not a repository. It delegates and can replace implementation.

</details>

**10. Can two ordinary overloads differ only in return type?**

<details>
<summary>Answer</summary>

No. Return type alone is not an overload discriminator.

</details>

**11. Can Print(int, string) and Print(string, int) coexist?**

<details>
<summary>Answer</summary>

Yes, parameter type order differs.

</details>

**12. Employee emp = new Developer(); emp.Work(); with a virtual override: which method?**

<details>
<summary>Answer</summary>

Developer's override, selected at runtime.

</details>

**13. Same call with non-virtual base Work and derived new Work?**

<details>
<summary>Answer</summary>

Employee.Work, selected from declared type.

</details>

**14. Developer dev = new Developer(); Employee emp = dev; both call hidden Work. Output?**

<details>
<summary>Answer</summary>

Developer then Employee, even though the object is shared.

</details>

**15. Override calls base.Work() first, then prints Developer. Output?**

<details>
<summary>Answer</summary>

Employee then Developer.

</details>

**16. Construct Developer with Employee base: constructor bodies and object count?**

<details>
<summary>Answer</summary>

Employee body then Developer body; one object.

</details>

**17. Base has only Employee(string name); derived constructor has no initializer. Valid?**

<details>
<summary>Answer</summary>

No, implicit base() has no matching accessible parameterless constructor.

</details>

**18. this() chain A -> B -> C: constructor body order?**

<details>
<summary>Answer</summary>

C, B, A.

</details>

**19. Three new Employee calls with explicit static constructor: counts?**

<details>
<summary>Answer</summary>

Static once, instance three times.

</details>

**20. Static constructor sets Count=100; two instance constructors increment. Final value?**

<details>
<summary>Answer</summary>

102.

</details>

**21. Can you instantiate an abstract class? Can it be a reference variable type?**

<details>
<summary>Answer</summary>

No direct new; yes as a variable type for concrete derived objects.

</details>

**22. Does a concrete derived class need to override an implemented normal method?**

<details>
<summary>Answer</summary>

No. It must implement inherited abstract members, not normal methods.

</details>

**23. Can an abstract class have a constructor?**

<details>
<summary>Answer</summary>

Yes, to initialize base state in derived objects.

</details>

**24. Can a class derive from an abstract class and implement two interfaces?**

<details>
<summary>Answer</summary>

Yes, if it satisfies required members.

</details>

**25. Can an interface have instance fields or instance constructors?**

<details>
<summary>Answer</summary>

No. It can declare property contracts and modern static members.

</details>

**26. Default ILogger.Log exists, FileLogger has no Log. Which receiver works?**

<details>
<summary>Answer</summary>

ILogger reference or explicit interface cast; FileLogger-typed direct call does not.

</details>

**27. IEmail.Send and ISms.Send explicitly implemented. Can Notification.Send be called directly?**

<details>
<summary>Answer</summary>

No; call through IEmail or ISms.

</details>

**28. Can SeniorDeveloper inherit Developer if Work is sealed override?**

<details>
<summary>Answer</summary>

Yes, provided the class is not sealed; it cannot override that Work.

</details>

**29. Employee emp = new Tester(); (Developer)emp — compile or runtime failure?**

<details>
<summary>Answer</summary>

Compiles, fails at runtime with InvalidCastException for sibling types.

</details>

**30. object obj = "Shivam"; obj as string, obj is object, obj is int?**

<details>
<summary>Answer</summary>

Shivam, True, False.

</details>

**31. Can two partial declarations access each other's private fields?**

<details>
<summary>Answer</summary>

Yes, they form one type.

</details>

**32. Must a class containing a static method itself be static?**

<details>
<summary>Answer</summary>

No, a normal class can contain both static and instance members.

</details>

**33. Extension emp.Work() — where is implementation and how is it found?**

<details>
<summary>Answer</summary>

In the external static helper; compiler searches in-scope extensions when no applicable instance member exists.

</details>

**34. What if Employee has an applicable Work instance method too?**

<details>
<summary>Answer</summary>

The instance method wins.

</details>

**35. Does private set permit mutation in a normal method of the same class?**

<details>
<summary>Answer</summary>

Yes, not limited to constructors.

</details>

**36. Can an init property be reassigned after initialization?**

<details>
<summary>Answer</summary>

Not by ordinary assignment.

</details>

**37. Can a required nullable property be set to null explicitly?**

<details>
<summary>Answer</summary>

Yes, required concerns initialization, not non-nullness.

</details>

**38. Two record class objects with equal components: == and ReferenceEquals?**

<details>
<summary>Answer</summary>

True, False.

</details>

**39. Record with List Scores copied using with; add element to copy. What happens?**

<details>
<summary>Answer</summary>

Both records see the change because their list reference is shared.

</details>

**40. Two distinct ordinary Employee objects have matching Name. ==, Equals, ReferenceEquals?**

<details>
<summary>Answer</summary>

False, False, False, absent custom equality.

</details>

**41. Two independently constructed equal strings: ==, Equals, ReferenceEquals?**

<details>
<summary>Answer</summary>

True, True, False.

</details>

**42. Assign those strings to object-typed variables. == and Equals?**

<details>
<summary>Answer</summary>

False, True; operator selected at compile time, virtual Equals dispatched at runtime.

</details>

**43. Can two unequal objects have the same hash code?**

<details>
<summary>Answer</summary>

Yes, a hash collision. Equal objects must have matching hash codes under the relevant comparer.

</details>
