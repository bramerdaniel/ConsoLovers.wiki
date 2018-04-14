### 1. The IndexedArgumentAttribute

Decorating a property with the IndexedArgumentAttribute looks like this.
``` C#
      [IndexedArgument(0)]
      [Argument("SourceFile", "s", Required = true)]
      public string SourceFile { get; set; }
``` 
The IndexedArgumentAttribute can be applied additionally to the ArgumetAttribute or as stand alone attribute. 

This can be used if you don't want to make it necessary for the user of your application to use the parameter name in every call.
E.g. if your application can copy a file from parameter 'Source' to 'Destination' you probably want to call it like this:

> mycopy.exe "C:\temp\anyFile.txt" "D:\dest\anyFile.txt" 

For the other available attributes see the [[argument attributes|ArgumentAttributes]] page