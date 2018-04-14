### 1. The CommandAttribute

Decorating a property with the CommandAttribute looks like this.
``` C#
[Command("Detete", "d")]
public DeleteCommand Detete { get; set; }
``` 
The type of the command property must implement the ICommand or ICommand&lt;T&gt; interface otherwise you will get an error. 
The implementation in our sample (including the arguments class) would look like this:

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

For the other available attributes see the [[argument attributes|ArgumentAttributes]] page