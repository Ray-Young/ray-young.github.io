---
layout: post
title: "Building a REST API with Jersey 1.x"
date: 2017-04-23
comments: true
tags: [JAX-RS, WebService]
---

For an Android app I was building, I needed a server. I chose a REST-style HTTP API so that clients on different platforms could use the same service. My project used Tomcat, MySQL, and Jersey as its JAX-RS implementation.

> This tutorial documents a 2017 Jersey 1.x project. The APIs and deployment configuration shown here are version-specific and should not be treated as current setup guidance.

## Project structure

The request URL in this project followed this shape:

```text
http://localhost:8080/ProjectName/url-pattern/resource/path
```

- `ProjectName` is the deployed web application's context path.
- `url-pattern` is configured in `web.xml`.
- `resource` maps to a JAX-RS class-level `@Path`.
- `path` maps to a method-level `@Path`.

For example:

```text
http://localhost:8080/DoMeAFavorServer/rest/user/getUser
```

In the sample, `/rest/*` is the servlet mapping:

```xml
<servlet-mapping>
    <servlet-name>jersey</servlet-name>
    <url-pattern>/rest/*</url-pattern>
</servlet-mapping>
```

The `UserService` class defines the `/user` resource path, and its method defines `/getUser`:

```java
@Path("/user")
public class UserService {
    @GET
    @Path("/getUser")
    @Produces(MediaType.APPLICATION_JSON)
    public String getUser() {
        // Return the response for this endpoint.
    }
}
```

The request and response formats are part of an API's design; REST does not require every endpoint to use JSON, though this sample produced JSON.

## Configure the Jersey servlet

The `web.xml` format depends on the servlet and Jersey versions. This was the configuration used by the original Jersey 1.x project:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xmlns="http://java.sun.com/xml/ns/javaee"
         xmlns:web="http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd"
         xsi:schemaLocation="http://java.sun.com/xml/ns/javaee
                             http://java.sun.com/xml/ns/javaee/web-app_3_0.xsd"
         id="WebApp_ID" version="3.0">
    <display-name>DoMeAFavorServer</display-name>
    <servlet>
        <servlet-name>jersey</servlet-name>
        <servlet-class>com.sun.jersey.spi.container.servlet.ServletContainer</servlet-class>
        <load-on-startup>1</load-on-startup>
    </servlet>
    <servlet-mapping>
        <servlet-name>jersey</servlet-name>
        <url-pattern>/rest/*</url-pattern>
    </servlet-mapping>
</web-app>
```

The [sample project][3] includes the original code and configuration. The architecture and project diagrams are shown below.

![Service architecture][4]

![Project overview][2]

Related: [Eclipse setup for Jersey 1.x][1].

[1]: {% post_url 2017-04-21-Jersey-WebService-Eclipse-Environment-setup %}
[2]: {{ '/assets/Jerseys/jerseys_project_overview.png' | relative_url }}
[3]: https://github.com/Ray-Young/DoMeAFavor
[4]: {{ '/assets/Jerseys/architecture.png' | relative_url }}
