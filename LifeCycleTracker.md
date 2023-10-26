`LifeCycleTracker` is an abstract parent for classes tracking lifecycles of [event emitters](https://nodejs.org/docs/latest/api/events.html) by transforming their events into [winston](https://github.com/winstonjs/winston) style log information and feeding it to specified `.logger`s.

For this, each `LifeCycleTracker` descendant must implement several methods corresponding to event types: 
* `startMessage` for `'start'` event, 
* `finishMessage` for `'finish'` event, 

etc. `${event}Message` for all supported event types.

Each such method receives the event's payload and must return either a `message` string or a complete `{level, message}` object to be fed to its `.logger`.

# Descendants
| Name  | Observed event emitter
| ------| -- |
| [JobLifeCycleTracker](https://github.com/do-/node-doix/wiki/JobLifeCycleTracker) | [Job](https://github.com/do-/node-doix/wiki/Job)
| [DbEventLogger](https://github.com/do-/node-doix-db/wiki/DbEventLogger) | [DbClient](https://github.com/do-/node-doix-db/wiki/DbClient)

# Constructor

Takes a single parameter: the `emitter` to subscribe to.

# Properties

| Name  | Description
| ------| -- |
| `start` | [`Date.now ()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/now) for the moment of the `'start'` event
| `logger` | a [winston](https://github.com/winstonjs/winston) compatible logger instance (local [ConsoleLogger](ConsoleLogger) will do)

# Methods

## `getLevel (event)`
Returns the log level name based on the event name. In the default implementation, returns `'error'` for `'error'`, `'info'` otherwise.

## `getPrefix (payload)`
If non-empty, the returned string (supposed to be the logged context's unique id) is prepended to the log message. An empty string in the default implementation.

## `startMessage ()`
Sets `this.start` to [Date.now()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/now) and returns `'>'`. 

## `finishMessage ()`
Returns `'< ${Date.now () - this.start} ms'`.

## `errorMessage (error)`
Returns the Error's [stack](https://nodejs.org/dist/latest/docs/api/errors.html#errorstack) with normalized whitespace, to fit in one line of a text file.

If `error` is not an Error instance, just converts it `toString ()`.
