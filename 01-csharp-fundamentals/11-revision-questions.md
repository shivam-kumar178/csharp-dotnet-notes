# 11. Active-recall interview questions

[Back to module index](README.md)

Answer aloud or write the output first, then expand the answer. Revisit failed questions using the topic index.

## Data types

**1. Why are int and System.Int32 equivalent?**

<details>
<summary>Answer</summary>

int is a C# keyword alias for the System.Int32 struct. [Notes](01-data-types.md).

</details>

**2. Why does decimal use the suffix m, and when is it useful?**

<details>
<summary>Answer</summary>

d is reserved for double; m is the decimal literal suffix. Money is a mnemonic. Decimal arithmetic can represent many base-10 fractions exactly.

</details>

## Conversions

**3. Given long value = 2147483648L, what does unchecked((int)value) produce? What about checked?**

<details>
<summary>Answer</summary>

Unchecked returns -2147483648. Checked throws OverflowException at runtime. A checked constant expression known to overflow can fail compilation.

</details>

**4. Compare (int)3.9, Convert.ToInt32(3.9) and Convert.ToInt32(4.5).**

<details>
<summary>Answer</summary>

3, 4 and 4. Casting truncates; Convert rounds to nearest with midpoint-to-even.

</details>

## Parsing

**5. Which method is preferred when user input may be invalid? How is successful parsing different from business validation?**

<details>
<summary>Answer</summary>

TryParse. It indicates success or failure without routine format/overflow exceptions. Additional rules such as an ID being positive still need validation. [Notes](02-type-conversions-and-parsing.md).

</details>

## Types

**6. Given var a = "Hello"; dynamic b = "Hello"; object c = "Hello"; which can access Length directly?**

<details>
<summary>Answer</summary>

a and b can access Length (compile-time and runtime binding respectively). c.Length fails compilation because object has no Length member.

</details>

**7. If dynamic value = "Hello"; becomes 100, what happens when accessing value.Length?**

<details>
<summary>Answer</summary>

RuntimeBinderException. The compiler permits dynamic member binding, but Int32 has no Length property. [Notes](03-var-dynamic-and-object.md).

</details>

## Naming

**8. Why is MaxRetries PascalCase in a const declaration? Does the underscore in _id make it readonly?**

<details>
<summary>Answer</summary>

Naming conventions are for readability. const defines constant behaviour; _id is a private-field convention and has no readonly semantics.

</details>

## Constants

**9. Can const int B = A + 20 compile when A is const int A = 10? Can const DateTime C = DateTime.Now compile?**

<details>
<summary>Answer</summary>

B = 30 is a compile-time constant. C cannot compile: DateTime is not a supported constant type and Now is a runtime value.

</details>

## Readonly

**10. What happens when Skills.Add("C#") is called on a readonly `List<string>` field?**

<details>
<summary>Answer</summary>

It succeeds. The list object is mutable. Readonly restricts reassignment of the field's reference; readonly int instead restricts assignment of the integer value itself.

</details>

## Static

**11. Can an instance constructor change a static int Count? Can a static method directly read an instance Id?**

<details>
<summary>Answer</summary>

Yes to changing Count. No to direct instance-field access without an explicit object reference. [Notes](05-const-readonly-and-static.md).

</details>

## Operators

**12. `int x = 10; if (true || ++x > 10) Console.WriteLine(x);` What is printed?**

<details>
<summary>Answer</summary>

10. The right operand is skipped.

</details>

**13. `int a = 5; int b = a++ + ++a;` Predict a and b.**

<details>
<summary>Answer</summary>

a = 7, b = 12. The left operand returns 5 and increments a to 6. The right increments it to 7 and returns 7.

</details>

**14. What are `5 & 3` and `5 | 3`?**

<details>
<summary>Answer</summary>

AND produces 1 (0001); OR produces 7 (0111). With bool operands, single operators evaluate both sides.

</details>

## Control flow

**15. A loop iterates i = 0 to 4, continues when i == 2, breaks when i == 4, and otherwise prints. What is printed?**

<details>
<summary>Answer</summary>

0, 1, 3. [Notes](06-operators-and-control-flow.md).

</details>

## Nullable

**16. int? a = 10; int? b = null; var r = a + b; What is r?**

<details>
<summary>Answer</summary>

null. Nullable arithmetic is lifted.

</details>

**17. Is string? represented by `Nullable<string>`?**

<details>
<summary>Answer</summary>

No. string? is a nullable reference-type annotation. `Nullable<T>` is a struct for value types.

</details>

## Request contracts

**18. Can a required int? Age property receive null? Can it be omitted?**

<details>
<summary>Answer</summary>

Null is permitted by the type. With standard modern required-property deserialization, omission is rejected. Other validation can reject null.

</details>

## Null operators

**19. What does int? n = 0; n ??= 100; produce?**

<details>
<summary>Answer</summary>

n remains 0, because 0 is not null.

</details>

**20. For string? name = null;, what type and value does var len = name?.Length infer?**

<details>
<summary>Answer</summary>

int? and null.

</details>

**21. Does string result = name!; guarantee that result is not null?**

<details>
<summary>Answer</summary>

No; ! changes compiler nullability analysis only. A later dereference may throw NullReferenceException. [Notes](07-nullability-and-null-operators.md).

</details>

## Methods

**22. A method receives an int parameter by value and sets it to 100. Does the caller's 10 change?**

<details>
<summary>Answer</summary>

No. It is a local copy of the value.

</details>

**23. What is the difference between ref, out and in?**

<details>
<summary>Answer</summary>

ref requires initialized variable and allows read/write; out may start unassigned and must be assigned before normal return; in is readonly by reference. in is usually optional at the call site.

</details>

**24. Can params int[] numbers appear before a string parameter? Does int? number alone make a method argument optional?**

<details>
<summary>Answer</summary>

No to both. params must be last. A nullable parameter needs a default value such as int? number = null to be optional. [Notes](08-methods-and-parameters.md).

</details>

## Arrays

**25. What if a method receives an int[] by value and sets arr[0] = 100? What if it assigns arr = new int[5]?**

<details>
<summary>Answer</summary>

The first changes the shared array object. The second changes just the local reference unless passed by ref.

</details>

**26. Why does Array.Resize(ref arr, 5) use ref? Does resizing change the old array?**

<details>
<summary>Answer</summary>

It may allocate a new array, copy old elements and replace the caller's reference. The old object remains unchanged.

</details>

**27. Why does new int[3][] start with null elements, while new int[3,4] has zeros?**

<details>
<summary>Answer</summary>

The jagged outer array holds uninitialized references to inner arrays; rectangular array allocates all integer elements. [Notes](09-arrays.md).

</details>

## Strings

**28. string s = "hello"; s.ToUpper(); What does printing s produce?**

<details>
<summary>Answer</summary>

hello. String is immutable, and the return value was not assigned.

</details>

**29. char[] chars = s.ToCharArray(); chars[0] = 'H'; What do s and new string(chars) contain?**

<details>
<summary>Answer</summary>

hello and Hello, assuming s originally contained hello. ToCharArray copied the character values.

</details>

**30. Why use StringBuilder in a loop with repeated append operations?**

<details>
<summary>Answer</summary>

It can mutate its storage and reduce intermediate string allocations and copies. Use ToString() to obtain the result. [Notes](10-strings-and-stringbuilder.md).

</details>
