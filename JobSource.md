`JobSource` is an ancestor to factories producing [`Job`](Job)s bound to a given [`Application`](Application) and all having some common nature, for instance:
* [Queue](Queue)
* [WebService](https://github.com/do-/node-doix-http/wiki/WebService)
* [DbServicePg](https://github.com/do-/node-doix-db-postgresql/wiki/DbServicePg)

Basically, this is a collection of event handers and other options that are set to a `job` at the moment of creation.

# Constructor
This class is considered abstract parent, so the constructor should be only called through `super`:
```js
super (app, options)
```
## Parameters
| Name      | Description
| --------- | -- |
| `app`     | an [Application](Application) instance.
| `options` | a bag of options (see below)

### Options
| Name | Type | Default | Description
| ---- | -- | -- | -- |
| `jobClass` | constructor function | `app.jobClass` | [`Job`](Job) subclass which instances are produced by this source
| `name` | String | | The unique name with which this JobSource is registered in the hosting [Application](https://github.com/do-/node-doix/wiki/Application)
| `globals` | Object | `{...app.globals, src: this, logger: this.logger}` | an object of properties to be injected in each new job as is. For function valued properies, this works like using mixins.
| `generators` | Object | `{...app.generators}` | an object of functions to calculate properties (called without any parameters) injected in each new job
| `pools` | Object | `{...app.pools}` | an object of [ResourcePool](ResourcePool)s to inject proxies to necessary shared resources in each new job
| `on` | Object | `{...app.handlers}` | a bag of event handlers
| `logger` | `app.logger` | A [winston](https://github.com/winstonjs/winston) Logger
| `request` | Object | `{}` | request parameters, common to all jobs produced
| `lag`| Number or Array or [Lag](Lag)| 0 | The minimum time between the constructor call and the `finished` event
| `maxLatency` | Number | Infinity | the maximum time between since the job creation to the `end` or `error` event, in milliseconds
| `maxPending` | Number | Infinity | the maximum number of jobs pending in parallel

# Properties
| Name      | Type | Description | Notes
| --------- | -- | -- | -- |
| `capacity` | Number | computed as `maxPending - pending.size`: the number of jobs allowed to be created at once
| `isStopped` | Boolean | `false` | Set to `true` by `stop ()`
| `pending` | Set | created jobs still in progress
| `tracker` | [Tracker](https://github.com/do-/node-events-to-winston) | listening to the job's events and registering it with `logger` | In the base class, without `[Tracker.LOGGING_EVENTS]` defined, does nothing
| [`[Tracker.LOGGING_ID]`](https://github.com/do-/node-events-to-winston) | String | computed as `name`


# Methods
## Public
## `createJob (request = {}, options = {})`
Returns a new [Job](https://github.com/do-/node-doix/wiki/Job) instance with the `request` provided (with `this.request` prepended), `parent` set from `options` (if any) and `globals`, `generators`, `pools`, `handlers` applied.

If `maxPending` is exhausted by `pending.size`, throws a `JobSource.OverflowError`.

If the numeric value of `lag` is infinite (which normally means that the [Lag](Lag) instance observed the maximum consecutive errors allowed), throws a `JobSource.LockedError`.

## `exec (request = {}, options = {})`
This asynchronous method invokes `createJob (request, options)`, awaits the result's [outcome](https://github.com/do-/node-doix/wiki/Job#outcome-) and returns the value obtained or rethrows the error occured.

## `spawn (request = {}, options = {})`
This synchronous method invokes `createJob (request, options)` and exits immediately having let the job [run](https://github.com/do-/node-doix/wiki/Job#run-).

## `onJobInit (job)`
This asynchronous method is executed prior to `init` for every [Job](Job) created.

## `onJobEnd (job)`
This asynchronous method is executed just after handling the `end` event for every [Job](Job) emitting it.

## `onJobError (job)`
This asynchronous method is executed just after handling the `error` event for every failed [Job](Job).

## `reset ()`
Emits the `reset` event. Makes sense to notify `lag` if it's a [Lag](Lag) instance.

## `stop ()`
This synchronous method:
* sets `maxPending` to `0` which ensures no new [Job](Job)s will be created;
* removes this queue from the parent Application's `jobSources`;
* sets `isStopped` to `true`.

Overloaded versions call this base method in the end, having closed all known incoming event sources (timers etc.)

## Internal
### `addHandler (event, handler)`
Adds an event handler to an internal collection.
#### Parameters
| Name      | Description
| --------- | -- |
| `event`   | a String, one of [`Job`](`Job`)'s event names.
| `handler` | a `job => {...}` function to be set as handler

### `getJobLoggingDetails (job)`
Returns the `[Tracker.LOGGING_DETAILS]` property for the `job`. In the base implementation, it's `{request: job.request, user: job.user}`

# Static members
| Name      | Description
| --------- | -- |
| `JobSource.LockedError` | the class of error thrown when `lag` is infinite
| `JobSource.OverflowError` | the class of error thrown when `maxPending` is exhausted

# Events
| Name  | When emitted | Payload
| ------| -- | -- |
| `job-start` | When a new job emits `start` | The job
| `job-end` | When a job emits `end` | The job
| `job-error` | When a job emits `error` | The job
| `job-finish` | When a job emits `finish` | The job
| `job-next` | When a job emits `next` | The job
| `reset` | When `reset ()` is called | 
