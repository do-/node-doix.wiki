`FileDirectoryQueue` is a [Queue](https://github.com/do-/node-doix/wiki/Queue) descendant.

# Options
| Name | Type | Description
| ---- | -- | -- |
| `dirname` | String | The underlying directory's absolute path

# Methods
## `test (name)`
This synchronous method is called by `peek ()` for each `dirent.name` (local, but with extension included) supplied by [`fs.Dir`](https://nodejs.org/docs/latest/api/fs.html#class-fsdir).