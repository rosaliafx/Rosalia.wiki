## AssemblyInfo TaskLib ##

NuGet install (**Make sure to set Pre-Release option**):

```Shell
PM> Install-Package Rosalia.TaskLib.AssemblyInfo -Pre
```

AssemblyInfo package has a single task `GenerateAssemblyInfo` that generates `AssemblyInfo.cs` file for your solution.

### Task: GenerateAssemblyInfo ###

Generates `AssemblyInfo.cs` file with provided set of attributes and saves it to a file.

<table>
    <tr>
        <td><b>Input</b></td>
        <td>List of attributes, Output file path</td>
    </tr>
    <tr>
        <td><b>Output</b></td>
        <td>none</td>
    </tr>
</table>

##### Example #####

```C#
ITaskFuture<Nothing> = Task(
    "GenerateAssemblyInfo",
    new GenerateAssemblyInfo(WorkDirectory/"Src"/"CommonAssemblyInfo.cs")
    {
        Attributes =
        {
            _ => new AssemblyProductAttribute("MyProjectName"),
            _ => new AssemblyVersionAttribute("1.0.0.0"),
            _ => new AssemblyFileVersionAttribute("1.0.0.0")
        }
    });```