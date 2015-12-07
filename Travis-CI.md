This article describes how to setup a build process with Rosalia and [Travis CI](//travis-ci.org). The article mainly concentrated on composing .travis.yml file consumed by Travis, if you do not know what it is, go to [Getting Started](https://docs.travis-ci.com/user/getting-started/) section of Travis docs.

We start with declaring C# as a target build language:

```yml
language: csharp
```

This will force Travis to install Mono before running actual build.

Next step would be obtaining Rosalia.exe CLI as a step of script. We probably already have NuGet tool within the source control (or installed in the system), so we can just force Rosalia package installation:

```yml
language: csharp
  
script:
  - mono PATH_TO_NUGET install Rosalia -ExcludeVersion
```

Note we use `-ExcludeVersion` that makes the path Rosalia.exe independent of package version. We might also need to enable auto-package restore feature of NuGet:

```yml
language: csharp
  
script:
  - export EnableNuGetPackageRestore="true"
  - mono PATH_TO_NUGET install Rosalia -ExcludeVersion
```

The final step would be running rosalia build:

```yml
language: csharp
  
script:
  - export EnableNuGetPackageRestore="true"
  - mono PATH_TO_NUGET install Rosalia -ExcludeVersion
  - mono Rosalia/tools/Rosalia.exe /workDirectory=YOUR_WORK_DIRECTORY YOUR_BUILD_CSPRJ_PATH 
```

##### Working Example #####

Here is working Rosalia build file example from [CrystalQuartz project](https://github.com/guryanovev/CrystalQuartz):

```yml
language: csharp

install:
  npm i -g typescript
  
script:
  - export EnableNuGetPackageRestore="true"
  - mono src/.nuget/NuGet.exe install Rosalia -ExcludeVersion -Prerelease
  - mono Rosalia/tools/Rosalia.exe /workDirectory=src "CrystalQuartz.Build/CrystalQuartz.Build.csproj" 
```

and result of this build on Travis: [![Build Status](https://travis-ci.org/guryanovev/CrystalQuartz.svg?branch=master)](https://travis-ci.org/guryanovev/CrystalQuartz)