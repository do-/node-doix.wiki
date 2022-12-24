`ModuleMap` is a class representing a collection of [modules](https://nodejs.org/api/modules.html) initially loaded by [`require`](https://nodejs.org/en/knowledge/getting-started/what-is-require/) from directories under given roots with a given filter condition and then [merged](ObjectMerger) by name.

Map keys correspond to modules' base file names but the extension, that must be common to all source files.

It is a [`Map`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) with all [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) keys and [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) values.

# Constructor

The standard [constructor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/Map) is totally overridden, there is no way to set the initial content to ModuleMap.

```js
const myModuleMap = new ModuleMap ({
  dir: {
    root: ['/opt/myProject'], 
//    filter: (str, arr) => arr.at (-2) === 'Model', // **/Model/*
//    live: false,
  },
// ext: '.js',
// merger: new myObjectMerger (someOptions)
})
```
The only parameter here is a bag of options (see below). For the `dir` option, a [DirList](DirList) instance is created, other ones are stored as is in eponymous properties.

## Options
| Name | Default value| Description
| ------------- | ------------- |-- |
| `dir` |  | a [DirList](DirList) options object
| `ext` | `'.js'` | module files extension
| `merger` | new [ObjectMerger](ObjectMerger) () | applied to new values for existing keys

# Methods
## get (key)
The standard [get](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/get) method is rewritten so:
* the `key` must be a [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String);
* if `key` is not found:
  * `dir` is scanned for files named `${key}${ext}`;
  * each one is [`require`](https://nodejs.org/en/knowledge/getting-started/what-is-require/)d;
  * the `value` obtained is stored with `set (key, value)` (with merging, see below);
  * if none if found, an Error is thrown;
* finally, 
  * the `complete` event is emitted by the means of [ObjectMerger](ObjectMerger);
  *`super.get (key)` is returned.

## set (key, value)
The standard [set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/set) method is rewritten so:
* the `key` must be a [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String);
* the `value` must be an [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object), not `null`, nor an [`Array`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array);
* for an existing `key`, the new `value` is processed with `merger` instead of overwriting the old one.

In this class, `set` is intended for internal use.

## load ()
This method scans the entire `dir` for files named `*${ext}` and for each of them:
* calls [`require`](https://nodejs.org/en/knowledge/getting-started/what-is-require/);
* calculates the `key` as the [base name](https://nodejs.org/api/path.html#pathbasenamepath-suffix), without `ext`;
* stores the obtained `value` with `set (key, value)` (with merging);
* finally, emits the `complete` event by the means of [ObjectMerger](ObjectMerger) for each existing entry.