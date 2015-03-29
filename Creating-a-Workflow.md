Workflow is a starting point for Rosalia tool. Once Rosalia.exe determines an assembly to work with, it looks for a workflow class within that assembly. To define a workflow, you need to create a class inherited from `Rosalia.Core.Api.Workflow`.

```C#
using Rosalia.Core.Api;

public class DefaultWorkflow : Workflow 
{
}
```

`Rosalia.Core.Api.Workflow` is an abstract class, the only thing you should implement here is `RegisterTasks` method - a place where the tasks should be defined:

```C#
using Rosalia.Core.Api;

public class DefaultWorkflow : Workflow 
{
    protected override void RegisterTasks()
    {
      Task(/*...*/);
      Task(/*...*/);
      Task(/*...*/);
      /*...*/
    }
}
```

- **[[Defining tasks &rarr;|Defining tasks]]**