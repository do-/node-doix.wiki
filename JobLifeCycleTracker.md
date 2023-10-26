`JobEventLogger` is an [`EventLogger`](EventLogger) descendant for tracking and logging [`Job`](Job)'s lifecycle.

# Constructor
Not to be called explicitly. [Application](https://github.com/do-/node-doix/wiki/Application) creates instances of this class if it's set as the 'trackerClass' option.

# Properties

| Name  | Description
| ------| -- |
| `now` | [`Date.now ()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/now) for the moment of creation (inherited)
| `job` | the observed [`Job`](Job) instance
| `logger` | the observed `job.logger` (copied by constructor)
| `prefix` | `job.uuid`, or a path like `${ancestor uuid}/.../${parent uuid}/${this uuid}` for a non empty `job.parent`

# Methods
## `methodMessage ()`
Returns `{level: 'info', message: prefix + '${method} ${rq}'}`. Here, the method and all parameters are known, but the execution didn't yet start.