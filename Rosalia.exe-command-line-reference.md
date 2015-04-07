Rosalia.exe is a CLI that ships with Rosalia NuGet package and aimed to run workflows.

Usage:

```
Rosalia.exe [OPTIONS] [INPUT_FILE]
```

### INPUT_FILE

`INPUT_FILE` could be:

  1. path to compiled dll that contains a workflow;
  2. path to a csproj file for a project that contains a workflow.

The first case suits well for development stage, because when you do `Debug->Start New Instance` on build project Visual Studio builds the code for you and creates output dll. The second option is useful when you run build from external script file or on Continuous Integration server. If the second option is chosen, Rosalia will build workflow project in order to run the primary workflow.

### OPTIONS

Option              | Description
--------------------|--------------------------
`/nl`<br/>`/nologo` | do not show Rosalia logo
`/h`<br/>`/help`    | display help message
`/p`<br/>`/prop`    | pass property value to workflow <h5>usage:</h5><pre><code>/p:Version=1.0</code></pre>
`/hl`<br/>`/hold`   | do not close the console after execution (helpful for debugging)
`/w`<br/>`/workflow`| a filter to be used if multiple workflows defined in the target assembly <h5>usage:</h5><pre><code>/w=MyWorkflow</code></pre>
`/wd`<br/>`/workDirectory` | set work directory <h5>usage:</h5><pre><code>/wd=C:\Build</code></pre>
`/workflowBuildOutput`|set the path to build project output (by default is `bin/Dibug`). Only suitable if input file is csproj <h5>usage:</h5><pre><code>/workflowBuildOutput=C:\Build\bin</code></pre>
`/workflowBuildConfiguration`| set build project Configuration (by default is `Debug`). Only suitable if input file is csproj <h5>usage:</h5><pre><code>/workflowBuildConfiguration=Release</code></pre>



