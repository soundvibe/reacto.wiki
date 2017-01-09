```java
Vertx vertx = Vertx.vertx();
ServiceRegistry services = new ReactoServiceRegistry(ServiceDiscovery.create(vertx));

services.execute(Command.create("makeDemo"))
    .subscribe(event -> System.out.println(event.name));
```