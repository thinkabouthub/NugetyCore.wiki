Nugety employs a Provider Model for the discovery of modules which are then [loaded](https://github.com/thinkabouthub/NugetyCore/wiki/Load-Module) into the [Assembly Load Context](https://github.com/thinkabouthub/NugetyCore/wiki/Assembly-Load-Context). 

A commonly used provider is the DirectoryModuleProvider. The DirectoryModuleProvider will use the the filesystem as it's module Catalog. By default, the DirectoryModuleProvider will search for all Modules contained in the "Nugety" folder. Each subfolder of the "Nugety" folder is considered to be a separate module. A module folder should contain the module assembly and all dependent assemblies.

# DirectoryModuleProvider

## Sample Code

Is the following code sample, Nugety will search the "DevelopmentModules" folder rather than the default "Nugety" folder.

```C#
var modules = new NugetyCatalog()
	.FromDirectory("DevelopmentModules")
	.GetModules<IModuleInitializer>();
```

## Module Directory Structure
![NugetyDirectoryStructure](https://github.com/thinkabouthub/NugetyCore/blob/master/NugetyDirectoryStructure.png)
