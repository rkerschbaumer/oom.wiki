# Fundamentals II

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

### Unnamed Methods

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

### Examples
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

## Inheritance

A class can be derived (can inherit) from another class, which means it will automatically have all the same fields, properties, and methods, but can also add it's own additional members.

If a class `Customer `is derived from class `Person`, then `Person` is called **base class** or **parent class**, and `Customer` is called **sub-class**, **child class**, or **derived class**.

Class `Customer` is said to **specialize** class `Person`, and class `Person` is said to **generalize** class `Customer`.

A class can have any number of sub-classes, and a sub-class can again be a base class for other (sub-sub-)classes. This means, it is possible to create class hierarchies.

Example:

```C#
// A person.
class Person
{
    public string Name { get; }
    public DateTime DateOfBirth { get; }
    public bool HasBirthday
    {
        get
        {
            return DateTime.Now.Month == DateOfBirth.Month
                && DateTime.Now.Day == DateOfBirth.Day;
        }
    }

    // Constructor.
    public Person(string name, DateTime dateOfBirth)
    {
         Name = name;
         DateOfBirth = dateOfBirth;
    }
}

// Customer is derived from Person.
// It has a Name, a DateOfBirth and a HasBirthday property.
// Additionally to the inherited properties, it also has a CustomerId.
class Customer : Person
{
    public int CustomerId { get; }

    // Customer constructor calls inherited Person constructor via ': base(...)' ...
    public Customer(string name, DateTime dateOfBirth, int customerId)
        : base(name, dateOfBirth)
    {
        // ... and initializes remaining members not inherited from base class
        CustomerId = customerId;
    }
}
```

Private members of the base class are inherited, but are invisible to the child class.
They are initialized by calling a constructor from the base class via `: base(...)`.
This pattern guarantees, that encapsulation is also maintained across inheritance hierarchies.

### Abstract Classes

### Abstract Methods, Virtual Methods, and Method Overriding

## Interfaces

## Polymorphism

# Tasks
Extend your project (`<your-oom-repository>/tasks/Task2`) you started last time.

## T3.1
  * Invent and implement an **interface** similar to the [IItem](https://github.com/bicoom/oom/blob/master/lessons/lesson3/lesson3/IItem.cs) interface we created in lesson 3.

## T3.2
  * Change your existing class (from last week) so that it implements your newly defined interface.

## T3.3
  * Add at least one more class (similar to the [GiftCard](https://github.com/bicoom/oom/blob/master/lessons/lesson3/lesson3/GiftCard.cs) class) that also implements the interface.

## T3.4
  * In the main function, create an array (of your interface type) containing a mix of instances of all your classes which implement this interface.
  * Add some test code similar to the lesson3 example (e.g. a loop over the array which prints properties or returns values of method calls).

## T3.5
  * Commit and push all your changes to your git repository.

## Checklist for Lesson 4
  1. be prepared to log in to your github account ...
  2. ... and present your project