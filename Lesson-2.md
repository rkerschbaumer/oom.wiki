# Fundamentals I

## Classes

A class is a construct that enables you to create your own custom types by grouping together variables and methods *[1]*. A class is like a blueprint. It defines the data and behavior of a type. This extends the concept of structs in C, which only allow you to group together variables (but not functions).

```C#
class Book
{
    ...
}
```

You can create **instances** (also called **objects**) of a class by using the `new` keyword.

The `new` operator allocates memory *[2]* and returns a **reference** *[3]* to the new object. It also initializes the new object using a special kind of methods called constructors. Constructors will be explained in the next section.

```C#
Book a = new Book("Real-Time Rendering", "978-1568814247", 78.95, Currency.EUR);
Book b = new Book("The Hitchhiker's Guide to the Galaxy", "978-0345391803", 6.60, Currency.EUR);
Book c = b; // both 'c' and 'b' reference the same Book object in memory; 'c' is NOT a copy of 'b'
```


A class contains different kinds of members:
* fields
* properties
* methods
* constructors
 
*[1] In object-oriented jargon, functions are called methods.*

*[2] In the C programming language you would use `Book * a = malloc(sizeof(Book))` to achieve the same thing.*

*[3] A reference is similar to a pointer in C, as you can assign a reference to multiple variables all referencing the same object. BUT, a reference is NOT a memory address - you cannot manipulate it, and you cannot perform pointer arithmetic.*

### Visibility

Each member is marked with a visibility (`public` or `private`), which determines if the member can be used from code outside the class (public) or only from code inside the class (private).

There are also additional types of visibility, like `protected` or `internal`, which are useful in more advanced scenarios, like class inheritance, or when creating libraries.

Visibility is only relevant for code outside of a class.
For all code inside a class, visibility is of no concern.
All fields, properties and methods are always fully accessible.

### Fields

Fields are used to store data. This is exactly the same concept as in C-structs.
All fields should be private!
As public fields can be written and read by anyone, they violate the **encapsulation principle**.
This means that an object should guarantee, that its internal state is always consistent.
This can only be achieved if all fields are private, and all object manipulation is performed via methods or properties, which ensure that only valid data enters or leaves the object.

```C#
public class Book
{
    private decimal m_price;
}
```

### Properties

Properties appear like public fields, but have special methods to set and/or get the property's value.

```C#
public class Book
{
    private decimal m_price;

    public decimal Price
    {
        get // this code is executed when the value of a property is read
        {
            return m_price;
        }
        set // this code is executed when a value is assigned to the property
        {
            // the keyword 'value' represents the value that is assigned
            if (value < 0) throw new Exception("Price must not be negative.");
            m_price = value;
        }
    }
}
```

It is possible to omit the **set** block to create read-only properties.

```C#
// read-only
public decimal Price
{
    get { return m_price; }
}
```

If the return value of a read-only property can be written as a single expression, you can also use the more compact arrow-notation: 

```C#
// read-only
public decimal Price => m_price;
```

Omitting the **get** block creates a write-only property.

```C#
// write-only
public decimal Price { set { /* your code */ } }
```

When no additional logic is required you can use auto-implemented properties, where the compiler automatically creates a backing field for the property. While this basically acts like a public field, it is still a property, and you can replace the get/set with a real implementation later, without changing the public signature of the class.

```C#
// auto-implemented property
public decimal Price { get; set; }
```

If a property should appear read-only from outside the class, but should be writable from inside the class, you can use the following pattern:

```C#
public decimal Price { get; private set; }
```

### Methods

In object-oriented languages **functions** are called **methods**.

The syntax is identical to C functions: `<return-type> <name>(<argument-list>) { /* implementation */ }`

Methods are always part of a class declaration and are invoked on objects of that class.

```C#
public class Rectangle
{
    private double width, height;

    public double ComputeArea()
    {
        return Width * Height;
    }

    public double ComputeCircumference()
    {
        return 2 * (Width + Height);
    }
}
```

There are no global methods outside of class declarations.

#### Constructors

Constructors are special methods used to initialize objects of a class and are automatically called when an object is created with the `new` keyword.
A constructor is always named the same as its containing class and in contrast to normal methods no return type is specified.

```C#
public class Rectangle
{
    private double width, height;

    // Constructor.
    public Rectangle(double newWidth, double newHeight)
    {
        if (newWidth < 0) throw new ArgumentOutOfRangeException("Width must not be negative.");
        if (newHeight < 0) throw new ArgumentOutOfRangeException("Height must not be negative.");

        width = newWidth;
        height = newHeight;
    }

    /* ... */
}
```

