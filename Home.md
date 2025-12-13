# TFeatureManagement

TFeatureManagement extends the Microsoft.FeatureManagement and Microsoft.FeatureManagement.AspNetCore libraries to add support for using enums to define and reference feature flags. It does so by implementing generic classes, methods and interfaces (hence the name TFeatureManagement) that wrap the Microsoft.FeatureManagement and Microsoft.FeatureManagement.AspNetCore classes, methods and interfaces. These generic classes, methods and interfaces ensure the use of an enum to define and consume feature flags.

As TFeatureManagement extends the Microsoft.FeatureManagement and Microsoft.FeatureManagement.AspNetCore libraries, it is recommended that you familiarise yourself with those libraries in addition to reading this wiki as a lot of the concepts and functionality in those libraries apply to TFeatureManagement as well. The project website and source repository for those libraries can be found in the [Microsoft.FeatureManagement](https://github.com/microsoft/FeatureManagement-Dotnet) GitHub repo.

**NOTE: This wiki is a work in progress and will be split up into separate pages over time.**

## Feature Flag Configuration

As TFeatureManagement extends the Microsoft.FeatureManagement and Microsoft.FeatureManagement.AspNetCore libraries, the .NET Core configuration system is used to determine the state of feature flags. See [Feature Flags](https://learn.microsoft.com/en-au/azure/azure-app-configuration/feature-management-dotnet-reference#feature-flags) for more information on declaring feature flags using the .NET Core configuration system.

## Registration

### Referencing

To make it possible to reference the configured feature flags in code, define feature flag variables like below.

``` C#
// Define feature flags in an enum
public enum Feature
{
    FeatureX,
    FeatureY,
    FeatureZ
}
```
    
### Service Registration

TFeatureManagement can be used with .NET Core dependency injection. The following code shows how to register feature management services.

For a .NET Core Console Application:

``` C#
using Microsoft.Extensions.Hosting;
using TFeatureManagement.DependencyInjection;

var builder = Host.CreateApplicationBuilder(args);

builder.Services.AddFeatureManagement<Feature>();
```

For an ASP.NET Core Application:

``` C#
using TFeatureManagement.AspNetCore.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddFeatureManagement<Feature>();
```

### Dependency Injection

TFeatureManagement services can be obtained through standard dependency injection when using with .NET Core dependency injection.

``` C#
public class HomeController : Controller
{
    private readonly IFeatureManager<Feature> _featureManager;
    private readonly IFeatureVariantManager<Feature> _featureVariantManager;
    
    public HomeController(
        IFeatureManager<Feature> featureManager
        IFeatureVariantManager<Feature> featureVariantManager)
    {
        _featureManager = featureManager;
        _featureVariantManager = featureVariantManager;
    }
}
```

## Consumption

The simplest use case for feature flags is to do a conditional check for whether a feature is enabled to take different paths in code. The use cases grow from there as the feature flag API begins to offer extensions into ASP.NET Core.

### Feature Check

The basic form of feature management is checking if a feature is enabled and then performing actions based on the result. This is done through the `IFeatureManager<TFeature>`'s `IsEnabledAsync` method.

``` C#
…
IFeatureManager<Feature> featureManager;
…
if (await featureManager.IsEnabledAsync(Feature.FeatureX))
{
    // Do something
}
```

The `IFeatureManager<TFeature>`'s `IsEnabledAsync` method can also be used to check if a set of features are enabled.

``` C#
…
IFeatureManager<Feature> featureManager;
…
if (await featureManager.IsEnabledAsync(Feature.FeatureX, Feature.FeatureY))
{
    // Do something
}
```

The above example checks whether all the features are enabled, but the `IFeatureManager<TFeature>`'s `IsEnabledAsync` method also allows specifying a [RequirementType](https://github.com/TFeatureManagement/TFeatureManagement/blob/main/src/TFeatureManagement.Abstractions/RequirementType.cs) to specify which features in the given set should be required to be enabled for the set to be considered enabled.

``` C#
…
IFeatureManager<Feature> featureManager;
…
// Check whether any of the features are enabled.
if (await featureManager.IsEnabledAsync(RequirementType.Any, Feature.FeatureX, Feature.FeatureY))
{
    // Do something
}

// Check whether all of the features are enabled.
if (await featureManager.IsEnabledAsync(RequirementType.All, Feature.FeatureX, Feature.FeatureY))
{
    // Do something
}

// Check whether not any of the features are enabled (none are enabled).
if (await featureManager.IsEnabledAsync(RequirementType.NotAny, Feature.FeatureX, Feature.FeatureY))
{
    // Do something
}

// Check whether not all of the features are enabled (any are disabled).
if (await featureManager.IsEnabledAsync(RequirementType.NotAll, Feature.FeatureX, Feature.FeatureY))
{
    // Do something
}
```

## Performance Considerations

Using enums for features introduces some performance considerations / issues when performing certain operations on enum values. Specifically, using ToString() on an enum value is a relatively slow operation. Prior to Version 2, TFeatureManagement called ToString() on enum values in various places when calling through to the Microsoft.FeatureManagement classes and thus suffered the performance hit of using ToString(). Version 2 replaced those calls of ToString() with calls to a new IFeatureNameProvider interface and a default implementation of the interface. This allowed for a more performant means of getting the string representation of a feature. The current default implementation is still not the most performant means, but significantly improves performance over using ToString() and is the best implementation without requiring code generation (this may come in the future). The IFeatureNameProvider interface allows consumers of TFeatureManagement to implement their own custom more performant implementations if desired.

The following are some good articles on enum performance (including libraries to address performance issues):
- https://www.meziantou.net/caching-enum-tostring-to-improve-performance.htm (TFeatureManagement uses the typed dictionary approach from this article)
- https://andrewlock.net/netescapades-enumgenerators-a-source-generator-for-enum-performance/

## ASP.NET Core

See [ASP.NET Core](https://github.com/TFeatureManagement/TFeatureManagement/wiki/ASP.NET-Core) for more information on usages specific to ASP.NET Core.