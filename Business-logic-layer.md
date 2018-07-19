Business logic structured by Services. In root of `BLL` project Services interfaces are located. Web project must depend only on this interfaces. Implementations of each interface locates in `Implementation` namespace. Each service contains instance of IUnitOfWork and use it for manipulate any data.

**Service** -- part of business logic which in general is used for one DTO type or for several logical related DTOs. All services represented as interfaces in `BLL` namespace and implementations in `Implementation` namespace.

**DictionaryService** -- returns Dictionary which will be used for dropdown lists or something like, for example payment type for group, available cities for group etc. Key is id of item(for example city id) value is name(for example name of city).

**Enum** -- `enum` represents data from small tables will not be changed. They serve to restrict to range some values in DTO contains in `Enums` namespace.

**DTO** -- grouped data contains related information, in usually it is a business entities, like Group or Student. DTO contain data in fields, with minimum nesting or complicated relations in data.

![Detailed structure image](https://raw.githubusercontent.com/tnikolaiev/Dp-133-.Net/master/Documentation/Images/ServiceClassDiagram.png)