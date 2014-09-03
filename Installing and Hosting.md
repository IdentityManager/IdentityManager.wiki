### Installing IdentityManager

IdentityManager is [available on NuGet](https://www.nuget.org/packages/Thinktecture.IdentityManager) and can be installed via:

```
PM> Install-Package Thinktecture.IdentityManager -Pre
```

### Hosting IdentityManager

IdentityManager is hosted as OWIN middleware. It can be configured with the `UseIdentityManager` extension method for Katana and accepts an `IdentityManagerConfiguration` configuration object, as such:

```
public class Startup
{
    public void Configuration(IAppBuilder app)
    {
        var config = new IdentityManagerConfiguration {
            // configuration values in here
        };
        app.UseIdentityManager(config);
    }
}
```