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

You can also say, that `Customer` **IS A ** `Person`. Any code that uses a `Person` object will also work with a `Customer` object (or any other sub-type). Since `Customer` inherits everything from it's base class `Person`, a `Customer` object can do (at least) everything a `Person` object can. Therefore, objects of a type T can always be substituted with objects of any sub-type of T.

```C#
Person x = new Person("Alice", new DateTime(1984, 2, 23));
Person y = new Customer("Bob", new DateTime(1993, 5, 17), 999123);
```

In the above example, variable `y` is assigned a `Customer` object, although `y` is of type `Person`.
This is no error, since a `Customer` object also **IS A** `Person` object.
You can say `y.Name`, `y.DateOfBirth` and `y.HasBirthday`, but not `y.CustomerId`.

Private members of the base class are inherited, but are invisible to the child class.
They are initialized by calling a constructor from the base class via `: base(...)`.
This pattern guarantees, that encapsulation is also maintained across inheritance hierarchies [1].

[1] *There also exists a special visibility called `protected`, which basically means `public` inside sub-classes, and `private` for everything else. NEVER USE `protected` since it clearly violates the encapsulation principle and is usually considered bad design.*

### Abstract Classes

If a base class is not intended to be instantiated, but only to hand down common functionality to sub-classes, then it should be marked as `abstract`. No objects can be created from an abstract class.


```C#
abstract class C { ... }

...

var c = new C(); // compile error
```

### Virtual Methods

Methods can be marked as `virtual`, which allows a sub-class to **override** the method.
Overriding an inherited method means to replace the method with a different implementation.

```C#
class A
{
    public virtual void Print()
    {
        Console.WriteLine("Hello World!");
    }
}

class B : A
{
    public override void Print()
    {
        Console.WriteLine("I am a B!");
    }
}

class C : A
{
    public override void Print()
    {
        Console.WriteLine("I am a C!");
    }
}

...

A x = new A();
B y = new B();
C z = new C();

x.Print();
y.Print();
z.Print();
```

```
Output:
Hello World!
I am a B!
I am a C!
```

### Polymorphism

We can observe an interesting effect, if we slightly change the above example:

```C#
A x = new A();
A y = new B();
A z = new C();
```

Although we changed the types of both `y` and `z` to `A`, we still get the same output:

```
Output:
Hello World!
I am a B!
I am a C!
```

This means, that **virtual** method calls are not resolved at compile time (which would be `A`'s `Print`-method for all three calls), but at runtime.

When the actual method call happens at runtime, a so-called `dispatch` happens.
Dependent on the actual type of object that is referenced by the variable (`A`, `B`, or `C`), the appropriate implementation of `Print()` will be called.

### Abstract Methods
If a base class wants to provide a common method for all it's sub-classes, but there is no meaningful implementation, then the method can be marked as `abstract`. Abstract methods have no implementation but are virtual. This means, that each base-class has to override the method - "replace" the inherited, non-existing implementation with it's own implementation.

```C#
abstract class A
{
    public abstract void Print();
}

class B : A
{
    public override void Print()
    {
        Console.WriteLine("I am a B!");
    }
}

class C : A
{
    public override void Print()
    {
        Console.WriteLine("I am a C!");
    }
}

...

// A x = new A(); // not possible, abstract class A can't be instantiated
A y = new B();
A z = new C();

//x.Print();
y.Print();
z.Print();
```

```
Output:
I am a B!
I am a C!
```

## Interfaces

An abstract base class containing **only** abstract methods is called an **interface**.
It basically specifies **WHAT** it's sub-classes should be able to do, but not **HOW**.

You should use the `interface` keyword instead of `class`.
When using `interface` you can omit all `abstract` and `public` keywords, and the compiler will also ensure that no method has an implementation.

Of course you can define variables of an interface type and assign objects of any type derived from this interface.
Method calls will again be resolved at runtime, since all interface methods are virtual.

```C#
interface A
{
    void Print();
}

class B : A
{
    public override void Print()
    {
        Console.WriteLine("I am a B!");
    }
}

class C : A
{
    public override void Print()
    {
        Console.WriteLine("I am a C!");
    }
}

...

// A x = new A(); // not possible, interfaces can't be instantiated
A y = new B();
A z = new C();

//x.Print();
y.Print();
z.Print();
```

```
Output:
I am a B!
I am a C!
```

There can be no fields in interfaces, because this would not make sense. Fields represent pure data and therefore can't have different "implementations" in sub-classes.

See also:
"Protected in interfaces" [https://github.com/bicoom/oom/issues/36]

# Tasks
Extend your project (`<your-oom-repository>/tasks/Task2`) you started last time.

You can keep on working in the `tasks/Task2` directory.
Or, if you want, you can also create a new `tasks/Task3` project.
It's up to you!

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