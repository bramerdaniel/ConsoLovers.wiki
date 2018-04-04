The ConsoleApplicationManager class is used to start and configure (using a bootstrapper) your application logic from the entry point of your console application.

This could look something like this:
```C#
      private static void Main(string[] args)
      {
            ConsoleApplicationManager.For<TheApplication>()
            .SetWindowWidth(150)
            .SetWindowHeight(40)
            .Run(args);
      }
```
The class 'TheApplication' must inherit from the 'IApplication' or 'IApplication&lt;T&gt;' interface, otherwise you will get an exception because the 'ConsoleApplicationManager' does not know what to do.

To make life realy simple, we use the 'ConsoleApplicationWith&lt;T&gt;' class as base class in our sample.
So implemementing the 'TheApplication' class would look like this.   
```C#
   public class TheApplication : ConsoleApplicationWith<TheArguments>
   {
      public TheApplication(ICommandLineEngine commandLineEngine)
         : base(commandLineEngine)
      {
      }

      public override void RunWith(TheArguments arguments)
      {
         if (arguments.WaitForDebugger)
            Console.ReadLine();
         
         Console.WriteLine("Doing some hard stuff");
      }
   }
```
**NOTE** You have already left this ugly static context of the main method, and are ready to write clean code here ! 