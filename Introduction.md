Now, when we talk about any microservices library, the first thing that pops up in our mind is the service implementation to meet our business ends and along with that the client support to invoke those services. There exists a lot of features that makes this library pretty awesome and with that it must also be admitted that it is also quite easy to learn and start with.

What we will really try, is to understand the orchestration among different components of this library, which in turn will aid in getting idea about Control Flow while we use this toolkit.

Reacto consists of these modules (additional modules could be implemented quite easily):
* [reacto](https://github.com/soundvibe/reacto) - core library containing all necessary abstractions and logic
* [reacto-vertx](https://github.com/soundvibe/reacto-vertx) - uses Vert.x for Service Publishing and Service discovery along with other features corresponding to [Vert.x](http://vertx.io/)
* [reacto-couchbase-service-registry](https://github.com/soundvibe/reacto-couchbase-service-registry) - reacto service discovery implementation using [Couchbase](https://www.couchbase.com)

The Heart and Soul of this toolkit is centered around two entities:

1. **Commands**: The input to the services hosted.
1. **Events**: The output that the services provide while responding to valid Commands. (Basically Observable of Events)

Now the mapping between these entities, i.e. which command would produce what Stream (Observable) of Events is being maintained by another component known as `CommandRegistry`.
`CommandRegistry` with the help of a Collection maintains the aforementioned mapping. It also contributes to this mapping creation (between command and events) with its various utility methods. One noteworthy component that this Registry uses  is `CommandRegistryMapper`. This utility basically maps `Command` class to any Pojo and also Any Pojo to `Event` class. Using this mapper we can specify any two distinct Pojos to play the role of Command its Corresponding events (Please note we also need to specify a `Function` which will relate these two distinct Pojos i.e. `Function<CommandPojo, Observable<EventPojo>>`).

Once `CommandRegistry` is configured properly we are all set to publish our service.
Publishing services is carried out with another component known as `CommandProcessor` which could be easily embedded into custom implementations, e.g. in reacto-vertx it is used in one of it's http server handlers.

### Service Discovery or Service Registry
Service Registry is the component through which we invoke commands. Implementations are:

1. `VertxServiceRegistry` - uses Service Discovery features from Vert.x
1. `LocalServiceRegistry` - invokes local commands. Can be used in unit and/or integration testing
1. `CouchbaseServiceRegistry` - Service Discovery implementation using Couchbase NoSQL database

One of main responsibilities of `ServiceRegistry` is to find only already published commands, so if someone would try to invoke unpublished command, `CannotDiscoverService` exception is emitted. Also, if `ServiceRegistry` is able to find multiple services, capable of processing given command, it automatically balances the load between them.

