## Consuming a service using provided dynamic types (Command and Event)
```java
Vertx vertx = Vertx.vertx();
ServiceRegistry services = new ReactoServiceRegistry(ServiceDiscovery.create(vertx), new JacksonMapper(Json.mapper));

services.execute(Command.create("makeDemo"))
    .subscribe(event -> System.out.println(event.name));
```
## Consuming a service in type safe way
```java
Vertx vertx = Vertx.vertx();
ServiceRegistry services = new ReactoServiceRegistry(ServiceDiscovery.create(vertx), new JacksonMapper(Json.mapper));

services.execute(new MakeDemo("Hello, World!"), DemoMade.class)
    .subscribe(demoMade -> System.out.println(demoMade.name)); //prints Hello, World!
```
Reacto protects you from calling incompatible commands. `CannotDiscoverService` exception will be emitted from Observable if incompatible command or event has been executed.

