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

Option              | Description
--------------------|--------------------------
`/nl`<br/>`/nologo` | do not show Rosalia logo
`/h`<br/>`/help`    | display help message
`/p`<br/>`/prop`    | pass property value to workflow <pre><code>/p:Version=1.0</code></pre>
`/hl`<br/>`/hold`   | do not close the console after execution (helpful for debugging)
`/w`<br/>`/workflow`| a filter to be used if multiple workflows defined in the target assembly <pre><code>/w=MyWorkflow</code></pre>
`/wd`<br/>`/workDirectory` |/wd=C:\Build   | set work directory
`/workflowBuildOutput`|set the path to build project output (by default is `bin/Dibug`). Only suitable if input file is csproj <pre><code>/workflowBuildOutput=C:\Build\bin</code></pre>
`/workflowBuildConfiguration`| set build project Configuration (by default is `Debug`). Only suitable if input file is csproj <pre><code>/workflowBuildConfiguration=Release</code></pre>



