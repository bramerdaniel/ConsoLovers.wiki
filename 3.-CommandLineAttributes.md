There are four attributes that derive from 'CommandLineAttribute' at the moment. 
All of them can be used to decorate a property (normal fields are not supported) of your 'argument' class
in order to give it a spectial meaning.

### 1. The ArgumentAttribute

Decorating a property with the ArgumentAttribute looks like this.
``` C#
      [Argument("DestinationFile", "d", Required = true)]
      public string DestinationFile { get; set; }
``` 
The ArgumentAttribute indicates that this parameter has a value of type string and it can be set by using the identifiers "DestinationFile" or "d". By setting the 'Required' prooerty to true the 'CommandLineEngine' ensures that this argument is passed, otherwise it will raise an error.   

A call of you application with this parameter would look like this:  
_-destinationfile="some path"_  or _-d:"some path"_

When not changing the defaut behavior of the 'CommandLineEngine' you can allways use the = and the : sign to seperate the identifier from the value. Furthermore the default behavior is not case sensitive, so destinationfile and DestinationFile would both work. This applies for the other 'CommandLineAttribute's as well.

### 2. The OptionAttribute
(comming soon)
### 3. IndexedArgument
(comming soon)
### 4. CommandAttribute
(comming soon)