## Scope
Playwright ensures that tests run independently and don't affect each other. When writing a Playwright test, you will inherit from one of the three available contexts.

 - **PageTest**: Tests create a new page instance in the browser for isolation, they focus on interactions on the same page. 

   `public class Test: PageTest`

 - **BrowserTest**: These tests give you access to creating the browser instance; each test can interact across multiple pages or browser contexts.

   `public class Test: Browser`

 - **PlaywrightTest**: The main parent for any test written using Playwright. You have access to all the instances of the browser and pages.
   
    `public class Test: PlaywrightTest`

_Each test usually runs in a new browser context, with a new incognito session, which prevents data sharing like cookies and local storage between tests._

```C#
using var playwright = await Playwright.CreateAsync();
var browser = await playwright.Chromium.LaunchAsync();
var context = await browser.NewContextAsync();
var page = await context.NewPageAsync();
```

### Automatic TearDown
Each Playwright class has its own TearDown to ensure browser contexts and pages close after each test to maintain a clean state.

_Example (This is the BrowserTest class from playwright):_ 

```C#
public class BrowserTest : PlaywrightTest
{
    public IBrowser Browser { get; internal set; } = null!;
    private readonly List<IBrowserContext> _contexts = new();

    public async Task<IBrowserContext> NewContext(BrowserNewContextOptions? options = null)
    {
        var context = await Browser.NewContextAsync(options).ConfigureAwait(false);
        _contexts.Add(context);
        return context;
    }

    [SetUp]
    public async Task BrowserSetup()
    {
        var service = await BrowserService.Register(this, BrowserType).ConfigureAwait(false);
        Browser = service.Browser;
    }

    [TearDown]
    public async Task BrowserTearDown()
    {
        if (TestOk())
        {
            foreach (var context in _contexts)
            {
                await context.CloseAsync().ConfigureAwait(false);
            }
        }
        _contexts.Clear();
        Browser = null!;
    }
}
```

### Fixtures
Use fixtures to inherit from the Playwright classes and use setup/teardown to ensure your tests are consistent in each starting state.

```C#
[Parallelizable(ParallelScope.Self)]
[TestFixture]
public class TestFixture : PageTest
{

    [SetUp]
    public async Task SetUp()
    {
        await Page.GotoAsync("https://yourtestsite.com");
    }
}
```

```C#
public class MyTest: TestFixture
{

    [Test]
    public async Task Test1()
    {
        await Expect(Page).ToHaveURLAsync("https://yourtestsite.com");
    }
}
```
