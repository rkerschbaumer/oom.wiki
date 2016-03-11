# Software Quality

A short and very incomplete list of things you should do to create high-quality software.

## Refactoring

Code refactoring [1] is the process of restructuring and cleaning up existing computer code without changing its external behavior. Refactoring improves code readability and maintainability and reduces complexity. Typically, refactoring applies a series of micro-refactorings, each of which is (usually) a tiny change in the source code that preserves the behaviour of the software. If done extremely well, code refactoring may also resolve hidden, dormant, or undiscovered bugs in the system by simplifying the underlying logic and eliminating unnecessary levels of complexity. If done poorly it may fail the requirement that external functionality not be changed, and/or introduce new bugs.

Before refactoring a section of code, a solid set of automatic unit tests is needed (see next section on how to create such tests). These tests are used to demonstrate that the behavior of code is correct before the refactoring. 
After the refactoring, the tests are run again to verify the refactoring didn't break the tests. Of course, the tests can never prove that there are no bugs, but the important point is that this process can be cost-effective: good unit tests can catch enough errors to make them worthwhile and to make refactoring safe enough.

[1] based on https://en.wikipedia.org/wiki/Code_refactoring

## Unit Tests

Before we can start writing unit tests, we need to choose and set up a unit testing framework.
Such a framework provides all the necessary infrastructure and there are several frameworks to choose from.
A very popular framework for C# is [NUnit](http://www.nunit.org/).

Because we do not want to manually download and install the necessary libraries, we will use a **package manager** to do this for us. A package manager for programming languages is a tool to easily find and install software libraries from a large repository of libraries. Such repositories often contain tens of thousands of different libraries.

In the C#/.NET ecosystem the prevalent package manager is [NuGet](https://www.nuget.org/), therefore we will use NuGet to add the NUnit framework to our project.

