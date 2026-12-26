# Active-recall questions

[Module index](README.md)

Answer each question before opening the answer. The last two questions are preliminary variance context; the deeper variance pass remains pending.

**1. Why not use object for every generic argument?**

<details>
<summary>Answer</summary>

It loses specific compile-time type safety, can require casts and can box value types.

</details>

**2. What is the difference between T and int in Container of int?**

<details>
<summary>Answer</summary>

T is a type parameter; int is a type argument.

</details>

**3. Does the compiler emit separate generic class definitions for int and string on the stack?**

<details>
<summary>Answer</summary>

No. It emits a generic IL definition with metadata; the CLR maintains constructed types.

</details>

**4. Why can Container of string and Container of Employee generally share JIT code?**

<details>
<summary>Answer</summary>

Both use managed-reference representation. The runtime still retains the distinct type identities and generic context.

</details>

**5. Does shared instructions mean shared objects?**

<details>
<summary>Answer</summary>

No. Separate instances have separate state; the same executable code can operate on different receivers.

</details>

**6. Do constructed generic types share static Count?**

<details>
<summary>Answer</summary>

No. Each closed constructed type has its own statics.

</details>

**7. Are Container of string and Container of Employee the same Type?**

<details>
<summary>Answer</summary>

No, even when native method bodies are shared.

</details>

**8. Can a non-generic class have a generic method?**

<details>
<summary>Answer</summary>

Yes.

</details>

**9. What is generic type inference?**

<details>
<summary>Answer</summary>

The compiler determines method type arguments from suitable supplied arguments.

</details>

**10. Can unconstrained T access an arbitrary Name property?**

<details>
<summary>Answer</summary>

No. A suitable constraint is needed.

</details>

**11. Why require new() for new T()?**

<details>
<summary>Answer</summary>

The compiler needs assurance that the type is constructible with a public parameterless constructor and is not abstract.

</details>

**12. Can int satisfy new()?**

<details>
<summary>Answer</summary>

Yes; new int() returns zero.

</details>

**13. Can int satisfy class, new()?**

<details>
<summary>Answer</summary>

No; int is a value type.

</details>

**14. Does a class with only Employee(string name) also have an implicit parameterless constructor?**

<details>
<summary>Answer</summary>

No. Declaring an instance constructor suppresses the implicit one.

</details>

**15. Difference between default(Employee) and new Employee(), assuming a class?**

<details>
<summary>Answer</summary>

default is null and creates no object; new constructs an instance.

</details>

**16. A struct has an explicit parameterless constructor assigning Salary=50000. What do default and new produce?**

<details>
<summary>Answer</summary>

default: Salary=0; new: Salary=50000.

</details>

**17. With where T : struct, what is T? for T=int?**

<details>
<summary>Answer</summary>

Nullable of int (int?). A null result is represented without boxing.

</details>

**18. Can IRepository<Employee>.Save accept an unrelated Workflow?**

<details>
<summary>Answer</summary>

No. Its parameter is Employee.

</details>

**19. Can List<Employee> accept Developer and Tester objects?**

<details>
<summary>Answer</summary>

Yes. They are compatible with Employee, and their references can be stored.

</details>

**20. Can List<Employee> be assigned an existing List<Developer>?**

<details>
<summary>Answer</summary>

No; invariance prevents unsafe insertion through the broader list type.

</details>
