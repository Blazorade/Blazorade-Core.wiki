The **Blazorade.Core** library provides functionality that is shared across all Blazorade libraries.

Getting Started
---------------

Blazorade.Core is [available on Nuget](https://www.nuget.org/packages/Blazorade.Core), so the easiest way to start using this library is to add it to your application with the package manager.

Version 5.0.1 targets .NET 10 and updates the ASP.NET Core Components dependencies to address security vulnerabilities. Applications using this version must target .NET 10 or later.

Imports
-------

To make it easy to use the components in the **Blazorade Core** library in your project, the the following using statements to your `_Imports.razor` file.

``` Razor
@using Blazorade.Core.Components
@using Blazorade.Core.Components.Builder
@using Blazorade.Core.Services
@using Blazorade.Core.Components.Server // Only for Blazor Server applications
```
