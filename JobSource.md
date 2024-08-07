`JobSource` is an ancestor to factories producing [Job](`Job`)s bound to a given [Application](`Application`) and all having some common nature, for instance:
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
| `name` | String | | The unique name with which this JobSource is registered in the hosting [Application](https://github.com/do-/node-doix/wiki/Application)
| `globals` | Object | `{...app.globals, src: this, logger: this.logger}` | an object of properties to be injected in each new job as is. For function valued properies, this works like using mixins.
| `generators` | Object | `{...app.generators}` | an object of functions to calculate properties (called without any parameters) injected in each new job
| `pools` | Object | `{...app.pools}` | an object of [ResourcePool](ResourcePool)s to inject proxies to necessary shared resources in each new job
| `on` | Object | `{...app.handlers}` | a bag of event handlers
| `logger` | `app.logger` | A [winston](https://github.com/winstonjs/winston) like Logger object
| `trackerClass`| `app.trackerClass` | A [JobLifeCycleTracker](https://github.com/do-/node-doix/wiki/JobLifeCycleTracker) descendant class to create for each new `Job` instance|
| `rq` | Object | `{}` | request parameters, common to all jobs produced
| `lag`| Number or Array or [Lag](Lag)| 0 | The minimum time between the constructor call and the `finished` event
| `maxLatency` | Number | Infinity | the maximum time between since the job creation to the `end` or `error` event
| `maxPending` | Number | Infinity | the maximum number of jobs pending in parallel

# Properties
| Name      | Type | Description
| --------- | -- | -- |
| `app`     | [Application](Application) | the constructor's first parameter.
| `globals` | `Map` | inherited from `app`, enriched with the `globals` option 
| `generators` | `Map` | inherited from `app`, enriched with the `generators` option 
| `pools` | `Map` | inherited from `app`, enriched with the `pools` option  
| `handlers` | `Map` | inherited from `app`, enriched with the `on` option  
| `capacity` | Number | computed as `maxPending - pending.size`: the number of jobs allowed to be created at once
| `lag`| Number or [Lag](Lag) | copy of the `lag` constructor option
| `maxLatency` | Number | copy of the `maxLatency` constructor option
| `maxPending`| Number | copy of the `maxPending` constructor option
| `pending`    | `Set` | [`Job`](`Job`)s created so far, but not yet `finished`.
| `rq` | Object | copy of the `rq` constructor option

# Methods

### Parameters
| Name      | Description
| --------- | -- |
| `event`   | a String, one of [`Job`](`Job`)'s event names.
| `handler` | a `job => {...}` function to be set as handler

## Public
## `createJob (rq = {})`
Returns a new [Job](https://github.com/do-/node-doix/wiki/Job) instance with the `rq` provided (with `this.rq` prepended) and `globals`, `generators`, `pools`, `handlers` applied.

If `maxPending` is exhausted by `pending.size`, throws a `JobSource.OverflowError`.

If the numeric value of `lag` is infinite (which normally means that the [Lag](Lag) instance observed the maximum consecutive errors allowed), throws a `JobSource.LockedError`.

## `reset ()`
Emits the `reset` event. Makes sense to notify `lag` if it's a [Lag](Lag) instance.

## Internal
### `addHandler (event, handler)`
Adds an event handler to an internal collection.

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
| `job-finished` | When a job emits `finished` | The job
| `reset` | When `reset ()` is called | 
