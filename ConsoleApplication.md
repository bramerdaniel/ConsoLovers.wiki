# The ConsoleApplication class

The ConsoleApplication class is the start for every application using the ConsoLovers.Toolkit.Core infrastructure.
You use it to configure and lauch your application.

```C#
public static async Task Main()
{
   await ConsoleApplication.WithArguments<MyArgs>()
      .UseApplicationLogic(typeof(CustomLogic))
      .RunAsync();
}
```

The `MyArgs` class is the class that represent the arguments of your application.

```C#
   internal class MyArgs
   {
      [Argument("path", "p")]
      internal string Path { get; set; }

      [Option("Wait", "w")]
      internal bool Wait { get; set; }

      #endregion
   }
```
### The application logic

The `CustomLogic` is an implementation of the IApplicationLogic<T> interface, and it will be executed 
when your application is **called without a command**.

```C#
internal class CustomLogic : IApplicationLogic<MyArgs>
{
   public async Task ExecuteAsync(MyArgs arguments, CancellationToken cancellationToken)
   {
      // do something with the parameters
      await ProcessFileAsync(arguments.Path);
   }
}
```

### Inline application logic