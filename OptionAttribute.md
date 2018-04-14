### 1. The OptionAttribute

Decorating a property with the OptionAttribute looks like this.
``` C#
      [Option("OverwriteExisting", "x")]
      public bool OverwriteExisting { get; set; }
``` 
Whate the OptionAttribute defines is more a boolean flag that a parameter.
Unlike ArgumentAttributes an OptionAttribute must be of type bool and can not have a default value, because
this would not make sense.

> XCopyApp.exe -source:"C:\temp" -destination:"D:\temp" -overwriteexisting

**NOTE**:
Using this parameter with a value (even if the value is a boolean value) will cause an error. 

> XCopyApp.exe -source:"C:\temp" -destination:"D:\temp" -overwriteexisting=true <img src="https://github.com/bramerdaniel/ConsoLovers/blob/master/src/Documentation/ErrorIcon.png" width="16" height="16" />

For the other available attributes see the [[argument attributes|ArgumentAttributes]] page