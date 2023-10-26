`JobLifeCycleTracker` is a [`LifeCycleTracker`](LifeCycleTracker) descendant for tracking and logging [`Job`](Job)'s lifecycle.

# Constructor
Not to be called explicitly. [Application](https://github.com/do-/node-doix/wiki/Application) creates instances of this class if it's set as the 'trackerClass' option.

# Properties

| Name  | Description
| ------| -- |
| `job` | the observed [`Job`](Job) instance
| `prefix` | `job.uuid`, or a path like `${ancestor uuid}/.../${parent uuid}/${this uuid}` for a non empty `job.parent`

# Methods
## `methodMessage ()`
Returns `{level: 'info', message: prefix + '${method} ${rq}'}`. Here, the method and all parameters are known, but the execution didn't yet start.