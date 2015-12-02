##Step 1##
Create a new Class Library project in your solution and name it [MySolytionName].Build
  
![](https://raw.githubusercontent.com/wiki/rosaliafx/Rosalia/images/getting-started-new-project.png)

##Step 2##
Install Rosalia NuGet package to that project. ~~Make sure to set Pre-Release option~~

```Shell
PM> Install-Package Rosalia -Pre
```

![](https://img.shields.io/nuget/vpre/Rosalia.svg)

Visual Studio will complain about changing the project file, make sure you click `Reload` to apply the changes. As a result of this step, you should be able to see MainWorkflow class in your project:

![](https://raw.githubusercontent.com/wiki/rosaliafx/Rosalia/images/getting-started-nuget-installed.png)

##Step 3##
**The build project is ready to go!**

You can run it with `Debug->Start New Instance`

![](https://raw.githubusercontent.com/wiki/rosaliafx/Rosalia/images/getting-started-debug.png)

Once you click `Debug->Start New Instance`, the Rosalia tool window should appear:

![](https://raw.githubusercontent.com/wiki/rosaliafx/Rosalia/images/getting-started-result.png)

##Step 4##
Open `ManiWorkflow` class and replace content of `RegisterTasks` with your own task definitions!

- **[[Read more about Workflows &rarr;|Creating a Workflow]]**
- **[[Defining tasks &rarr;|Defining tasks]]**

