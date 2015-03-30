Rosalia.exe is a CLI that ships with Rosalia NuGet package and aimed to run workflows.

Usage:

```
Rosalia.exe [OPTIONS] [INPUT_FILE]
```

### INPUT_FILE

`INPUT_FILE` could be:

  * path to compiled dll that contains a workflow;
  * path to a csproj file for a project that contains a workflow.

If the second option is chosen, Rosalia will build workflow project in order to run the primary workflow.

### OPTIONS

Option              | Usage            | Description
--------------------|------------------|--------------------------
`/nl`<br/>`/nologo`     |&nbsp;            | do not show Rosalia logo
`/h`<br/>`/help`        |&nbsp;            | display help message
`/p`<br/>`/prop`        |/p:Version=1.0    | pass property value to workflow
`/hl`<br/>`/hold`       |&nbsp;            | do not close the console after execution (helpful for debugging)
`/w`<br/>`/workflow`    |/w=MyWorkflow     | a filter to be used if multiple workflows defined in the target assembly
`/wd`<br/>`/workDirectory` |/wd=C:\Build   | set work directory
`/workflowBuildOutput`|/workflowBuildOutput=C:\Build\bin | set the path to build project output (by default is `bin/Dibug`). Only suitable if input file is csproj
`/workflowBuildConfiguration`|/workflowBuildConfiguration=Release | set build project Configuration (by default is `Debug`). Only suitable if input file is csproj



