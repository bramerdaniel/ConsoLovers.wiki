The Consolovers.Toolkit is fully relying on depenceny injection for every object it creates during the execution process.
This means every class you define (including Arguments, Command, Service and so on) is able to get services injected in the constructor.

```C#
internal class CustomArgs
{
   public CustomArgs(IConsole console)
   {
      Console = console ?? throw new ArgumentNullException(nameof(console));
   }

   public IConsole Console { get; }

   [Argument("path", "p")]
   internal string Path { get; set; }
}

```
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
 
This is the microsoft way, and ASP.NET Core does it this way to. 
That is why you should find factoy packages for the most used DI-Containers.

The code below shows the usage of the package [Autofac.Extensions.DependencyInjection](https://www.nuget.org/packages/Autofac.Extensions.DependencyInjection).

```C#
public static async Task Main()
{
   await ConsoleApplication.WithArguments<CustomArgs>()
      .UseServiceProviderFactory(new AutofacServiceProviderFactory())
      .RunAsync();
}
```