```C#
Rectangle a = new Rectangle(12.5, 6.3);
Rectangle b = new Rectangle(-1.0, 2.0); // throws an exception, no object is created
```

#### Method Overloading

It is possible to specify multiple methods with the same name, but different arguments.

```C#
public class OverloadExample
{
    public void Test(int x) { /* ... */ }
    public void Test(string s) { /* ... */ }
    public void Test(int x, int y) { /* ... */ }
}
```


## Static, Const and Readonly

You can use the `static` keyword to declare class variables, class properties and class methods.
These only exists once for the class, and not for each object of that class.
Therefore you also access them via the class name, and not an object of that class.

Great examples for this are the `Console` and `Math` classes.
All fields, properties and methods defined in these classes are static.

For example

```C#
Console.WriteLine("Hello World!");
```

or

```C#
var radius = 2.5;
var area = 2 * radius * Math.PI;
```

You can even mark a class as `static`.

A static class
* can only contain static members
* can not be instantiated (no objects of this class can be created)

You use the `const` keyword to declare a constant field or a constant local. Constant fields and locals aren't variables and may not be modified ([C# Reference](https://msdn.microsoft.com/library/e6w8fe1b.aspx)).

Examples from the standard libraries

```C#
public static class Math
{
    public const double PI = 3.1415926535897931;

    public static double Sin(double a)
    {
        /* ... */
    }

    /* ... */
}
```

```C#
public static class Console
{
    public static void WriteLine(string value)
    {
        /* ... */
    }
}
```

