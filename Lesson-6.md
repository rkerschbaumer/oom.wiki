# Events and Asynchrony

## Push vs. Pull

Almost all programs have to deal with sequences of values, e.g.
* arrays or lists of values
* lines in a file
* mouse movements
* keyboard input
* timer events
* sensor inputs
* network packets
* ...

If the consumer of the data (a part of your program) is in control of when to process the next value in the sequence, this is called **pull**. The most simple example is a `foreach` loop over a list of values. In each iteration the consumer basically says *give me the next value*. It does not matter how long such an iteration takes.

There is also the opposite scenario, where the values of a sequence are **pushed** to the consumer (a part of your program) by a producer of values (another part of your program or some external mechanism). In this scenario, the consumer does not control the rate at which values arrive. A typical example is user input, like e.g. mouse movements. A program cannot control when a user moves the mouse and can only react.

Push scenarios are typically more complex since there is concurrency involved. There are at least two parts of the system (usually more) that are running concurrently (a producer and a consumer of values). If such concurrent threads of execution have to interact, you need to think about synchronization, which is hard (and out of scope of this lesson). Another possible problem is, that a producer may overwhelm the consumer by pushing values at a rate too high for the consumer to keep up with. In such a scenario, you need to think about buffering or creating more consumers running in parallel - also not easy and also out of scope.

### Pull (Foreach and IEnumerable)

In C# you can use `foreach` on every type that implements the `IEnumerable` interface. This interface defines a single operation `GetEnumerator`, which returns an enumerator object which basically has 2 operations:
* `bool MoveNext()` moves to the next value in the sequence (and returns false if there is no next value)
* `Current` is a property holding the current value of the sequence

The compiler simply rewrites a foreach loop into a while loop.

For example, the following loop 
```C#
var xs = new List<int> { 1, 2, 3, 4, 5, 6, 7, 8 };
foreach (var x in xs) WriteLine(x);
```
is rewritten to
```C#          
var xs = new List<int> { 1, 2, 3, 4, 5, 6, 7, 8 };
var e = xs.GetEnumerator();
while (e.MoveNext()) WriteLine(e.Current);
```

All data structures in C# implement the `IEnumerable` interface.
Your own types can also implement the interface, if you'd like to *foreach* over them. 

#### Linq
The `System.Linq` namespace provides a large number of generic methods to work with enumerable sequences of values:
* Select - applies a user-specified function to each value of a sequence
* Where - filers values using a user-specified function
* Take, Skip - takes or skips a user-specified number of values from a sequence
* First - returns first value of the sequence
* ...

#### `yield return` Keyword
It's also possible to write methods that return a sequence of values (`IEnumerable<T>`) one value at a time using the `yield return` statement.

For example, the following method generates the positive integers (Natural Numbers) by yielding one value at a time
(and of course it will overflow at some point):

```C#
public static IEnumerable<long> NaturalNumbers()
{
    long i = 1;
    while (true) yield return i++;
}
```

When calling such a method, its code will not be executed immediately, but a compiler-generated object implementing `IEnumerable<T>` will be returned. Only if you start iterating over this object (e.g. using foreach) then each `MoveNext` will execute the method's code up to the next `yield return` which gives a new value for `Current`. The state of the method (all its variables) will be remembered and the next call to `MoveNext` will resume execution until the next `yield return` is reached.

For example
```C#
WriteLine("enumerables: print the first 10 natural numbers");
var firstTenNaturalNumbers = NaturalNumbers().Take(10);
foreach (var i in firstTenNaturalNumbers) WriteLine(i);
```

### Push (Events and the Observer Pattern)

In C# there are two built-in ways to deal with push sequences:
* events
* observables

#### `event` Keyword
Events are built into the language. There is an `event` keyword which is used to define *producers* of values, and the `+=` and `-=` operators can be used to register/unregister methods to be called each time a new value arrives.

For example, the WinForms library which is used to create Graphical User Interfaces (GUIs) makes heavy use of events.
(there are multiple other/newer libraries for GUI programming, e.g. WPF, but WinForms is relatively simple and therefore well suited for this lesson).

We first create an empty window using the `Form` class:

```C#
var w = new Form() { Text = "Lesson 6", Width = 800, Height = 600 };
```

The `Form` class defines a large number of events, e.g.

`public event MouseEventHandler MouseMove;`

which pushes the current mouse position each time the user moves the mouse.

We can subscribe to the event (register a method, also called event handler) using a lambda expression:

`w.MouseMove += (sender, eventArgs) => WriteLine($"[MouseMove event] ({eventArgs.X}, {eventArgs.Y})");`

Now each time the mouse moves, the x- and y-position of the mouse cursor (relative to the upper left corner of the window) will be printed to the console.

#### IObservable/IObserver

The event keyword is part of C# since the beginning. Unfortunately, over the years it became clear that the design of this language feature was not perfect and other alternatives emerged. One of these alternatives is **Rx** which stands for Reactive Extensions (where reactive is just another word for push-based programming).

Rx is implemented as a library (NuGet package **Rx-Main**) and is based on two interfaces
* `IObservable`, which represents a producer of values, and
* `IObserver`, which represents a consumer of values.

Consumers (IObservers) can **subscribe** to producers (`IObservable`). In contrast to the 'old' event mechanism, such observable sequences also have a well-defined notion of exception handling and cancellation. In a way the design is also very similar to IEnumerable sequences, as it is possible to implement generic methods (similar to Linq) which create new reactive sequences from existing reactive sequences, e.g. `Where`, `Select`, aso., but also many time-based operators, e.g. `Sample`.

