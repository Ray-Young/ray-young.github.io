---
layout: post
title: "Using Mockito in JUnit Tests: Stubs, Mocks, and Spies"
date: 2017-06-19
comments: true
tags: [JUnit, Mockito]
---

Mockito lets a test replace a dependency with a controlled test double. This note introduces three common terms: stubs, mocks, and spies.

## Stub: control the result

A stub returns a value chosen by the test. This lets the test focus on how the system behaves for a particular dependency response.

```java
when(mockService.fetch()).thenReturn("sample");
```

## Mock: verify an interaction

A mock can also be used to check whether a dependency was called, and with which arguments. The mock's behavior is supplied by the test rather than being the real implementation.

```java
when(mockService.fetch()).thenReturn("sample");

service.load();

verify(mockService).fetch();
```

Stubbing controls a response; verification checks an interaction. The same Mockito mock can be used for both.

## Spy: wrap a real object

A spy wraps a real instance. By default, calls use the real object's behavior, while selected methods can be stubbed or verified.

```java
List<String> values = new ArrayList<>();
List<String> spyValues = spy(values);

spyValues.add("one");

verify(spyValues).add("one");
```

These examples omit test setup and imports. Mockito's behavior and recommended JUnit integration depend on the library version in use.
