The Consolovers.Toolkit is fully relying on depenceny injection for every object it creates during the execution process.
This means every class you define (including Arguments, Command, Service and so on) is able to get services injected in the constructor.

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

## Exchangeing the DI-Container

The toolkit ships with an own simple DI-Container, that is sufficient for most simple usecases.
However, if you like one specific container, you can use your own.

Just call the `UseServiceProviderFactory` method on the `IApplicationBuilder<T>` class,
and provide your ServiceProviderFactory.
 
This is the microsoft way, and ASP.NET Core does it this way to, 
that is why you shoudl find factoy packages for the most used DI-Containers.

See the sample for Autofac below.

```C#
public static async Task Main()
{
   await ConsoleApplication.WithArguments<CustomArgs>()
      .UseServiceProviderFactory(new AutofacServiceProviderFactory())
      .RunAsync();
}
```




