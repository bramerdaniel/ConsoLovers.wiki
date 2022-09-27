## Start the application execution

The ConsoleApplication class is the start for every application using the ConsoLovers.Toolkit.Core infrastructure.
You use it to configure and lauch your application.

```C#
public static async Task Main()
{
   await ConsoleApplication.WithArguments<CustomArgs>()
      .UseApplicationLogic(typeof(CustomLogic))
      .RunAsync();
}
```

## The application arguments

The `CustomArgs` class is the class that represent the arguments of your application. 


```C#
   internal class CustomArgs
   {
      [Argument("path", "p")]
      internal string Path { get; set; }

      [Option("Wait", "w")]
      internal bool Wait { get; set; }
   }
```
This is the only thing you have to do to setup your command line argumens. 
The toolkit will parse the passed arguments, and map them to an instance of your argument class.
During the execution, this instance will be passed to the processing component.

## The application logic

The `CustomLogic` is an implementation of the IApplicationLogic<T> interface, and it will be executed 
when your application is **called without a command**.

```C#
internal class CustomLogic : IApplicationLogic<CustomArgs>
{
   public async Task ExecuteAsync(CustomArgs arguments, CancellationToken cancellationToken)
   {
      // do something with the parameters
      await ProcessFileAsync(arguments.Path);
   }
}
```

## Inline application logic