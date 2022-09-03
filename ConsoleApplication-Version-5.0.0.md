```C#
   static void Main()
   {
      var application = ConsoleApplication.WithArguments<MyArgs>()
         .Run();
   }

   internal class ApplicationArguments
   {
      [Argument("path", "p")]
      internal string Path { get; set; }

      [Option("Wait", "w")]
      public bool Wait { get; set; }

      #endregion
   }
```