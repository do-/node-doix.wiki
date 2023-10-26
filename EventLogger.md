`EventLogger` is an abstract parent for classes tracking lifecycles of [event emitters](https://nodejs.org/docs/latest/api/events.html) by transforming their events into [winston](https://github.com/winstonjs/winston) style log information and feeding it to specified `.logger`s.

For this, each `EventLogger` descendant must implement several methods corresponding to event types: 
* `startMessage` for `'start'` event, 
* `finishMessage` for `'finish'` event, 

etc. `${event}Message` for all supported event types.

Each such method receives the event's payload and must return a `{level, message}` object to be fed to `.logger`.

# Descendants
| Name  | Observed event emitter
| ------| -- |
| [JobEventLogger](https://github.com/do-/node-doix/wiki/JobEventLogger) | [https://github.com/do-/node-doix/wiki/Job](https://github.com/do-/node-doix/wiki/Job)
| [DbEventLogger](https://github.com/do-/node-doix-db/wiki/DbEventLogger) | [DbClient](https://github.com/do-/node-doix-db/wiki/DbClient)

# Constructor

Takes a single parameter: the `emitter` to subscribe to.

# Properties

| Name  | Description
| ------| -- |
| `now` | [`Date.now ()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/now) for the moment of creation
| `logger` | a [winston](https://github.com/winstonjs/winston) compatible logger instance (local [ConsoleLogger](ConsoleLogger) will do)
| `prefix` | if non-empty, this string (supposed to be the observed emitter's unique id) is prepended to all log messages (see below)

# Methods
## `errorToString (error)`
Returns the Error's [stack](https://nodejs.org/dist/latest/docs/api/errors.html#errorstack) with normalized whitespace, to fit in one line of a text file.

If `error` is not an Error instance, just converts it `toString ()`.

## `message (message, level = 'info')`
A helper method that:
* defaults `level` (mandatory in [winston](https://github.com/winstonjs/winston)) to `'info'`;
* prepends `this.prefix` to the `message` text;
* returns the `{message, level}` info object.

## `errorMessage (error)`
Returns `{level: 'error', message: prefix + error}`. For actual [Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error) instances, the stack trace is linearized to fit in one text file line (to be looked up with [grep](https://www.gnu.org/software/grep/manual/grep.html) or similar tools).

## `finishMessage ()`
Returns `{level: 'info', message: prefix + '${duration} ms'}`.