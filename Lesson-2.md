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

### Methods

### Constructors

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