# Introduction

  In the previous semester you learned the C programming language - a procedural programming language.
  In this semester, we will have a look at object-oriented programming (OOP) and design (OOD).
  
  OOP does not replace anything you learned in C-Programming, but provides additional concepts and tools.
  Everything you learned in C-programming is still useful.
  
  Even better, since C# and C (and Java and C++) share the same fundamental syntax, you can immediately start coding in C# and we will gradually add all the new concepts.

  As this is a hands-on course, you will immediately dive into C# programming, and as an added bonus, you will also become familiar with modern cooperative software development practices, like distributed source control, issue tracking, wiki-based project documentation and continuous integration. 

## Grading

  You can score 7 x 24 points for the first 7 lessons by completing tasks (168 points total).

  Lesson 8 will be a final evaluation of all your work, where you can score an additional 168 points.

  Therefore you can score a total maximum of 336 points for OOD/OOP, which is exactly 50% of the complete OOM course.
  The other 50% can be scored in the OOA lessons.

## Help and Feedback

  Use [the issue tracker](https://github.com/bicoom/oom/issues) for questions, suggestions, improvements, reporting of errors, or other feedback.

  Help out your colleagues by answering and commenting issues!

  Relevant content will be merged back into the [wiki](https://github.com/bicoom/oom/wiki)
  and will be rewarded with **bonus points** for your score.

# C# for C Programmers - First Steps

## Some differences between C# and C
  * no pointers in C#
    * actually there are pointers, but you usually do not need them
  * no manual memory management in C#
    * instead of `malloc` and `free`, memory is automatically managed by a garbage collector
  * arrays are actual types
    * e.g. they know their length
  * there is a built-in `string` type
    * no more character arrays
  * there is a built-in `bool` type
    * with possible values `true` and `false`
  
## Variables and Primitive Types

Variable declarations work exactly the same as in C, e.g.

```c#
int a = 5;
string hello = "Hello World!";
double x = 123.456;
bool b = true;
```

## Console

```c#
// instead of printf, use Console.WriteLine
Console.WriteLine("Hello World!");
```

## Strings

```c#
// strings and other values can be concatenated using `+`.
Console.WriteLine("The value of x*a is " + (x * a) + ", and b is " + b + ".");

// ... or you can use place holders ...
Console.WriteLine("The value of x*a is {0}, and b is {1}.", x * a, b);

// ... or string interpolation
Console.WriteLine($"The value of x*a is {x * a}, and b is {b}.");
```

## Arrays

Array declarations have a slightly different syntax than in C.
Instead of `int a[]` you say `int[] a` in C#.

```c#
int[] xs = new int[] { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };
int firstElement = xs[0];
xs[9] = 100;
```

## Type Inference

Instead of manually specifying the types of variables, the compiler will automatically find out the correct type of a variable or an expression, where possible.

So instead of typing
```c#
int[] xs = new int[] { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };
```
you can also say
```c#
var xs = new [] { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };
```
In the second example, the type of `xs` is still `int[]`, we simply did not have to write down the obvious.
While this is a trivial example, we will later see that for more complex types, this leads to much cleaner and more succinct code.

## Data Structures and Generics

Generics allow to re-use the same implementation (e.g. of a data structure) for different data types, by using  placeholders (type parameters). Only when such a data structure is created, the concrete data type(s) that should be inserted are supplied.

Type parameters are listed in angular brackets.
For example, the standard data structure `List<T>` can be used as follows:

```c#
var list1 = new List<string> { "This", "is", "a", "list", "of", "strings", "!" };
var list2 = new List<int> { 10, 20, 30, 40, 50, 60, 70, 80, 90 };
list1.Add("Hello World.");
list2.Add(100);
```

## Operators

Most operators you know from C, also exist in C#:

  * `+ - * / %` (addition, subtraction, multiplication, division, modulo)
  * `++ --` (increment, decrement)
  * `<= < == != > >=` (less or equal, less, equal, not equal, greater, greater or equal)
  * `&& || !` (logical and, or, negation)
  * `& | ^ ~ << >>` (bitwise and, or, xor, complement, shift left, shift right)
  * `= += -= ...` (assignment)
  * `?:` (conditional operator)

[Full list of C# operators](https://msdn.microsoft.com/library/6a71f45d.aspx)

## Statements

### Selection

```c#
if (x > 100)
{
    Console.WriteLine ("x is greater than 100");
}
else
{
    Console.WriteLine ("x is NOT greater than 100");
}
```

```c#
switch (a)
{
    case 0:
        Console.WriteLine("a is 0");
        break;
    case 5:
        Console.WriteLine("a is 5");
        break;
    default:
        Console.WriteLine("a is something else");
        break;
}
```

[Specification](https://msdn.microsoft.com/library/676s4xab.aspx)

### Iteration

```c#
for (var i = 0; i < xs.Length; i++)
{
    Console.WriteLine(i);
}      
```

```c#
while (a < 100)
{
    Console.WriteLine($"a = {a}");
    a *= 2;
}
```

```c#
do
{
    Console.WriteLine($"a = {a}");
    a /= 2;
} while (a > 5);
```

```c#
foreach (var s in list1)
{
    Console.WriteLine(s);
}
```

[Specification](https://msdn.microsoft.com/library/32dbftby.aspx)

### Exception Handling

```c#
try
{
    Console.WriteLine("Hello");
    throw new Exception("Something happened!");
    Console.WriteLine("World");
}
catch (Exception e)
{
    Console.WriteLine("Error: " + e.Message);
}
```

Output:
```
Hello
Error: Something happened!
```

[Specification](https://msdn.microsoft.com/en-us/library/s7fekhdy.aspx)

# Tasks

## T1.1
  install C#

  * **on Windows only**

    Visual Studio 2015 Community (free), https://www.visualstudio.com

  * **on Windows, Linux or Mac OS X**

    Xamarin Studio (free), http://www.monodevelop.com/download

## T1.2
  install git
 
  * **on Windows, Linux or Mac OS X**

  http://git-scm.com/downloads

  When installing on **Windows** please see [Walkthrough - Windows Git Install](https://github.com/bicoom/oom/wiki/Walkthrough-Git-Install-Windows) for correct options.

  * **[optional] Windows Shell Extension**

  https://tortoisegit.org

## T1.3
  register a github account at https://github.com

  See [Walkthrough - Sign Up Github](https://github.com/bicoom/oom/wiki/Walkthrough-Sign-Up-Github)

## T1.4
  fork repository https://github.com/bicoom/oom

  See [Walkthrough - Fork Repository](https://github.com/bicoom/oom/wiki/Walkthrough-Fork-Repository)

## T1.5
  clone *oom* repository to local machine

  See [Walkthrough - Clone Repository](https://github.com/bicoom/oom/wiki/Walkthrough-Clone-Repository)

## T1.6
  create a *Hello World* project in `<your-oom-repository>/tasks/Task1`

  See [Walkthrough - Hello World](https://github.com/bicoom/oom/wiki/Walkthrough-Hello-World)
  
## Checklist for Lesson 2
  1. be prepared to log in to your github account ...
  2. and show the *Hello World* project in the `tasks/Task1` folder