Web layer provides access to data with Web API.

**Controller** -- class that contains actions which will be available as HTTP requests handlers. Controller usually contains all needed services as fields which will be filled by constructor. Each controller instantiates on every request, constructor in controller gets services as arguments by dependecy injection. Controllers locates in `Controllers` namespace.

**ViewModel** -- class represents data which will be directly returned as HTTP Response Body. ViewModels contains inside `Models` namespace.


### Dependency injection
The project uses built-in dependency injection in ASP.NET Core. To set up binding is used ConfigureServices method in Startup class. Part of DI bindings is delegated to Infrastructure project.