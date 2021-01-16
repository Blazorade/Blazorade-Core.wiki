# DotNetInstanceCallbackHandler Class

This class is designed to support advanced interop scenarios combining calling JavaScript functions from .NET with calling .NET methods from JavaScript. For instance, if you want to leverage a JavaScript library that returns its data using callback methods or `Promise` objects, then this class will help you a lot.

## Inheritance

`DotNetInstanceCallbackHandler : IDisposable`

> **Please note!** The `DotNetInstanceCallbackHandler` class implements the `IDisposable` interface, you need to dispose of the object instance when you are done with it to prevent memory leaks and other unwanted side effects.

## Example

The code sample below demonstrates how you use the `DotNetInstanceCallbackHandler` class in your own code. The JavaScript code is simplified as much as possible to give a better overview, and just uses the `setTimeout()` function where the callback back to .NET is called after the timeout has elapsed.

The JavaScript code then looks like this.

``` JavaScript
export function getDelayedTimeString(args) {
    try {
        setTimeout(() => {
            args.successCallback.target
                .invokeMethodAsync(
                    args.successCallback.methodName, 
                    new Date().toLocaleTimeString()
                );
        }, 100);
    }
    catch(err) {
        args.failureCallback.target
            .invokeMethodAsync(
                args.failureCallback.methodName,
                err
            );
    }
}
```

> Note that instead of `setTimeout()`, you would call whatever JavaScript SDK or library the requires you to pass in a callback function, which then is executed when the data you request is ready.

Then, in you component class you would need to have the following using statements.

``` C#
using System.Threading.Tasks;
using Microsoft.AspNetCore.Components;
using Microsoft.AspNetCore.Components.Web;
using Microsoft.JSInterop;
using Blazorade.Core.Components;
using Blazorade.Core.Interop;
```

Now, your component class could define the following members.

``` C#
public class MyComponent : BlazoradeComponentBase
{
    [Parameter]
    public string Data { get; set; }

    protected override async Task OnAfterRenderAsync(bool firstRender)
    {
        if(firstRender)
        {
            using(var handler = await this.GetHandlerAsync())
            {
                this.Data = await handler.GetResultAsync();
            }
        }
    }

    private async Task<DotNetInstanceCallbackHandler> GetHandlerAsync()
    {
        var module = await this.GetJsModuleAsync();
        return new DotNetInstanceCallbackHandler<string>(
            module, 
            "getDelayedTimeString"
        );
    }

    Task<IJSObjectReference> jsModule;
    private Task<IJSObjectReference> GetJsModuleAsync()
    {
        return this.jsModule ??=
            this.jsRuntime
                .InvokeAsync<IJSObjectReference>(
                    "import",
                    "./js/your-js-module.js"
                )
                .AsTask();
    }

}
```

The `GetHandlerAsync` and `GetJsModuleAsync` methods are just helper methods that you can easily refactor out to a base class or a helper class.

The real action happens in this example in the `OnAfterRenderAsync` method. That method creates an instance of the `DotNetInstanceCallbackHandler<string>` class and then just calls the GetResultAsync() method. That's all. Everything else is taken care of by the `DotNetInstanceCallbackHandler` class.

The benefit of using this class over the [`DotNetInstanceMethod`](DotNetInstanceMethod) class is that you don't have to synchronize the execution of the method where you need the data with the method that you specify with the `DotNetInstanceMethod` class and that will be called by your JavaScript code.
