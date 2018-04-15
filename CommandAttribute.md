### 1. The CommandAttribute

Decorating a property with the CommandAttribute looks like this.

``` C#
[Command("detete", "d")]
public DeleteCommand Detete { get; set; }
``` 

Using this CommandAttribute is required if an application should be able to perform multiple different action by passing different arguments.
If one of the defined commands should be used as default (without the usage of one of its identifiers)
set the 'IsDefaultCommand' property to true.

``` C#
[Command("copy", "c", IsDefaultCommand = true)]
[HelpText("Copies the source to the destination.")]
public CopyCommand Copy { get; set; } 
``` 

For more details how to implement an application using commands see the [[Commands|Commands]] page.

For the other available attributes see the [[argument attributes|ArgumentAttributes]] page