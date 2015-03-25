*DRAFT*

Once you have defined the [workflow](https://github.com/rosaliafx/Rosalia/wiki/Creating-a-Workflow), you can start definig the tasks, `Rosalia.Core.Api.Workflow` class has a bunch of methods for that. In general the signature of these methods looks like this:

```C#
Task(TASK_ID, TASK_OBJECT, BEHAVIORS);
```

where

| Argument    | Type     | Description
|-------------|----------|----------------
|TASK_ID      | `String` | A string identifier of the task, used for external references and logging
|TASK_OBJECT  | `ITask`, `Action`, `Func` or Linq-comprehension object | An object representing task "body"
|BEHAVIORS    | `ITaskBahavior[]` | Optional array of task modifiers

Every overload of `Task` method returns a special `TaskFuture` object as a result. The meaning of this object will be explained below, for now let's just assume that task registration syntax should look like this:

```C#
var fooTask = Task(TASK_ID, TASK_OBJECT, BEHAVIORS);
```