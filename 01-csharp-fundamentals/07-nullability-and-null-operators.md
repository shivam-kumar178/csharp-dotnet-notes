# 07. Nullable types and null-handling operators

[Back to module index](README.md)

## Nullable value types vs nullable reference types

~~~csharp
int? age = null;
Nullable<int> otherAge = null; // equivalent

DateTime? resignationDate = null;
string? name = null;           // nullability annotation
~~~

`Nullable<T>` is a generic struct for non-nullable value types. Reference types already support null. With nullable reference types enabled, string? annotates a reference as potentially null for compiler analysis; it does not turn string into `Nullable<string>` or change its underlying CLR type.

~~~csharp
int? age = null;

Console.WriteLine(age.HasValue);            // False
Console.WriteLine(age.GetValueOrDefault()); // 0
Console.WriteLine(age.GetValueOrDefault(18)); // 18
// Console.WriteLine(age.Value); // InvalidOperationException
~~~

## Lifted arithmetic operators

~~~csharp
int? a = 10;
int? b = null;

int? sum = a + b;   // null
int value = (a + b) ?? 5; // 5
~~~

For nullable arithmetic operands in this example, the result is null when either is null. Explicitly reading .Value from a null nullable value throws InvalidOperationException.

## Nullable vs optional vs required

- Nullable: whether null is a meaningful or permitted value.
- Optional: whether the caller can omit a field or argument.
- Required: whether initialization or presence must be enforced.

~~~csharp
public class CreateEmployeeRequest
{
    public required string Name { get; set; }
    public int? Age { get; set; }
    public string? Department { get; set; }
}
~~~

With standard modern System.Text.Json behaviour, a required member must be present during deserialization. An ordinary nullable member may generally be omitted. The required keyword requires initialization/presence; it does not alone reject an explicitly supplied null.

~~~csharp
public required int? Age { get; set; }
~~~

For this property, a JSON object with "age": null can satisfy presence, but a JSON object omitting age fails required-property handling (assuming the expected JSON naming configuration). Validation can independently reject null.

| Declaration (auto-property) | C# required initialization? | Type permits null? |
| --- | --- | --- |
| int Age | No | No |
| int? Age | No | Yes |
| required int Age | Yes | No |
| required int? Age | Yes | Yes |

Serialization settings, validation rules and API contracts may impose additional requirements. JSON Schema's required keyword checks presence; null is a separate type decision. Protobuf optional tracks explicit field presence in the applicable contract and is separate from C# nullability.

## Null-handling operators

| Operator | Meaning | Result when x is null |
| --- | --- | --- |
| `x ?? fallback` | Null coalescing | Returns fallback |
| `x ??= fallback` | Null-coalescing assignment | Assigns fallback |
| `x?.Length` | Null-conditional member access | Returns null |
| `x!` | Null-forgiving | Same null value; suppresses nullable warnings |

~~~csharp
int? number = 0;
number ??= 100;              // remains 0

string? name = null;
string result = name ?? "Unknown";
                             // name remains null
name ??= "Shivam";           // name is updated

string? text = null;
var length = text?.Length;   // inferred int?
int safeLength = text?.Length ?? 0;
~~~

Null-coalescing operators do not replace zero, false or empty strings. The fallback is evaluated only when needed. Null-conditional access skips member access when the receiver is null.

~~~csharp
string city = employee?.Address?.City ?? "Unknown";
~~~

The null-forgiving operator performs no runtime validation:

~~~csharp
string? name = null;
string result = name!;        // compiles with nullable analysis
Console.WriteLine(result);    // empty line (null)
// Console.WriteLine(result.Length); // NullReferenceException
~~~

## Interview checks

1. Is ? always `Nullable<T>`? No, only for nullable value types in this context.
2. Does ? make a method argument optional? No; a default value is needed.
3. What is the inferred type of var len = name?.Length? int?.
4. Does ! stop a NullReferenceException? No, it suppresses warnings.
5. Can a required nullable property accept JSON null? Yes, provided presence rules are satisfied and validation permits it.

Next: [Methods and parameters](08-methods-and-parameters.md).
