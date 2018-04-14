### 1. The OptionAttribute

Decorating a property with the OptionAttribute looks like this.
``` C#
      [Option("OverwriteExisting", "x")]
      public bool OverwriteExisting { get; set; }
``` 
Whate the OptionAttribute defines is more a boolean flag that a parameter.
This can be additionally applied to other parameters.

Unlike ArgumentAttributes an OptionAttribute must be of type bool and can not have a default value, because
this would not make sense.


> XCopyApp.exe -source:"C:\temp" -destination:"D:\temp" -overwriteexisting

**NOTE**:
Using this parameter with a value (even it the value is a boolean value) will cause an error. 

![ErrorIcon](https://github.com/github/markup)> XCopyApp.exe -source:"C:\temp" -destination:"D:\temp" -overwriteexisting=true