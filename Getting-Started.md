1. Create a new Class Library project in your solution and name it [MySolytionName].Build
2. Install Rosalia NuGet package to that project. Make sure to set Pre-Release option

  ```PowerShell
  PM> Install-Package Rosalia -Pre
  ```

  ![](https://img.shields.io/nuget/vpre/Rosalia.svg)

3. The build project is ready to go! 
   You can run it with `Debug->Start New Instance`