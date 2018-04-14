### 1. The CommandAttribute

Decorating a property with the CommandAttribute looks like this.
``` C#
      [Command("Detete", "d")]
      public DeleteCommand Detete { get; set; }
``` 

For the other available attributes see the [[argument attributes|ArgumentAttributes]] page