Business logic structured by Services. In root of BLL project Services interfaces are located. Web project must depend only on this interfaces. Implementations of each interface locates in `Implementation` namespace.
`Enums` namespace contains enums which serves to restrict to range some values in DTO.

**Service** -- part of business logic which in general is used for one DTO type or for several logical related DTOs.