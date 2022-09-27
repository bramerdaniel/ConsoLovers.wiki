The consolovers toolkit is fully relying on depenceny injection for every object it creates during the execution process.
This means every class you define (including Arguments, Command, Service and so on) is able to get services injected.

## Adding custom services

Adding a custom service has to be done during the configuration phase of the application. 
```C#
public static async Task Main()
{
   await ConsoleApplication.WithArguments<CustomArgs>()
      .AddService(x => x.AddSingleton<ICustomService, CustomService>())
      .RunAsync();
}
```

The `AddService` method passes you the `IServiceCollection` for adding your required services.
