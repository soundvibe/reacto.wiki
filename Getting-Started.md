
```java
public class Client {
    public static void main(String[] args) {
         CommandExecutors.webSocket(Nodes.ofMain("http://localhost:8080/greet"))
             .execute(Command.create("sayHello", Pair.of("param", "Hello, ")))
             .map(event -> event.get("answer"))
             .subscribe(text -> System.out.println(text)); //prints Hello, World!
    }
}

public class Server{
    public static void main(String[] args) {
        CommandRegistry commands = CommandRegistry.of("sayHello", cmd -> 
            Observable.just(Event.create("clientGreeted", Pair.of("answer", cmd.get("param") + "World!"))));

        Server server = new VertxServer(Router.router(vertx), vertx.createHttpServer(new HttpServerOptions()
                .setPort(8080)), "greet/", commands);
        server.start();
    }
}
```