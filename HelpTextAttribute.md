### The HelpTextAttribute

Decorating a property with the HelpTextAttribute looks like this.
``` C#
      [Argument("DestinationFile", "d", Required = true)]
      [HelpText("This is the path the file should be copied to.")]
      public string DestinationFile { get; set; }
``` 
The HelpTextAttribute has three properties that can be set. 

The first one is the `string Description { get; set; }` which contains the unlocalized help text that gets diplayed when the help is printed.

The second one is the `int Priority { get; set; }` which is use for sorting the properties before they are written to the console. This **higher** the priority value is, the **further up** the properties help text will be written.

The third one is the `string ResourceKey { get; set; }` which can be set to set to a resource key from your local resources. This would it make possible to create a localitzed help (if this is required for a console application)

An argument class providing help text could look like this

``` C#
   public class CopyCommandArgs
   {
      [Argument("DestinationFile", "d", Required = true)]
      [HelpText("The path to the destination the file should be copied to.", nameof(Properties.Resources.DestinationFileHelpText), Priority = 100)]
      public string DestinationFile { get; set; }

      [Argument("SourceFile", "s", Required = true)]
      [HelpText("The path to the file that should be copied", nameof(Properties.Resources.SourceFileFileHelpText), Priority = 10)]
      public string SourceFile { get; set; }
   }
``` 

To create a more detailed help see [[DetailedHelpTextAttribute|DetailedHelpTextAttribute]] or the [[IHelpProvider|IHelpProvider]] interface.