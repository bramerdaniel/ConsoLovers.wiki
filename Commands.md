# Commands
 
### Why should you use commands

Working with commands makes the written code much cleaner because every commad does only get the arguments it cares about  and the dependencies it realy requires. This is the reason why you autmatically get a better separation of concerns.

### Implementation

1. Create a command class that implements the ICommand or ICommand&lt;T&gt; interface. I personally allways use a naming convetion. 
 - The command class ends with 'Command' 
 - The argument class has the same name ending with 'Args'.
 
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

### Usage 

The usage of an application that is defining multiple commands looks like this:

> XCopyApp.exe -copy source="C:\temp" destination="D:\temp" 

> XCopyApp.exe -delete path="C:\temp" 

Asuming that the 'copy command' has set its `IsDefaultCommand` property to true, you could also use it like 

> XCopyApp.exe source="C:\temp" destination="D:\temp"



For the other available attributes see the [[argument attributes|ArgumentAttributes]] page