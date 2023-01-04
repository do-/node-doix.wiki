`JobEventLogger` is an [`EventLogger`](EventLogger) descendant for tracking and logging [`Job`](Job)'s lifecycle.

# Constructor
The only parameter is the [`Job`](Job) to be observed. Presumed to be used in [`Application`](Application)'s `generators` list:

```js
//new Application ({...
  generators: {			
    eventLogger: job => new JobEventLogger (job),
    //...
  },
//...}
```
# Properties

| Name  | Description
| ------| -- |
| `now` | [`Date.now ()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/now) for the moment of creation (inherited)
| `job` | the observed [`Job`](Job) instance
| `logger` | the observed `job.logger` (copied by constructor)
| `prefix` | `job.uuid`, or a path like `${ancestor uuid}/.../${parent uuid}/${this uuid}` for a non empty `job.parent`

# Methods
## `startMessage ()`
Always returns `{level: 'info', message: prefix + '>'}`. At the `start`, parameters may be totally unknown (e. g. to be fetched from an HTTP POST body), but it still worth to record the initial timestamp.

## `methodMessage ()`
Returns `{level: 'info', message: prefix + '${method} ${rq}'}`. Here, the method and all parameters are known, but the execution didn't yet start.

## `errorMessage ()`
Returns `{level: 'error', message: prefix + error}`. For real Errors, the stack trace is linearized to fit in one text file line (to grep on later).

## `finishMessage ()`
Returns `{level: 'info', message: prefix + '${duration} ms'}`. 