Please see [Walkthrough NuGet](https://github.com/bicoom/oom/wiki/Walkthrough-NuGet) on how to install NUnit via NuGet. 

So what exactly IS a unit test?

*A unit test is a piece of code, that invokes a single piece of functionality of your system and then checks a single assumption about the behavior of this functionality.*

In real systems you usually have hundreds or even thousands of such unit tests, which cover all aspects of your system, and can be run automatically using a unit testing framework.

This means, if you change or add code to fix a bug, add new functionality or clean up (refactor) your code base, you can simply run all unit tests and see if you have broken something.

### A simple example
Let's say we have a very simple `class Book` which has a read-only property `Price` and the specification says that the price must not be negative. From this, we can already derive two unit tests.

First, we expect that when we create a new book object with a certain price, that we will get the same price from the read-only `Price` property of the book.

```C#
[Test]
public void PricePropertyReturnsSameValueWeUsedForInitialization()
{
    var x = new Book(9.90);
    Assert.IsTrue(x.Price == 9.90);
}
```

Second, we expect that an exception is thrown if we try to create a book object with a negative price.

```C#
[Test]
public void CannotCreateBookWithNegativePrice()
{
    Assert.Catch(() =>
    {
        var x = new Book(-14.99);
    });
    
}
```

The `[Test]` snippet before each test method is a so-called *attribute*, which is defined by the NUnit library and tells the NUnit-Testrunner that this is a unit test method and should be run.

You can find many more examples in the [Lesson 4 Tests Project](https://github.com/bicoom/oom/tree/master/lessons/lesson4/Tests).

## Continuous Integration

Imagine you are working on a software project. It may be you alone for some weeks or a large team for years.
You are using a version control system like git. Of course there are unit tests. Maybe there are different versions of the software. Maybe your system runs on multiple platforms. Maybe you have customized versions for important clients.

Now imagine you fix a bug reported by a client using version 5.7 of your software on MacOS X. How do you know that the changes you made to the code do not break other versions on other platforms. Do you run all the tests for all existing versions on all supported platforms? Every time you make a little change to the source code? This probably is not very efficient. Even if there was such a guideline in your team - in practice it will never be strictly followed by everyone every time.

**Continuous integration (CI) means to completely automate all of these steps.**

In a basic setup, each commit pushed to the version control system (e.g. git) will trigger the continuous integration environment (e.g. TeamCity), which in turn would automatically perform a clean checkout of the source code for each version for each platform and run all the compile/build/test steps for each variation. If something goes wrong, e.g. your change does not compile in an old version of some exotic operating system, then this build target will be flagged as broken and you will be automatically notified.

In more advanced setups, the CI system may also create documentation, package up libraries to be consumed by others, handle versioning, create installers, copy downloadable packages to your web server, and so on.

A continuous integration system that ensures that your current code/software is always in a state that can be deployed to users is also called **continuous delivery** system.

### Example
Using the free (for open source github projects) CI service ([AppVeyor](https://www.appveyor.com/)), all projects in the oom/lessons directory are built on each new commit that is pushed to the oom repository. In addition, all unit tests are executed. The result can be seen here:

lessons/
  * lesson1 [![Build status](https://ci.appveyor.com/api/projects/status/sly26u733h5p6dbc?svg=true)](https://ci.appveyor.com/project/bicoom/oom-x9b3l)
  * lesson2 [![Build status](https://ci.appveyor.com/api/projects/status/w7rjmh0y9u394xn2?svg=true)](https://ci.appveyor.com/project/bicoom/oom-61ebt)
  * lesson3 [![Build status](https://ci.appveyor.com/api/projects/status/olpjs9vra5bdnppy?svg=true)](https://ci.appveyor.com/project/bicoom/oom-8xqfv)
  * lesson4 [![Build status](https://ci.appveyor.com/api/projects/status/6e5h7fiyhtwdpbce?svg=true)](https://ci.appveyor.com/project/bicoom/oom)

# Toolbox

## Files
The static classes `File` and `Directory` in namespace `System.IO` provide a large number of methods to deal with files and directories:

  * `File.Exists`, `File.Delete`, `File.Copy`
  * `File.WriteAllText`, `File.WriteAllLines`
  * `File.ReadAllText`, `File.ReadAllLines`
  * `Directory.Exists`, `Directory.CreateDirectory`, `Directory.Delete`
  * `Directory.GetFiles`
  * ...

For example, to print the contents of a text file to the console:

```C#
string content = File.ReadAllText(@"C:\myfile.txt");
Console.WriteLine(content);
```

The `@` in front of the string containing the file path tells the compiler **not** to interpret backslashes `\` as the start of an escape sequence, like for example `\n` for newline.

## Serialization
Real systems usually need to write objects to files or a database. Users usually do not want to enter their data all over again each time they (re)start the system.

Converting an object to a representation that can be stored in a file (e.g. text or a sequence of bytes) is called **serialization**. Recreating an object from such a representation is called **deserialization**.

A very popular format is JSON, because it is a simple human-readable text format, and it can be easily used across different programming languages and systems, especially in web programming.

Install the Newtonsoft.Json package for the following examples to work.
See [Walkthrough NuGet](https://github.com/bicoom/oom/wiki/Walkthrough-NuGet).

For example, you can use `JsonConvert.SerializeObject` to create a JSON string from an object. 

```C#
var book = new Book("C# 6.0 in a Nutshell", "978-1491927069", 44.95m, Currency.EUR);
string s = JsonConvert.SerializeObject(book);
Console.WriteLine(s);
```

The JSON string is

```JSON
{
  "Title": "C# 6.0 in a Nutshell",
  "ISBN": "978-1491927069",
  "Description": "C# 6.0 in a Nutshell",
  "Price": {
    "Amount": 44.95,
    "Unit": 0
  }
}
```

If you want to create a C# object from a JSON string, you can use `JsonConvert.DeserializeObject`.

```C#
Book x = JsonConvert.DeserializeObject<Book>(s);
```

Complete documentation and many examples can be found at http://www.newtonsoft.com/json/help/html/Samples.htm.

# Tasks
Extend your project.

You can keep on working in the `tasks/Task2` or `tasks/Task3` directory.
Or, if you want, you can also create a new `tasks/Task4` project.
It's up to you!

## T4.1
  * Use NuGet to add the following packages to your project ([Walkthrough](https://github.com/bicoom/oom/wiki/Walkthrough-NuGet)):
    * `NUnit`
    * `Newtonsoft.Json`

## T4.2
  * Add at least 8 unit tests to your project ([Walkthrough](https://github.com/bicoom/oom/wiki/Walkthrough-NUnit)). 
  * If you do not succeed in setting up your unit tests, create an issue at https://github.com/bicoom/oom/issues, including a detailed problem description.

## T4.3
  * Create an array of several objects of your project's classes.
  * Serialize (write) and deserialize (read) these objects to/from a .json file.
  * Print the contents of the file to the console.
  * Use the examples at http://www.newtonsoft.com/json/help/html/Samples.htm
  * If you do not succeed in serializing your objects, create an issue at https://github.com/bicoom/oom/issues, including a detailed problem description.

## T4.4
  * Commit and push all your work to your git repository.

## Checklist for Lesson 5
  1. be prepared to log in to your github account ...
  2. ... and present your work