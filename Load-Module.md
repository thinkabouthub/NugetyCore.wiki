# How to load a module instance?

The NugetyCatalog Load method can be used to create an instance of the module intitialiser. You may also choose to use a helpful extension method available via ```IEnumerable<ModuleInfo<T>>``` for loading a collection of modules.

## Sample Code

```C#
var modules = new NugetyCatalog()
    .FromDirectory()
    .GetModules<IModuleInitializer>().Load();
```