The `readonly` keyword can be used on fields. Assignments to such fields can only occur as part of the declaration or in a constructor in the same class ([C# Reference](https://msdn.microsoft.com/library/acdd6hb7.aspx)).

## Methods as Values

Methods can be treated as values. This means it is possible to assign a method to a variable, or to pass a method as an argument to a method. The type of such variables is one of the generic `Func` or `Action` types. For methods that do not return a value (`void`) you use `Action`, for non-void methods you use `Func`.

For example
* a method that takes a `string` and a `bool` and returns an `int` has type `Func<string, bool, int>`. Please observe, that the return type is always the last type parameter.
* a method that takes a string and returns nothing (`void`) is of type `Action<string>`

```C#
// assign the Math.Sin method to variable f
Func<double, double> f = Math.Sin;
// compute the sine of Pi
var x = f(Math.PI);

// assign the Console.WriteLine method to variable log
Action<string> log = Console.WriteLine;
// use log to print to the console
log("Hello World!");
```

## Unnamed Methods

Unnamed methods are also called **anonymous functions** or **lambda expressions**, and are a very succinct way of writing methods in-place for a variable assignment or as an argument to a method call
([C# Reference](https://msdn.microsoft.com/library/bb397687.aspx)).

The syntax is `(<argument list>) => { <method body> }`, e.g.

```C#
Func<int, int> sqr;
sqr = (int x) => { return x * x; }
Console.WriteLine("The square of 5 is {0}.", sqr(5));
```

Instead of `(int x) => { return x * x; }`, we can also write

```C#
(x) => { return x * x; }
```

because the compiler can automatically infer that `x` is of type `int`.

If there is only a single argument, we can also remove the parentheses

```C#
x => { return x * x; }
```

and, if the method body can be written as a single expression, we can remove the curly braces and the return statement altogether, and simply write

```C#
x => x * x
```

### Motivation and Example Usage
Imagine that you would like to implement a method, that will copy an array of doubles and apply a user-specified computation to each element.

For example, imagine you have an array of angles and would like to compute an array of the corresponding sines and another array with the corresponding cosines.

A simple implementation of such a method could look like this:

```C#
public static double[] Map(double[] data, Func<double, double> computation)
{
    var result = new double[data.Length];
    for (var i = 0; i < data.Length; i++)
    {
        result[i] = computation(data[i]);
    }
    return result;
}
```

Now you can

```C#
var angles = new double[] { 0.0, 22.5, 45.0, 90.0, 180.0, 360.0 };
var sines = Map(angles, Math.Sin);
var cosines = Map(angles, Math.Cos);
```

Let's say you now discover that the angles are specified in degrees and not in radians. Since `Math.Sin` and `Math.Cos` expect their input in radians, we will first have to convert the angles from degrees to radians.

Instead of implementing a complete method just to pass it to the `Map` call, we can use lambda notation.

```C#
var radians = Map(angles, degrees => degrees * Math.PI / 180);
```
Finally, we can generalize our method to not only work on double arrays, but arrays of any type, using a generic function with type parameters.

```C#
public static R[] Map<T, R>(T[] data, Func<T, R> computation)
{
    var result = new R[data.Length];
    for (var i = 0; i < data.Length; i++)
    {
        result[i] = computation(data[i]);
    }
    return result;
}
```

As you can see, our generalized version can now even map an array of one type (`T[] data`) to an array of another type (`R[]`), since the computation method takes a value of type `T` and returns a value of type `R`.

Now we can do the following

```C#
var strings = new [] { "Hello", " ", "World", "!" };
var lengths = Map(strings, s => s.Length);
```

or

```C#
var integers = new [] { 1, 2, 3, 4, 5, 6, 7, 8, 9 };
var cubes = Map(strings, x => x * x * x);
```
.

## Using Namespaces

Like classes encapsulate logically related data and methods, namespaces can be used to group together multiple logically related classes. This is a useful and necessary feature for large or very large projects. Namespaces can even contain other namespaces and create a hierarchy.

For example

```C#
namespace Shop
{
    namespace Items
    {
        public class Book { /* ... */ }
        public class GiftCard { /* ... */ }
    }

    namespace Billing
    {
        public class Order { /* ... */ }
        public class Receipt { /* ... */ }
    }
}

namespace HumanResources
{
    class Employee { /* ... */ }
}
```

In the above example, the **fully qualified type name** of each class is
* `Shop.Items.Book`
* `Shop.Items.GiftCard`
* `Shop.Billing.Order`
* `Shop.Billing.Receipt`
* `HumanResources.Employee`

All code in a namespace can use all the types in the same namespace without qualification, e.g. code in `Book` can simply say `GiftCard`.
 
Code that needs to use types from a different namespace needs to use qualified names, e.g. if code in the `Order` class needs to use the `Book` class, it has to say `Items.Book`. If code in the `Employee` class needs to use the `GiftCard` class, it has to say `Shop.Items.GiftCard`.

In order to avoid using qualified names, you can use the `using` statement.

```C#
using Shop.Items;
using Shop.Billing;

namespace WebShop
{
    class Program
    {
        static void Main(string[] args)
        {
            Book a;  // instead of Shop.Items.Book
            Order b; // instead of Shop.Billing.Order
            
            // but
            HumanResources.Employee c;
        }
    }
}
```

The `using` statement even works for static classes.
For example, `Math` is a static class declared in namespace `System`.
If you have code that heavily uses math functions, you could do the following:

```C#
using System;
using static System.Math;

namespace MyProject
{
    class Program
    {
        static void Main(string[] args)
        {
            var x = Sin(0.5); // instead of Math.Sin(0.5)
        }
    }
}
```

## Structs

Like classes, structs can have fields, properties and methods.
Unlike classes, structs are **value types**.
This means, that when you create a new instance of a struct, you do not get a reference, but the value itself, which is the same behavior as with primitive types (e.g. `int`).

```C#
public struct Vector3d
{
    public double X;
    public double Y;
    public double Z;
}
```

When used to encapsulate a set of values, then fields are often made public, like in the example above.
This is in contrast to classes, where fields should always be kept private.

# Toolkit

In this section we will explore some useful classes, which are available out-of-the-box, like `Console`, or `Math`.

For example, what can we do if we would like to download some data from the web?

## System.Net.WebClient

Let's download the text of the wiki page you are reading right now.

And print it to the console.

```C#
var webclient = new System.Net.WebClient();
var url = "https://github.com/bicoom/oom/wiki/Lesson-2.md";
var text = webclient.DownloadString(url);
Console.WriteLine(text);
```
Done.

# Tasks

## T2.1
  Create a new project named "Task2" in `<your-oom-repository>/tasks/Task2`.

  See [Walkthrough - Hello World](https://github.com/bicoom/oom/wiki/Walkthrough-Hello-World) (but use "Task2" instead of "Task1" as project name).

## T2.2
  * Invent and implement your own class similar to the [Book](https://github.com/bicoom/oom/blob/master/lessons/lesson2/lesson2/Book.cs) class we created in lesson 2. There are no restrictions - think about your hobbies, your environment, your job ...
  * Your class must contain at least (can be more)
    * 1 constructor
    * 2 public properties (like Title or ISBN)
    * 1 public method (like UpdatePrice)
    * 1 private field (like m_price)

## T2.3
  * Add code to your main function, which
    * creates instances (objects) of your class (with the `new` operator)
    * prints properties of these objects to the console (using Console.WriteLine)
    * calls methods on these objects and prints the effects to the console (e.g. if you call UpdatePrice on a book, you would print the price of the book again to see if it really changed)

## T2.4
  * Commit and push all your changes to your git repository.

## Checklist for Lesson 3
  1. be prepared to log in to your github account ...
  2. and present your project in the `tasks/Task2` folder