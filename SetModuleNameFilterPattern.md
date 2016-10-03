While a Nugety catalog may contain many modules, it is possible to restrict the modules to be loaded via a module search flter.

## Sample Code

In the following sample, Nugety will only discover modules which contain the word "Development".

```C#
var modules = new NugetyCatalog()
    .Options.SetModuleNameFilterPattern("*Development*")
    .FromDirectory()
    .GetModules<IModuleInitializer>().Load();
```