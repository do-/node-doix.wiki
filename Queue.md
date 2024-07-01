`Queue` is an abstract [JobSource](JobSource) descendant representing a [Job](Job) factory bound to a request data source represented by the asynchronous `peek ()` method.

The `Queue`'s basic functionality (implemented as the `check ()` method) is to produce a [Job](Job) that `peek ()`s its parameters on `start`, handles them and schedules the next check upon its completion. This loop breaks when yet another `peek ()` returns `null`. After that, if the queue storage is refilled, an external call to `check ()` is required to resume the process.

For a `Queue`, `maxPending` is `1` by default and it is recommended to leave it so in general: otherwise, one need some additional locking to prevent [Job](Job) duplication. Unlike the generic [JobSource](JobSource), `Queue` never throws `OverflowError`: while existing job(s) are in progress, subsequent `check ()` calls are just no-ops.

# Methods
## `check ()`
This synchronous method tries to [createJob ()](https://github.com/do-/node-doix/wiki/JobSource#createjob-rq--) with default parameters and [immediately](https://nodejs.org/api/timers.html#setimmediatecallback-args) launch [job.toComplete ()](https://github.com/do-/node-doix/wiki/Job#tocomplete-). In case of a `JobSource.OverflowError`, exits silently. The return value is always `undefined`.

## `onJobStart ()`
This asynchronous method, scheduled to `start` for every [Job](Job) created, tries to fetch the `rq` object with `peek ()` and,
* is it's `null`, breaks the execution by setting `job.rq = null`;
* otherwise, merges its content into `job.rq` and schedules `onJobFinished ()` to the `finished` event.

## `onJobFinished ()`
Calls `this.check ()`

## `peek ()`
This asynchronous method must return either `null` (meaning the queue is empty) or a non-`null` Object to be used as the `rq` property for the next [Job](Job) created. The same Object can be returned by `peek ()` multiple times: it's up to the successful [Job](Job) to delete it from the underlying storage.

In the base implementation, returns `null`.