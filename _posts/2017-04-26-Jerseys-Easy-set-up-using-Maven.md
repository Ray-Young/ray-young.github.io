---
layout: post
title: "Setting Up a Jersey 1.x Project with Maven"
date: 2017-04-26
comments: true
tags: [WebService, Jersey]
---

My first Jersey setup involved downloading JAR files and configuring the project by hand. In 2017, I found it easier to let Maven manage the dependencies. This note records the workflow I used with Eclipse Neon and Jersey 1.17.1.

> The tools and dependency versions here are old. Use the current documentation for Eclipse, Maven, and your chosen JAX-RS implementation when creating a new project.

## Convert the Eclipse project to Maven

In Eclipse, right-click the project and choose **Configure → Convert to Maven Project**. Choose a project name and use `war` packaging for a web application. Eclipse creates a `pom.xml` file.

![Maven tooling in Eclipse][2]

![Convert the project to Maven][3]

## Declare dependencies

The original project used these dependencies:

```xml
<dependencies>
    <dependency>
        <groupId>asm</groupId>
        <artifactId>asm</artifactId>
        <version>3.1</version>
    </dependency>
    <dependency>
        <groupId>com.sun.jersey</groupId>
        <artifactId>jersey-bundle</artifactId>
        <version>1.17.1</version>
    </dependency>
    <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <version>5.1.41</version>
    </dependency>
    <dependency>
        <groupId>com.google.code.gson</groupId>
        <artifactId>gson</artifactId>
        <version>2.3.1</version>
    </dependency>
</dependencies>
```

MySQL Connector and Gson were included for planned database and JSON work; they were not required by every Jersey service. Maven downloads the declared libraries and makes them available to the project.

The application still needs the appropriate servlet configuration in `web.xml`; see the [Jersey server setup notes][4].

## Build the WAR

In Eclipse, choose **Run As → Maven Install**. Maven creates the build output under `target/`.

![Maven build output][5]

The resulting WAR can be deployed to a compatible servlet container. The [sample project][6] contains the original implementation.

Related: [Setting up Jersey 1.x in Eclipse][1].

[1]: {% post_url 2017-04-21-Jersey-WebService-Eclipse-Environment-setup %}
[2]: {{ '/assets/Jerseys/maven_download.png' | relative_url }}
[3]: {{ '/assets/Jerseys/maven_config.png' | relative_url }}
[4]: {% post_url 2017-04-23-JAX-RS-Jerseys-Server-WebService %}
[5]: {{ '/assets/Jerseys/maven_result.png' | relative_url }}
[6]: https://github.com/Ray-Young/DoMeAFavor-Android-Servlet
