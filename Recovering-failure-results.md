If one of the tasks fails during the workflow execution it cause the whole workflow to fail. If you want to prevent this behavior for a particular task, you can use `RecoverWith` helper. Consider we have a version task from previous topics:

```C#
public string Version { get; set; } // passed from Rosalia CLI

protected override void RegisterTasks()
{
    ITaskFuture<string> getVersionTask = Task(
        "svnVersion",
        new SvnVersionTask
        {
            /* ... */
        }
        .TransformWith(svnVersion => 
            string.Format("1.0.{0}.0", svnVersion.Max.Number)));
}
```

and we want to cover the case when SvnVersionTask fails. It would look like this:

```C#
public string Version { get; set; } // passed from Rosalia CLI

protected override void RegisterTasks()
{
    ITaskFuture<string> getVersionTask = Task(
        "svnVersion",
        new SvnVersionTask
        {
            /* ... */
        }
        .TransformWith(svnVersion => 
            string.Format("1.0.{0}.0", svnVersion.Max.Number))
        .WithPrecondition(
            string.IsNullOrEmpty(Version),  
            Version)
        .RecoverWith("1.0.0.0"));          // <---
}
```

The value of `"1.0.0.0"` will be used in case of failure.