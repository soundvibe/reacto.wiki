TODO: update 

## Consuming a service using provided default types (Command and Event)
```java
Vertx vertx = Vertx.vertx();
ServiceRegistry services = new ReactoServiceRegistry(ServiceDiscovery.create(vertx), new JacksonMapper(Json.mapper));

services.execute(Command.create("makeDemo"))
    .subscribe(event -> System.out.println(event.name));
```
## Consuming a service using your own command and event types in type safe way
```java
Vertx vertx = Vertx.vertx();
ServiceRegistry services = new ReactoServiceRegistry(
    ServiceDiscovery.create(vertx), 
    new JacksonMapper(Json.mapper) //to use any other mapper we just need to implement an interface
);

services.execute(
    new MakeDemo("Hello, World!"), //we are creating our own MakeDemo class which represents the command 
    DemoMade.class //we are providing event class we will be subscribing to
).subscribe(demoMade -> System.out.println(demoMade.name)); //prints Hello, World!
```
### Notes
Reacto protects you from calling incompatible commands. `CannotDiscoverService` exception will be emitted from Observable if incompatible command or event has been executed.

