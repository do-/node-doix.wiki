`Queue` is an abstract [Job](Job) factory bound to a request data source represented by the asynchronous `peek ()` method.

The basic idea behind `Queue` is decoupling [Job](Job) creation from the flow of incoming signals: they cannot have any payload, request parameters are fetched from a known data store; if it's empty or some work is in progress, new signals are silently ignored, but with each job completed, a new request is scheduled.

The `Queue`'s basic functionality (implemented as the `check ()` method) is to produce a [Job](Job) that `peek ()`s its parameters on `init`, handles them and schedules the next check upon its completion. This loop breaks when yet another `peek ()` returns `null`. After that, if the queue storage is refilled, an external call to `check ()` is required to resume the process.

Two (mutually exclusive) options are provided for calling `check ()` periodically:
* `interval` launches the standard [setInterval()](https://nodejs.org/docs/latest/api/timers.html#setintervalcallback-delay-args);
* `cron` leads to creating a [`croner`](https://www.npmjs.com/package/croner) instance.

Alternatively, some other means must be used to decide when to invoke `check ()`: for instance, notifications on appending content to the queue. 

For a `Queue`, `maxPending` is `1` by default and it is recommended to leave it so in general: otherwise, one need some additional locking to prevent [Job](Job) duplication. Unlike the generic [JobSource](JobSource)'s `createJob`, `Queue`'s `check` never throws `JobSource.OverflowError`: while existing job(s) are in progress, subsequent `check ()` calls are just no-ops. In case of `JobSource.LockedError`, it will be rethrown though.

The `stop ()` method performs the necessary cleanup: cancels all kinds of timers preventing the queue from making new requests and unregisters it from the hosting application. It's called automatically on [Application](https://github.com/do-/node-doix/wiki/Application)'s `'finish'` event.

# Options
[JobSource's options](https://github.com/do-/node-doix/wiki/JobSource#options)

| Name | Type | Default | Description
| ---- | -- | -- | -- |
| `cron` | String | `undefined` | A [`cron`](https://en.wikipedia.org/wiki/Cron) like pattern, argument to create a [croner](https://www.npmjs.com/package/croner) instance
| `interval` | Number | `undefined` | The [setInterval()](https://nodejs.org/docs/latest/api/timers.html#setintervalcallback-delay-args) argument
| `isStopped` | Boolean | `false` | Set to `true` by `stop ()`

# Methods
## `check ()`
This synchronous method tries to [createJob ()](https://github.com/do-/node-doix/wiki/JobSource#createjob-request--) with default parameters and [immediately](https://nodejs.org/api/timers.html#setimmediatecallback-args) launch [job.outcome ()](https://github.com/do-/node-doix/wiki/Job#outcome-). When  `JobSource.OverflowError` is caught, exits silently. The return value is always `undefined`.

## `onJobInit (job)`
This asynchronous method, scheduled to `init` for every [Job](Job) created, tries to fetch the `request` object with `peek ()` and,
* is it's `null`, breaks the execution by setting `job.request = null`;
* otherwise, merges its content into `job.request` and schedules `onJobNext ()` to the `next` event.

## `onJobNext ()`
Calls `this.check ()`

## `peek (job)`
This asynchronous method must return either `null` (meaning the queue is empty) or a non-`null` Object to be merged into `job.request`. 

The same Object must be returned by `peek ()` repeatedly unless properly handled or temporarily locked: it's up to the `job` to somehow move it out of `peek ()`'s visibility.

The `job` parameter is available to the `peek` method to provide it with the `job`'s context: mostly, resources, such as database connections. `peek ()` should not alter the `job`'s state. The `request` property is updated by `onJobInit`.

In the base implementation, returns `null`.

## `stop ()`

This synchronous method:
* stops the `cron` instance (if present);
* removes this queue from the parent Application's `jobSources`;
* sets `isStopped` to `true`.