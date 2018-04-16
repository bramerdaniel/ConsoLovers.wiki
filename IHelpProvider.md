## The IHelpProvider interface

The IHelpProvider is can be used to customize the look of the help or even to generate your own one.
There is an already exising implementation, the `TypeHelpProvider` that will in most case be enought to derive from.

This class offers some handy methods to overwrite without having to do the whole formatting work on your own.
To indicat the class that implements the `IHelpProvider` interface you have to use the `HelpTextProviderAttribute` on the arguments class, and pass type of the implementation. In the XCopy sample this is the same as the argument class itselfe. 

```C#
   [HelpTextProvider(typeof(XCopyArguments))]
   public class XCopyArguments : TypeHelpProvider
   {
      public override void WriteTypeHeader(TypeHelpRequest helpRequest)
      {
         Console.WriteLine(" ╔══════════════════════════╗");
         Console.WriteLine(" ║  XCOPY ARGUMENT HELP     ║");
         Console.WriteLine(" ╚══════════════════════════╝");
         Console.WriteLine();
      }

      public override void WriteTypeFooter(TypeHelpRequest helpRequest)
      {
         Console.WriteLine();
         Console.WriteLine("►───────────────────────────────────────────────────────────────────────────◄");
      }
      .
      .
      . 
    }
```
This would make the the help look like this:

![CustomHelpProvider](Images/CustomHelpProvider.png)

