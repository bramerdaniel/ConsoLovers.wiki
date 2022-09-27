# Welcome to the ConsoLovers wiki for version 4.0.0!

As mentioned in the readme, the ConsoLovers.ConsoleToolkit is a set of tools to speed up and simplify the work of creating a console application. Let's take a closer look on it's funtions.

The [ConsoLovers.Toolkit.Core](https://www.nuget.org/packages/ConsoLovers.ConsoleToolkit.Core/) package was the result of extracting all possible functions form the [ConsoLovers.Toolkit V4.0](https://www.nuget.org/packages/ConsoLovers.ConsoleToolkit/4.0.1), to make them available for .Net Standard 2.0 applications. This basically means that all functions that required PInvoke stuff stayed in the [ConsoLovers.Toolkit](https://www.nuget.org/packages/ConsoLovers.ConsoleToolkit/5.0.0-rc1) package, and all the other stuff was moved to the he [ConsoLovers.Toolkit.Core](https://www.nuget.org/packages/ConsoLovers.ConsoleToolkit.Core/) package.

**Here is an overview what functions/classes are in the two packages.**

***
## [The ConsoLovers.Toolkit.Core](https://www.nuget.org/packages/ConsoLovers.ConsoleToolkit.Core/)

For parsing command line arguments and impementing your application logic there are some helpfull classes. 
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

# The `ConsoleApplication<T>`

<a name="top" />
The `ConsoleApplication&lt;T&gt;` class is the class you should use as base class for your application logic where T is the type of the class that contain the definitions of the command line arguments, your application supports.

So let's asume we want to create an application that can perform some basic file operations like the 'xcopy' program can.
The operations are copy, move and delete.

Lets create the required inftastructure classes together, starting at the application logic.

```C#
   public class XCopyApplication : ConsoleApplication<XCopyArguments>
   {
      public TheApplication(ICommandLineEngine commandLineEngine)
         : base(commandLineEngine)
      {
      }

      public override void RunWith(XCopyArguments arguments)
      {
         if (arguments.Copy)
         { 
             // Do the real copy from the passed arguments...
             Copy(arguments);
         }
         else if(arguments.Move)
         {
             // Do the real move from the same arguments...
             Move(arguments);
         }
         else if(arguments.Delete)
         {
             // Do the real delete from the move/copy arguments. Can this be good ?
             Delete(arguments);
         }
  
         throw Exception(...);
      }
   }
```
This could be the first approach and it is totaly valid to do it like this. In this case, the 'XCopyArguments' class would have to defne the three used properties we used in the 'RunWith' method and some variables to pass the required paths (e.g. for copying the file from a 'source' to a 'destination')

The minimal definition of the 'XCopyArguments' class would look like this:

```C#
   internal class XCopyArguments
   {
      [Option("Copy")]
      public bool Copy { get; set; }

      [Option("Move")]
      public bool Move { get; set; }

      [Option("Delete")]
      public bool Delete { get; set; }

      [Argument("Source")]
      public string Source { get; set; }

      [Argument("Destination")]
      public string Destination { get; set; }
   }
```
For more details about the available attributes that can be used see the [[argument attributes page|ArgumentAttributes]].

But what comes next ? Check out one of the following toppics:

 - [[Configure and run the application using the ConsoleApplicationManager|V4-ConsoleApplicationManager]] 
 - [[Better separation of concerns by using Commands|Commands]]
 - [[Support for automatic argument help generation|ArgumentHelp]]
 - [[Error handling|ErrorHandling]]

Back to [top](#top) 


# Commands

### Why should you use commands

Working with commands makes the written code much cleaner because every commad does only get the arguments it cares about  and the dependencies it realy requires. This is the reason why you autmatically get a better separation of concerns.

### Implementation

1. Create a command class that implements the ICommand or ICommand&lt;T&gt; interface. I personally always use the following naming convetion:

 - The command class ends with 'Command' 
 - The argument class is named &lt;CommandName&gt; + Args.
 
``` C#
public class DeleteCommand : ICommand<DeleteCommandArgs>
{
   public void Execute()
   {
      File.Delete(Arguments.Path);
   }

   public DeleteCommandArgs Arguments { get; set; }
}

public class DeleteCommandArgs
{
   [Argument("Path", Required = true)]
   public string Path { get; set; }
}
``` 
2. Create a property of this class in your application arguments and apply the [[CommandAttribute|CommandAttribute]] to it.

``` C#
[Command("detete", "d")]
public DeleteCommand Detete { get; set; }
``` 
Now the application is ready to use the command with its defined identifiers.

### Usage 

The usage of an application that is defining commands looks like this:

> XCopyApp.exe -copy source="C:\temp" destination="D:\temp" 

> XCopyApp.exe -delete path="C:\temp" 

Asuming that the 'copy command' has set its `IsDefaultCommand` property to true, you could also use it like 

> XCopyApp.exe source="C:\temp" destination="D:\temp"

### Help
The usage of commands makes the itegrated help system even more powerfull that with arguments only.  
See [[argument help page |ArgumentHelp]] for more details.

# Error handling

If your application logic throws an exception e.g. during the execution of a command the application will crash as well.  
To make the error handling a bit more comfortable there is a simple exception handling supported by the toolkit.

To avoid unhandled crashes just implement the `IExceptionHandler` in your application.
This is not required when you derive from 'ConsoleApplication' because this class already derives from `IExceptionHandler`.

In the `HandleException` you can check for known exceptions an e.g. terminate your application with some special return code. See the sample below

```C#
      public override bool HandleException(Exception exception)
      {
         if (exception is FileNotFoundException)
            Environment.Exit(-1);

         if (exception is PathTooLongException)
            Environment.Exit(-2);

         // e.g. do some logging for unknown exceptions...
         Environment.Exit(666);
         return true;
      }
```

# Attributes for the argument classes

There are four attributes that derive from 'CommandLineAttribute' at the moment. 
All of them can be used to decorate a property (normal fields are not supported) of your 'argument' class in order to give it a special meaning.
- [[Argument|ArgumentAttribute]]
- [[Option|OptionAttribute]]
- [[IndexedArgument|IndexedArgumentAttribute]]
- [[Command|CommandAttribute]]

Additionally there are some attributes that can be used to modify the behavior of the toolkit when is processes one of the defined arguments. The listed attributes are used for an automatic help genetation and validation.
- [[HelpTextAttribute|HelpTextAttribute]]
- [[DetailedHelpTextAttribute|DetailedHelpTextAttribute]]
- [[ArgumentValidatorAttribute|ArgumentValidatorAttribute]]


## [The ConsoLovers.Toolkit](https://www.nuget.org/packages/ConsoLovers.ConsoleToolkit/)

 - [[ConsoleMenu|ConsoleMenu]] 
    The ConsoleMenu is a fully functional menu/tree with keyboard and mouse navigation

 - [[InputBox|InputBox]]
    The InputBox is a helper class to get type safe input from the user and supports a password mask

***
