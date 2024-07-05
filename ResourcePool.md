`ResourcePool` is an abstract parent for classes implementing database connection pools and other similar limited size containers for scarce resources sequentially used by several [Job](Job)s.

The key feature here is to assure for each resource to be returned to the pool when it is no longer needed. This is achieved by listening to the `finish` message emitted in the `Job.toComplete ()`'s `finally` block.

Another feature is connecting on demand only. `ResourcePool`s can inject to `Job`s not the resources themselves, but proxy objects with all same asynchronous methods each of which first acquires the resource and then calls its eponymous method.

As a result, the business method called by the `Job` can operate on resources seen as properties of `this` (e. g. `this.db` for the main database connection) without any care about proper acquiring and releasing.

# Constructor

...is absent here. This is a totally abstract class.

# Properties

| Name  | Description
| ------| -- |
| `app` | the [Application](Application) instance this resource belongs to
| `name` | the name with which this resource is registered in `app.pools`
| `wrapper` | This property must be set by each descendant constructor to the wrapper [Class](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes) which instances are injected into `Job`s by this pool. Such class must implement the asynchronous method `release ()`.
| `logger` | A [winston](https://github.com/winstonjs/winston) like Logger object instance to inject by default in resource given out
| `shared` | a [Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set) of properties to be copied in each resource from `this` pool. For function valued properties, this works like using mixins.

# Events

| Name | Payload | When emitted
| ------| -- | -- |
| `acquire` | The new resource instance | At the end of `toSet`. Normally, handlers should call `waitFor` with Promises to complete before the first use (like setting context parameters for a database connection)
| `error` | The error caught | If the `release ()` call is terminated abnormally.

# Methods
## `acquire ()`
This asynchronous method (not implemented in the abstract ancestor) must return a new instance of raw object (such as native driver's database connection) to be used as the single parameter for creating a `new wrapper (raw)` -- that eventually will be injected in a `Job` instance.

## `toSet (job, name)`
This asynchronous method:
* calls `acquire ()`;
* wraps it with `wrapper` class thus producing the resource instance;
* sets `job [name]` to the wrapped acquired resource;
* sets the resource's fields:
  * `.job` to the containing job;
  * `.name` to `name`;
* if the resource has no `.logger` copies `this.logger` or, unless it's defined, `job.logger` there;
* sets other properties with `inject (o)`;
* sets the private TODO field to `[]`, injects the `waitFor` method (as [in Job](https://github.com/do-/node-doix/wiki/Job#tocomplete-));
* schedules `job [name].release ()` to the `job`'s `finish`;
* awaits for all TODO tasks to finish;

## `setProxy (job, resourceName)`
This synchronous method sets `job [resourceName]` to a disposable proxy object mocking a `wrapper` instance and replacing itself with one upon the first use. It has:
* the `job` back reference;
* all properties set with `inject (o)`; 
* all asynchronous methods with names found in `wrapper`'s class. 

Each of these methods:
* first, checks if `job [resourceName]` is (still) pointing to this same proxy object;
* if it is, calls `await toSet (job, resourceName)` thus acquiring a real resource;
* finally, forwards the `arguments` received to its eponymous method real implementation.

## `inject (o)`
This synchronous method, used internally by `toSet` and `setProxy`, sets its 'o.pool' property to `this` and copies from `this` to `o` all properties which names are listed in `this.shared` and are yet absent from `o`.