### Hosting

IdentityManager is hosted as Katana middleware. It can be configured with the `UseIdentityManager` extension method and accepts an `IdentityManagerConfiguration` configuration object, as such:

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