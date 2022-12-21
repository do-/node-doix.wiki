`ModuleMergingMap` is a class representing a collection of [modules](https://nodejs.org/api/modules.html) initially loaded by [`require`](https://nodejs.org/en/knowledge/getting-started/what-is-require/) and then [merged](ObjectMerger) by name.

It is a [`Map`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) with all [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) keys and [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) values.

# Instance properties
| Name | Default value| Description
| ------------- | ------------- |-- |
| `merger` | new [ObjectMerger](ObjectMerger) () | applied to new values for existing keys
# Constructor
```js
const myModuleMergingMap = new ModuleMergingMap (/*{
// merger: new myObjectMerger (someOptions)
}*/)
```

The only parameter here is a bag of options from which only one is taken by default: `merger`, to copy to homonymous property.

# Methods
## set (key, value)

The standard [set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/set) method is rewritten so:
* the `key` must be a [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String);
* the `value` must be an [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object), but not an [`Array`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array);
* for an existing `key`, the new `value` is processed with `merger` instead of overwriting the old one.