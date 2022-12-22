`FilePaths` is an iterator listing paths of files in a given list of directories and satisfying a given condition.

```js
for (const path of DirPaths ({
  dir: ['/opt/myProject'], 
  filter: (fileName, directoryPath, filePath) => /^vw_/.test (fileName)
})) console.log ({path})
```

# Options
| Name | Default value| Description
| ------------- | ------------- |-- |
| `dir` | `undefined` | Directories to scan. Must be set as a String (for a single path) or an Iterator (e. g. a [DirPaths](DirPaths) instance or a regular Array) of Strings.
| `filter` | `FilePaths.isJs` | See below

## `filter`

This function is called for each subdirectory with three arguments:

| Name | Type | Description
| ------------- | ------------- |-- |
| `fileName` | `String` | The local name of the file.
| `directoryPath` | `String` | The path to containing directory; one of `dir` values
| `filePath` | `String` | `directoryPath` + [`path.sep`](https://nodejs.org/dist/latest/docs/api/path.html#pathsep) + `fileName`

The result returned by the `filter` is converted [to Boolean](https://262.ecma-international.org/5.1/#sec-9.2). When it's `true`, the `str` value is yielded.

# Global functions

`FilePaths.isJs` is used as a `filter` by default. It checks if the file (extension)[https://nodejs.org/docs/latest/api/path.html#path_path_extname_path] is `'.js'`.