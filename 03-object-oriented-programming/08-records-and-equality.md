# 08. Records, equality and hashing

[Module index](README.md)

## Record types

~~~csharp
record Employee(string Name, int Age);

var e1 = new Employee("Shivam", 25);
var e2 = new Employee("Shivam", 25);
Console.WriteLine(e1 == e2); // True
Console.WriteLine(ReferenceEquals(e1, e2)); // False
~~~

record (record class) is a reference type with synthesized value equality. record struct is a value type with synthesized value equality. A normal struct has default field-based Equals, but does not automatically support == unless an operator is available. Value-based equality does not imply value-type storage.

Records can be mutable if mutable members are declared; positional record class properties are normally init-only. Record equality is based on the values of its data members and appropriate record type compatibility, not a recursive deep comparison of all referenced objects.

## with and shallow copying

~~~csharp
record Employee(string Name, List<int> Scores);
var e1 = new Employee("Shivam", new List<int> { 10 });
var e2 = e1 with { Name = "Rahul" };
e2.Scores.Add(20);
Console.WriteLine(e1.Scores.Count); // 2
Console.WriteLine(e2.Scores.Count); // 2
~~~

For this record class, with creates a new record object, but copies the list reference. It is shallow, not a deep clone. To get a separate list explicitly copy it, e.g. Scores = new List<int>(e1.Scores).

## ==, Equals and ReferenceEquals

For two separately created non-null objects containing matching data:

| Type | == | Equals | ReferenceEquals |
| --- | --- | --- | --- |
| Ordinary class, no custom equality | False | False | False |
| string | True | True | False |
| record class with equal components | True | True | False |

== is an operator (ordinary overload resolution is compile-time). Equals(object) is virtual and can be overridden. ReferenceEquals tests object identity, not contents; boxing value-type operands can create distinct objects.

~~~csharp
string a = new string('A', 3);
string b = new string('A', 3);

Console.WriteLine(a == b); // True
Console.WriteLine(a.Equals(b)); // True
Console.WriteLine(ReferenceEquals(a, b)); // False

object obj1 = a;
object obj2 = b;
Console.WriteLine(obj1 == obj2); // False
Console.WriteLine(obj1.Equals(obj2)); // True
~~~

The declared types object select reference equality for ==, whereas the runtime type string supplies the overridden Equals implementation.

## GetHashCode

Hash-based collections such as Dictionary and HashSet use a hash code to narrow candidate elements and equality to resolve matches. A hash code is not a unique ID.

- Equal objects under a comparer must have equal hash codes under that comparer.
- Equal hash codes do not imply equal objects (hash collision).
- Override GetHashCode consistently when overriding Equals; if defining ==, also define != and keep equality semantics consistent.
- Avoid changing equality-relevant state of an object while it is used as a hash collection key.
- Do not persist hash codes or assume stability across runtime processes.

~~~csharp
var names = new HashSet<string>();
names.Add("Shivam");
names.Add("Rahul");
names.Add("Shivam");
Console.WriteLine(names.Count); // 2
~~~

The detailed collection implementation and complexity belong in the collections module.

Next: [Active recall questions](09-revision-questions.md).
