```java
    Vertx vertx = Vertx.vertx();
    DiscoverableService discoverableService = new DiscoverableService(ServiceDiscovery.create(vertx));

    discoverableService.execute(Command.create("makeDemo"))
    	.subscribe(event -> System.out.println(event.name));
```