For example:
```C#
// use Observable.FromEventPattern to convert the MouseMove event to an IObservable
IObservable<Point> moves = Observable.FromEventPattern<MouseEventArgs>(w, "MouseMove")
    .Select(x => x.EventArgs.Location) // ... only interested in the position
    ;

// subscribe to positions where X > 50
var subscription = moves
    .Where(e => e.X > 50)
    .Subscribe(e => WriteLine($"[MouseMove] ({e.X}, {e.Y})"))
    ;

// unsubscribe if a key is pressed
Observable.FromEventPattern<KeyEventArgs>(w, "KeyDown")
    .Take(1) // create new sequence containing only the first value
    .Subscribe(k => { subscription.Dispose(); WriteLine("unsubscribed"); })
    ;
```

In order to create your own 'producer' (IObservable) you can use `Subject<T>`.

```C#
var producer = new Subject<int>();

producer.Subscribe(x => Console.WriteLine($"received value {x}"));

for (var i = 0; i < 100; i++)
{
    System.Threading.Thread.Sleep(TimeSpan.FromSeconds(1));
    producer.OnNext(i); // push value i to subscribers
}
```

# Asynchrony

When you start creating reactive systems you soon end up in a position, where you not only deal with push-based sequences of values (or events), but also with push-based control flow in your program. This means, that in real-world systems you not simply execute a single method (callback function) for each incoming value, but these methods will usually have control flow (if-statements, exception handling, loops, etc.) and produce/push new values themselves. Such code is quite hard to understand and debug, since the order in which parts of your program execute now depends on the timing and order in which events or results are pushed into the system. This quickly can become very chaotic and is aptly named **callback hell**.

A very useful abstraction which can help in such a kind of system is **futures** or **promises** and so-called **continuation-based** programming. A **future** or **promise** is a thing that represents a value (a result) that will be available at some later point in time (in the future).

In C# the type `Task<T>` implements this concept. For example, a `Task<string>` represents a string that will be available at some point in the future. Although you can get the concrete value using `Task`'s `.Result` property, it usually is a bad idea to directly access this property - your program will simply block until the value becomes available.

The correct way to use **promises** is to register one or more so-called **continuation functions** which are executed as soon as the result is available. This is very similar to subscribing to a push-based sequences, but only for a single value - the result. In C# you can use `Task<T>`s `ContinueWith` method to register a continuation.

## IO-bound vs. CPU-bound
There are two main scenarios for `Task<T>` and continuation-based programming.

If you interact with other systems, e.g. web services, databases, file system, etc., you usually have latency. This means, that after you sent your request, it takes some time until this request is received, processed and the result is sent back. If you simply wait until the result arrives, your program will not do anything useful while waiting for the result. The process or thread will simply block. This is called IO-bound - your program blocks waiting for disk or network IO.
Using continuation-based programming in such scenarios is a very good idea and can boost the throughput of your system.

Example IO-bound:
In our `ExchangeRates` example we used
```C#
string data = new WebClient().DownloadString(url);
Console.WriteLine(data);
```
to download the current exchange rate from a web service. Unfortunately the `DownloadString` call will block our program until the result has been returned from the web-service. This could take seconds or even much longer if the service is currently not reachable and we have to wait for a timeout. If instead we use
```C#
Task<string> futureData = new WebClient().DownloadStringAsync(url);
futureData.ContinueWith(t => Console.WriteLine(t.Result));
```
then the method call returns immediately by returning not a `string`, but a `Task<string>`. We can register a continuation function and we will never block.

If you have to perform expensive computations, it usually is a good idea to hand off such tasks to worker threads to keep your main thread responsive. Not only will this enable the system to continue to react to incoming events, but on multi-core systems you can also perform multiple such computations in parallel on multiple cores. In this case your system is CPU-bound. In this scenario continuation-based programming is useful to orchestrate chains of computations.

Example CPU-bound:
Instead of performing an expensive computation like this, which will block
```C#
double result = ComputationThatTakesAReallyLongTime();
```

we could also

```C#
Task<double> result = Task.Run(ComputationThatTakesAReallyLongTime);
```

which will run the given method on a separate worker thread and return a `Task<double>`. Again, we can register a continuation.

## async/await

Instead of ContinueWith you can also use the `await` keyword. For example, instead of
```C#
Task<string> futureData = new WebClient().DownloadStringAsync(url);
futureData.ContinueWith(t => Console.WriteLine(t.Result));
```
you can write
```C#
string data = await new WebClient().DownloadStringAsync(url);
Console.WriteLine(data);
```
which the compiler will rewrite into ContinueWith-style, similar to the first example.

**Important**: You can use the await keyword only in methods that return a Task and are marked with the `async` keyword.

See also [await (C# Reference)](https://msdn.microsoft.com/library/hh156528.aspx).

# Tasks
Extend your project.

You can keep on working in your previous project.
Or, if you want, you can also create a new `tasks/Task6` project.
It's up to you!

## T6.1
  * Use NuGet to add the **Rx-Main** package to your project.
  * Add using statements for `System.Reactive.Linq` and `System.Reactive.Subjects`.
  * Create a `Subject<T>` where `T` is one of your classes (e.g. `Book`) to simulate an external system pushing new T objects into your system.
  * Experiment with different Rx queries.
  * Also see http://rxwiki.wikidot.com/101samples.

## T6.2
  * Experiment with asynchronous programming, e.g.
    * starting tasks using Task.Run
    * creating continuations using ContinueWith
    * using async/await 

## Checklist for Lesson 7
  1. be prepared to log in to your github account ...
  2. ... and present and explain your experiments