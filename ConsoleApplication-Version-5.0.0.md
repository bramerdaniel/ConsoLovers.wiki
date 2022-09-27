# The ConsoleApplication class

The ConsoleApplication class is the start for every application using the ConsoLovers.Toolkit.Core infrastructure.
You use it to configure and lauch your application.

```C#
   static void Main()
   {
      var application = ConsoleApplication.WithArguments<MyArgs>()
         .Run();
   }
```
The MyArgs class is the class that represent the arguments of your application.



```C#
   static void Main()
   {
      var application = ConsoleApplication.WithArguments<MyArgs>()
         .Run();
   }

   internal class MyArgs
   {
      [Argument("path", "p")]
      internal string Path { get; set; }

      [Option("Wait", "w")]
      public bool Wait { get; set; }

      #endregion
   }
```