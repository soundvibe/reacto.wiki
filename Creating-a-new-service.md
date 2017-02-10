TODO: update

## We can also register type safe command processors when creating a service
```java
Vertx vertx = Vertx.vertx();
JacksonMapper mapper = new JacksonMapper(Json.mapper);
ServiceRegistry serviceRegistry = new ReactoServiceRegistry(ServiceDiscovery.create(vertx), mapper);
Server server = new VertxServer(
    new ServiceOptions("myService", "my-service/", "0.1"), 
    Router.router(vertx), 
    vertx.createHttpServer(new HttpServerOptions().setPort(8282)), 
    CommandRegistry.ofTyped(MakeDemo.class, //class of the command of our domain type
            DemoMade.class, //class of the domain event
            makeDemo -> Observable.just(new DemoMade(makeDemo.name)), //we provide function which will be executed when command is found
            mapper //mapper interface
    ).and("makeDemo", //we add another command with the name of the default command type
           cmd -> Observable.just(Event.create("demoCreated")), //implementation function
    serviceRegistry);

server.start()
    .subscribe(httpServer -> System.out.println("Server successfully started on " + httpServer.actualPort() + " port));
```
### Notes
After starting the server, commands will be automatically registered in the service registry and will be available to use by other services. 
Also, service discovery records will be automatically updated with the service status.