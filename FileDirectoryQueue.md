`FileDirectoryQueue` is a [Queue](https://github.com/do-/node-doix/wiki/Queue) descendant.

For storage means, it uses a directory of underlying file system.

# Options
| Name | Type | Description
| ---- | -- | -- |
| `dirname` | String | The underlying directory's absolute path

# Methods
## `test (name)`
This synchronous method is called by `peek ()` for each `dirent.name` supplied by [`fs.Dir`](https://nodejs.org/docs/latest/api/fs.html#class-fsdir).

If `test (name)` returns `true` (wich is the default) or any other [truthy](https://developer.mozilla.org/en-US/docs/Glossary/Truthy) value, `{...this.request, id: name}` request is invoked.

Otherwise (including cases where errors are thrown from `test (name)`), the file is skipped and the scanning goes on.