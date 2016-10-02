# How to load a module instance?

The NugetyCatalog Load method can be used to create an instance of the [module intitialiser](https://github.com/thinkabouthub/NugetyCore/wiki/Module-Initializer). A helpful extension method is also accessible via ```IEnumerable<ModuleInfo<T>>``` for loading a collection of modules.

## Sample Code

```C#
var modules = new NugetyCatalog()
    .FromDirectory()
    .GetModules<IModuleInitializer>().Load();
```