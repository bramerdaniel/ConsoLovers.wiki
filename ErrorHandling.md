# Error handling

If your application logic throws an exception e.g. during the execution of a command the application will crash as well.  
To make the error handling a bit more comfortable there is a simple exception handling supported by the toolkit.

To avoid unhandled crashes just implement the `IExceptionHandler` in your application.
This is not required when you derive from 'ConsoleApplication' because this class already derives from `IExceptionHandler`.

In the `HandleException` you can check for known exceptions an e.g. terminate your application with some special return code. See the sample below

```C#
      public override bool HandleException(Exception exception)
      {
         if (exception is FileNotFoundException)
            Environment.Exit(-1);

         if (exception is PathTooLongException)
            Environment.Exit(-2);

         // e.g. do some logging for unknown exceptions...
         Environment.Exit(666);
         return true;
      }
```