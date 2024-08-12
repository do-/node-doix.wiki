`Router` is a general purpose message processor that only forwards each incoming message to the first known child processor that is ready to accept it. 

Think Apache HTTP Server's [`<VirtualHost>`](https://httpd.apache.org/docs/current/mod/core.html#virtualhost) with multiple [`<Location>`](https://httpd.apache.org/docs/current/mod/core.html#location)s. Or just a [`switch`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/switch) statement.

This simple, standalone class is not directly connected to [`Application`](Application)s nor [`Job`](Job)s nor other `doix` internals. But it's designed mainly with [JobSource](JobSource)s as message processors in mind. 

Note that, a single `Router` instance may simultaneously host `JobSource`s bound to different `Application`s. Think again `<VirtualHost>` with nested `<Location>`s having totally different [handlers](https://httpd.apache.org/docs/current/mod/core.html#sethandler) set.

`Router` intercepts both uncaught errors and unhandled `error` events from child processors and publishes it as its own `error` events. It's the caller responsibility to set up an `error` handler for `Router`: otherwise, the entire node process may be shut down.

# Properties
| Name  | Description
| ----------| -------- | 
| `name` | the name of this router to use in logs etc.
| `logger` | A [winston](https://github.com/winstonjs/winston) Logger
| `tracker` | the [Tracker](https://github.com/do-/node-events-to-winston) listening to the router's events and registering them with `logger`

# Events
| Name  | Description
| ----------| -------- | 
| `start` | By convention, must be emitted at the end of `listen ()`
| `error` | emitted when a processor throws an error or, being an event emitter itself, emits an `error` event that it doesn't handle
| `finish` | By convention, must be emitted just after the router stopped receiving messages

# Methods
## `add ({process, test})`
Registers a new child message processor and sets its `router` back reference. It must be an object with two synchronous methods:

| Name | Required? | Description
| ----------| -------- | - |
| `test`    | optional | to detect if the message is acceptable for this processor
| `process` | required | to actually process the message

The argument object is not required to inherit from any common ancestor. It may be an ad hoc object with two lambda valued properties. On the other hand, any `Router` instance fits too: routers can be nested.

If `test` is missing, it defaults to `() => true`. Normally, each router must have such a catch-all processor registered the last (as `switch`'s `default` clause): at least, to report errors on non-processed messages.

## `listen ()`
Doesn't actually start any listening process but checks all child processors: if `error` handler is not set, adds one to broadcast the error by emitting own `error` event.

This method should be called from `super` in any derived router class.

## `process (message)`

Scans the list of previously `add`ed processors, in the order they were added.

Skips all of them having the `test` method not returning `true` for `test (message)` call.

For the first non-skipped processor, `process (message)` is called and `undefined` is returned.