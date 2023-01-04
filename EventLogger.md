`EventLogger` is an abstract parent for classes tracking lifecycles of [event emitters](https://nodejs.org/docs/latest/api/events.html) (such as [Job](Job)) by transforming events emitted into [winston](https://github.com/winstonjs/winston) style log information and feeding it to own emitters' `.logger`s.

For this, each `EventLogger` descendant must implement several methods corresponding to event types: `startMessage` for `'start'` event, `finishMessage` for `'finish'` event, etc. `${event}Message` for all supported event types.

Each such method receives same parameters as come with the event and must return a `{level, message}` object to be fed to `.logger`.

The base `EventLogger` have none of those `${event}Message` methods, but its constructor scans `this` for them and does the necessary subscription, so derived classes have to only implement formatting.

# Constructor

Takes a single parameter: the `emitter` to subscribe to.

# Properties

| Name  | Description
| ------| -- |
| `now` | [`Date.now ()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/now) for the moment of creation
| `prefix` | if non-empty, this string (supposed to be the observed emitter's unique id) is prepended to all log messages (see below)

# Methods
## `message (message, level = 'info')`
A helper method that:
* defaults `level` (mandatory in [winston](https://github.com/winstonjs/winston)) to `'info'`;
* prepends `this.prefix` to the `message` text;
* returns the `{message, level}` info object.
