The [main NuGet package](https://www.nuget.org/packages/Dapper.FastCrud/) contains the .NET 4.5 and 4.6 DLLs, one of which being installed based on the target framework of your project. 

For .NET 4.5, the package has a dependency on ``StringInterpolationBridge``, which contains the polyfills required when using string interpolation with the C# 6 compiler in VS2015. The reason why the polyfills were not directly included in the library is to avoid clashes with other libraries that sooner or later will make use of them as well.


The T4 template, included in a [separate NuGet package](https://www.nuget.org/packages/Dapper.FastCrud.ModelGenerator/), can be used to automatically generate the entities from on a ``LocalDb`` or ``SQL Server`` database. More details can be found in the [[entity registration|Entity Registration]] section of this wiki.