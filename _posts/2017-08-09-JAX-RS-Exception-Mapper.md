---
layout: post
title: "Mapping JAX-RS Exceptions to HTTP Responses"
date: 2017-08-09
comments: true
tags: [Java, JAX-RS]
---

JAX-RS provides `ExceptionMapper<E>` to convert an exception into an HTTP response. Annotate the mapper with `@Provider` so the JAX-RS runtime can discover it.

## Map a client error

This example handles `ClientErrorException` and returns its existing response:

```java
@Provider
public class ClientExceptionMapper
        implements ExceptionMapper<ClientErrorException> {

    @Override
    public Response toResponse(ClientErrorException exception) {
        return exception.getResponse();
    }
}
```

The exception type in `ExceptionMapper<E>` determines which exceptions the mapper handles. If you need a different response body or headers, build a new `Response` in `toResponse()` while preserving the status and information appropriate for the error.
