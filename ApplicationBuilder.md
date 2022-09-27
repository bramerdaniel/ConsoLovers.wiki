The IApplicationBuilder<T> is the interface for configuring the services or extension points of your application.
There are many extension methods provided by the toolkit for this class.

```C#
public interface IApplicationBuilder<T> : IDependencyInjectionAbstraction<IApplicationBuilder<T>>
   where T : class
{
   IConsoleApplication<T> Build();

   IApplicationBuilder<T> UseServiceCollection(IServiceCollection collection);
}
```

```C#
public interface IDependencyInjectionAbstraction<out T>
{
   T AddService(Action<IServiceCollection> serviceSetup);

   T RemoveService(Action<IServiceCollection> serviceSetup);

   T UseServiceProviderFactory<TContainerBuilder>(IServiceProviderFactory<TContainerBuilder> factory);
}
```

You get the application builder by calling the ConsoleApplication.WithArguments method.

```C#
      var applicationBuilder = ConsoleApplication.WithArguments<CustomArgs>();
```