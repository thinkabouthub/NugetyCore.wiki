# <img src="https://github.com/thinkabouthub/NugetyCore/blob/master/nugety_icon.png" width="48">ugety for .NET Core

Nugety for Microsoft .NET Core provides support for the **Modular Composition** of both Web and Native applications. It employs a Provider Model for the [discovery](https://github.com/thinkabouthub/NugetyCore/wiki/Module-Discovery) of modules which are then [loaded](https://github.com/thinkabouthub/NugetyCore/wiki/Load-Module) into the [Assembly Load Context](https://github.com/thinkabouthub/NugetyCore/wiki/Assembly-Load-Context). Nugety is best suited to ASP.NET Core or any application which employs an IoC container such as [Autofac](https://autofac.org), [Castle](http://www.castleproject.org/container/index.html), [Spring.Net](http://www.springframework.net/) or [Unity](http://unity.codeplex.com/). An IoC container will allow the modules to interact while still maintaining the all important **Seperation of Concerns**.
 
## Build Status
<a href="https://www.myget.org/"><img src="https://www.myget.org/BuildSource/Badge/nugety-core?identifier=b22965e9-f0b4-4e47-a73e-6f1e3a7b906f" alt="nugety-core MyGet Build Status" /></a>

# Why use Nugety?

This question is best answered by the likes of **Martin Fowler** in his blog post [Sacrificial Architecture](http://martinfowler.com/bliki/SacrificialArchitecture.html). The most effective way of adhering to the principal of Sacrificial Architecture is through Modular Architecture. Modular architecture encourages the logical and physical Separation of Concerns allowing functionality to be easily upgraded or replaced.

In comparison to monolithic composition of components and assemblies which is arguably an anti-pattern, Modular design is now actively encouraged by Microsoft and is a fundamental principal of ASP.NET Core. 

Nugety allows all related aspects of a feature, including Services, Components and Static Files to be registered with the host application. [NugetyCore](https://github.com/thinkabouthub/NugetyCore) will load each [Module Initializer](https://github.com/thinkabouthub/NugetyCore/wiki/Module-Initializer) assembly and any dependencies via a module specific [Assembly Load Context](https://github.com/thinkabouthub/NugetyCore/wiki/Assembly-Load-Context). This will help in the Separation of Concerns and in minimising any leakage between modules.

# So what now?

## How about some [Use Cases](https://github.com/thinkabouthub/NugetyCore/wiki/use-cases/) for Nugety?

## How do I [Get Started](https://github.com/thinkabouthub/NugetyCore/wiki/getting-started/) with Nugety?

## Where can I find latest [NuGet packages](https://www.nuget.org/packages?q=nugetycore) for NugetyCore?
