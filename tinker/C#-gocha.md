## Tips
- `bin` folder is build output, `obj` folder is just temp files.

## SOLID principles
### Dependency injection
- `DependencyInitializer` registers types mapping to interfaces, and returns a container.
- `WebApiConfig` configure exception handlers, json seralizers, http routing, perf tracking, action tracking, and `HttpControllerActivator`. 
  - ```config.Services.Replace(typeof(IHttpControllerActivator), new HttpControllerActivator(DependencyInitializer.Container));```
- `Startup.cs` -> `WebApiConfig` -> `HttpControllerActivator` -> `container`.
  - `Startup` class the ultimate *starting point where dependencies are injected*.

### How are each part testable?
- Controllers e.g. `SolutionController` depends on `ISolutionService`
- Exception handling, e.g. handlers provide error response and logger logs the information, they both can be tested.
- Filters are classes that are executed when before&after a request is processed. Then only depend on the `HttpActionContext`. It is IOC -- the framework has the control and decide when to execute the filters.
- Request classes and context classes. These are data classes. Context contains request. Context is created in controllers.
- Providers depend on proxies. Providers are thus testable. Proxies deal with the real I/O. j
- Services depend on providers. Why do we need two level in-direction, i.e. service -> provider -> proxy?
  - A service could have multiple providers, based on configuration. 
  - A provider has business logic and IO. Proxy wraps the IO so that the business logic part is testable.

- Does each controller instance run within a thread? or process?