`Bottleneck` is a class representing a queue of capacity 1 which handler creates [Job](https://github.com/do-/node-doix/wiki/Job)s.

At any moment the `Bottleneck` instance is:
* either _free_ or _busy_;
* either _locked_ or not.

And
* when both _free_ ant not _locked_ (which state is called _available_), it lets create a new [Job](https://github.com/do-/node-doix/wiki/Job) by the means of the corresponding [Application](https://github.com/do-/node-doix/wiki/Application);
* otherwise, it prevents new jobs from being created.

On creating a new job, the bottleneck gets _busy_ and stays so until a computed timeout after the job's `'finished'` event. 

This timeout depends on how many jobs were failed after the last successful one. Having failed too much, the bottleneck can get _locked_ until the explicit reset operation.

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
| Name  | Description 
| ------| -- |
| `app` | the [Application](Application) instance this object belongs to
| `busy` | The Boolean flag describing the current bottleneck's _busy_ state 
| `lag` | Copy of the `lag` option
| `fails` | The number of jobs failed in succession

# Methods
## `getTimeout ()`
This synchronous method returns:
* the finite number of milliseconds to free the bottleneck after the job has `'finished'`
* or `Infinity` if the bottleneck has to get free, but locked immediately.

Returns the `lag` element corresponding to `getFailCount ()`, or the last element in case of the overflow.

## `isLocked ()`
Returns the Boolean meaning the _locked_ status of the bottleneck.

In the base implementation, it's whether `getTimeout ()` is `Infinity`.

## `isAvailable ()`
Returns a Boolean calculated as not `busy` nor `isLocked ()`.

## `notifyOnState ()`
If `isAvailable ()`, emits `'available'`.
Otherwise, if `isLocked ()`, emits `'locked'`.

## `reset ()`
Sets `fails` to `0` and calls `notifyOnState ()`.

## `tryCreateJob (rq = {})`
Unless `isAvailable ()`, returns `null`. 

Otherwise, calls [createJob](https://github.com/do-/node-doix/wiki/Application#createjob-rq--) and returns its result.

The following handlers are assigned to the job's events:
* on `end`, the `fails` count is set to `0`;
* on `error`, the `fails` count is incremented;
* on `finished`, `this.onJobFinished (job)` is called.

## `onJobFinished (job)`
`getTimeout ()` is called and 
* if it returns `Infinity`, `notifyOnState ​()` is called;
* оtherwise, the following is scheduled with the corresponding delay:
  * reset the `busy` flag to `false`;
  * call `notifyOnState ()`.

# Events
| Name  | When emitted 
| ------| -- | 
| `available` | When the bottleneck gets _free_ and not locked
| `locked` | When the bottleneck gets locked