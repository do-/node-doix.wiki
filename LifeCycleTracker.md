`LifeCycleTracker` is an abstract parent for classes tracking lifecycles of [event emitters](https://nodejs.org/docs/latest/api/events.html) by transforming their events into [winston](https://github.com/winstonjs/winston) style log information and feeding it to specified `.logger`s.

To do this, `LifeCycleTracker` implements the following methods: 
* `startMessage` for `'start'` event, 
* `errorMessage` for `'error'` event, 
* `finishMessage` for `'finish'` event, 

plus its descendants implement additional `${event}Message` methods for each other supported `event`.

Each such method receives the event's payload and must return either a `message` string or a complete `{level, message}` object to be fed to its `.logger`.

It's presumed that each of `'start'` and `'finish'` events are emitted exactly once in a lifetime of the observable object.

# Descendants
| Name  | Observed event emitter
| ------| -- |
| [JobLifeCycleTracker](https://github.com/do-/node-doix/wiki/JobLifeCycleTracker) | [Job](https://github.com/do-/node-doix/wiki/Job)
| [DbCallTracker](https://github.com/do-/node-doix-db/wiki/DbCallTracker) | [DbCall](https://github.com/do-/node-doix-db/wiki/DbCall)
| [HttpRouterLifeCycleTracker](https://github.com/do-/node-doix-http/wiki/HttpRouterLifeCycleTracker) | [HttpRouter](https://github.com/do-/node-doix-http/wiki/HttpRouter) |

# Constructor
## Parameters
| Name  | Description
| ------| -- |
| `emitter` | The [event emitter](https://nodejs.org/docs/latest/api/events.html) to observe
| `logger` | A [winston](https://github.com/winstonjs/winston) logger instance, [ConsoleLogger](ConsoleLogger) or a compatible object

# Properties

| Name  | Description
| ------| -- |
| `prefix` | If set, this string is prepended to every message text. It's presumed to be some identifier of the logging context.
| `start` | [`Date.now ()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/now) for the moment of the `'start'` event

# Methods

## `getLevel (event)`
Returns the log level name based on the event name. In the default implementation, returns `'error'` for `'error'`, `'info'` otherwise.

## `startMessage ()`
Sets `this.start` to [Date.now()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/now) and returns `'>'`. 

## `finishMessage ()`
Returns `'< ${Date.now () - this.start} ms'`.

## `errorMessage (error)`
Returns the Error's [stack](https://nodejs.org/dist/latest/docs/api/errors.html#errorstack) with normalized whitespace, to fit in one line of a text file.

If `error` is not an Error instance, just converts it `toString ()`.
