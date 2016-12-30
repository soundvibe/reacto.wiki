```java
    Vertx vertx = Vertx.vertx();
    ServiceDiscovery serviceDiscovery = ServiceDiscovery.create(vertx);
    DiscoverableService discoverableService = new DiscoverableService(serviceDiscovery);
    VertxServer server = new VertxServer(
        new ServiceOptions("myService", "my-service/", "0.1", discoverableService), 
        Router.router(vertx), 
        vertx.createHttpServer(new HttpServerOptions().setPort(8282), 
        CommandRegistry.of("makeDemo", cmd -> Observable.just(Event.create("demoCreated")));

    server.start()
        .subscribe(httpServer -> System.out.println("Server successfully started on " + httpServer.actualPort() + " port));
```