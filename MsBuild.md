MsBuild package has a single task `MsBuildTask` that runs MsBuild.exe.

NuGet install:

```Shell
PM> Install-Package Rosalia.TaskLib.MsBuild
```

### Task: MsBuildTask ###

Calls MsBuild.exe executable with provided arguments. Rosalia allows you to configure MsBuild project file and switches (see [MsBuild command line reference](https://msdn.microsoft.com/en-us/library/ms164311.aspx) for details).

<table>
    <tr>
        <td><b>Input</b></td>
        <td>Project file (.sln, .csproj etc), MsBuild switches</td>
    </tr>
    <tr>
        <td><b>Output</b></td>
        <td>none</td>
    </tr>
</table>

##### Example #####

```C#
ITaskFuture<Nothing> buildSingleProject = Task(
    "BuildMyProject",
    new MsBuildTask
    {
       ProjectFile = Src/"MyProject"/"MyProject.csproj",
       Switches =
       {
           MsBuildSwitch.Configuration("Debug"),
           MsBuildSwitch.VerbosityMinimal()
       }
    });
```

#### XBuild (running on mono) ####

Rosalia calls `xbuild` instead of `MsBuild.exe` when the build runs on mono.

#### Resolving MsBuild.exe location ####

Rosalia tries to find the latest version of MsBuild installed on the machine. It is done by looking up specific keys in Windows Registry. An absolute path to the latest `MsBuild.exe` is used. If no info fount in the Registry or there are no executables Registry referencing to, Rosalia will use just `msbuild` command as a fallback. In case you want to avoid `MsBuild.exe` lookup mechanism, just specify particular location of the executable:

```C#
ITaskFuture<Nothing> buildSingleProject = Task(
    "BuildMyProject",
    new MsBuildTask
    {
       // ...
       ToolPath = "C:/MyMsBuildLocation/bin/MsBuild.exe"
    });
```
