`DirList` is an [iterator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterator_protocol) over  subdirectories belonging to a given list of roots and satisfying a given condition.

```js
const {DirList} = require ('doix')

const myDir = new DirList ({
  root: ['/opt/myProject'], 
  filter: (str, arr) => 
    /src/.test (str)            // contains 'src'
    && arr.at (-2) === 'Model', // **/Model/*
  live: false,
})

for (const path of myDir.paths) console.log ({path})
```

# Propreties
## `paths`
The value of this property is always an [iterable](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol) listing requested directories.

# Options
| Name | Default value| Description
| ------------- | ------------- |-- |
| `root` | `undefined` | Must be set as a String or an Iterator (e. g. a regular Array) of Strings
| `filter` | `(str, arr) => true` | See below
| `live` | `true` | See below

## `filter`

This function is called for each subdirectory with two arguments:

| Name | Type | Description
| ------------- | ------------- |-- |
| `str` | `String` | The string representation of the path.
| `arr` | `Array` | The same value, as an array

`arr` is never empty. Its 1st element is one of `root` values, verbatim, not split nor normalized anyhow. All subsequent elements (if any) are local names of nested subdirectories.

`str` is `arr` joined with [`path.sep`](https://nodejs.org/dist/latest/docs/api/path.html#pathsep). Whether it is absolute depends on the way the `root` was provided. Anyway, all `root` values must be visible to the application as paths of existing directories, or an Error will be thrown.

The result returned by the `filter` is converted [to Boolean](https://262.ecma-international.org/5.1/#sec-9.2). When it's `true`, the `str` value is yielded.

## `live`

The boolean valued `live` option, `true` by default, means:
* `true`: each time `paths` is accessed, a new [DirPaths](DirPaths) will be created with the same options;
* `false`: on the first access to `paths`, a [DirPaths](DirPaths) instance will be created, scanned and materialized as an Array.
