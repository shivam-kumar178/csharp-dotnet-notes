# Object-oriented programming — roadmap module 4

[Back to repository](../README.md) · [Previous: Memory fundamentals](../02-memory-fundamentals/README.md)

## Topic index

| Topic | Revision focus |
| --- | --- |
| [OOP, encapsulation and abstraction](01-oop-and-encapsulation.md) | Paradigms, types and objects, four pillars |
| [Inheritance and access](02-inheritance-and-access-modifiers.md) | Access modifiers, IS-A vs HAS-A, composition |
| [Polymorphism](03-polymorphism.md) | Overloading, overriding, hiding, base |
| [Constructors](04-constructors.md) | Base and this chaining, static initialization |
| [Abstract classes and interfaces](05-abstract-classes-and-interfaces.md) | Contracts, default and explicit interface implementations |
| [Class modifiers and casting](06-class-modifiers-and-casting.md) | Sealed, static, partial, upcast/downcast, is/as |
| [Extensions and properties](07-extension-methods-and-properties.md) | Compiler resolution, fields, private set, init, required |
| [Records and equality](08-records-and-equality.md) | Shallow copy, operator vs virtual equality, hashing |
| [Revision questions](09-revision-questions.md) | 43 questions with expandable answers |

## High-priority revision

- Constructor bodies: base and this chains run before the calling constructor body; static once, instance per object.
- Normal inheritance is not method hiding; virtual dispatch depends on runtime type, while non-virtual calls depend on the compile-time selection.
- Abstract types can be variable types and have constructors; concrete derived classes implement abstract members, not every inherited member.
- Default and explicit interface methods may require an interface-typed receiver.
- Extension methods are static methods resolved by the compiler, not members injected into a type; instance methods take priority.
- Private setters allow mutation from normal methods in the declaring class; init and required solve different problems.
- Record value equality does not imply value-type storage or deep copying.
- For separate ordinary class instances, default Equals and == compare identity. For strings under object-typed references, == and virtual Equals can differ.

Study one topic at a time, then answer the active-recall questions. Examples are independent illustrative snippets; some intentionally show compilation errors.

**Next module:** SOLID principles.
