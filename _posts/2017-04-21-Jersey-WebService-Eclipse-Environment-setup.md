---
layout: post
title: "Setting Up Jersey 1.x in Eclipse"
date: 2017-04-21
comments: true
tags: [WebService, JAX-RS]
---

These are the steps I used in 2017 to configure an Eclipse Neon web project with Jersey 1.x. The versions and Eclipse menus below are historical; use current project documentation for a new application.

## Install Eclipse web tools

In Eclipse, open **Help → Install New Software** and select the update site for your Eclipse release. For Eclipse Neon, I installed these web development components:

- JST Server Adapters
- JST Server Adapters Extensions
- Eclipse Java EE Developer Tools
- Eclipse Java Web Developer Tools
- Eclipse Web Developer Tools
- Eclipse XML Editors and Tools

## Add Jersey libraries

I used the Jersey 1.17.1 bundle and ASM 3.1:

```text
jersey-bundle-1.17.1.jar
asm-3.1.jar
```

The JAR files went in the web application's `WebContent/WEB-INF/lib` directory. Once the libraries were on the project's build path, I could start implementing the service.

The [sample project][1] contains the original setup.

[1]: https://github.com/Ray-Young/DoMeAFavor
