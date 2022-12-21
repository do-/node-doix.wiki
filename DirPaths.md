`DirPaths` is an iterator listing absolute paths of subdirectories under a given root and satisfying a given condition.

Technically, it's a function returning an [iterator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterator_protocol) looking like a [Generator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Generator) from caller's perspective.

```js
for (const path of DirPaths ({
  root: ['/opt/myProject'], 
  filter: (str, arr) => 
    /src/.test (str)            // contains 'src'
    && arr.at (-2) === 'Model', // **/Model/*
})) console.log ({path})
```

# Options
| Name | Default value| Description
| ------------- | ------------- |-- |
| `root` | `undefined` | Must be set as a String or an Array of Strings (all to be scanned)
| `filter` | `(str, arr) => true` | See below

## `filter`

This function is called for each subdirectory with two arguments:

| Name | Type | Description
| ------------- | ------------- |-- |
| `str` | `String` | The [`path.join`](https://nodejs.org/dist/latest/docs/api/path.html#pathjoinpaths) result for the directory, INcluding the root.
| `arr` | `Array` | The same path represented by an array of local directory names, EXcluding the root.

The result returned by the `filter` is converted [to Boolean](https://262.ecma-international.org/5.1/#sec-9.2). When it's `true`, the `str` value is [yield](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/yield)ed.