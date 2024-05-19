For this project I added CI using github actions.

The setup is very easy with the github UI. We go to to the Actions tab in our repository and create a new `.yml` for our project.


![image](https://github.com/LinoHallerRios/google-maps-playwright/assets/43352884/d8a5f4e6-27c8-4827-80be-be1cb4f9169c)

We choose to setup a workflow manually.
This will create a new configuration file in our repository `.github/workflows/main.yml`

For running playwright we can use the following configuration:

```yml
name: CI
on:
  push:
    branches: [ master ]
  pull_request:
    branches: [ master ]
jobs:
  test:
    timeout-minutes: 5
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - name: Build project
      uses: actions/setup-dotnet@v3
      with:
        dotnet-version: 8.0.x
    - run: dotnet build
    - name: Install browsers
      run: pwsh bin/Debug/net8.0/playwright.ps1 install --with-deps
    - name: Run Chromium tests
      run: xvfb-run dotnet test
```
These are the minimum steps for building and running our Playwright project.


> xvfb-run is a extra parameter for ubuntu, this lets us run the tests in headful mode.

## Adding Coverage badge

If we want to a Coverage badge to our README we will first modify our test command in the CI.

```yml
    - name: Run Chromium tests
      run: xvfb-run dotnet test GoogleMapsPlaywright.csproj /p:CollectCoverage=true /p:IncludeTestAssembly=true /p:CoverletOutputFormat=cobertura --settings=chromium.runsettings
```

Then we use a github actions plugin to generate the badge in a specific branch.

```yml
    - name: Generate coverage
      uses: action-badges/cobertura-coverage-xml-badges@0.3.1
      with:
        file-name: coverage.svg
        badge-branch: badges
        github-token: '${{ secrets.MAPS_CI }}'
        coverage-file-name: /home/runner/work/google-maps-playwright/google-maps-playwright/coverage.cobertura.xml
```

You will need to create a **github token** for the repository.
> The path for coverage-file-name will be displayed the first time you run the command in the CI in the Run tests step

![image](https://github.com/LinoHallerRios/google-maps-playwright/assets/43352884/0d24f0e8-a6c1-4ee8-900a-697b05f7cba8)


## Cross Browser

We already created different `.runsettings` files for each browser. Now we can run them all in our CI for better feedback and consistency.

Add a new step for each browser:

```yml
    - name: Run Chromium tests
      run: xvfb-run dotnet test GoogleMapsPlaywright.csproj /p:CollectCoverage=true /p:IncludeTestAssembly=true /p:CoverletOutputFormat=cobertura --settings=chromium.runsettings
    - name: Run Firefox tests
      run: xvfb-run dotnet test --settings=firefox.runsettings
    - name: Run Webkit tests
      run: xvfb-run dotnet test --settings=webkit.runsettings
```

> You don't need to generate a new coverage report for each browser.