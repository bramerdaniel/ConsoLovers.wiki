<a name="top" />
The `ConsoleApplication&lt;T&gt;` class is the class you should use as base class for your application logic where T is the type of the class that contain the definitions of the command line arguments, your application supports.

So let's asume we want to create an application that can perform some basic file operations like the 'xcopy' program can.
The operations are copy, move and delete.

Lets create the required inftastructure classes together, starting at the application logic.

```C#
   public class XCopyApplication : ConsoleApplication<XCopyArguments>
   {
      public TheApplication(ICommandLineEngine commandLineEngine)
         : base(commandLineEngine)
      {
      }

      public override void RunWith(XCopyArguments arguments)
      {
         if (arguments.Copy)
         { 
             // Do the real copy from the passed arguments...
             Copy(arguments);
         }
         else if(arguments.Move)
         {
             // Do the real move from the same arguments...
             Move(arguments);
         }
         else if(arguments.Delete)
         {
             // Do the real delete from the move/copy arguments. Can this be good ?
             Delete(arguments);
         }
  
         throw Exception(...);
      }
   }
```
This could be the first approach and it is totaly valid to do it like this. In this case, the 'XCopyArguments' class would have to defne the three used properties we used in the 'RunWith' method and some variables to pass the required paths (e.g. for copying the file from a 'source' to a 'destination')

The minimal definition of the 'XCopyArguments' class would look like this:

```C#
   internal class XCopyArguments
   {
      [Option("Copy")]
      public bool Copy { get; set; }

      [Option("Move")]
      public bool Move { get; set; }

      [Option("Delete")]
      public bool Delete { get; set; }

      [Argument("Source")]
      public string Source { get; set; }

      [Argument("Destination")]
      public string Destination { get; set; }
   }
```
For more details about the available attributes that can be used see the [[argument attributes page|ArgumentAttributes]].

But what comes next ? Check out one of the following toppics:

 - [[Configure and run the application using the ConsoleApplicationManager|V4-ConsoleApplicationManager]] 
 - [[Better separation of concerns by using Commands|Commands]]
 - [[Support for automatic argument help generation|ArgumentHelp]]
 - [[Error handling|ErrorHandling]]

Back to [top](#top) 


