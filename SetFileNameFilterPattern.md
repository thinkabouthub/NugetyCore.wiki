As each module may be comprised of many assemblies, to more efficiently find the [module Initialiser\entry point](https://github.com/thinkabouthub/NugetyCore/wiki/Module-Initializer) for a module, you may provide a search filter using the **FileNameFilterPattern** property.

## Sample Code

In the following sample, Nugety will only search files which contain the word "module" and are of type "*.dll".

```C#
var modules = new NugetyCatalog()
	.Options.SetFileNameFilterPattern("*module*.dll")
	.FromDirectory()
	.GetModules<IModuleInitializer>().Load();
```

_Please note: If the filename extension is not provided, Nugety will automatically restrict the search to files of type ".dll"._