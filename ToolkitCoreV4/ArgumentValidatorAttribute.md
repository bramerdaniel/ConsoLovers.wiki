
The ArgumentValidatorAttribute can be used to specify a type that implements the `IArgumentValidator<T>` interface.
```C#
      [Argument("SourceFile", "s", Required = true)]
      [ArgumentValidator(typeof(PathIsRootedValidator))]
      public string SourceFile { get; set; }
```
Done so, this class will be called when the argument is assigned to the property with the value that should be validated.  
I our case let's asume we don't want to support relative paths. The validator would look like so:

```C#
   public class PathIsRootedValidator : IArgumentValidator<string>
   {
      public void Validate(string value)
      {
         if (!Path.IsPathRooted(value))
            throw new CommandLineArgumentValidationException("Relative paths are not supported.");
      }
   }
```
If the validation should fail, just throw a `CommandLineArgumentValidationException` with the appropriate message.
