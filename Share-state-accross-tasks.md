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

The problem here is that we could not pass `VERSION` to `GenerateAssemblyInfo` directly because it is not determined yet at registration time. Here `TaskFuture` comes into play!