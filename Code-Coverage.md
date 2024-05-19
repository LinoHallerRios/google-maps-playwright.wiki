## Setup
If we want to add a code coverage report to our project, we can use the coverlet plugin for C# projects.

First we add the packages to our project.

```powershell
dotnet add package coverlet.collector
```

```powershell
dotnet add package coverlet.msbuild
```

## Usage

Now every time we run our tests we add the following parameters:

```powershell
dotnet test ProjectName.csproj /p:CollectCoverage=true /p:IncludeTestAssembly=true /p:CoverletOutputFormat=cobertura
```

It will generate a `coverage.cobertura.xml` file to our root folder.
Addionally, the terminal will show print the coverage summary.

![image](https://github.com/LinoHallerRios/google-maps-playwright/assets/43352884/e0880b00-1242-4069-bc03-9650aa718325)

You could use this report later in your CI pipeline.
