### Requirements
_This guide is for C# and Nunit_
 - .net version
 - Powershell
 - Visual Studio


# Installation & Project Setup



The first whink in order to create a Playwright is to create wit .net a **test project**, 
we can achieve by creating it with visual studio or using:

```
dotnet new nunit -n ProjectName
```

Now we open a new terminal in the root folder and add the Playwright package:

```
dotnet add package Microsoft.Playwright.NUnit
```

We build the project and **intall** all the playwrigt **browsers**:

```
dotnet build
```

```
pwsh bin/Debug/net8.0/playwright.ps1 install --with-deps
```

## Considerations

> If you have other .net version your build folder will be different `bin/Debug/netVersion/`


> If the `pwsh` is not avaliable you will have to donwload powershell