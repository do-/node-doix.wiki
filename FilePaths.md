`FilePaths` is a [Generator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Generator) function listing paths of files in a given list of directories and satisfying a given condition.

```js
const {DirPaths, FilePaths} = require ('doix')

for (const path of FilePaths ({
  dir: DirPaths ({
    root: ['/opt/myProject']
    filter: (s, a) => a.at (-2) === 'dw'
  }, 
  filter: (fileName, directoryPath, filePath) => /^vw_/.test (fileName)
})) console.log ({path})
```

# Options
| Name | Default value| Description
| ------------- | ------------- |-- |
| `dir` | `undefined` | Directories to scan. Must be set as a String (for a single path) or an Iterator (e. g. a [DirPaths](DirPaths) instance or a regular Array) of Strings.
| `filter` | `s=>path.extname(s)==='.js'` | See below

## `filter`

A String constant or a function to be called for each subdirectory with three arguments:

| Name | Type | Description
| ------------- | ------------- |-- |
| `fileName` | `String` | The local name of the file.
| `directoryPath` | `String` | The path to containing directory; one of `dir` values
| `filePath` | `String` | `directoryPath` + [`path.sep`](https://nodejs.org/dist/latest/docs/api/path.html#pathsep) + `fileName`

The result returned by the `filter` is converted [to Boolean](https://262.ecma-international.org/5.1/#sec-9.2). When it's `true`, the `filePath` value is yielded.

String `filter` value acts like a function performing strict comparison of `fileName` with the provided constant.