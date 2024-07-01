`Queue` is an abstract [JobSource](JobSource) descendant representing a [Job](Job) factory bound to a request data source represented by the asynchronous `peek ()` method.

The `Queue`'s basic functionality (implemented as the `check ()` method) is to produce a [Job](Job) that `peek ()`s its parameters on `start`, handles them and schedules the next check upon its completion. This loop ends when `peek ()` returns `null`. After that, an external call to `check ()` is required to resume the process.

# Methods
## `check ()`
If 
* `maxPending` is exhausted by `pending.size` (normally, if the previous job is in progress) or 
* the `lag` is infinite (so the queue is blocked due to prior errors), 

does nothing. 

Otherwise, calls [createJob ()](https://github.com/do-/node-doix/wiki/JobSource#createjob-rq--) and launches [toComplete ()](https://github.com/do-/node-doix/wiki/Job#tocomplete-).

## `onJobStart ()`
This asynchronous method, scheduled to `start` for every [Job](Job) created, tries to fetch the `rq` object with `peek ()` and,
* is it's `null`, breaks the execution by setting `job.rq = null`;
* otherwise, merges its content into `job.rq` and schedules `onJobFinished ()` to the `finished` event.

## `onJobFinished ()`
Calls `this.check ()`

## `peek ()`
This asynchronous method must return either `null` (meaning the queue is empty) or a non-`null` Object to be used as the `rq` property for the next [Job](Job) created. The same Object can be returned by `peek ()` multiple times: it's up to the successful [Job](Job) to delete it from the underlying storage.

In the base implementation, returns `null`.