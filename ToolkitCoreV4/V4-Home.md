# Welcome to the ConsoLovers wiki for version 4.0.0!

As mentioned in the readme, the ConsoLovers.ConsoleToolkit is a set of tools to speed up and simplify the work of creating a console application. Let's take a closer look on it's funtions.

The [ConsoLovers.Toolkit.Core](https://www.nuget.org/packages/ConsoLovers.ConsoleToolkit.Core/) package was the result of extracting all possible functions form the [ConsoLovers.Toolkit V4.0](https://www.nuget.org/packages/ConsoLovers.ConsoleToolkit/4.0.1), to make them available for .Net Standard 2.0 applications. This basically means that all functions that required PInvoke stuff stayed in the [ConsoLovers.Toolkit](https://www.nuget.org/packages/ConsoLovers.ConsoleToolkit/5.0.0-rc1) package, and all the other stuff was moved to the he [ConsoLovers.Toolkit.Core](https://www.nuget.org/packages/ConsoLovers.ConsoleToolkit.Core/) package.

**Here is an overview what functions/classes are in the two packages.**

***
## [The ConsoLovers.Toolkit.Core](https://www.nuget.org/packages/ConsoLovers.ConsoleToolkit.Core/)

For parsing command line arguments and impementing your application logic there are some helpfull classes. 
 - [[ConsoleApplicationManager|V4-ConsoleApplicationManager]]
 - [[ConsoleApplication|ConsoleApplication]]
 - [[CommandLineEngine|CommandLineEngine]]
 - [[ArgumentAttributes|ArgumentAttributes]]
***

## [The ConsoLovers.Toolkit](https://www.nuget.org/packages/ConsoLovers.ConsoleToolkit/)

 - [[ConsoleMenu|ConsoleMenu]] 
    The ConsoleMenu is a fully functional menu/tree with keyboard and mouse navigation

 - [[InputBox|InputBox]]
    The InputBox is a helper class to get type safe input from the user and supports a password mask

***
