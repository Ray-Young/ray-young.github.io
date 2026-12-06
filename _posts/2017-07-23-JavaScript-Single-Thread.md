---
layout: post
title: "JavaScript Promises and Asynchronous HTTP Calls"
date: 2017-07-23
comments: true
tags: [JavaScript, AngularJS]
---

While building a front-end interface, I needed to call a REST endpoint and use its response. The key lesson was that starting an asynchronous request does not pause the rest of the program until the response arrives.

> The examples below use AngularJS 1.x and `$resource`, which are legacy APIs. They are kept as a record of the project rather than a recommendation for a new application.

## The event loop and asynchronous work

JavaScript code in a browser's main thread runs on an event loop. Network operations can proceed asynchronously, allowing the page to do other work while the request is in flight. A promise represents a result that may become available later; it does not itself create a new thread.

## Make an AngularJS `$resource` request

The `ngResource` module can define a resource with a URL and actions. A resource method returns an object whose `$promise` can be handled with `.then()`:

```javascript
var User = $resource("/api/users/:id", { id: "@id" });

User.get({ id: 42 }).$promise.then(function (user) {
    // Use the response after the request succeeds.
});
```

Handle failures as well as success when the application needs to respond to network or server errors:

```javascript
User.get({ id: 42 }).$promise.then(
    function (user) {
        // Handle the response.
    },
    function (error) {
        // Handle the failed request.
    }
);
```

Trying to read the response immediately after starting the request can access a value that has not arrived yet. Put response-dependent work in the promise callback instead.
