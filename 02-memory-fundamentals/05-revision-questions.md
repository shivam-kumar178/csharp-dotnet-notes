# 05. Active-recall interview questions

[Back to module index](README.md)

Predict the output and explain why. Expand the answer only after attempting each question.

## Types

**1. What is copied when assigning one int variable to another?**

<details>
<summary>Answer</summary>

An independent copy of the integer value.

</details>

**2. What is copied when assigning one Employee class variable to another?**

<details>
<summary>Answer</summary>

The object reference. Both variables can point to the same object.

</details>

**3. Given object a = "123"; object b = 123;, what do a.GetType() and b.GetType() return?**

<details>
<summary>Answer</summary>

System.String and System.Int32. The second represents a boxed integer.

</details>

**4. Given object a = "Hello"; var b = a;, can b.Length compile?**

<details>
<summary>Answer</summary>

No. b is statically inferred as object; object does not expose Length.

</details>

## Reference copying

**5. Given a.Id = 10, var b = a; b.Id = 20;, what is a.Id?**

<details>
<summary>Answer</summary>

20. Both variables refer to the same mutable object.

</details>

**6. Given a.Id = 10, var b = a; b = new Employee { Id = 20 };, what do a.Id and b.Id return?**

<details>
<summary>Answer</summary>

10 and 20. Reassigning b does not affect the reference in a.

</details>

**7. Given a.Id = 10, Employee? b = a; b.Id = 50; b = null;, what does a.Id return?**

<details>
<summary>Answer</summary>

50. The object was mutated first. Clearing b does not clear a.

</details>

## Memory

**8. Does int always live on the stack?**

<details>
<summary>Answer</summary>

No. A value type can be inline in a heap object's field or in an array, and local values may be in registers or stack storage.

</details>

**9. Where is an int Id field of a typical Employee class instance stored?**

<details>
<summary>Answer</summary>

Directly inside the managed object, generally on the heap.

</details>

**10. Where are the int values of int[] arr stored?**

<details>
<summary>Answer</summary>

Inside the array object, generally on the managed heap.

</details>

**11. A method creates an Employee and returns it to a caller. Does the object disappear when the method's frame ends?**

<details>
<summary>Answer</summary>

No. The caller can continue referencing it.

</details>

**12. Does assigning null to the last reference immediately trigger GC?**

<details>
<summary>Answer</summary>

No. Once unreachable, the object is eligible for collection; reclamation occurs during a later collection.

</details>

**13. What happens if a method creates an object, never returns its reference and terminates?**

<details>
<summary>Answer</summary>

Assuming no reference escapes and the object was allocated, it becomes eligible for GC when no longer reachable.

</details>

## Boxing

**14. int a = 10; object b = a; a = 20; What are a and b?**

<details>
<summary>Answer</summary>

20 and boxed 10. Boxing copies the value.

</details>

**15. Does object o = "Hello"; perform boxing?**

<details>
<summary>Answer</summary>

No. It is a reference conversion.

</details>

**16. object a = 10; long b = (long)a; Will it print 10?**

<details>
<summary>Answer</summary>

No. It throws InvalidCastException. The box contains an Int32.

</details>

**17. How do you safely convert a known boxed Int32 into long?**

<details>
<summary>Answer</summary>

Unbox to int first, then widen to long: (long)(int)a.

</details>

**18. Why can `List<int>` be preferable to ArrayList when storing integers?**

<details>
<summary>Answer</summary>

`List<int>` can store integer values directly without boxing each integer as object.

</details>

## Parameters

**19. A method receives Employee by value, sets Id = 200 and then assigns a new Employee with Id = 300. Caller originally holds Id = 100. What is its final Id?**

<details>
<summary>Answer</summary>

200. The original object was updated; reassigning the parameter did not replace the caller's reference.

</details>

**20. How can a method replace the caller's Employee reference?**

<details>
<summary>Answer</summary>

Receive ref Employee and call with ref emp. The parameter aliases the caller's reference variable.

</details>
