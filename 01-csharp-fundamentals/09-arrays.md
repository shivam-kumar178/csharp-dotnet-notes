# 09. Arrays, rectangular arrays and jagged arrays

[Back to module index](README.md)

## Syntax for DSA

An array is a fixed-length reference type. Its elements are accessed using zero-based indices.

~~~csharp
int[] a = new int[5];             // 5 zeros
int[] b = { 10, 20, 30 };
int[] c = new int[] { 10, 20 };
var d = new[] { 10, 20 };
int[] e = [10, 20, 30];          // C# 12 collection expression

b[0] = 100;
Console.WriteLine(b.Length);     // 3
~~~

Valid indices go from 0 to Length - 1. Therefore arr[arr.Length] throws IndexOutOfRangeException.

| Array declaration | Default element |
| --- | --- |
| new int[5] | 0 |
| new bool[5] | false |
| new string[5] | null |
| new int?[5] | null |
| new Employee[5] (Employee class) | null |

## Common operations

~~~csharp
int[] arr = { 30, 10, 20 };
Array.Sort(arr);           // [10, 20, 30]
Array.Reverse(arr);        // [30, 20, 10]
int index = Array.IndexOf(arr, 20); // 1; -1 if absent

for (int i = arr.Length - 1; i >= 0; i--)
    Console.WriteLine(arr[i]);
~~~

Array is the .NET class System.Array, and these methods are static.

## Reference copying and resizing

~~~csharp
int[] arr = { 10, 20, 30 };
int[] alias = arr;

arr[0] = 100;              // alias[0] is also 100
arr = new int[5];          // new blank array; no copying
~~~

The assignment alias = arr copies the reference, not all elements. Both initially point to the same object. Reassigning arr changes only arr.

~~~csharp
int[] arr = { 10, 20, 30 };
int[] original = arr;

Array.Resize(ref arr, 5); // arr: [10,20,30,0,0]
                         // original: [10,20,30]
Array.Resize(ref arr, 2); // arr: [10,20]
~~~

When the length changes, Resize creates a new array, copies as many applicable existing elements as fit, and replaces the caller's array reference. The old array is not deleted or modified by the resize. It becomes eligible for GC if no references to it remain.

Resizing repeatedly can be inefficient. We will study `List<T>` in the collections module.

## Rectangular array

~~~csharp
int[,] matrix =
{
    { 1, 2, 3 },
    { 4, 5, 6 }
};

Console.WriteLine(matrix[1, 2]);      // 6
Console.WriteLine(matrix.Length);    // 6
Console.WriteLine(matrix.GetLength(0)); // 2 rows
Console.WriteLine(matrix.GetLength(1)); // 3 columns
Console.WriteLine(matrix.Rank);      // 2 dimensions
~~~

Creating new int[3, 4] creates all twelve integer elements, initialized to zero.

## Jagged array — an array of arrays

~~~csharp
int[][] matrix =
{
    new[] { 1, 2, 3 },
    new[] { 4, 5 },
    new[] { 6 }
};

Console.WriteLine(matrix[1][0]);   // 4
Console.WriteLine(matrix.Length);  // 3 rows
Console.WriteLine(matrix[1].Length); // 2
~~~

Rows can have different lengths. This syntax is common in matrix/grid problems.

~~~csharp
int[][] arr = new int[3][];
// arr[0] is null, so arr[0][0] throws NullReferenceException.

for (int i = 0; i < arr.Length; i++)
    arr[i] = new int[4];

Console.WriteLine(arr[0][0]); // 0
~~~

The outer array contains int[] references. Its default elements are null because int[] is a reference type, even though int is a value type.

### Traverse every jagged row safely when rows are initialized

~~~csharp
for (int row = 0; row < matrix.Length; row++)
{
    for (int col = 0; col < matrix[row].Length; col++)
    {
        Console.WriteLine(matrix[row][col]);
    }
}
~~~

## Interview checks

1. Why is arr[5] invalid for an array of five elements? Last valid index is 4.
2. Can an array change size in place? No.
3. Does another variable assigned the same array copy its elements? No, it copies the reference.
4. Why does new int[3][] contain nulls? Inner arrays are reference types and are not constructed yet.
5. Which expression selects a rectangular element? matrix[row, col]. A jagged element uses matrix[row][col].

Next: [Strings and StringBuilder](10-strings-and-stringbuilder.md).
