### 1. The CommandAttribute

Decorating a property with the CommandAttribute looks like this.
``` C#
      [Command("Detete", "d")]
      public DeleteCommand Detete { get; set; }
``` 
The type of the command must implement the ICommand or ICommand<T> interface otherwise you will get an error. 
 


For the other available attributes see the [[argument attributes|ArgumentAttributes]] page