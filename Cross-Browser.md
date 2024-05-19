Playwright gives us the possibility to run tests on three different browsers; you install them all the first time you [set up](https://github.com/LinoHallerRios/google-maps-playwright/wiki/Installation#project-setup) the project:

- Chromium
- Firefox
- Webkit

It is usually recommended that your tests run in all browsers. You can achieve this in Playwright in multiple ways:

## Changing the browser directly

You can create a new Browser by using the Playwright class and launching a specific browser.

```C#
 var chrome = Playwright.Chromium.LaunchAsync();
 var firefox = Playwright.Firefox.LaunchAsync();
 var webkit = Playwright.Webkit.LaunchAsync();
```

## Creating run settings

.NET lets you run the tests with an `xml` settings file. You can add environment variables and also Playwright configuration.

- Create a `.runsettings` file in your project: `chromium.runsettings`

```xml
<?xml version="1.0" encoding="utf-8"?>
<RunSettings>
    <Playwright>
        <BrowserName>chromium</BrowserName>
        <ExpectTimeout>30000</ExpectTimeout>
        <LaunchOptions>
            <Headless>false</Headless>
        </LaunchOptions>
    </Playwright>
</RunSettings>
```

Put your desired configuration in it and launch your test.

```powershell
dotnet test --settings:chromium.runsettings
```

Then, if you don't specify a browser in the Playwright test, it will use the one in the <BrowserName> tag. 

This way, you could create one file for each browser and run your tests on all browsers.

