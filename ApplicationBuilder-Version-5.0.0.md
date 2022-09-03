The IApplicationBuilder<T> is interface for configuring the services or extension points of your application.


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