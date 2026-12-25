# 10. Strings and StringBuilder

[Back to module index](README.md)

## String immutability

~~~csharp
string s = "shivam";
s.ToUpper();
Console.WriteLine(s); // shivam

s = s.ToUpper();
Console.WriteLine(s); // SHIVAM
~~~

System.String is an immutable reference type. Transforming its text returns a string; the existing object is not modified. Reassigning the variable is allowed. A string can contain UTF-16 code units, so Length counts those units rather than necessarily visible characters.

~~~csharp
string name = "Hello";
// name[0] = 'h'; // Compilation error
name += " World"; // new combined string
~~~

## DSA string syntax

For `string s = "hello";`:

| Expression | Result |
| --- | --- |
| s.Length | 5 |
| s[0] | 'h' |
| s[^1] | 'o' |
| s.Substring(1, 3) | "ell" |
| s[1..4] | "ell" (end exclusive) |
| s.IndexOf('e') | 1 |
| s.Contains("ell") | true |
| s.ToCharArray() | new char array |
| s[0].ToString() | "h" |

Additional common methods: Split, Join (static string.Join), Trim, Replace, StartsWith and EndsWith. Pay attention to case and culture when comparing strings.

## Modify characters using an array

~~~csharp
string s = "hello";

char[] chars = s.ToCharArray();
chars[0] = 'H';

Console.WriteLine(s);              // hello
Console.WriteLine(new string(chars)); // Hello
~~~

ToCharArray creates a character array with copied code units. new string(chars) creates a string from all the array elements.

### Reversing a string

~~~csharp
string s = "hello";
char[] chars = s.ToCharArray();

Array.Reverse(chars);
string reversed = new string(chars); // olleh
~~~

This is appropriate for simple character-based DSA input. Reversing UTF-16 code units is not in general sufficient for all Unicode text (surrogate pairs and grapheme clusters need special handling).

## StringBuilder

Repeated string concatenation in a loop can cause many intermediate allocations and copies.

~~~csharp
string result = "";
for (int i = 0; i < 1000; i++)
{
    result += i;
}
~~~

StringBuilder (System.Text.StringBuilder) maintains mutable storage and expands when necessary.

~~~csharp
using System.Text;

var sb = new StringBuilder();
for (int i = 0; i < 1000; i++)
    sb.Append(i);

string result = sb.ToString();
~~~

~~~csharp
var sb = new StringBuilder("Hello");
sb.Append(" World");
sb.Insert(0, "Hi ");
sb.Remove(0, 3);
sb.Replace("World", "C#");

Console.WriteLine(sb.ToString()); // Hello C#
~~~

| Feature | string | StringBuilder |
| --- | --- | --- |
| Mutable? | No | Yes |
| Individual char update | Cannot assign s[i] | Can assign sb[i] |
| Repeated appends | Can be inefficient | Generally efficient |
| Final conversion | Already a string | ToString() |

For a few concatenations, ordinary string operations are often fine. StringBuilder is particularly valuable for many edits/appends.

## Interview checks

1. Does ToUpper modify the original string? No.
2. What does new string(chars) produce? A string built from all character-array elements.
3. Does StringBuilder.Append modify the existing builder? Yes.
4. Does ToCharArray make the original string mutable? No.
5. Why use StringBuilder for repeated concatenation? Fewer intermediate strings and copying.

Next: [Active-recall interview questions](11-revision-questions.md).
