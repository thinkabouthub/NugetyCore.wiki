While each module may be comprised of many assemblies, one of these assemblies must contain a known type. This type is usually an interface and is used by Nugety to identify the entry point or initialiser for the module. In the case of an ASP.NET Core application, the **IModuleInitializer** interface is often used.

If Nugety is unable to discover an initialiser for your module, then the module will fail to load.

## Sample Code

```C#
var modules = new NugetyCatalog()
	.FromDirectory()
	.GetModules<IModuleInitializer>();
```

### Note
Although most sample code will likely use **IModuleInitializer**, this could in fact be any interface or class used to identify the initialiser for a module.
