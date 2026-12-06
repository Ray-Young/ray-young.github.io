---
layout: post
title: "Google Guice: Modules and Bindings"
date: 2017-07-30
comments: true
tags: [Guice]
---

In my [previous post][1], I introduced dependency injection and why I used Guice. This note looks at the module that tells Guice how to resolve dependencies.

## Define a module

A Guice module extends `AbstractModule` and configures bindings in `configure()`:

```java
public class ApplicationModule extends AbstractModule {
    private final Settings settings;

    public ApplicationModule(Settings settings) {
        this.settings = settings;
    }

    @Override
    protected void configure() {
        bind(Service.class).to(ServiceImpl.class);
        bind(Settings.class).toInstance(settings);
        install(new StorageModule());
        install(new AuditModule());
        requireBinding(AuditLogger.class);
    }
}
```

The constructor receives the `settings` instance that the module provides. The binding methods serve different purposes:

- `bind(Service.class).to(ServiceImpl.class)` maps a type to an implementation.
- `bind(Settings.class).toInstance(settings)` supplies a particular object instance.
- `install(new StorageModule())` includes bindings defined by another module.
- `requireBinding(AuditLogger.class)` declares that another installed module must provide that binding.

For a class binding, specify its scope separately when needed:

```java
bind(ServiceImpl.class).in(Singleton.class);
```

`toInstance(SomeClass.class)` does not declare a singleton class binding; `toInstance` expects an object, while `.in(Singleton.class)` sets the scope for a type binding.

See the [Guice documentation][2] for more examples.

[1]: {% post_url 2017-06-15-Guice-Dependency-Injection %}
[2]: https://github.com/google/guice/wiki
