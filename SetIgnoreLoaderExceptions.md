When [GetModule](https://github.com/thinkabouthub/NugetyCore/wiki/Module-Discovery) is called, Nugety will search for the [Module Initializer](https://github.com/thinkabouthub/NugetyCore/wiki/Module-Initializer). Although the files to search can be restricted using the [FileNameFilterPattern](https://github.com/thinkabouthub/NugetyCore/wiki/SetFileNameFilterPattern) property, depending on the filter pattern set, Nugety may still load multiple assemblies in search of the Initializer.

Under certain circumstances, a [ReflectionTypeLoadException](https://msdn.microsoft.com/en-us/library/system.reflection.reflectiontypeloadexception(v=vs.110).aspx) may be thrown. For example, if there is no FileNameFilterPattern set or the FileNameFilterPattern is very broad, Nugety may search for the Initializer in any or all assemblies associated with the module.

By default, Nugety will ignore this exception and will continue to search for the Initializer. However, this behaviour can be explicitly set or overridden using the **IgnoreLoaderExceptions** property.

## Sample Code

```C#
var modules = new NugetyCatalog()
	.Options.SetIgnoreLoaderExceptions(true)
	.FromDirectory()
	.GetModules<IModuleInitializer>().Load();
```