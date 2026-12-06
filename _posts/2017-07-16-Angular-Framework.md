---
layout: post
title: "AngularJS Notes: Scope, Services, and Directives"
date: 2017-07-16
comments: true
tags: [AngularJS, JavaScript]
---

This is a personal overview of AngularJS, the original 1.x framework. AngularJS is now a legacy framework; these notes describe its concepts and should not be confused with modern Angular.

![AngularJS component overview][1]

## How the pieces fit together

An AngularJS application is organized into modules. Directives extend HTML with reusable behavior, controllers provide view-related logic, and services hold reusable functionality or data access. A service can be injected into a controller or directive; the diagram above shows the relationships in the project I was studying.

## Scope and bindings

In AngularJS, a scope provides the context used by templates and controllers. For example:

```javascript
$scope.flag = true;
$scope.total = 100;
```

The template can display these values through AngularJS expressions.

When passing a value into a directive, the HTML attribute uses kebab-case while the JavaScript binding uses camelCase:

```html
<test-modal current-data="passData"></test-modal>
```

The directive can declare an isolate-scope binding for that value:

```javascript
scope: {
    currentData: "<"
}
```

With this binding, the directive receives the parent's `passData` value as `currentData`. AngularJS also used `@` for string attributes and `=` for two-way bindings. Binding options depend on the AngularJS version.

## Services and `$resource`

AngularJS services can wrap calls to REST endpoints. The `ngResource` module's `$resource` service provides a client-side abstraction for common REST operations.

## Compile and link

AngularJS compiles a template and links it to a scope for each instance. A directive's controller can expose behavior to that instance. See the [AngularJS guide][2] for the framework's terminology and lifecycle.

[1]: {{ '/assets/angular/overview.png' | relative_url }}
[2]: https://docs.angularjs.org/guide
