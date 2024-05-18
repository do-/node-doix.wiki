`Bottleneck` is a class representing a queue of capacity 1 which handler creates [Job](https://github.com/do-/node-doix/wiki/Job)s.

At any moment the `Bottleneck` instance is:
* either _free_ or _busy_;
* either _locked_ or not.

And
* when _free_ ant not _locked_, it lets create a new [Job](https://github.com/do-/node-doix/wiki/Job) by the means of the corresponding [Application](https://github.com/do-/node-doix/wiki/Application);
* otherwise, it prevents new jobs from being created.

On creating a new job, the bottleneck gets _busy_ and stays so until a computed timeout after the job's `'finished'` event. Depending on the job's outcome, the `failCount` field:
* is set to `0` for a success (the `'end'` event);
* is incremented for a fail (the `'error'` event).

Whether the bottleneck is _locked_ or not is determined based on its internal state: normally, the `failCount`, but maybe other properties too.

# Constructor
```js
const bottleneck = new Bottleneck (app, {lag: [0, 100, 1000, Infinity]})
```
## Parameters
| Name      | Description
| --------- | -- |
| `app`     | an [Application](Application) instance
| `options`     | bag of options, see below
### Options
| Name      | Default| Description
| --------- | -- |-- |
| `lag`     | `[0]` | Array of numbers meaning delays by fail count, in milliseconds. Infinity means locking.

# Properties
## Private
| Name  | Description
| ------| -- |
| `Symbol('BUSY')` | The Boolean flag describing the current bottleneck's _busy_ state 
| `Symbol('LAG')` | Copy of the `lag` option
| `Symbol('FAIL_COUNT')` | The number of jobs failed in succession

## Public

| Name  | Description 
| ------| -- |
| `app` | the [Application](Application) instance this object belongs to

# Methods
## `getFailCount ()`
Public getter for the `Symbol('FAIL_COUNT')` property.

## `getTimeout ()`
This synchronous method returns the number of milliseconds to free the bottleneck after the job has `'finished'`.

For the `Infinity` as result, the bottleneck immediately gets free, but locked.

Returns the `lag` element corresponding to `getFailCount ()`, or the last element in case of the overflow.

## `isBusy ()`
Public getter for the `Symbol('BUSY')` property.

## `isLocked ()`
Must return the Boolean meaning the _locked_ status of the bottleneck, e. g. based on `failCount`. In the default implementation, always returns `false`.

## `isAvailable ()`
Returns a Boolean alculated as not `isBusy ()` and not `isLocked ()`.

## `checkState ()`
If `isAvailable ()`, emits `'available'`.

## `reset ()`
In the base implementation, sets `Symbol('FAIL_COUNT')` to `0` and calls `checkState ()`. In derived classes, may reset additional some fields.

## `tryCreateJob (rq = {})`
Unless `isAvailable ()`, returns `null`. Otherwise, calls [createJob](https://github.com/do-/node-doix/wiki/Application#createjob-rq--) and returns its result.

# Events
| Name  | When emitted 
| ------| -- | 
| `available` | When the bottleneck gets _free_ and not locked
