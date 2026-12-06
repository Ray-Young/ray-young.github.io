---
layout: post
title: "Dependency Injection with Google Guice"
date: 2017-06-15
comments: true
tags: [Design Pattern, Java]
---

Dependency injection (DI) means that an object receives the dependencies it needs from outside, instead of constructing them itself. This makes object creation easier to change and can make classes simpler to test.

## Constructor injection

`TicketService` needs a `Ticket`. With constructor injection, that requirement is explicit:

```java
public class TicketService {
    private final Ticket ticket;

    @Inject
    public TicketService(Ticket ticket) {
        this.ticket = ticket;
    }
}
```

The `Ticket` class represents the dependency. In a real application, its constructor might take the configuration or collaborators it needs rather than performing hidden network or disk work during construction.

## Compare a factory

A service could create its own dependency through a factory:

```java
public class TicketService {
    private final Ticket ticket = TicketFactory.getInstance();
}
```

This couples `TicketService` to the factory and makes it harder to substitute a different `Ticket` implementation in a test. Constructor injection moves that choice to the caller or dependency-injection container.

## Create objects with Guice

Guice can provide the constructor dependency and build the service. A module can also define a scope or bind an interface to an implementation:

```java
public class TicketModule extends AbstractModule {
    @Override
    protected void configure() {
        bind(Ticket.class).in(Singleton.class);
    }
}
```

Then request an instance from an injector:

```java
Injector injector = Guice.createInjector(new TicketModule());
TicketService ticketService = injector.getInstance(TicketService.class);
```

The injector resolves `TicketService`'s constructor dependency. This is useful when an application has many dependencies or needs configurable implementations; DI does not automatically make object creation cheaper, but it can make wiring and testing more manageable.

See the [Guice documentation][1] for more information.

[1]: https://github.com/google/guice/wiki
