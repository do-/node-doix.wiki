`ResourcePool` is an abstract parent for classes implementing database connection pools and other similar limited size containers for scarce resources sequentially used by several [Job](Job)s.

The key feature here is to assure for each resource to be returned to the pool when it is no longer needed. This is achieved by listening to the `finish` message emitted in the `Job.toComplete ()`'s `finally` block.

Another feature is connecting on demand only. `ResourcePool`s can inject to `Job`s not the resources themselves, but proxy objects with all same asynchronous methods each of which first acquires the resource and then calls its eponymous method.

As a result, the business method called by the `Job` can operate on resources seen as properties of `this` (e. g. `this.db` for the main database connection) without any care about proper acquiring and releasing.

# Constructor

...is absent here. This is a totally abstract class.

| Name  | Description
| ------| -- |
| `wrapper` | This property must be set by each descendant constructor to the wrapper [Class](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes) which instances are injected into `Job`s by this pool. Such class must implement the asynchronous method `release ()`.