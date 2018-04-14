### 1. The IndexedArgumentAttribute

Decorating a property with the IndexedArgumentAttribute looks like this.
``` C#
      [IndexedArgument(0)]
      [Argument("SourceFile", "s", Required = true)]
      public string SourceFile { get; set; }
``` 