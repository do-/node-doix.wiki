`ModuleMergingMap` is a class representing a collection of [modules](https://nodejs.org/api/modules.html) initially loaded by [`require`](https://nodejs.org/en/knowledge/getting-started/what-is-require/) and [merged](ObjectMerger) by name.

It is a [`Map`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) with
* [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) keys meaning `name`s and
* [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) values meaning modules.
