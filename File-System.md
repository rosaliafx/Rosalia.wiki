Working with files is a common task for a typical build script. That's why Rosalia has special set of helper classes to make work with File system more comfortable.

### Basics ###

Two classes, `IFile` and `IDirectory` forms the core or Rosalia's FS library. They intended to incapsulate information for a file or a directory respectively.

#### Getting started ####

Both `IFile` and `IDirectory` could be instantiated by implicit conversion from string representing the path:

```C#
IDirectory src = "C:/Projects/MyProject/Src";
IFile solutionFile = "C:/Projects/MyProject/Src/MyProject.sln";
```

but for a build script the WorkDirectory is usualy a root of all File System items:

```C#
IDirectory src = WorkDirectory/"Src";
IFile solutionFile = WorkDirectory/"Src"/"MyProject.sln";
```

as you can see, `IFile` and `IDirectory` could be accessed via "/" operator from parent `IDirectory`:

```C#
IDirectory src = WorkDirectory/"Src";
IFile solutionFile = src/"MyProject.sln";
```

#### Typical File System operations ####

Once you've got an instance of `IFile` or `IDirectory`, you can use it to achieve your actual File-System-related tasks. 
Both `IFile` and `IDirectory` classes have a set of methods for typical FS operations. Please see **[[IFile members|IFile]]** and **[[IDirectory members|IDirectory]]** for details.