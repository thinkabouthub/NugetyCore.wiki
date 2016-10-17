In addition to the .NET strategy for [locating and binding](https://msdn.microsoft.com/en-us/library/aa720133.aspx) to a dependency, Nugety will probe the Catalog for dependencies that .NET has failed to resolve. However, this behaviour can be explicitly set or overridden using the **ProbeCatalogForDependency** property.

## Sample Code

```C#
var modules = new NugetyCatalog()
	.Options.SetProbeCatalogForDependency(true)
	.FromDirectory()
	.GetModules<IModuleInitializer>().Load();
```