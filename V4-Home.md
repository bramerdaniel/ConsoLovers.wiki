# Welcome to the ConsoLovers wiki for version 4.0.0!

As mentioned in the readme, the ConsoLovers.ConsoleToolkit is a set of tools to speed up and simplify the work of creating a console application. Let's take a closer look on it's funtions.

The [ConsoLovers.Toolkit.Core](https://www.nuget.org/packages/ConsoLovers.ConsoleToolkit.Core/) package was the result of extracting all possible functions form the [ConsoLovers.Toolkit V4.0](https://www.nuget.org/packages/ConsoLovers.ConsoleToolkit/4.0.1), to make them available for .Net Standard 2.0 applications. This basically means that all functions that required PInvoke stuff stayed in the [ConsoLovers.Toolkit](https://www.nuget.org/packages/ConsoLovers.ConsoleToolkit/5.0.0-rc1) package, and all the other stuff was moved to the he [ConsoLovers.Toolkit.Core](https://www.nuget.org/packages/ConsoLovers.ConsoleToolkit.Core/) package.

**Here is an overview what functions/classes are in the two packages.**

***
## [The ConsoLovers.Toolkit.Core](https://www.nuget.org/packages/ConsoLovers.ConsoleToolkit.Core/)

For parsing command line arguments and impementing your application logic there are some helpfull classes. 
 - [[ConsoleApplicationManager|V4-ConsoleApplicationManager]]
 - [[ConsoleApplication|ConsoleApplication]]
 - [[CommandLineEngine|CommandLineEngine]]
 - [[ArgumentAttributes|ArgumentAttributes]]
***

# The ConsoleApplicationManager

The ConsoleApplicationManager class is used to start and configure your application logic (using a bootstrapper) from the entry point of your console application.

This could look something like this:
```C#
      public static void Main(string[] args)
      {
            ConsoleApplicationManager.For<TheApplication>()
            .SetWindowWidth(150)
            .SetWindowHeight(40)
            .Run(args);
      }
```
The class 'TheApplication' must inherit from the 'IApplication' or 'IApplication&lt;T&gt;' interface, otherwise you will get an exception because the 'ConsoleApplicationManager' does not know what to do.

To make life realy simple, we use the 'ConsoleApplication&lt;T&gt;' class as base class in our sample.
So implemementing the 'TheApplication' class would look like this.   
```C#
   public class TheApplication : ConsoleApplication<TheArguments>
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

The 'RunWith' method gets called when you run your application (with or without command line arguments).
To react on a call that was performed without passing any parameters,(e.g. to provide your own help) you could override the 'RunWithoutArguments' method.
The instance of the 'TheArguments' parameters class will be created and filled with the passed command line parameters.
To make this possible , the definition of the 'TheArguments' class musst provide some additional information about it's properties. See the sample below.

```C#
   internal class TheArguments
   {
      [Argument("Path", "p")]          // The Argument attribute can be used to to mark this property as
      public string Path { get; set; } // an argument that will be set from the command line. 
                                       // usage in call => path="anyValue" or p:"otherValue"

      [Option("WaitForKey", "w")]      // An boolean property could also use the Option attribute to indicate 
      public bool Wait { get; set; }   // that this is a kind of flag.
                                       // usage in call => -WaitForKey or -w
   }
```


## [The ConsoLovers.Toolkit](https://www.nuget.org/packages/ConsoLovers.ConsoleToolkit/)

 - [[ConsoleMenu|ConsoleMenu]] 
    The ConsoleMenu is a fully functional menu/tree with keyboard and mouse navigation

 - [[InputBox|InputBox]]
    The InputBox is a helper class to get type safe input from the user and supports a password mask

***
