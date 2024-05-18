`Bottleneck` is class representing a queue of capacity 1 which handler lets creating [Job](https://github.com/do-/node-doix/wiki/Job)s.

At any moment the `Bottleneck` instance is either _free_ or _busy_:
* when _free_, it lets create a new [Job](https://github.com/do-/node-doix/wiki/Job) by the means of the corresponding [Application](https://github.com/do-/node-doix/wiki/Application);
* when _busy_, it prevents new jobs from being created.

On creating a new job, the bottleneck gets _busy_ and stays so until a configured timeout after the job's `'finished'` event.
# Constructor
```js
const bottleneck = new Bottleneck (app, {
  delay: 10,
})
```
## Parameters
| Name      | Description
| --------- | -- |
| `app`     | an [Application](Application) instance.
| `options` | a bag of options (see below)
### Options
| Name | Default | Description
| ---- | -- | -- |
| `delay` |0| Number of milliseconds to wait after a job finishes to free the bottleneck

# Properties
## Private
| Name  | Description
| ------| -- |
| `Symbol('BUSY')` | The Boolean flag describing the current bottleneck's state 

## Public

| Name  | Description
| ------| -- |
| `app` | the [Application](Application) instance this job belongs to
| `delay` | the configured delay

# Methods
## `tryCreateJob (rq = {})`
This synchronous method returns 
a new [Job](Job) instance bound to this `Application`. 