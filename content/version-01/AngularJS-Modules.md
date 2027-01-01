### AngularJS (1 file)

**`AngularJS-Modules.md`**
```markdown
---
date: 2026-12-24 09:00:00 +0700
title: AngularJS Modules
group: ANGULARJS TUTORIAL
sorts: 17
terms: programming
owner: Intania Arzaqina
description: Defining AngularJS applications and grouping components with modules.
---

## General
A module (`angular.module`) defines an AngularJS application and groups controllers, directives, services, and config blocks.

## Attribute
- Module name, dependency injection array `[]`.

## Example
```javascript
const app = angular.module("myApp", []);
app.controller("MainCtrl", function($scope) {$scope.message = "Hello AngularJS";
});
