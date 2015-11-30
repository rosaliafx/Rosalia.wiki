Working with files is a common task for a typical build script. That's why Rosalia has special set of helper classes to make work with File system more comfortable.

### Basics ###

Two classes, `IFile` and `IDirectory` forms the core or Rosalias' FS library. They intended to incapsulate information for a file or a directory respectively.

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

--------

#### IFile members ####

##### `AbsolutePath` #####

Gets file "absolute" path. It is the path the file was originaly created with:

```C#
IFile solutionFile = "C:/Projects/MyProject.sln";

string path = solutionFile.AbsolutePath; // path is C:/Projects/MyProject.sln
```

...or the path derived from parent directory:

```C#
IDirectory src = "C:/Projects/MyProject"
IFile solutionFile = src/"MyProject.sln";

string path = solutionFile.AbsolutePath; // path is C:/Projects/MyProject/MyProject.sln
```

There is an implicit to `string` conversion operation that returns `AbsolutePath` so the call to this property could be omited:

```C#
IFile solutionFile = "C:/Projects/MyProject.sln";

// implicit conversion
string path = solutionFile; // path is C:/Projects/MyProject.sln
```

##### `Exists` #####

Gets the flag indicating whether the file exists.

```C#
IFile solutionFile = "C:/Projects/MyProject.sln";

bool solutionFileExists = solutionFile.Exists;
```

##### `Name` #####

Gets file name with extension without preceding path.

```C#
IFile solutionFile = "C:/Projects/MyProject.sln";

string fileName = solutionFile.Name; // MyProject.sln
```

##### `NameWithoutExtension` #####

Gets file name without extension.

```C#
IFile solutionFile = "C:/Projects/MyProject.sln";

string fileName = solutionFile.NameWithoutExtension; // MyProject
```

##### `ReadStream` #####

Gets file reading stream.

```C#
IFile dataFile = "C:/Projects/data.txt";

using(var reader = new StreamReader(dataFile.ReadStream))
{
    // reading data
}
```

##### `WriteStream` #####

Gets file writing stream.

```C#
IFile dataFile = "C:/Projects/data.txt";

using (var writer = new StreamWriter(dataFile.WriteStream))
{
    // writing data
}
```

##### `Extension` #####

Gets an object of type `ExtensionInfo` that encapsulates information about file extension.

##### `Length` #####

Gets size of the file in bytes.

##### `Directory` #####

Gets parent directory object (`IDirectory`) of the file.

##### `EnsureExists()` #####

Creates file (and it's parent directory) if it does not exist.

```C#
IFile dataFile = "C:/Projects/data.txt";

// creates C:/Projects (if it does not exist) 
// directory and empty data.txt file:
dataFile.EnsureExists(); 
```

##### `Delete()` #####

Deletes the file.

##### `GetRelativePath(IDirectory directory)` #####

Calclulates relative path from provided `directory` to current file.

```C#
IFile file = "C:/A/B/file.txt";
IDirectory dir = "C:/A/D";

string relativeFilePath = file.GetRelativePath(dir); // "../B/file.txt"
```

--------

#### IDirectory members ####

##### `AbsolutePath` #####

Gets directory "absolute" path. It is the path the directory was originaly created with:

```C#
IFile projectsDir = "C:/Projects";

string path = projectDir.AbsolutePath; // path is C:/Projects
```

...or the path derived from parent directory:

```C#
IDirectory myProjectsDir = "C:/Projects/MyProject"
IDirectory src = myProjectsDir/"Src";

string path = src.AbsolutePath; // path is C:/Projects/MyProject/Src
```

There is an implicit to `string` conversion operation that returns `AbsolutePath` so the call to this property could be omited:

```C#
IDirectory myProjectsDir = "C:/Projects/MyProject"
IDirectory src = myProjectsDir/"Src";

string path = src; // path is C:/Projects/MyProject/Src
```

##### `Exists` #####

Gets the flag indicating whether the directory exists.

```C#
IFile artifacts = "C:/Projects/MyProject/Artifacts";

bool artifactsExists = artifacts.Exists;
```

##### `Name` #####

Gets directory name without preceding path.

```C#
IFile artifacts = "C:/Projects/MyProject/Artifacts";

string dirName = artifacts.Name; // "Artifacts"
```

##### `Parent` #####

Gets parent directory object (`IDirectory`).

##### `EnsureExists()` #####

Creates the directory if it does not exist.

```C#
IFile artifacts = "C:/Projects/MyProject/Artifacts";

// creates C:/Projects/MyProject/Artifacts (if it does not exist) directory
artifacts.EnsureExists(); 
```

##### `Delete()` #####

Deletes the directory.

##### `GetRelativePath(IDirectory directory)` #####

Calclulates relative path from provided `directory` to the current directory.

```C#
IFile file = "C:/A/B/file.txt";
IDirectory dir = "C:/A/D";

string relativeFilePath = file.GetRelativePath(dir); // "../B/file.txt"
```

##### `GetDirectory(string name)` #####

Gets a `IDirectory` object representing child of current dirrectory. It is functionally close to `/` operator, but the difference is that `GetDirectory` always returns `IDirectory` while `/` could return `IFile`:

```C#
IDirectory dir = "C:/Projects";
IDirectory myProject1 = dir.GetDirectory("MyProject");
IDirectory myProject2 = dir/"MyProject";

// myProject1 and myProject2 are the same directories
```

##### `GetFile(string name)` #####

Gets a `IFile` object representing child file of current dirrectory. Just like `GetDirectory` it could be used instead of `/` operator:

```C#
IDirectory dir = "C:/Projects";
IFile myProject1 = dir.GetFile("MyProject.csproj");
IFile myProject2 = dir/"MyProject.csproj";

// myProject1 and myProject2 are the same files
```

**work on this page is on progress**