In most of the cases, a consle application that takes arguments would benefit from a help.
Even if you are the author of the application, remembering the name and meaning of the parameters seams impossible for me.

This is where the toolkit realy shines and does most of the work for you.

In order to have a generated help you have to do two things.

1. Declare a command property of type [HelpCommand](https://github.com/bramerdaniel/ConsoLovers/blob/bc574bdc7ca6f1b86d1de709496feb4cd26834db/src/Core/ConsoLovers.ConsoleToolkit.Core/Help/HelpCommand.cs) in your arguments class and apply the [[CommandAttribute|CommandAttribute]] to it.
This looks typically something like this:

```C#
      [Command("Help", "h", "?")]
      [HelpText("Displays the help you are watching at the moment.", "None")]
      public HelpCommand Help { get; set; }
```
**NOTE** This is not really required. If you don't want to work with commands you can have a look at the [ICommadLineEngine](https://github.com/bramerdaniel/ConsoLovers/blob/master/src/ConsoLovers.ConsoleToolkit.Core/CommandLineArguments/ICommandLineEngine.cs) interface. That provides the methods the [HelpCommand](https://github.com/bramerdaniel/ConsoLovers/blob/master/src/ConsoLovers.ConsoleToolkit.Core/CommandLineArguments/HelpCommand.cs) used for printing the help on the console.

2. Decorate all properties in your argument classes with the HelpTextAttribute (and the DetailedHelpTextAttribute if wanted). This can be done for all argument classes (the root class defining the commands, and all the command argument classes as well) 

```C#
   public class Commands 
   {
      [Command("copy", "c")]
      [HelpText("Copies the source to the destination.")]
      public CopyCommand Copy{ get; set; }

      [Command("move", "m")]
      [HelpText("Moves the given source to the destination.")]
      public MoveCommand Move{ get; set; }

      [Command("delete", "d")]
      [HelpText("Deletes the given path.")]
      public DeleteCommand Delete{ get; set; }

      [Command("Help", "h" ,"?")]
      [HelpText("Displays the help you are watching at the moment.", "None")]
      public HelpCommand Help { get; set; }

      [Option("Wait", "w")]
      [HelpText("Waits for key press after the executed command has finished", "None")]
      public bool Wait { get; set; }
   }
```

Now start you application using one of the defined help command identifiers.
> XCopyApp.exe -?

You should allready see a help like this.

![XCopyApplication](Images/SimpleHelp.png)

# Help for command arguments

If you are creating an application using commands, like we did in the sample above, 
it would of course be helpful to get support for the arguments of e.g. the copy command as well.  
Fortunately the console toolkit supports this as well. 

For getting the detailed help of an argument or the help of a command just applend it in the help request.

> XCopyApp.exe -copy -?

The result would look like this:

![CopyCommandHelp](Images/CopyCommandHelp.png)

If an argument of a command has specified a [[DetailedHelpText|DetailedHelpTextAttribute]] you can even go one step further and call the help like this:

> XCopyApp.exe -copy -sourcefile -?

This would display the content of the detailed help text.

# Customize an argument

The [ICustomizedHeader](https://github.com/bramerdaniel/ConsoLovers/blob/bc574bdc7ca6f1b86d1de709496feb4cd26834db/src/Core/ConsoLovers.ConsoleToolkit.Core/Help/ICustomizedHeader.cs) and [ICustomizedFooter](https://github.com/bramerdaniel/ConsoLovers/blob/bc574bdc7ca6f1b86d1de709496feb4cd26834db/src/Core/ConsoLovers.ConsoleToolkit.Core/Help/ICustomizedFooter.cs) interfaces can be implemented by the arguments class to provide a header and a footer.
That way you can explain more details about what the command is doing, and how it can/shoud be used
