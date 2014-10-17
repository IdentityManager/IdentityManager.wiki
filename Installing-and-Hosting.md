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

To run IdentityManager under a specific path, you can use the `IAppBuilder.Map` method:


```
public class Startup
{
    public void Configuration(IAppBuilder app)
    {
        var config = new IdentityManagerConfiguration {
            // configuration values in here
        };
        app.Map("/idm", _ => { _.UseIdentityManager(config); });
    }
}
```

#### Hosting in IIS and RAMMFAR

The files for the web pages are served up as embedded assets within the IdentityManager assembly itself. When hosting in IIS or IIS Express to allow these files to be served RAMMFAR (_runAllManagedModulesForAllRequests_) needs to be enabled in web.config:

```
<system.webServer>
  <modules runAllManagedModulesForAllRequests="true">
  </modules>
</system.webServer>
```