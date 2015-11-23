Let's assume we have a task **A** that produces a value and task **B** that wants to consume this value. To be more specific, let's say the task **A** extracts version from source control and task **B** uses this version to generate `CommonAssemblyInfo.cs` file. Task **A** can be registered like this:

```C#
protected override void RegisterTasks()
{
    Task(
        "getVersion", 
        () => {
            // ...
            return "v1.0.2".AsTaskResult();
        });
}
```

And for task **B** we are going to use `GenerateAssemblyInfo` task:

```C#
Task(
    "generateCommonAssembyInfo", 
    new GenerateAssemblyInfo(pathToFile)
    {
        Attributes = 
        {
            _ => new AssemblyProductAttribute("MyProduct"),
            _ => new AssemblyVersionAttribute(VERSION),
            _ => new AssemblyFileVersionAttribute(VERSION)
        }
    });
```

The problem here is that we could not pass `VERSION` to `GenerateAssemblyInfo` directly because it is not determined yet at registration time. Here `TaskFuture` comes into play! `TaskFuture` is the thing that the `Task` method returns:

```C#
protected override void RegisterTasks()
{
    ITaskFuture<string> getVersionTask = Task( 
        "getVersion", 
        () => {
            // ...
            return "v1.0.2".AsTaskResult();
        });
}
```

`TaskFuture` holds information about the task it was created for. More general, `TaskFuture` is a [monad](http://en.wikipedia.org/wiki/Monad_(functional_programming))! Luckily, C# has integrated syntax to work with monads - [Language Integrated Queries](http://en.wikipedia.org/wiki/Language_Integrated_Query). So Rosalia uses Linq as a query-comprehension syntax to produce dependant tasks from `TaskFuture`s. For our case it looks like this:

```C#
protected override void RegisterTasks()
{
    var getVersionTask = Task(
        "getVersion", 
        () => {
            // ...
            return "v1.0.2".AsTaskResult();
        });

    Task(
        "generateCommonAssembyInfo", 
        from version in getVersionTask                // <<---     
        select new GenerateAssemblyInfo(pathToFile)   // <<---
        {
            Attributes = 
            {
                _ => new AssemblyProductAttribute("MyProduct"),
                _ => new AssemblyVersionAttribute(version),
                _ => new AssemblyFileVersionAttribute(version)
            }
        });
}
```

## A note aboute Linq

Everyone knows that Linq could be used to work with IEnumerables and other sort of collections, but actually Linq is a more abstract framework and it's aimed to work with monads just like for-comprehensions in Scala or similar tools in other FP languages. Rosalia defines custom `Select` and `SelectMany` methods for `TaskFuture` monads that allows using `from...select` syntax for tasks registration.

> **from wiki:**
> LINQ extends the language by the addition of query expressions, which are akin to SQL statements, 
> and can be used to conveniently extract and process data from arrays, enumerable classes, XML documents, 
> relational databases, and third-party data sources. Other uses, which utilize query expressions as a general 
> framework for readably composing arbitrary computations, include the construction of event handlers
> or monadic parsers.

## Going further

If we look at assembly info generation task, we will see that it uses the argument we do not defined - `pathToFile`:

```C#
new GenerateAssemblyInfo(pathToFile /* pathToFile was never defined! */)
```

Let's create another task for defining `pathToFile`:

```C#
    var resolveAssemblyInfoTask = Task(
        "resolveAssemblyInfo", 
        context => {
            IFile file = context.WorkDirectory/"Src"/"CommonAssemblyInfo.cs";
            return file.AsTaskResult();
        });
```

Now we can use this `file` in target task:

```C#
protected override void RegisterTasks()
{
    var getVersionTask = Task(
        "getVersion", 
        () => {
            // ...
            return "v1.0.2".AsTaskResult();
        });

    var resolveAssemblyInfoTask = Task(
        "resolveAssemblyInfo", 
        context => {
            IFile file = context.WorkDirectory/"Src"/"CommonAssemblyInfo.cs";
            return file.AsTaskResult();
        });

    Task(
        "generateCommonAssembyInfo", 
        from version in getVersionTask                
        from pathToFile in resolveAssemblyInfoTask    // <<--
        select new GenerateAssemblyInfo(pathToFile)   
        {
            Attributes = 
            {
                _ => new AssemblyProductAttribute("MyProduct"),
                _ => new AssemblyVersionAttribute(version),
                _ => new AssemblyFileVersionAttribute(version)
            }
        });
}
```

Here we see Linq working with two TaskFutures, but this approach can be extended to any amount of futures:

```C#
protected override void RegisterTasks()
{
    Task(
        "mainTask", 
        from value1 in task1
        from value2 in task2
        /* ... */
        from valueN in taskN
        select new MainTask(value1, value2, /* ... */ valueN));
}
```

- **[[Mastering Dependencies &rarr;|Mastering Dependencies]]**