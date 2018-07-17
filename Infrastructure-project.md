### Logging proxies
Infrastructure layer contains logging proxies for services. They logs all calls of public service methods. 
Each service has his logging proxy. All proxies derives from `ServiceLogProxy` class, it has inner service(now it is a real service, but it can be another proxy with real service inside) and logger will be used to log method calls.

`ServiceLogProxy` provides protected method `LogBegin` and `LogEnd` which must be placed before and after inner service call.

### Dependecy injection
Binding of BLL services placed in `ServiceBinder` static class. It contains `BindServices` method which binds all BLL service interfaces to implementation. It binds all services to logging proxies with real services inside.