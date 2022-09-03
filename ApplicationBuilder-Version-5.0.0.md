```C#
   public interface IApplicationBuilder<T> : IDependencyInjectionAbstraction<IApplicationBuilder<T>>
      where T : class
   {
      /// <summary>Builds this <see cref="IConsoleApplication{T}"/> instance.</summary>
      /// <returns>The created <see cref="IConsoleApplication{T}"/></returns>
      IConsoleApplication<T> Build();

      /// <summary>Tells the <see cref="IApplicationBuilder{T}"/> to uses a initialized <see cref="IServiceCollection"/>.</summary>
      /// <param name="collection">The <see cref="IServiceCollection"/> to use.</param>
      /// <returns>The <see cref="IApplicationBuilder{T}"/> for more configuration</returns>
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