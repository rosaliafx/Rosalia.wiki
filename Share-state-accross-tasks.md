Let's assume we have a task **A** that produce a value and task **B** that wants to consume this value. To be more specific, let's say the task **A** extracts version from source control and task B uses this version to generate `CommonAssemblyInfo.cs` file. Task **A** can be registered like this:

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

`TaskFuture` holds information about the task it was created for. More general, `TaskFuture` is a monad! Luckily, C# has integrated syntax to work with monads - Language Integrated Queries. So Rosalia uses Linq as a query comprehension syntax to produce dependant tasks from `TaskFuture`s. For our case it looks like this:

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
        from version in getVersionTask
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

## A note aboute Linq

> LINQ extends the language by the addition of query expressions, which are akin to SQL statements, 
> and can be used to conveniently extract and process data from arrays, enumerable classes, XML documents, 
> relational databases, and third-party data sources. Other uses, which utilize query expressions as a general 
> framework for readably composing arbitrary computations, include the construction of event handlers[2] 
> or monadic parsers.
