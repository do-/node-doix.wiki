`DirList` is a reusable listing of subdirectories belonging to a given list of roots and satisfying a given condition. Basically, it is a container for [DirPaths](DirPaths) options.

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
`root` and `filter` are exactly same as in [DirPaths](DirPaths).

The boolean valued `live` option, `true` by default, means:
* `true`: each time `paths` is accessed, a new [DirPaths](DirPaths) will be created with the same options;
* `false`: on the first access to `paths`, a [DirPaths](DirPaths) instance will be created, scanned and materialized as an Array.