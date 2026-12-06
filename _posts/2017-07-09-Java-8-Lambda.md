---
layout: post
title: "Java 8 Lambdas: Tasks and Streams"
date: 2017-07-09
comments: true
tags: [Java]
---

Java 8 introduced lambda expressions, a concise way to provide an implementation of a functional interface. This note looks at two common uses: submitting work to an executor and processing a collection with streams.

## Submit a task to a thread pool

Instead of creating a separate `Runnable` class for a small task, a lambda can provide its `run()` implementation:

```java
ExecutorService executor = Executors.newFixedThreadPool(5);

Runnable task = () -> {
    String threadName = Thread.currentThread().getName();
    System.out.println("Running on " + threadName);
};

executor.submit(task);
executor.shutdown();
```

If a task returns a value, submit a `Callable<T>` and use its `Future<T>` to retrieve the result. This is an alternative to the `Runnable` example above; submit it before shutting down the executor:

```java
Callable<String> task = () -> Thread.currentThread().getName();
Future<String> result = executor.submit(task);

System.out.println("Ran on " + result.get());
executor.shutdown();
```

`Future.get()` waits for the task to finish, so handle its checked exceptions and avoid blocking a thread that must remain responsive.

## Process a collection with streams

Streams let a sequence of operations transform or filter collection data:

```java
List<String> values = Arrays.asList("e1", "e2", "e3");

values.stream()
    .filter(value -> value.contains("1"))
    .map(String::toUpperCase)
    .forEach(System.out::println);
```

This prints `E1`. The example filters values containing `1`, converts each match to uppercase, and prints the result.
