While each module may be comprised of many assemblies, there must be one assembly which contains a known type. This type is usually an interface and is used by Nugety to identify the entry point or initializer class for [loading a module](https://github.com/thinkabouthub/NugetyCore/wiki/Load-Module). 

If Nugety is unable to discover an initializer for your module, then the module will fail to load.

## Sample Code

```C#
var modules = new NugetyCatalog()
	.FromDirectory()
	.GetModules<IModuleInitializer>();
```

By default, Nugety will [register](https://github.com/thinkabouthub/NugetyCore/wiki/Module-Discovery) all modules made available via the module provider. However, this can be restricted to a defined list of modules 

```C#
var modules = new NugetyCatalog()
    .FromDirectory()
    .GetModules<IModuleInitializer>("CRMModule", "PayrollModule");
```

### Creating an ASP.NET Core application?`
Although any interface or class can be used to define the module intitializer, if you're creating an ASP.NET Core application the **IModuleInitializer** interface is a convenient option.

IModuleInitializer is accessible via [NugetyCore.AspNetCore](https://www.myget.org/feed/nugety-core/package/nuget/NugetyCore.AspNetCore) and will allow your module to easily inject its own initialisation logic into the ASP.NET application startup.

```C#
public interface IModuleInitializer
{
    bool ConfigureServices(IServiceCollection services, IMvcBuilder builder = null, IServiceProvider provider = null);

    bool Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory);
}
```
