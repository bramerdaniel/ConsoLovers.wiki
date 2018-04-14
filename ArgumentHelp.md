# Command line help

In most of the cases, a consle application that takes arguments would benefit from a help.
Even if you are the author of the application, remembering the name and meaning of the parameters seams impossible for me.

This is where the toolkit realy shines and does most of the work for you.

In order to have a generated help you have to do two things.

1. Declare a command property of type [HelpCommand](https://github.com/bramerdaniel/ConsoLovers/blob/master/src/ConsoLovers.ConsoleToolkit.Core/CommandLineArguments/HelpCommand.cs) in your arguments class.
This looks typically something like this:

```C#
      [Command("Help", "h", "?")]
      [HelpText("Displays the help you are watching at the moment.", "None")]
      public HelpCommand Help { get; set; }
```