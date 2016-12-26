Generates .nuspec file according to the [NuGet spec](https://docs.nuget.org/ndocs/schema/nuspec).

<table>
    <tr>
        <td><b>Input</b></td>
        <td>Output file path, package metadata, package dependencies, package file</td>
    </tr>
    <tr>
        <td><b>Output</b></td>
        <td>none</td>
    </tr>
</table>

## Summary Example ##

```C#
ITaskFuture<Nothing> generateNuSpec = Task(
    "GenerateNuSpec",
    new GenerateNuGetSpecTask(root/"Artifacts"/"MyPackage.nuspec") // output path
        .Id("MyPackage")                                           // package ID
        .Description("My package description")
        .WithFile("C:\\MyPachakeTool.exe", "tools")            // adding single file
        .WithFiles(GetContentFiles(), "content")               // adding multiple files
        .WithDependency("Foo.Dependency", "1.0.0.0"));
```

## Output path ##

Output [[IFile]] instance is passed as a required constructor argument:

```C#
IFile nuspec = root/"Artifacts"/"MyPackage.nuspec";

ITaskFuture<Nothing> generateNuSpec = Task(
    "GenerateNuSpec",
    new GenerateNuGetSpecTask(nucpec))
```

