# Parallelizable

The NUnit [Parallelizable] attribute allows us to run tests in parallel. You can apply it to an assembly to specify the scope, which can improve execution time. 

> However, you should ensure the handling of contexts to avoid closing contexts that other tests are using. Specially with the ParallelScope.Children scope.

Nunit has several scopes:

- **ParallelScope.None**: Tests run sequentially.
- **ParallelScope.Self**: The test can run in parallel with other tests with `Self` scope.
- **ParallelScope.Children**: All the Child tests of the fixture can run in parallel with each other.
- **ParallelScope.Fixtures**: Test fixtures can run in parallel with other fixtures.

_This is very helpful in Playwright, because the tests are usually slow due to the fact that they have to load a browser and page._

```C#

// This is an example of the repository project, you can check the full usage there.

[Parallelizable(ParallelScope.Fixtures)] // Example Attribute
public class TestFixture : BrowserTest
{
    string GoogleMaps => "https://www.google.com/maps/";
    
    protected async Task<IPage> LoadGoogleMapsPageIn(Geolocation place)
    {
        var context = await Browser.NewContextAsync();
        var page = await context.NewPageAsync();

        await page.GotoAsync(GoogleMaps);

        await Expect(page).ToHaveTitleAsync(new Regex("Google Maps"));
        
        await page.NavigateTo(place);

        return page;
    }
}
```

**In this example all test classes that inherit from this fixture can run simultaneously, but not the children they contain. This means that each children will run sequentially.**
