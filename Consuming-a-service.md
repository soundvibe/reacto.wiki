    DiscoverableServices.execute(Command.create("makeDemo"), serviceDiscovery)
    	.subscribe(event -> System.out.println(event.name));