```java
Vertx vertx = Vertx.vertx();
ServiceRegistry serviceRegistry = new ReactoServiceRegistry(ServiceDiscovery.create(vertx));
VertxServer server = new VertxServer(
    new ServiceOptions("myService", "my-service/", "0.1"), 
    Router.router(vertx), 
    vertx.createHttpServer(new HttpServerOptions().setPort(8282)), 
    CommandRegistry.of("makeDemo", cmd -> Observable.just(Event.create("demoCreated")),
    serviceRegistry);

server.start()
    .subscribe(httpServer -> System.out.println("Server successfully started on " + httpServer.actualPort() + " port));
```