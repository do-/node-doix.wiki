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
| `job` | the observed `job`
| `logger` | the observed `job.logger`
| `prefix` | `job.uuid`, or a path like `${ancestor uuid}/.../${parent uuid}/${this uuid}` for a non empty `job.parent`