Using subflows is a way to organize complicated build processes by splitting it into smaller parts. Subflow is a class inherited from `Rosalia.Core.Api.Subflow`, it has `RegisterTasks` and all the rest registration methods just like `Workflow`.

There are three major reasons to use Subflows. First is - **a big amount of tasks in a single Workflow**. Here we can seen N + M tasks that logically belongs to two groups:

```C#
using Rosalia.Core.Api;

public class DefaultWorkflow : Workflow 
{
    protected override void RegisterTasks()
    {
        var fooTask1 = Task(/*...*/);
        var fooTask2 = Task(/*...*/);
        /* ... */
        var fooTaskN = Task(/*...*/);

        var barTask1 = Task(/*...*/);
        var barTask2 = Task(/*...*/);
        /* ... */
        var barTaskM = Task(/*...*/);
    }
}
```

We can introduce two sublfows to simplify the process:

```C#
using Rosalia.Core.Api;

public class Foo: Subflow
{
    protected override void RegisterTasks()
    {
        var fooTask1 = Task(/*...*/);
        var fooTask2 = Task(/*...*/);
        /* ... */
        var fooTaskN = Task(/*...*/);
    }
}

public class Bar: Subflow
{
    protected override void RegisterTasks()
    {
        var barTask1 = Task(/*...*/);
        var barTask2 = Task(/*...*/);
        /* ... */
        var barTaskM = Task(/*...*/);
    }
}

public class DefaultWorkflow : Workflow 
{
    protected override void RegisterTasks()
    {
        var foo = Task("foo", new Foo());
        var bar = Task("bar", new Bar());
    }
}
```

Second reason is **duplication of the same dependencies accross many tasks**. Assume we have a workflow like this:

```C#
using Rosalia.Core.Api;

public class DefaultWorkflow : Workflow 
{
    protected override void RegisterTasks()
    {
        var parent1 = Task(/*...*/);
        var parent2 = Task(/*...*/);
        
        var bazTask1 = Task(
            "bazTask1",
            from parent1Value in parent1
            from parent2Value in parent2
            select new BazTask(parent1Value, parent2Value).AsTask());

        var bazTask2 = Task(
            "bazTask2",
            from parent1Value in parent1
            from parent2Value in parent2
            select new BazTask(parent1Value, parent2Value).AsTask());

        /* ... */

        var bazTaskK = Task(
            "bazTaskK",
            from parent1Value in parent1
            from parent2Value in parent2
            select new BazTask(parent1Value, parent2Value).AsTask());
    }
}
```

Here we have K tasks and all of them depends on `parent1` and `parent2` tasks. It is kind of annoying to write LINQ code for every of these tasks, so we can extract all baz tasks to a separate Subflow:

```C#
using Rosalia.Core.Api;

public class Baz : Subflow
{
    private Something _parent1Value;
    private Something _parent2Value;
    
    public Baz(Something parent1Value, Something parent2Value)
    {
        _parent1Value = parent1Value;
        _parent2Value = parent2Value;
    }

    protected override void RegisterTasks()
    {
        var bazTask1 = Task(
            "bazTask1"
            new BazTask(_parent1Value, _parent2Value);

        var bazTask2 = Task(
            "bazTask2"
            new BazTask(_parent1Value, _parent2Value);

        /* ... */

        var bazTaskK = Task(
            "bazTaskK"
            new BazTask(_parent1Value, _parent2Value);
    }
}

public class DefaultWorkflow : Workflow 
{
    protected override void RegisterTasks()
    {
        var parent1 = Task(/*...*/);
        var parent2 = Task(/*...*/);
        
        var bazTasks = Task(
            "baz",
            from parent1Value in parent1
            from parent2Value in parent2
            select new Baz(parent1Value, parent2Value).AsTask());
    }
}
```