While a Nugety catalog may contain many modules, by setting the **ModuleNameFilterPattern** property, it's possible to restrict the modules loaded via a filter pattern.

## Sample Code

In the following sample, Nugety will only discover modules which contain the word "Development".

```C#
var modules = new NugetyCatalog()
    .Options.SetModuleNameFilterPattern("*Development*")
    .FromDirectory()
    .GetModules<IModuleInitializer>().Load();
```